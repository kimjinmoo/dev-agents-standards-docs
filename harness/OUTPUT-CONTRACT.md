# 출력 계약

- 하네스 버전: 1.0.0 (2026-12-02)
- 리뷰 결과는 **사람이 읽는 보고서**(Markdown)와 **기계가 읽는 결과**(JSON) 두 부분으로 낸다. 내용은 같아야 한다
- 서브에이전트가 오케스트레이터에게 돌려줄 때는 JSON 만 낸다(`SUBAGENT-POLICY.md` §4)

## 1. 사람이 읽는 보고서

읽는 사람은 PR 작성자다. 첫 화면에서 「병합해도 되는가, 안 되면 무엇을 고쳐야 하는가」를 알 수 있어야 한다.

```markdown
## 리뷰 결과: <BLOCK | REQUEST_CHANGES | APPROVE_WITH_COMMENTS | APPROVE>

<한두 문장: 판정 이유. 가장 무거운 발견이 무엇인지>

- 범위: `<기준>...<대상>` · 파일 <n>개 · +<추가>/−<삭제>줄
- 적용 정책: <읽은 정책 문서와 버전>
- 발견: BLOCKER <n> · MAJOR <n> · MINOR <n> · 질문 <n>

### BLOCKER

#### [F1] <한 줄 제목 — 무엇이 잘못되는가> · `XP-01` · CONFIRMED
- 위치: `src/main/java/.../OrderService.java:42-51`
- 코드:
  ```java
  <해당 줄 인용 — 최소한으로>
  ```
- 문제: <실패 시나리오. 어떤 순서로 무엇이 일어나 어떤 결과가 되는가>
- 권고: <무엇으로 바꾸면 되는가. 필요하면 짧은 코드>
- 확인한 것: <반증 시도에서 본 것 — 「전역 설정 KafkaConfig.java 확인, 아웃박스 모듈 없음」>

### MAJOR
…

### MINOR
…

### 질문 (답이 판정을 바꿀 수 있음)
- [Q1] `RM-04` · `V42__add_index.sql:3` — `orders` 테이블의 행 수는? 100만 행 이상이면 BLOCKER.

### 기존 문제 · 면제 (판정 미반영)
- [P1] `RQ-03` · PRE-EXISTING · `…:88` — <한 줄>
- [W1] `KC-10` · WAIVED (WV-2026-014, 만료 2027-01-31) · `…:20`

### 확인하지 못한 것
- <읽지 못한 파일·다른 저장소의 컨슈머 등. 없으면 「없음」>
```

작성 규칙:

- 발견은 심각도 순, 같은 심각도 안에서는 파일 경로 순
- 제목은 증상이 아니라 결과로 쓴다: 「트랜잭션 안에서 send 호출」이 아니라 「커밋 실패 시 일어나지 않은 주문의 이벤트가 발행됨」
- 해당 사항이 없는 절은 지운다(빈 「MINOR」 절을 남기지 않는다). 단 「확인하지 못한 것」은 항상 남긴다
- 칭찬·총평·일반 조언을 쓰지 않는다
- 비밀·개인정보의 값을 인용하지 않는다. `<가림>` 으로 바꾼다
- 권고의 코드는 방향을 보여 주는 최소한으로. 리뷰어가 전체 구현을 대신 쓰지 않는다

## 2. 기계가 읽는 결과

보고서 뒤에 ```` ```json ```` 블록 하나로 낸다. CI 는 이 블록만 읽는다.

```json
{
  "schema_version": "1.0",
  "harness_version": "1.0.0",
  "verdict": "BLOCK",
  "summary": "커밋 실패 시 일어나지 않은 주문의 이벤트가 발행될 수 있음 (XP-01).",
  "scope": {
    "base": "<커밋>",
    "head": "<커밋>",
    "files_reviewed": ["src/main/java/.../OrderService.java"],
    "files_skipped": [{"path": "gradle.lockfile", "reason": "잠금 파일"}],
    "policies_loaded": [
      {"file": "policies/KAFKA-POLICY.md", "version": "1.0.0"},
      {"file": "policies/KAFKA-RDB-CONSISTENCY-POLICY.md", "version": "1.0.0"}
    ],
    "profile": "review-profile.md"
  },
  "counts": {"blocker": 1, "major": 0, "minor": 0, "questions": 1},
  "findings": [
    {
      "id": "F1",
      "rule_id": "XP-01",
      "severity": "BLOCKER",
      "confidence": "CONFIRMED",
      "status": "NEW",
      "file": "src/main/java/.../OrderService.java",
      "line_start": 42,
      "line_end": 51,
      "title": "커밋 실패 시 일어나지 않은 주문의 이벤트가 발행됨",
      "evidence": "<인용한 코드>",
      "failure_scenario": "<구체적 순서>",
      "recommendation": "<권고>",
      "verification": "<반증 시도에서 확인한 것>",
      "assumption": null,
      "waiver_id": null
    }
  ],
  "questions": [
    {
      "id": "Q1",
      "rule_id": "RM-04",
      "file": "src/main/resources/db/migration/V42__add_index.sql",
      "line_start": 3,
      "question": "orders 테이블의 행 수는?",
      "if_yes": "100만 행 이상이면 BLOCKER",
      "blocking_rule_severity": "BLOCKER"
    }
  ],
  "coverage_gaps": [
    {"what": "order-events 토픽의 다른 저장소 컨슈머", "why": "저장소 밖"}
  ]
}
```

필드 규칙:

| 필드 | 값 |
|---|---|
| `verdict` | `BLOCK` · `REQUEST_CHANGES` · `APPROVE_WITH_COMMENTS` · `APPROVE` |
| `severity` | `BLOCKER` · `MAJOR` · `MINOR` · `INFO` |
| `confidence` | `CONFIRMED` · `LIKELY` (`NEEDS-INFO` 는 `findings` 가 아니라 `questions` 에) |
| `status` | `NEW` · `PRE-EXISTING` · `WAIVED` |
| `rule_id` | 정책 문서의 ID. 정책에 없는 관찰은 `"NONE"` + `severity: "INFO"` |
| `assumption` | `LIKELY` 일 때 필수. 무엇을 가정했는지 |
| `verification` | `BLOCKER` 일 때 필수 |
| `waiver_id` | `WAIVED` 일 때 필수 |
| `file`·줄 | 저장소 루트 기준 상대 경로. 줄 번호는 **대상 커밋** 기준 |
| `counts` | `status: NEW` 인 발견만 센다 |

- 발견이 없으면 `findings: []` 이고 `verdict` 는 판정 표를 따른다
- `coverage_gaps` 는 없으면 `[]`. 생략하지 않는다
- JSON 은 유효해야 한다(주석·후행 쉼표 금지). 문자열 안의 코드 줄바꿈은 `\n`

## 3. CI 연동 기준

| `verdict` | 종료 코드 | 병합 |
|---|---|---|
| `BLOCK` | 2 | 차단 |
| `REQUEST_CHANGES` | 1 | 차단(또는 사람 승인으로 넘김 — 프로파일의 「판정 효력」) |
| `APPROVE_WITH_COMMENTS` | 0 | 허용 |
| `APPROVE` | 0 | 허용 |
| JSON 없음·파싱 실패·`schema_version` 불일치 | 3 | **차단** — 리뷰 실패를 통과로 취급하지 않는다 |
