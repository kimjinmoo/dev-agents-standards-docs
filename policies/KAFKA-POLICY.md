# Kafka 리뷰 정책

- 정책 버전: 1.0.1 (2026-12-02) — 1.0.1 은 형식 정비(판정 변화 없음)
- 상태: 시행
- 관련 문서: `KAFKA-RDB-CONSISTENCY-POLICY.md`(DB 와 함께 쓸 때) · `../harness/SEVERITY-AND-VERDICT.md`(심각도) · `../review-profile.md`(토픽 등급)
- 적용 대상: Kafka 프로듀서·컨슈머 코드, 토픽·스키마 정의, Kafka 클라이언트 설정
- 기준 스택: Java/Kotlin · Spring for Apache Kafka (다른 클라이언트에도 규칙 본문은 그대로 적용하고 탐지 신호만 바꿔 읽는다)
- 범위 밖: Kafka Streams·ksqlDB 토폴로지, 브로커 운영(용량·업그레이드), Kafka Connect 커넥터 내부 구현
- DB 와 함께 쓰는 경우의 규칙은 `KAFKA-RDB-CONSISTENCY-POLICY.md` 가 우선한다

## 한눈에

Kafka 를 쓰는 코드에서 **메시지 유실 · 중복 · 순서 뒤바뀜 · 형식 호환성 파기**를 막는 규칙이다. 전달 보장은 「적어도 한 번」이라는 전제에서 출발한다 — 유실은 설정과 커밋 순서로 막고, 중복은 컨슈머가 견딘다.

가장 중요한 규칙 다섯 가지:

| # | 규칙 | ID |
|---|---|---|
| 1 | 오프셋은 처리가 끝난 뒤에만 커밋한다 | KC-01 |
| 2 | 컨슈머는 횟수가 정해진 재시도 + DLT + 예외 분류를 갖는다. 예외를 삼키지 않는다 | KC-02 · KC-03 |
| 3 | 중요 이벤트 프로듀서는 `acks=all` 과 멱등성을 명시한다 | KP-01 |
| 4 | 발행 중인 이벤트 스키마에 호환되지 않는 변경을 하지 않는다 | KT-01 |
| 5 | 순서가 필요한 토픽은 집합체 식별자를 키로 쓴다 | KP-03 |

## 목차

0. 읽는 법 — 이벤트 등급 · 순서 요구
1. 프로듀서 (KP)
2. 컨슈머 (KC)
3. 토픽·스키마 (KT)
4. 보안 (KS)
5. 관측 (KO)
6. 흔한 오탐
- 부록 A — 작성자 점검표

---

## 0. 읽는 법

각 규칙은 `ID · 심각도 · 규칙 · 이유 · 탐지 신호` 로 적는다. 심각도 정의와 판정 기준은 `harness/SEVERITY-AND-VERDICT.md` 를 따른다.

**이벤트 등급.** 규칙의 심각도는 이벤트 등급에 따라 달라진다.

| 등급 | 뜻 | 판단 근거 |
|---|---|---|
| 중요 이벤트 (기본값) | 유실·중복·순서 뒤바뀜이 업무 오류로 이어지는 이벤트 | 아래에 해당하지 않으면 전부 중요 이벤트로 본다 |
| 유실 허용 이벤트 | 일부 유실돼도 업무 결과가 달라지지 않는 이벤트 (클릭 로그·지표 등) | `review-profile.md` 의 「유실 허용 토픽」 목록에 토픽 이름이 있을 때만 |

등급을 알 수 없으면 중요 이벤트로 본다. 코드 주석이나 PR 설명의 「유실돼도 됨」 주장만으로는 등급을 낮추지 않는다 — 프로파일에 등재돼야 한다.

**순서 요구.** 같은 집합체(주문·계좌 등)의 이벤트가 발생 순서대로 처리돼야 하면 「순서 요구 토픽」이다. 프로파일에 명시가 없으면, 상태 변경 이벤트(생성·변경·취소·삭제가 한 토픽에 섞임)는 순서 요구로 본다.

---

## 1. 프로듀서 (KP)

| ID | 심각도 | 규칙 | 이유 | 탐지 신호 |
|---|---|---|---|---|
| KP-01 | BLOCKER (유실 허용 이벤트는 면제) | 중요 이벤트 프로듀서는 `acks=all` 과 `enable.idempotence=true` 를 **명시**한다. | `acks=0/1` 은 리더 장애 때 응답받은 메시지가 사라진다. 클라이언트 버전에 따라 기본값이 다르고, `acks=1` 을 명시하면 멱등성이 조용히 꺼지는 버전이 있어 기본값에 기대면 안 된다. | `acks: 1`·`acks: 0`·`ProducerConfig.ACKS_CONFIG`, `enable.idempotence: false`, 프로듀서 설정에 두 키가 아예 없음 |
| KP-02 | MAJOR | `send()` 결과를 반드시 처리한다. 실패 시 재시도·보상·경보 중 하나가 있어야 한다. | `KafkaTemplate.send()` 는 비동기다. 반환된 future 를 버리면 전송 실패가 로그 한 줄 없이 사라진다. | `kafkaTemplate.send(...)` 의 반환값 미사용, `whenComplete`/`addCallback`/`get(timeout)` 없음, 전역 `ProducerListener` 도 없음 |
| KP-03 | MAJOR | 순서 요구 토픽은 집합체 식별자를 메시지 키로 쓴다. 키 없는 전송, 매번 달라지는 키(UUID·타임스탬프) 금지. | 순서는 파티션 안에서만 보장되고 파티션은 키로 정해진다. 키가 없으면 같은 주문의 「생성」과 「취소」가 다른 파티션으로 가 순서가 뒤집힌다. | `send(topic, value)` 2인자 호출, 키에 `UUID.randomUUID()` · 이벤트 ID 사용 |
| KP-04 | MAJOR | 멱등성 사용 시 `max.in.flight.requests.per.connection ≤ 5`. 멱등성을 끈 프로듀서가 재시도를 쓰면 `max.in.flight = 1`. | 범위를 넘으면 재시도된 배치가 뒤 배치보다 늦게 기록돼 순서가 깨진다. | `max.in.flight` 값 6 이상, `enable.idempotence=false` + `retries>0` + `max.in.flight>1` |
| KP-05 | MAJOR | 요청 처리 스레드에서 `send().get()` 을 시간 제한 없이 부르지 않는다. 제한 시간과 초과 시 처리를 둔다. | 브로커 장애 때 `max.block.ms`·`delivery.timeout.ms`(기본 60초·120초) 동안 요청 스레드가 전부 묶여 서비스 전체가 멈춘다. | `.get()` 무인자 호출, `.join()` |
| KP-06 | MAJOR | 트랜잭션 프로듀서의 `transaction-id-prefix`(transactional.id)는 인스턴스마다 고유해야 한다. | 같은 transactional.id 를 쓰는 두 인스턴스는 서로를 좀비로 보고 차단(fencing)해 `ProducerFencedException` 이 번갈아 난다. | 고정 문자열 prefix, 호스트명·파드명·난수가 섞이지 않음, 다중 인스턴스 배포 |
| KP-07 | MAJOR | 메시지 본문은 `review-profile.md` 의 최대 크기(기본 1MB)를 넘지 않게 설계한다. 큰 내용은 저장소에 두고 참조만 싣는다. `max.request.size`·`message.max.bytes` 를 올려 해결하지 않는다. | 큰 메시지는 브로커 복제·컨슈머 메모리·처리 시간 제한을 한꺼번에 압박한다. 한도를 올리면 프로듀서·브로커·컨슈머 세 곳 설정이 어긋나는 순간 전송 또는 소비가 멈춘다. | 파일 바이트·Base64·무제한 목록을 본문에 실음, `max.request.size` 상향 |
| KP-08 | MINOR | `delivery.timeout.ms`, `linger.ms`, `compression.type` 을 의도를 갖고 명시한다. | 기본값 그대로면 장애 때 얼마 동안 재시도하다 포기하는지 아무도 모른다. | 프로듀서 설정에 해당 키 없음 |
| KP-09 | MAJOR | 프로듀서는 재사용한다. 요청마다 `KafkaProducer`·`ProducerFactory` 를 새로 만들지 않는다. | 생성마다 연결·메타데이터 조회·버퍼 할당이 일어나 지연이 커지고, 닫지 않으면 연결과 메모리가 샌다. | 메서드 안의 `new KafkaProducer`, `new DefaultKafkaProducerFactory` |

## 2. 컨슈머 (KC)

| ID | 심각도 | 규칙 | 이유 | 탐지 신호 |
|---|---|---|---|---|
| KC-01 | BLOCKER | 오프셋은 **처리가 끝난 뒤에만** 커밋한다. 처리 완료 전 ack, 다른 스레드로 넘기고 바로 반환, `enable.auto.commit=true` + 비동기 처리 금지. | 커밋된 뒤 처리가 실패하거나 프로세스가 죽으면 그 메시지는 다시 오지 않는다 — 유실. | 리스너 안의 `@Async` 호출·`executor.submit`·`CompletableFuture.runAsync`·코루틴 `launch` 뒤 반환, `ack.acknowledge()` 가 처리 코드보다 앞, `enable.auto.commit: true` |
| KC-02 | BLOCKER | 리스너는 예외를 삼키지 않는다. 잡았으면 다시 던지거나, DLT 로 보내거나, 「버려도 되는 이유」를 코드에 남긴다. | `catch (Exception e) { log.error(...) }` 로 끝나면 컨테이너는 성공으로 보고 오프셋을 넘긴다 — 실패한 메시지가 조용히 유실된다. | 리스너 본문 전체를 감싼 try-catch 에 rethrow 없음 |
| KC-03 | BLOCKER | 오류 처리 전략을 명시한다: 횟수가 정해진 재시도 + 소진 시 DLT(`DeadLetterPublishingRecoverer` 또는 동등 수단) + 재시도해도 소용없는 예외의 분류. | 기본 `DefaultErrorHandler` 는 10번 시도 뒤 **로그만 남기고 건너뛴다**(유실). 반대로 무한 재시도는 독약 메시지 하나가 파티션 전체를 영원히 막는다. | `DefaultErrorHandler`·`CommonErrorHandler` 빈 없음, 회복기(recoverer) 인자 없는 생성, `FixedBackOff(…, UNLIMITED_ATTEMPTS)`, `addNotRetryableExceptions` 없음 |
| KC-04 | BLOCKER | 역직렬화 실패를 처리한다: `ErrorHandlingDeserializer` 로 감싸고 실패 레코드는 DLT 로 보낸다. | 역직렬화 예외는 리스너에 닿기 전 `poll()` 에서 난다. 감싸지 않으면 같은 레코드에서 무한히 실패해 그 파티션의 소비가 멈춘다. | `value-deserializer` 가 `JsonDeserializer`·Avro 역직렬화기 직접 지정, `ErrorHandlingDeserializer` 없음 |
| KC-05 | MAJOR | 한 번의 poll 분량 처리 시간이 `max.poll.interval.ms` 를 넘지 않게 한다. 느린 외부 호출이 있으면 `max.poll.records` 를 줄이고 호출에 제한 시간을 둔다. | 초과하면 컨슈머가 그룹에서 쫓겨나 리밸런스가 나고, 처리 중이던 메시지가 다른 인스턴스에서 다시 처리된다. 반복되면 그룹 전체가 일을 못 한다. | 리스너 안의 제한 시간 없는 HTTP·DB 호출, `Thread.sleep`, 차단 재시도의 총 대기 시간이 `max.poll.interval.ms` 초과 |
| KC-06 | MAJOR | 순서 요구 토픽은 파티션 안에서 병렬 처리하지 않는다. 논블로킹 재시도(`@RetryableTopic`)도 쓰지 않는다. | 같은 파티션의 레코드를 스레드 풀로 나누거나 재시도 토픽으로 빼면 뒤 이벤트가 앞 이벤트보다 먼저 처리된다. | 순서 요구 토픽 리스너의 `parallelStream`·스레드 풀, `@RetryableTopic` |
| KC-07 | MAJOR | 운영 중인 컨슈머의 `group.id` 를 바꾸지 않는다. 새 그룹은 `auto.offset.reset` 을 명시하고 선택 이유를 남긴다. | 그룹 ID 가 바뀌면 저장된 오프셋을 잃는다. `latest` 면 배포 틈의 메시지 유실, `earliest` 면 보존 기간 전체 재처리. | `group-id`·`groupId` 값 변경 diff, `auto-offset-reset` 없음 |
| KC-08 | MAJOR | 트랜잭션 프로듀서가 쓰는 토픽을 읽는 컨슈머는 `isolation.level=read_committed`. | 기본값 `read_uncommitted` 는 중단(abort)된 트랜잭션의 메시지도 읽는다. | 상류가 트랜잭션 프로듀서인데 컨슈머에 `isolation.level` 없음 |
| KC-09 | MAJOR | 배치 리스너는 부분 실패를 다룬다: 실패한 레코드 위치를 알리거나(`BatchListenerFailedException`), 배치 전체 재처리가 안전하도록 멱등하게 만든다. | 배치 중간에서 예외가 나면 배치 전체가 다시 온다. 앞쪽 레코드는 두 번 처리된다. | `List<ConsumerRecord>`·`batch = "true"` 리스너에 실패 위치 처리 없음 |
| KC-10 | MAJOR | DLT 에는 감시(적재 건수 경보)와 재처리 경로가 있어야 한다. 원본 토픽·파티션·오프셋·예외 정보를 헤더로 보존한다. | 아무도 보지 않는 DLT 는 지연된 유실이다. | DLT 토픽만 만들고 소비자·경보·재처리 수단 언급 없음 |
| KC-11 | MAJOR | 컨슈머는 파티션 소유가 언제든 바뀐다고 가정한다. 인스턴스 메모리의 상태(맵·카운터·로컬 캐시)에 처리 결과가 의존하면 안 된다. | 리밸런스 뒤 다른 인스턴스가 이어받으면 메모리 상태는 없다. | 리스너 클래스의 `static`·필드 컬렉션에 누적 후 판단 |
| KC-12 | MINOR | `concurrency` 는 파티션 수 이하로 둔다. 수동 ack 모드를 쓰면 모든 경로(조기 반환 포함)에서 ack 또는 예외가 보장돼야 한다. | 파티션보다 많은 스레드는 논다. ack 가 빠진 경로는 재시작 때 중복 처리로 나타난다. | `concurrency` > 파티션 수, `MANUAL` ack 모드에서 `return` 전 ack 누락 |
| KC-13 | MAJOR | `JsonDeserializer` 의 신뢰 패키지에 `*` 를 쓰지 않는다. 역직렬화 대상 타입을 고정하거나 패키지를 한정한다. | 메시지 헤더의 타입 이름대로 임의 클래스를 만들게 되면 역직렬화 공격 경로가 열리고, 프로듀서의 클래스 이름에 컨슈머가 묶인다. | `spring.json.trusted.packages: "*"`, `addTrustedPackages("*")` |

## 3. 토픽·스키마 (KT)

| ID | 심각도 | 규칙 | 이유 | 탐지 신호 |
|---|---|---|---|---|
| KT-01 | BLOCKER | 이미 발행 중인 이벤트 스키마에 호환되지 않는 변경을 하지 않는다: 필드 삭제·이름 변경·타입 변경·필수 필드 추가·기존 값의 의미 변경. 필요하면 새 버전 토픽(`…v2`)이나 새 이벤트 타입으로 낸다. | 프로듀서와 컨슈머는 동시에 배포되지 않고, 토픽에는 옛 형식 메시지가 남아 있다. 호환이 깨지면 배포 순간 역직렬화 실패나 잘못된 값 처리가 난다. | 이벤트 DTO·Avro·Protobuf·JSON 스키마 파일의 필드 삭제·rename·타입 변경, Protobuf 필드 번호 재사용 |
| KT-02 | BLOCKER | 키로 순서를 보장하는 토픽의 파티션 수를 늘리지 않는다. 늘려야 하면 새 토픽으로 옮기는 계획이 있어야 한다. | 파티션 수가 바뀌면 같은 키가 다른 파티션으로 간다. 옛 파티션의 미처리 이벤트와 새 파티션의 이벤트 순서가 뒤집힌다. | `NewTopic`·IaC 의 `partitions` 증가 diff |
| KT-03 | MAJOR | 토픽은 코드나 IaC 로 선언한다(`auto.create.topics.enable` 에 기대지 않는다). 중요 이벤트 토픽은 복제 계수 3 이상, `min.insync.replicas` 2 이상, 보존 정책 명시. | 자동 생성 토픽은 브로커 기본값(흔히 파티션 1·복제 1)으로 만들어져 브로커 한 대 장애에 데이터가 사라진다. `acks=all` 도 `min.insync.replicas=1` 이면 보호가 없다. | 새 토픽 이름이 코드에만 등장하고 선언 없음, `replicas(1)`, `min.insync.replicas` 없음 |
| KT-04 | MAJOR | 스키마 변경은 호환 방향에 맞는 순서로 배포한다: 필드 추가는 컨슈머 먼저, 필드 사용 중단은 프로듀서가 마지막. 컨슈머는 모르는 필드와 모르는 enum 값을 견뎌야 한다. | 순서가 뒤집히면 새 형식 메시지를 옛 컨슈머가 받아 실패한다. | `FAIL_ON_UNKNOWN_PROPERTIES=true`, enum 역직렬화에 기본값 처리 없음, PR 설명에 배포 순서 없음 |
| KT-05 | MAJOR | 이벤트 본문에 공통 봉투 항목을 싣는다: `eventId`(전역 고유) · `eventType` · `occurredAt`(UTC) · `schemaVersion` · 집합체 식별자 · 추적 ID. | `eventId` 없이는 컨슈머가 중복을 가려낼 수 없고, `occurredAt`·버전 없이는 순서가 뒤바뀐 이벤트를 판별할 수 없다. | 새 이벤트 클래스에 해당 필드 없음 |
| KT-06 | MAJOR | 압축(compact) 토픽은 모든 메시지에 키가 있어야 하고, 삭제는 툼스톤(null 값)으로 표현하며 컨슈머가 null 값을 처리한다. 운영 중인 토픽의 `cleanup.policy` 를 바꾸지 않는다. | 키 없는 메시지는 압축 토픽에 기록되지 않는다. 정책을 바꾸면 기존 데이터가 예상과 다르게 지워진다. | `cleanup.policy=compact` 토픽에 키 없는 전송, 컨슈머의 null 값 미처리 |
| KT-07 | MAJOR | 보존 기간은 「컨슈머가 멈춰 있을 수 있는 최대 시간 + 복구 여유」보다 길어야 한다. | 컨슈머 장애가 보존 기간보다 길어지면 안 읽은 메시지가 지워진다. | `retention.ms` 가 수 시간 이하, 단축 diff |
| KT-08 | MINOR | 토픽 이름은 `review-profile.md` 의 이름 규칙을 따른다(기본 `<도메인>.<엔터티>.<이벤트>.v<N>`). | 이름에 버전과 소유 도메인이 없으면 호환 불가 변경 때 옮겨 갈 자리가 없다. | 규칙에 맞지 않는 새 토픽 이름 |

## 4. 보안 (KS)

| ID | 심각도 | 규칙 | 이유 | 탐지 신호 |
|---|---|---|---|---|
| KS-01 | BLOCKER | 접속 자격증명을 저장소에 넣지 않는다(SASL 비밀번호·키스토어 비밀번호·API 키). 환경변수나 비밀 저장소 참조만 허용. | 저장소에 들어간 비밀은 이력에 영구히 남고 복제본마다 퍼진다. | `sasl.jaas.config` 에 평문 `password=`, `ssl.keystore.password` 값 직접 기재 |
| KS-02 | BLOCKER | 개인정보·인증정보(주민번호·카드번호·비밀번호·토큰)를 평문으로 이벤트에 싣지 않는다. 메시지 본문 전체를 로그에 찍지 않는다. | 토픽은 보존 기간 동안 모든 구독자에게 열려 있고 지우기 어렵다. 로그는 접근 통제가 더 느슨하다. | 이벤트 필드명 `password`·`ssn`·`cardNumber`·`token`, `log.info("{}", record.value())` |
| KS-03 | MAJOR | 운영 프로파일은 암호화 전송(`SASL_SSL`·`SSL`)을 쓰고, 계정은 필요한 토픽·그룹에만 권한을 갖는다. | 평문 전송은 같은 망의 누구나 읽고 위조할 수 있다. | 운영 설정의 `security.protocol: PLAINTEXT`, 와일드카드 ACL |

## 5. 관측 (KO)

| ID | 심각도 | 규칙 | 이유 | 탐지 신호 |
|---|---|---|---|---|
| KO-01 | MAJOR | 새 컨슈머 그룹에는 지연(lag) 감시와 경보 기준이 있어야 한다. | 지연 감시가 없으면 컨슈머가 멈춘 것을 고객 문의로 알게 된다. | 새 `@KafkaListener` 그룹 추가인데 감시 설정·문서 변경 없음 |
| KO-02 | MINOR | 추적 ID 를 헤더로 전달하고 컨슈머 로그에 토픽·파티션·오프셋·`eventId` 를 남긴다. | 장애 때 「어느 메시지에서 무슨 일이 났는지」를 로그만으로 짚을 수 있어야 한다. | 프로듀서의 헤더 전달 없음, 컨슈머 오류 로그에 위치 정보 없음 |

---

## 6. 흔한 오탐 — 발견으로 올리기 전에 확인할 것

- **전역 설정이 이미 처리한다.** 오류 처리기·역직렬화기·`ProducerListener`·프로듀서 기본 설정은 흔히 공통 설정 클래스나 `application.yml`, 사내 공통 라이브러리에 있다. 리스너 파일에 없다는 것만으로 KC-03·KC-04·KP-01·KP-02 를 올리지 않는다 — 설정 파일과 `@Configuration` 클래스를 먼저 읽는다.
- **테스트 코드.** `src/test` 와 내장 브로커·Testcontainers 설정에는 KP-01·KT-03·KS-03 을 적용하지 않는다(KS-01 은 실제 자격증명이면 적용).
- **유실 허용 토픽.** 프로파일에 등재된 토픽이면 KP-01·KC-03 의 DLT 요구를 면제한다.
- **diff 밖의 기존 문제.** 이번 변경이 만들거나 악화시키지 않은 문제는 `PRE-EXISTING` 으로 표시하고 판정에 넣지 않는다.

---

## 부록 A — 작성자 점검표

리뷰를 요청하기 전에 스스로 확인한다. 점검표는 규칙의 요약이지 대체가 아니다.

**프로듀서**
- [ ] `acks=all` · `enable.idempotence=true` 를 명시했다 (KP-01)
- [ ] `send()` 의 실패를 처리한다 (KP-02)
- [ ] 순서가 필요한 이벤트에 집합체 식별자를 키로 썼다 (KP-03)
- [ ] 요청 스레드에서 제한 시간 없이 `get()` 하지 않는다 (KP-05)

**컨슈머**
- [ ] 처리가 끝난 뒤에 오프셋이 커밋된다. 다른 스레드로 넘기고 바로 반환하지 않는다 (KC-01)
- [ ] 예외를 삼키지 않는다 (KC-02)
- [ ] 재시도 횟수 · DLT · 재시도하지 않을 예외가 정해져 있다 (KC-03)
- [ ] 역직렬화 실패가 파티션을 막지 않는다 (KC-04)
- [ ] 한 번의 poll 분량이 `max.poll.interval.ms` 안에 끝난다 (KC-05)
- [ ] 순서가 필요한 토픽을 파티션 안에서 병렬 처리하지 않는다 (KC-06)

**토픽·스키마**
- [ ] 스키마 변경이 옛 프로듀서·옛 컨슈머와 호환된다. 배포 순서를 PR 에 적었다 (KT-01 · KT-04)
- [ ] 새 토픽을 선언했다 — 복제 계수 · `min.insync.replicas` · 보존 정책 (KT-03)
- [ ] 이벤트에 `eventId` · `occurredAt` · `schemaVersion` 이 있다 (KT-05)

**보안·관측**
- [ ] 자격증명·개인정보가 코드·이벤트·로그에 없다 (KS-01 · KS-02)
- [ ] 새 컨슈머 그룹의 지연 감시가 있다 (KO-01)

**DB 와 함께 쓴다면** → `KAFKA-RDB-CONSISTENCY-POLICY.md` 의 점검표도 확인한다.
