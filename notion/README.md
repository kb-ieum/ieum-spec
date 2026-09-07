# notion/ — 노션 「이음 서비스 명세」 원고

이 폴더는 팀 노션 워크스페이스(KB 해커톤 › 문서 DB › **이음 서비스 명세**)에 올라간 페이지들의
**원고(Notion-flavored Markdown)** 다. `docs/`·`implementation/`의 확정 명세를 팀원 관점으로 재구성한 것이며,
노션 쪽이 배포본, 이 폴더가 소스다.

## 규칙
- 팀원은 `docs/`·`implementation/` 폴더의 존재를 모른다는 전제로 쓴다. 원고 안에서 로컬 파일·절 번호를 참조하지 않는다.
  다른 노션 페이지는 `<mention-page url="…">` 태그로만 가리킨다.
- 변경 이력·결정 번호·버전 번호는 쓰지 않는다. **현재 최종안이 무엇이고 왜 그렇게 설계했는지**만 쓴다.
  (예외: `10-glossary.md`의 "이전 명칭 대조표" — 팀원이 노션의 옛 문서에서 본 이름을 찾기 위한 대조표)
- `docs/`가 바뀌면 해당 원고를 고치고 노션 페이지를 다시 올린다(전체 교체). 노션에서 직접 고친 내용은 여기로 역반영한다.
- 문법은 Notion-flavored Markdown: 탭 들여쓰기, 표는 `<table>` XML, 코드블록 밖에서는 `\ * ~ ` $ [ ] < > { } | ^` 이스케이프.
  큰 페이지는 최상위 블록 경계에서 45KB 안팎으로 나눠 `replace_content` → `insert_content(end)` 순으로 올렸다.

## 파일 ↔ 노션 페이지

| 파일 | 노션 페이지 | URL |
|---|---|---|
| `00-index.md` | 이음 서비스 명세 (부모, 문서 DB · 타입 개발) | https://app.notion.com/p/3d421aaa2bcb81eebbbfd6e4f98aa30a |
| `01-overview.md` | 1. 서비스 한눈에 보기 | https://app.notion.com/p/3d421aaa2bcb819a86fddc9670570f0d |
| `02-requirements.md` | 2. 요구사항 | https://app.notion.com/p/3d421aaa2bcb8118bc6ad9e0fe992a86 |
| `03-policy.md` | 3. 정책 (인증·확인·대화 안전) | https://app.notion.com/p/3d421aaa2bcb814eabbdc91b315ccb5d |
| `04-user-flow-screens.md` | 4. 유저 플로우 & 화면 | https://app.notion.com/p/3d421aaa2bcb81a68399c7e6044a9667 |
| `05-conversation-design.md` | 5. 대화 설계 (VUI) | https://app.notion.com/p/3d421aaa2bcb8191877bc54189000726 |
| `06-architecture.md` | 6. 시스템 아키텍처 | https://app.notion.com/p/3d421aaa2bcb8116820cf4d3b1345dc2 |
| `07-data-pipeline.md` | 7. 데이터 파이프라인 (STT → 의도 → LLM) | https://app.notion.com/p/3d421aaa2bcb81d3a113e1359f8ba657 |
| `08-erd.md` | 8. ERD (DB 설계) | https://app.notion.com/p/3d421aaa2bcb81678c47d41dcb6b58ef |
| `09-api-spec.md` | 9. API 명세 | https://app.notion.com/p/3d421aaa2bcb819cb268e6487fb3320c |
| `10-glossary.md` | 10. 용어집 | https://app.notion.com/p/3d421aaa2bcb81469c63db5cb594cae8 |

구버전 노션 페이지(API 명세서 · ERD · 기능 명세서)에는 상단에 최신 명세 링크 콜아웃만 추가했고 본문은 그대로다.

## 원고 작성 중 원본(`docs/`)에서 발견된 불일치 — 원고가 택한 값

원고는 아래처럼 정리했다. `docs/` 쪽도 맞춰 고치는 것이 좋다.

| 항목 | 원본 상태 | 원고가 택한 것 |
|---|---|---|
| 화면 개수 | 21개 / 22개 혼재 | **22개** (`screen-inventory.md`에 `S-TASK-SLOT` 포함 22개 정의) |
| 엔드포인트 개수 | 요약표 49 (인터페이스 결과 5) | **48개** (`/actions/*`는 실제 4개) |
| 업무별 난이도 | 업무 마스터 표(FIN-01~03 0~1, FIN-11~13 1~2) ↔ 공식 재계산값 | 공식 재계산값 (FIN-01~03: 0 또는 2, FIN-11: 4, FIN-12/13: 2). FIN-04 송금 6은 동일 |
| `INFO_INPUT`/`ADDRESS` | 일부 문서에 인터페이스로 잔존 | 필드 타입(`text`/`place`)으로만 서술 |
| `TASK_STEP_PROGRESS.slot_values` | 구현 문서에 잔존 | `ACTION_PROGRESS.field_values`만 |
| LLM 출력 `slot_updates` | "미사용" 취소선 필드로 잔존 | 스키마에서 제거 |
| 폴링 응답 예시 `kind:"interface"`, `context{task_instance_id,step_id,progress_id}` | 구형 예시 잔존 | `kind: action/state`, `context.action_progress_id` |
| `PATCH .../slots`, `SLOTS_INCOMPLETE`, `complete` 본문 `{progress_id}` | FE 구현 스케치에 잔존 | `PATCH .../fields`, `FIELDS_INCOMPLETE`, `complete` 본문 `{}` 또는 `{secret}` |
| 409 코드 | `STEP_ALREADY_COMPLETED` ↔ `ACTION_ALREADY_COMPLETED` | 둘 다 실었고 용어집 미확정 항목에 통일 필요로 표시 |
| PostgreSQL | 16+pgvector ↔ 18 | 18, pgvector 미사용 |
| 슬롯 키 언어 | 영문 ↔ 한글 예시 혼재 | 영문 키 |
| 예약 제안 날짜 | "9월 16일(화)" (16일은 수요일) | 9월 15일(화) |

### 팀 확인이 필요한 실제 설계 충돌 (원고에는 미확정으로 표시)
1. **업무 중 마이크 닫힘 ↔ "응 한 마디로 제출"**: `kind:"action"` 구간에서 마이크를 닫는 규칙과, 진입 화면에서 "응"으로 제출·"3만원으로 바꿔줘"로 갱신하는 서술이 충돌한다. 원고는 닫힘(화면 조작)을 본문으로 쓰고, 예/아니오 음성 확인은 action이 열리기 전·`state` 구간에서만 가능하다고 정리했다.
2. **`ACTION_MASTER` 시드 행 수**: "게이트 6 + 업무 단계 10"인데 카탈로그에 이름이 있는 업무 단계 action은 8종뿐. 조회 3종·통장 재발급 단계1·상담 예약 3종·안내의 `action_id`가 없고 `TASK_STEP.action_id`는 NOT NULL이라 시드를 채울 수 없다.
3. **LLM 출력 `task_type_id` ↔ action 카탈로그 `action_id`**: 카탈로그는 `FIN_04_TRANSFER`로 렌더링되는데 출력 스키마는 `task_type_id: "FR-S-FIN-04"`. 두 계열이 1:1도 아니다.
4. **CHN-02 페르소나 검산표**: 누적 숙련도 산식대로면 A=30/B≈17/C≈2인데 검산표는 28/12/5 (A 결과 88 vs 86). 원고는 "86/61/58 단위 테스트 고정" 쪽을 실었다.
5. **로그인 계열(`/auth/login/pin`, `/auth/login/biometric*`)의 `Authorization` 필수 여부** 명시 없음.
6. `ACTION_MASTER.default_duration_min` 단위(분 vs 초), `LIFE_SCHEDULE.event_datetime`(시각 null 가능성), FCM 토큰 컬럼 부재, 접수번호 저장 자리 부재, `TASK_STEP_GATE`·`TASK_TYPE_SUCCESS_RATE` PK 미명시 — ERD 페이지 "아직 정해지지 않은 것"에 정리.
