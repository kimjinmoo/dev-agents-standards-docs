# RDB 방언 부록 — PostgreSQL · MySQL(InnoDB)

- 정책 버전: 1.0.1 (2026-12-02) — 1.0.1 은 형식 정비(판정 변화 없음)
- 상태: 시행
- 관련 문서: `RDB-POLICY.md`(규칙 본문) · `../review-profile.md`(엔진·버전)
- `RDB-POLICY.md` 의 규칙을 엔진별로 구체화한다. 규칙 ID 는 본문 것을 그대로 쓴다
- 대상 엔진은 `review-profile.md` 의 「RDB 엔진·버전」에서 읽는다. 적혀 있지 않으면 마이그레이션 문법·JDBC URL·드라이버 의존성으로 추정하고, 추정했다는 사실을 보고서에 적는다
- 버전에 따라 동작이 다른 항목은 버전을 명시했다. 대상 버전을 모르면 `NEEDS-INFO` 로 묻는다
- 여기 없는 엔진(Oracle·SQL Server 등)은 본문 규칙만 적용하고, 엔진 특성에 달린 판단(RM-04·RM-05·RM-07·RT-05·RT-08)은 `NEEDS-INFO` 로 올린다

## 한눈에

같은 SQL 이 엔진에 따라 **즉시 끝나기도 하고 테이블을 몇 시간 멈추기도 한다.** 이 부록은 `RDB-POLICY.md` 의 규칙을 PostgreSQL 과 MySQL(InnoDB)에서 어떻게 지키는지를 나란히 적는다. 새 규칙은 없다.

가장 자주 틀리는 차이 다섯 가지:

| # | 주제 | PostgreSQL | MySQL |
|---|---|---|---|
| 1 | DDL 과 트랜잭션 | 묶인다 — 실패하면 전부 롤백 | 문장마다 암묵적 커밋 — 반쯤 적용된 채 남는다 |
| 2 | 온라인 인덱스 생성 | `CONCURRENTLY` + 비트랜잭션 마이그레이션 | `ALGORITHM=INPLACE, LOCK=NONE` 명시 |
| 3 | 기본 격리 수준 | `READ COMMITTED` | `REPEATABLE READ` |
| 4 | 범위 잠금 | 찾은 행만 | 틈새까지 잠근다 — 교착이 흔하다 |
| 5 | 잠금 대기 초과 | 문장 실패 → 트랜잭션 중단 | 그 문장만 롤백, 트랜잭션은 열린 채 남는다 |

## 목차

1. 마이그레이션
2. 스키마·타입
3. 트랜잭션·잠금
4. 연결·드라이버

---

## 1. 마이그레이션

| 주제 (규칙) | PostgreSQL | MySQL 8.0+ (InnoDB) |
|---|---|---|
| DDL 과 트랜잭션 (RM-09) | DDL 이 트랜잭션에 묶인다. 실패하면 파일 전체가 롤백된다 | DDL 마다 **암묵적 커밋**. 파일 중간에서 실패하면 앞 문장은 적용된 채 남는다 → 파일당 DDL 하나 |
| 인덱스 생성 (RM-04) | `CREATE INDEX CONCURRENTLY` 를 쓴다. 일반 `CREATE INDEX` 는 생성 내내 쓰기를 막는다. `CONCURRENTLY` 는 **트랜잭션 블록 안에서 실행할 수 없다** → Flyway 는 해당 스크립트를 비트랜잭션으로(스크립트 설정 `executeInTransaction=false`), Liquibase 는 `runInTransaction="false"`. 실패하면 `INVALID` 인덱스가 남으므로 지우고 다시 만든다 | `ALTER TABLE … ADD INDEX …, ALGORITHM=INPLACE, LOCK=NONE` 처럼 **알고리즘과 잠금을 명시**한다. 명시하면 온라인으로 못 할 때 조용히 테이블 복사로 넘어가지 않고 오류로 멈춘다 |
| 컬럼 추가 (RM-04) | 기본값 없는 추가, 그리고 11+ 에서 **상수 기본값** 추가는 메타데이터만 바꾼다. 휘발성 기본값(`now()` 는 문장 시각으로 고정되므로 해당 없음 · `gen_random_uuid()`·`random()` 등)은 테이블을 다시 쓴다 | `ALGORITHM=INSTANT` (8.0.12+ 는 맨 끝 컬럼만, 8.0.29+ 는 위치 무관). 명시해서 즉시 처리가 안 되면 실패하게 한다 |
| NOT NULL 추가 (RM-05) | `SET NOT NULL` 은 강한 잠금 아래 전체 검사를 한다. 대형 테이블은 ① `ADD CONSTRAINT … CHECK (col IS NOT NULL) NOT VALID` ② `VALIDATE CONSTRAINT` (약한 잠금) ③ `SET NOT NULL` (12+ 는 검증된 CHECK 가 있으면 검사 생략) ④ CHECK 삭제 | NULL 허용 → NOT NULL 변경은 INPLACE 로 가능하나 테이블을 재구성한다(쓰기는 허용, 시간·I/O 큼). 대형 테이블은 온라인 스키마 변경 도구 검토 |
| 외래 키 추가 (RM-04) | `ADD CONSTRAINT … FOREIGN KEY … NOT VALID` 뒤 별도 문장으로 `VALIDATE CONSTRAINT` | `foreign_key_checks=1`(기본)에서는 `COPY` 알고리즘만 가능 — 쓰기가 막힌다. 대형 테이블은 온라인 스키마 변경 도구를 쓰거나 FK 를 두지 않는 팀 규칙을 따른다 |
| 컬럼 타입 변경 (RM-04) | 대부분 테이블 재작성 + 강한 잠금. 예외: `varchar(n)` 길이 늘리기, `varchar` → `text` 등 이진 호환 변경 | 대부분 `COPY`(쓰기 차단). 예외: `VARCHAR` 길이 늘리기 중 길이 바이트 수가 같은 범위(255바이트 이하 ↔ 256바이트 이상 경계를 넘지 않음)는 INPLACE |
| 대형 테이블의 차단형 변경 (RM-04) | 새 컬럼 추가 → 이중 쓰기 → 백필 → 전환 → 옛 컬럼 삭제(확장·수축) | `gh-ost`·`pt-online-schema-change` 또는 확장·수축 |
| 잠금 대기 제한 (RM-07) | 마이그레이션 앞에 `SET lock_timeout = '5s'` (+ 필요 시 `statement_timeout`). **잠금을 기다리는 DDL 은 그 뒤에 오는 읽기까지 줄 세운다** — 긴 트랜잭션 하나로 테이블 전체가 멈춘다 | `SET SESSION lock_wait_timeout = 5` (메타데이터 잠금 대기 · 기본값은 1년). 긴 트랜잭션이 메타데이터 잠금을 쥐고 있으면 DDL 이 기다리고, 그 뒤 쿼리가 전부 줄 선다 |
| 복제 영향 (RM-06) | 대량 변경은 WAL 폭증 → 복제 지연·디스크 사용 | 주 서버에서 온라인이어도 복제본에서는 DDL 이 순차 적용돼 **복제 지연**이 생긴다 |
| 제약 삭제·컬럼 삭제 (RM-03) | `DROP COLUMN` 은 메타데이터만 바꿔 빠르지만 되돌릴 수 없다 | `DROP COLUMN` 은 8.0.29+ 에서 INSTANT 가능, 그 전은 테이블 재구성 |

## 2. 스키마·타입

| 주제 (규칙) | PostgreSQL | MySQL 8.0+ (InnoDB) |
|---|---|---|
| 시각 타입 (RS-05) | `timestamptz` 를 쓴다. `timestamp`(시간대 없음) 비권장 | `DATETIME(6)` + 애플리케이션·연결 시간대를 UTC 로 고정. `TIMESTAMP` 는 2038년 한계와 세션 시간대 변환이 있다 |
| 문자 집합 | UTF-8 기본 | `utf8mb4` 를 쓴다. `utf8`(=`utf8mb3`)은 이모지 등 4바이트 문자를 못 담는다. 조인 컬럼끼리 콜레이션이 다르면 인덱스를 못 쓴다 |
| upsert (XC-01) | `INSERT … ON CONFLICT (…) DO UPDATE / DO NOTHING` | `INSERT … ON DUPLICATE KEY UPDATE`. **`REPLACE INTO` 금지** — 삭제 후 삽입이라 자동 증가 값이 바뀌고 FK·트리거에 삭제로 보인다 |
| 대소문자 구분 (RQ-05) | 문자 비교가 대소문자를 구분한다. 구분 없는 검색은 `citext` 또는 `LOWER(col)` 함수 인덱스 | 기본 콜레이션(`_ci`)이 대소문자를 구분하지 않는다. 유일 제약도 `A` 와 `a` 를 같다고 본다 |
| 함수 인덱스 (RQ-05) | 표현식 인덱스 지원 | 8.0.13+ 함수 인덱스 지원 |
| 부분 인덱스 (RS-07) | `CREATE UNIQUE INDEX … WHERE deleted_at IS NULL` 로 소프트 삭제와 유일 제약을 함께 쓸 수 있다 | 부분 인덱스 없음. 생성 컬럼(삭제되지 않았을 때만 값이 있는)에 유일 인덱스를 거는 방식으로 우회 |
| 식별자 길이 (RM-10) | 63바이트 초과분은 조용히 잘린다 | 64자 |

## 3. 트랜잭션·잠금

| 주제 (규칙) | PostgreSQL | MySQL 8.0+ (InnoDB) |
|---|---|---|
| 기본 격리 수준 (RT-08) | `READ COMMITTED` — 같은 트랜잭션 안에서도 문장마다 새 스냅숏. 두 번 읽으면 값이 다를 수 있다 | `REPEATABLE READ` — 첫 읽기 시점의 스냅숏 유지. 단 잠금 읽기(`FOR UPDATE`)와 쓰기는 최신 값을 본다 |
| 범위 잠금 (RT-05) | 틈새 잠금 없음. `FOR UPDATE` 는 찾은 행만 잠근다 | `REPEATABLE READ` 에서 범위 조건·없는 행에 대한 `FOR UPDATE`·`UPDATE`·`DELETE` 가 **틈새(gap·next-key) 잠금**을 건다 → 무관한 삽입이 막히고 교착이 흔하다. 「없으면 삽입」 패턴끼리 교착하는 대표 원인 |
| 직렬화·교착 오류 (RT-04) | 교착 `40P01`, 직렬화 실패 `40001` → 트랜잭션 전체 재시도 | 교착 오류 `1213` → 트랜잭션 전체가 롤백됨, 재시도. **잠금 대기 초과 `1205` 는 기본 설정에서 그 문장만 롤백**하고 트랜잭션은 열린 채 남는다 — 애플리케이션이 명시적으로 롤백해야 한다 |
| 잠금 대기 제한 (RT-05) | `SET LOCAL lock_timeout`, 또는 `FOR UPDATE NOWAIT` | `innodb_lock_wait_timeout`(기본 50초), 또는 `FOR UPDATE NOWAIT` (8.0+) |
| 작업 대기열 패턴 (XP-03) | `FOR UPDATE SKIP LOCKED` (9.5+) | `FOR UPDATE SKIP LOCKED` (8.0+) |
| 긴 트랜잭션 (RT-06) | 긴 트랜잭션·`idle in transaction` 세션이 vacuum 을 막아 테이블이 부푼다. `idle_in_transaction_session_timeout` 설정 권장 | 긴 트랜잭션이 undo 로그를 키우고 메타데이터 잠금을 쥐어 DDL 을 막는다 |
| 원자적 조건 갱신 (RT-01) | `UPDATE … WHERE qty >= ? RETURNING …` 로 결과를 한 번에 받는다 | `RETURNING` 없음. 영향 행 수로 성공 여부를 판단한다. JDBC URL 의 `useAffectedRows` 설정에 따라 「찾은 행 수」와 「바뀐 행 수」 중 무엇이 돌아오는지 다르다 |

## 4. 연결·드라이버

| 주제 (규칙) | PostgreSQL | MySQL 8.0+ (InnoDB) |
|---|---|---|
| 배치 삽입 (RQ-08) | JDBC URL `reWriteBatchedInserts=true` 여야 다중 행 INSERT 로 합쳐진다 | JDBC URL `rewriteBatchedStatements=true` |
| JPA 식별자 생성 (RQ-08) | 시퀀스 + `allocationSize` 로 배치 삽입 가능 | `IDENTITY`(자동 증가) 전략은 Hibernate 의 **JDBC 배치 삽입을 끈다**. 대량 삽입 경로는 JDBC·MyBatis 로 직접 쓴다 |
| 연결 수명 (RO-03) | 서버 쪽 유휴 종료는 보통 없음. 앞단 풀러(PgBouncer)·방화벽의 유휴 종료 시간보다 짧게 | 풀의 `max-lifetime` 을 서버 `wait_timeout`(기본 8시간)보다 짧게 |
| 연결 풀러 주의 (RO-03) | PgBouncer 트랜잭션 모드에서는 세션 상태(`SET`·advisory lock·서버 쪽 prepared statement)가 유지되지 않는다 | ProxySQL 사용 시 읽기·쓰기 분리 규칙이 트랜잭션 안의 조회를 어디로 보내는지 확인(RO-04) |
| 쿼리 제한 시간 (RO-03) | `statement_timeout` (역할·세션 단위) | `max_execution_time` (SELECT 한정), 드라이버 `socketTimeout` |
