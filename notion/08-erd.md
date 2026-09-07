<callout icon="🗂️" color="blue_bg">
	**이 페이지에서 알 수 있는 것**
	- 이음이 쓰는 **관계형 테이블 35개 전부**의 컬럼·타입·제약·역할과 테이블 사이 관계
	- 무엇을 DB에 남기고 무엇을 남기지 않는가(영속 경계), JSONB를 쓰는 자리와 그 안의 스키마
	- 데모 시나리오 하나를 돌릴 때 어느 테이블에 어떤 순서로 row가 생기는지
	- Flyway 레인 규칙, 시드가 필요한 테이블, 그리고 **아직 정해지지 않은 것**
	BE는 이 페이지만 보고 마이그레이션과 시드를 작성할 수 있어야 한다. 앱이 주고받는 필드는 <mention-page url="https://app.notion.com/p/3d421aaa2bcb819cb268e6487fb3320c">9. API 명세</mention-page>, 용어의 정의는 <mention-page url="https://app.notion.com/p/3d421aaa2bcb81469c63db5cb594cae8">10. 용어집</mention-page>에 있다.
</callout>

<callout icon="⚠️" color="yellow_bg">
	**현재 상태: 초안이다.** 구조와 컬럼은 전부 확정 방향으로 정리돼 있지만, 아직 결정되지 않은 항목이 남아 있다 — 논리 타입의 PostgreSQL 매핑, 파생 컬럼(`TASK_STEP.channel_verdict`)의 캐시 여부, `DEVICE.last_sensitive_auth_at`의 서버 저장 여부, 정적 안내 콘텐츠 테이블 등. **전부 마지막 절 "아직 정해지지 않은 것"에 모아뒀다. 구조를 바꾸기 전에 그 절을 먼저 읽는다.**
</callout>

<table_of_contents/>

---

## 1. 설계 원칙

### 1-1. 영속 경계 — 무엇을 DB에 넣고 무엇을 넣지 않는가

가장 먼저 알아야 할 규칙이다. 이 시스템은 **대화 중에 생기는 것을 전부 저장하지 않는다.**

<table header-row="true" fit-page-width="true">
	<tr>
		<td>데이터</td>
		<td>저장 위치</td>
		<td>이유</td>
	</tr>
	<tr>
		<td>오간 메시지 기록</td>
		<td>**관계형** `CONVERSATION_SESSION` · `CONVERSATION_MESSAGE`</td>
		<td>세션이 끝나도 남아야 한다</td>
	</tr>
	<tr>
		<td>확인된 업무·단계 진행</td>
		<td>**관계형** `TASK_INSTANCE` · `TASK_STEP_PROGRESS`</td>
		<td>세션이 끊겨도 이어가야 한다</td>
	</tr>
	<tr>
		<td>진행 중 필드 값(프리필 포함)</td>
		<td>**관계형** `ACTION_PROGRESS.field_values`</td>
		<td>사용자가 진입 화면에서 분 단위로 머문다. 휘발되면 프리필이 통째로 날아간다</td>
	</tr>
	<tr>
		<td>업무 대기열(감지만 된 `pending` 업무)</td>
		<td>**인메모리** 세션 객체</td>
		<td>사용자가 하겠다고 한 적 없는 것은 아무것도 남기지 않는다</td>
	</tr>
	<tr>
		<td>예약 초안</td>
		<td>**인메모리** 세션 객체</td>
		<td>확정 전 휘발성. `RESERVATION`에 "초안" 상태를 두면 슬롯 카운터의 의미가 흐려진다</td>
	</tr>
	<tr>
		<td>마지막 시스템 질문</td>
		<td>**파생**</td>
		<td>그 세션의 가장 최근 assistant 메시지와 같다. 필요할 때 메시지 로그에서 파생시킨다</td>
	</tr>
	<tr>
		<td>실시간 신호 카운트(재시도·혼란·도움)</td>
		<td>**인메모리** 세션 스코프</td>
		<td>세션 종료 시 폐기. 정적 프로필로 승격하지 않는다</td>
	</tr>
	<tr>
		<td>LLM 판단 호출 로그</td>
		<td>**애플리케이션 로그만**</td>
		<td>쿼리 가능한 비즈니스 엔티티가 아니라 판단 스냅샷이다</td>
	</tr>
	<tr>
		<td>STT 정규화 이력</td>
		<td>**애플리케이션 로그만**</td>
		<td>대화 기록을 오염시키지 않기 위해</td>
	</tr>
	<tr>
		<td>SMS 인증번호(OTP) · `ticket`</td>
		<td>**서버 메모리** (OTP 3분 · `ticket` 300초)</td>
		<td>수명이 분 단위인 일회성 값이라 테이블을 만들지 않는다</td>
	</tr>
	<tr>
		<td>PIN · 생체 서명 원값</td>
		<td>**어디에도 저장하지 않는다**</td>
		<td>`field_schema[].persist = false`. 검증만 하고 결과만 남긴다</td>
	</tr>
</table>

<callout icon="💡" color="blue_bg">
	**영속화 경계는 "사용자가 하겠다고 확인한 순간"이다.** 발화에서 업무 의도가 감지된 `pending` 상태는 인메모리 큐에만 있고, 사용자가 "네"라고 해서 `in_progress`로 전환될 때 비로소 `TASK_INSTANCE` row가 생긴다. 이 선은 실행 전 확인 원칙과 같은 선이다 — "오늘 병원 갔다가 은행도 들러야 하는데" 하고 대화가 끝나면 은행 업무는 DB에 흔적을 남기지 않는다.
</callout>

### 1-2. ID 체계

<table header-row="true" fit-page-width="true">
	<tr>
		<td>항목</td>
		<td>규칙</td>
	</tr>
	<tr>
		<td>PK 타입</td>
		<td>**전부 문자열이다.** 자동 증가 정수를 쓰지 않는다. 형식(ULID/UUID/기타)은 서버 재량이고 **클라이언트는 형식을 가정하지 않는다**</td>
	</tr>
	<tr>
		<td>접두어</td>
		<td>테이블마다 짧은 접두어를 붙인다 (예: `us_` · `ap_`). 로그·에러 메시지에서 어느 엔티티의 ID인지 눈으로 구분하기 위한 것이다</td>
	</tr>
	<tr>
		<td>마스터 테이블의 PK</td>
		<td>**생성 ID가 아니라 의미 있는 코드다.** `TASK_TYPE.task_type_id` = `FR-S-FIN-04`, `ACTION_MASTER.action_id` = `SELF_AUTH` · `FIN_04_TRANSFER`. 시드에 그대로 박히고 LLM 프롬프트 카탈로그에도 그대로 나간다</td>
	</tr>
	<tr>
		<td>와이어에 나가는 진행 식별자</td>
		<td>**`ACTION_PROGRESS.action_progress_id` 하나뿐이다.** 클라이언트는 `instance_id` · `step_id` · `progress_id`를 들고 다니지 않는다 — 서버가 `action_progress_id` 하나로 나머지를 전부 조회한다</td>
	</tr>
</table>

지금까지 확정된 접두어는 아래와 같다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>접두어</td>
		<td>테이블 · 식별자</td>
		<td>접두어</td>
		<td>테이블 · 식별자</td>
	</tr>
	<tr>
		<td>`us_`</td>
		<td>`USER`</td>
		<td>`org_`</td>
		<td>`ORGANIZATION`</td>
	</tr>
	<tr>
		<td>`cr_`</td>
		<td>`AUTH_CREDENTIAL`</td>
		<td>`sl_`</td>
		<td>`ORG_SLOT`</td>
	</tr>
	<tr>
		<td>`ac_`</td>
		<td>`ACCOUNT`</td>
		<td>`rs_`</td>
		<td>`RESERVATION`</td>
	</tr>
	<tr>
		<td>`tx_`</td>
		<td>`TRANSACTION`</td>
		<td>`sc_`</td>
		<td>`LIFE_SCHEDULE`</td>
	</tr>
	<tr>
		<td>`cd_`</td>
		<td>`CARD`</td>
		<td>`ad_`</td>
		<td>`ADDRESS`</td>
	</tr>
	<tr>
		<td>`ct_`</td>
		<td>`CARD_TRANSACTION`</td>
		<td>`cs_`</td>
		<td>`CONVERSATION_SESSION`</td>
	</tr>
	<tr>
		<td>`ip_`</td>
		<td>`INSURANCE_POLICY`</td>
		<td>`ti_`</td>
		<td>`TASK_INSTANCE`</td>
	</tr>
	<tr>
		<td>`fv_`</td>
		<td>`FAVORITE_RECIPIENT`</td>
		<td>`st_`</td>
		<td>`TASK_STEP`</td>
	</tr>
	<tr>
		<td>`at_`</td>
		<td>`AUTOTRANSFER_RULE`</td>
		<td>`pg_`</td>
		<td>`TASK_STEP_PROGRESS`</td>
	</tr>
	<tr>
		<td>`ap_`</td>
		<td>`ACTION_PROGRESS`</td>
		<td>`rq_`</td>
		<td>폴링용 `request_id` (테이블 PK가 아니다)</td>
	</tr>
</table>

나머지 테이블(`DEVICE` · `AUTH_SESSION` · `ACCOUNT_CONSENT` · `PLACE` · `ORG_WEEKLY_SCHEDULE` · `CONVERSATION_MESSAGE` · `SCHEDULE_NOTIFICATION` · `GUARDIAN` 계열)의 접두어는 정해져 있지 않다. 같은 규칙으로 붙이되 **BE 세 명이 Day 0에 한 번에 정한다.**

### 1-3. 네이밍 규칙

- **테이블명은 단수 대문자 스네이크**다: `USER` · `TASK_STEP_PROGRESS` · `ORG_WEEKLY_SCHEDULE`. 복수형을 쓰지 않는다.
- **컬럼명은 소문자 스네이크**다. 필드 키(`recipient` · `amount`)도 전부 영문 스네이크이고, 한국어는 화면에 보여줄 `label`로만 존재한다. 서버가 응답에 `label`을 실어 보내므로 **DB에 한국어 키를 두지 않는다.**
- **시각 컬럼은 `<동사>_at`** 이다: `created_at` · `completed_at` · `transacted_at` · `revoked_at` · `sent_at`.
- **불리언은 `is_` 또는 `_yn`** 두 형태가 섞여 있다: `ACCOUNT.is_representative`, `RESERVATION.optimized_yn` · `companion_yn`. 두 형태를 그대로 쓴다.
- **상태값은 전부 영문 스네이크**다(`pending` · `in_progress` · `reserved`). 문서에서 한글을 병기하더라도 **코드·DB·API에는 영문만 들어간다.**

<callout icon="⚠️" color="yellow_bg">
	**예외 세 곳에만 한국어 값이 들어간다.** `TRANSACTION.transaction_type`(`입금`·`출금`·`이체`), `TASK_STEP.physical_delivery_method`·`document_signature_requirement`(`불필요`·`우편가능`·`본인직접수령필수` 등), `TASK_STEP.channel_verdict`(`비대면`·`대면`), `INSURANCE_POLICY.payment_status`(`정상납입`·`연체`·`납입완료`). 이 넷은 값 자체가 한국어로 정의돼 있어 그대로 쓴다. 다만 `channel_verdict`는 **코드 안에서는 `REMOTE` / `IN_PERSON`으로 다루기를 권장**한다.
</callout>

### 1-4. 시간 컬럼 규칙

- `created_at` / `updated_at` **쌍을 모든 테이블에 기계적으로 두지 않는다.** 실제로 두 개를 다 가진 테이블은 `ACCOUNT` 하나뿐이고, 나머지는 그 테이블에서 의미 있는 시각만 갖는다.
- 상태가 확정된 시각은 `completed_at`으로 통일한다 (`TASK_INSTANCE` · `TASK_STEP_PROGRESS` · `ACTION_PROGRESS` · `CONVERSATION_MESSAGE`). **전부 nullable이고, 그 상태에 도달하기 전에는 null이다.**
- **타임존 처리는 아직 정해지지 않았다.** 지금은 논리 타입 `datetime`으로만 정의돼 있다. `timestamptz`로 갈지 `timestamp`로 갈지는 BE가 Day 0에 정하고 전 테이블에 같은 선택을 적용한다.
- **시드에는 절대 날짜를 박지 않는다.** 기동 시점 기준 상대 날짜로 계산해 넣는다 — 8절 참고.

### 1-5. 소프트 삭제

**`deleted_at` 같은 소프트 삭제 컬럼은 어느 테이블에도 두지 않는다.** 지우는 방식은 두 가지로 갈린다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>방식</td>
		<td>대상</td>
		<td>이유</td>
	</tr>
	<tr>
		<td>**상태 전환**</td>
		<td>`RESERVATION`(`cancelled`) · `AUTOTRANSFER_RULE`(`cancelled`) · `ACCOUNT_CONSENT`(`revoked`) · `AUTH_SESSION`(`revoked_at`) · `CONVERSATION_SESSION`(`ended`)</td>
		<td>취소·해지·만료 자체가 **업무적으로 의미 있는 사실**이다. 슬롯 복원처럼 되돌리는 처리가 붙는다</td>
	</tr>
	<tr>
		<td>**물리 삭제**</td>
		<td>`LIFE_SCHEDULE` · `FAVORITE_RECIPIENT` · 생체 `AUTH_CREDENTIAL`</td>
		<td>사용자가 "지운다"고 한 것을 남길 이유가 없다. 감사 요구사항이 없다</td>
	</tr>
</table>

### 1-6. JSONB를 쓰는 기준

컬럼 하나를 JSONB로 여는 것은 **아래 세 패턴 중 하나에 해당할 때만**이다. 그 외에는 전부 정규화된 컬럼으로 둔다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>패턴</td>
		<td>설명</td>
		<td>해당 컬럼</td>
	</tr>
	<tr>
		<td>**① 판별합집합**</td>
		<td>하나의 개념인데 종류에 따라 필드 구성 자체가 다르다. 타입별로 테이블을 쪼개면 종류가 늘 때마다 마이그레이션이 늘고, 한 테이블에 합치면 대부분 NULL인 만능 테이블이 된다</td>
		<td>`ACTION_MASTER.field_schema`, `ACTION_PROGRESS.field_values`</td>
	</tr>
	<tr>
		<td>**② 중첩·가변 길이 + 휘발성**</td>
		<td>리스트 안에 리스트, 조건부로만 존재하는 하위 객체. 정규화 비용이 데이터의 수명·조회 패턴과 맞지 않는다</td>
		<td>`CONVERSATION_MESSAGE.next_interface` · `interface_outcome` · `parsed_input`</td>
	</tr>
	<tr>
		<td>**③ 오픈형 집합**</td>
		<td>값의 종류 자체가 나중에 늘어날 것을 전제로 한다. 컬럼이 아니라 값으로 열어둬야 스키마 변경 없이 확장된다</td>
		<td>`CONVERSATION_MESSAGE.signals`</td>
	</tr>
</table>

**공통 원칙: 느슨한 DB 스키마 + 애플리케이션 검증.** DB는 JSONB의 내부 구조를 강제하지 않고, 애플리케이션이 `ACTION_MASTER.field_schema`를 기준으로 검증한다. 각 JSONB의 실제 필드 구성은 6절에 전부 적어뒀다.

<callout icon="💡" color="blue_bg">
	**슬롯을 별도 테이블로 정규화하지 않은 이유**: 필드는 action당 0\~3개이고 **항상 그 action과 함께 읽힌다.** 별도 테이블로 쪼개면 조인만 늘고 얻는 것이 없다. 필드 단위 통계가 필요해지면 그때 분리한다.
</callout>

### 1-7. enum을 어떻게 둘 것인가

상태·종류 컬럼은 **전부 논리 타입 `string`으로 정의돼 있다.** PostgreSQL의 `ENUM` 타입을 만들라는 지시는 어디에도 없고, JSONB 설계와 같은 "느슨한 DB + 애플리케이션 검증" 방향과도 `ENUM` 타입은 어울리지 않는다(값 하나를 추가할 때마다 마이그레이션이 필요해진다).

- **문자열 컬럼으로 둔다.** 자바 쪽에서 enum으로 받아 매핑한다.
- **`CHECK` 제약을 걸지 말지는 정해지지 않았다** — 마지막 절에 남겼다.
- 허용 값은 **이 페이지의 각 테이블 절에 전부 나열돼 있다.** 값을 추가하려면 그 절을 고치는 것이 먼저다.

### 1-8. 마스터 테이블 vs 트랜잭션 테이블

<table header-row="true" fit-page-width="true">
	<tr>
		<td>구분</td>
		<td>테이블</td>
		<td>성격</td>
	</tr>
	<tr>
		<td>**마스터** — 시드로 들어가고 런타임에 변하지 않는다</td>
		<td>`TASK_TYPE` · `TASK_STEP` · `ACTION_MASTER` · `TASK_STEP_GATE` · `PLACE` · `ORGANIZATION` · `ORG_WEEKLY_SCHEDULE`</td>
		<td>PK가 의미 있는 코드다. **없으면 판정 자체가 돌지 않는다.** 값의 단일 출처는 시드 문서이고, 사람이 손으로 바꾸는 대상이다</td>
	</tr>
	<tr>
		<td>**준마스터** — 배치가 만든다</td>
		<td>`ORG_SLOT`</td>
		<td>`ORG_WEEKLY_SCHEDULE` 템플릿에서 배치가 향후 4주치를 생성한다. **수기로 넣지 않는다**</td>
	</tr>
	<tr>
		<td>**목데이터** — 실 서비스에서는 외부 연동 결과</td>
		<td>`ACCOUNT` · `TRANSACTION` · `CARD` · `CARD_TRANSACTION` · `INSURANCE_POLICY`</td>
		<td>해커톤에서는 시드로 채운다. `CARD` 계열과 `INSURANCE_POLICY`는 **읽기 전용**이다</td>
	</tr>
	<tr>
		<td>**트랜잭션** — 사용자 행동으로 생긴다</td>
		<td>나머지 전부</td>
		<td>런타임에 insert/update된다</td>
	</tr>
</table>

### 1-9. Flyway 규칙

<table header-row="true" fit-page-width="true">
	<tr>
		<td>레인</td>
		<td>담당 모듈</td>
		<td>버전 대역</td>
		<td>소유 테이블</td>
	</tr>
	<tr>
		<td>**A**</td>
		<td>`conversation` · `nlu`</td>
		<td>`V1xx__*.sql`</td>
		<td>`CONVERSATION_SESSION` · `CONVERSATION_MESSAGE` · `ACTION_MASTER` 시드</td>
	</tr>
	<tr>
		<td>**B**</td>
		<td>`channel` · `visit` · `schedule`</td>
		<td>`V2xx__*.sql`</td>
		<td>`TASK_*` · `ACTION_PROGRESS` · `PLACE` · `ORGANIZATION` · `ORG_*` · `RESERVATION*` · `LIFE_SCHEDULE` · `SCHEDULE_NOTIFICATION` · `PERSONALIZATION_*` · `GUARDIAN*`</td>
	</tr>
	<tr>
		<td>**C**</td>
		<td>`auth` · `finance`</td>
		<td>`V3xx__*.sql`</td>
		<td>`USER` · `DEVICE` · `AUTH_*` · `ADDRESS` · `ACCOUNT*` · `TRANSACTION` · `CARD*` · `INSURANCE_POLICY` · `FAVORITE_RECIPIENT` · `AUTOTRANSFER_RULE`</td>
	</tr>
</table>

- **버전 대역을 나누면 같은 번호를 두 사람이 쓰는 사고가 원천 차단된다.**
- **시드도 마이그레이션에 포함한다.** `docker compose down -v` 후 다시 띄우면 데모가 그대로 복구돼야 한다. 손으로 스크립트를 돌리는 방식은 리허설 중에 반드시 사고가 난다.
- **`ACTION_MASTER` 시드만 레인 A 소유다** — LLM 프롬프트 카탈로그와 같은 출처여야 하기 때문이다. 레인 B는 `action_id`로 **읽기만** 한다.

<callout icon="⚠️" color="yellow_bg">
	**FK는 DB에 그대로 건다. 끊는 것은 자바 코드의 의존이지 데이터 모델의 관계가 아니다.** 모듈 간에는 `@ManyToOne User user`가 아니라 `String userId`로 값만 참조하고(다른 모듈의 엔티티를 JPA 연관관계로 걸지 않는다), 다른 모듈의 테이블을 직접 조회하지 않는다 — 필요하면 조회 포트를 하나 추가한다. **정합성은 DB 제약으로 지키고, 컴파일 의존만 끊는다.**
</callout>

### 1-10. 인덱스에 대해

**인덱스 정의는 아직 없다.** 아래 각 테이블 절의 "조회 경로"는 실제로 그 테이블을 때리는 쿼리 패턴을 정리한 것이고, 인덱스를 실제로 걸지는 BE 판단이다. 해커톤 규모(지점 3곳 · 사용자 3명 · 슬롯 하루 12칸)에서 성능 문제는 생기지 않으므로 **PK와 FK 인덱스 외에는 급하지 않다.** 다만 아래 하나는 성능이 아니라 정합성 문제라 **반드시 걸어야 한다.**

<callout icon="⚠️" color="yellow_bg">
	**`TRANSACTION.idempotency_key`에 UNIQUE 제약을 건다.** 이 제약이 이중 송금을 insert 단계에서 막는다. 없으면 애플리케이션 로직만으로 막아야 하고, 그건 동시 요청에서 새어 나간다.
</callout>

---

## 2. 전체 ERD

테이블이 35개라 하나의 그림에 넣으면 읽히지 않는다. 도메인 5개로 나눠 그리고, 마지막에 **도메인을 가로지르는 관계**만 따로 모았다.

### 2-1. 사용자 · 인증 · 계좌 · 거래

```mermaid
erDiagram
    USER ||--o{ DEVICE : "소유한다"
    USER ||--o{ AUTH_CREDENTIAL : "등록한다"
    DEVICE ||--o{ AUTH_CREDENTIAL : "기기마다 저장한다"
    USER ||--o{ AUTH_SESSION : "발급받는다"
    DEVICE ||--o{ AUTH_SESSION : "기기별로 발급된다"
    USER ||--o{ ACCOUNT_CONSENT : "동의한다 (조회/이체 각각)"
    USER ||--o{ ACCOUNT : "보유한다"
    ACCOUNT_CONSENT ||--o{ ACCOUNT : "동기화 출처가 된다 (소유 아님)"
    ACCOUNT ||--o{ TRANSACTION : "거래내역을 갖는다"
    USER ||--o{ CARD : "보유한다 (읽기 전용 목데이터)"
    CARD ||--o{ CARD_TRANSACTION : "이용내역을 갖는다"
    USER ||--o{ INSURANCE_POLICY : "가입한다 (읽기 전용 목데이터)"
    USER ||--o{ FAVORITE_RECIPIENT : "즐겨찾기를 등록한다"
    USER ||--o{ AUTOTRANSFER_RULE : "자동이체 규칙을 등록한다"
    ADDRESS ||--o| USER : "거주지 주소로 쓰인다 (nullable)"
    ACCOUNT ||--o| USER : "대표계좌로 지정된다 (nullable)"

    USER {
        string user_id PK
        string phone_number
        datetime signup_at
        string representative_account_id FK "nullable"
        string home_address_id FK "nullable"
    }
    DEVICE {
        string device_id PK
        string user_id FK
        string fcm_token "nullable - 푸시 발송 대상"
        datetime registered_at
        datetime last_sensitive_auth_at "민감정보 게이트 5분 기준"
    }
    AUTH_CREDENTIAL {
        string credential_id PK
        string user_id FK
        string device_id FK
        string credential_type "PIN 또는 BIOMETRIC"
        string credential_key "PIN 해시 또는 생체 공개키"
        datetime created_at
        datetime last_used_at
    }
    AUTH_SESSION {
        string session_id PK
        string user_id FK
        string device_id FK
        string access_token_hash
        string refresh_token_hash
        datetime issued_at
        datetime expires_at
        datetime revoked_at "nullable - rotation 시 무효화"
    }
    ADDRESS {
        string address_id PK
        string address_text
        float lat "nullable"
        float lng "nullable"
    }
    ACCOUNT_CONSENT {
        string consent_id PK
        string user_id FK
        string consent_type "inquiry 또는 transfer"
        datetime consented_at
        datetime consent_expires_at
        string status "active/expired/revoked"
    }
    ACCOUNT {
        string account_id PK
        string user_id FK
        string last_synced_consent_id FK "nullable"
        string bank_name
        string account_number_masked
        string account_type
        decimal balance
        boolean is_representative
        datetime created_at
        datetime updated_at
    }
    TRANSACTION {
        string transaction_id PK
        string account_id FK
        string task_instance_id FK "nullable - 시드 거래는 null"
        string idempotency_key "nullable, UNIQUE"
        string status "pending/completed/failed/unknown"
        string transaction_type "입금/출금/이체"
        decimal amount
        string counterparty_name "nullable"
        string memo "nullable"
        datetime transacted_at
        decimal balance_after "nullable - completed일 때만"
    }
    CARD {
        string card_id PK
        string user_id FK
        string card_company
        string card_name
        string card_number_masked
        int payment_due_day "일정 자동 감지 입력"
        datetime created_at
    }
    CARD_TRANSACTION {
        string card_tx_id PK
        string card_id FK
        string merchant_name
        decimal amount
        datetime approved_at
    }
    INSURANCE_POLICY {
        string policy_id PK
        string user_id FK
        string insurer_name
        string product_name
        decimal premium_amount
        string payment_status "정상납입/연체/납입완료"
        date next_payment_date "일정 자동 감지 입력"
        datetime created_at
    }
    FAVORITE_RECIPIENT {
        string favorite_id PK
        string user_id FK
        string alias
        string account_number
        string bank_name
        string holder_name "등록 시 계좌실명조회로 확인"
        datetime created_at
    }
    AUTOTRANSFER_RULE {
        string rule_id PK
        string user_id FK
        string target_org "자유 문자열"
        decimal amount
        string cycle
        string status "active/cancelled"
        datetime created_at
    }
```

### 2-2. 업무 마스터 + 업무 진행

왼쪽 절반(`TASK_TYPE` · `TASK_STEP` · `ACTION_MASTER` · `TASK_STEP_GATE`)이 **시드로 들어가는 정의**이고, 오른쪽 절반(`TASK_INSTANCE` · `TASK_STEP_PROGRESS` · `ACTION_PROGRESS`)이 **런타임에 쌓이는 진행 상태**다. 왼쪽은 "이 업무는 무엇을 요구하는가", 오른쪽은 "이번에 실제로 어떻게 됐는가"를 담는다.

```mermaid
erDiagram
    TASK_TYPE ||--o{ TASK_STEP : "단계로 구성된다"
    TASK_STEP ||--o| TASK_STEP : "선행조건 (self)"
    ACTION_MASTER ||--o{ TASK_STEP : "그 단계의 값 채우기를 정의한다"
    TASK_STEP ||--o{ TASK_STEP_GATE : "게이트를 요구한다"
    ACTION_MASTER ||--o{ TASK_STEP_GATE : "게이트로 사용된다"

    USER ||--o{ TASK_INSTANCE : "요청한다"
    TASK_TYPE ||--o{ TASK_INSTANCE : "정의를 참조한다"
    CONVERSATION_SESSION ||--o{ TASK_INSTANCE : "업무를 시작시킨다"
    TASK_INSTANCE ||--o{ TASK_STEP_PROGRESS : "단계별로 추적한다"
    TASK_STEP ||--o{ TASK_STEP_PROGRESS : "어느 단계인지 가리킨다"
    TASK_STEP_PROGRESS ||--o{ ACTION_PROGRESS : "action 단위로 값과 결과를 남긴다"
    ACTION_MASTER ||--o{ ACTION_PROGRESS : "정의를 참조한다"

    TASK_TYPE {
        string task_type_id PK "예 FR-S-FIN-04"
        string domain "FIN 또는 LIFE"
        string bank_name "nullable - FIN만"
        string name
    }
    TASK_STEP {
        string step_id PK
        string task_type_id FK
        int step_order
        string name
        string precondition_step_id FK "self, nullable"
        string action_id FK "ACTION_MASTER 참조"
        string physical_delivery_method
        string document_signature_requirement
        int expected_duration_min
        string channel_verdict "비대면/대면 - 규칙에서 도출한 캐시값"
    }
    ACTION_MASTER {
        string action_id PK "SELF_AUTH, FIN_04_TRANSFER 등"
        string family "GATE 또는 TASK_STEP"
        string label "사용자 표시용"
        json field_schema "필드 정의 배열"
        int difficulty_weight
        string failure_mode "sync_4xx 또는 envelope"
        string feasible "Y 또는 N"
        int default_duration_sec
        boolean voice_confirm "기본 false"
    }
    TASK_STEP_GATE {
        string step_id PK,FK
        string action_id PK,FK "family=GATE인 행만"
    }
    TASK_INSTANCE {
        string instance_id PK
        string user_id FK
        string task_type_id FK
        string session_id FK "nullable"
        string status "in_progress/completed/failed/abandoned"
        datetime created_at
        datetime completed_at "nullable"
        string current_step_id FK "nullable"
    }
    TASK_STEP_PROGRESS {
        string progress_id PK "TRANSACTION 멱등성 키의 출처"
        string instance_id FK
        string step_id FK
        string status "pending/completed/failed"
        string receipt_number "nullable - 신청 단계가 발급"
        datetime completed_at "nullable"
    }
    ACTION_PROGRESS {
        string action_progress_id PK "와이어에 나가는 유일한 진행 식별자"
        string step_progress_id FK
        string action_id FK
        string status "pending/completed/failed"
        json field_values "채워진 값. persist=false 필드는 제외"
        string result "success/fail/null"
        datetime created_at
        datetime completed_at "nullable"
    }
```

### 2-3. 대화 이력

```mermaid
erDiagram
    USER ||--o{ CONVERSATION_SESSION : "세션을 시작한다"
    CONVERSATION_SESSION ||--o{ CONVERSATION_MESSAGE : "메시지를 갖는다"
    TASK_INSTANCE |o--o{ CONVERSATION_MESSAGE : "업무 맥락을 표시한다 (nullable)"
    TASK_STEP |o--o{ CONVERSATION_MESSAGE : "단계 맥락을 표시한다 (nullable)"

    CONVERSATION_SESSION {
        string session_id PK "인메모리 세션 객체와 같은 값"
        string user_id FK
        datetime started_at
        datetime ended_at "nullable"
        string status "active 또는 ended"
    }
    CONVERSATION_MESSAGE {
        string message_id PK
        string session_id FK
        int turn_seq "사용자-AI 한 쌍"
        string sender "user 또는 assistant"
        string content "텍스트 전용. processing이면 null"
        string status "processing/ready/failed - assistant 전용"
        datetime requested_at
        datetime completed_at "nullable"
        json parsed_input "user 전용"
        json signals "user 전용"
        string trigger "utterance 또는 help_request - assistant 전용"
        json next_interface "assistant 전용"
        json interface_outcome "assistant 전용"
        string task_instance_id FK "nullable"
        string step_id FK "nullable"
    }
```

### 2-4. 기관 · 장소 · 예약 슬롯 · 방문 예약

```mermaid
erDiagram
    PLACE ||--o| ORGANIZATION : "위치 정보를 제공한다"
    ORGANIZATION ||--o{ ORG_WEEKLY_SCHEDULE : "주간 운영 패턴을 정의한다"
    ORG_WEEKLY_SCHEDULE ||--o{ ORG_SLOT : "배치가 생성한다"
    ORGANIZATION ||--o{ ORG_SLOT : "슬롯을 갖는다"
    ORG_SLOT ||--o{ RESERVATION_SLOT : "점유된다"
    RESERVATION ||--|{ RESERVATION_SLOT : "필요 칸 수만큼 갖는다"
    USER ||--o{ RESERVATION : "예약한다"
    TASK_STEP_PROGRESS |o--o| RESERVATION : "대면 단계 하나에 붙는다"
    GUARDIAN |o--o{ RESERVATION : "동행할 수 있다 (스트레치)"

    PLACE {
        string place_id PK
        string name "nullable"
        string address
        float lat
        float lng
    }
    ORGANIZATION {
        string org_id PK
        string org_type "해커톤 bank_branch 고정"
        string name
        string place_id FK
    }
    ORG_WEEKLY_SCHEDULE {
        string schedule_id PK
        string org_id FK
        int day_of_week "0~6"
        time start_time
        time end_time
        int assigned_staff_count
        int slot_unit_minutes "30"
        int capacity_per_slot "2"
    }
    ORG_SLOT {
        string slot_id PK
        string org_id FK
        string schedule_id FK "nullable - 수기 예외면 null"
        date slot_date
        time start_time
        time end_time
        int capacity
        int available_count "확정 -1 / 취소 +1"
    }
    RESERVATION {
        string reservation_id PK
        string user_id FK
        string step_progress_id FK
        string business_type
        string status "reserved/cancelled/completed"
        datetime reserved_at
        datetime visit_datetime "첫 칸의 시작 시각"
        boolean optimized_yn
        string optimization_reason "nullable"
        boolean companion_yn
        string companion_contact "nullable"
        string guardian_id FK "nullable"
        string context_summary "nullable"
        string organization_notes "nullable"
    }
    RESERVATION_SLOT {
        string reservation_id PK,FK
        string slot_id PK,FK
        int slot_order "0부터"
    }
```

### 2-5. 생활 일정 · 개인화 · 보호자

```mermaid
erDiagram
    USER ||--o{ LIFE_SCHEDULE : "등록한다"
    LIFE_SCHEDULE ||--o{ SCHEDULE_NOTIFICATION : "발송 이력을 갖는다"
    ACCOUNT ||--o{ LIFE_SCHEDULE : "자동감지 소스가 된다 (nullable)"
    ADDRESS ||--o{ LIFE_SCHEDULE : "장소로 쓰인다 (nullable)"

    USER ||--o| PERSONALIZATION_PROFILE : "정적 프로필을 갖는다"
    USER ||--o{ TASK_TYPE_SUCCESS_RATE : "업무유형별 성공률을 갖는다"
    TASK_TYPE ||--o{ TASK_TYPE_SUCCESS_RATE : "기준이 된다"

    USER ||--o{ GUARDIAN : "등록한다 (스트레치)"
    GUARDIAN ||--o{ GUARDIAN_NOTIFICATION_LOG : "SMS를 받는다 (스트레치)"
    GUARDIAN ||--o{ GUARDIAN_INTERVENTION_LOG : "개입 이력을 남긴다 (스트레치)"

    LIFE_SCHEDULE {
        string schedule_id PK
        string user_id FK
        string category
        string title
        date event_date "NOT NULL"
        time event_time "nullable - 시각 없음이 정상"
        string source "auto 또는 manual"
        string account_id FK "nullable - 자동감지분만"
        string address_id FK "nullable"
    }
    SCHEDULE_NOTIFICATION {
        string notification_id PK
        string schedule_id FK
        datetime sent_at "중복 발송 방지용"
    }
    PERSONALIZATION_PROFILE {
        string user_id PK
        date signup_date
        int total_sessions
        int total_completed_tasks
        int recent_30d_frequency
    }
    TASK_TYPE_SUCCESS_RATE {
        string user_id PK,FK
        string task_type_id PK,FK
        float success_rate
    }
    GUARDIAN {
        string guardian_id PK
        string user_id FK
        string name
        string relationship
        string phone_number
        datetime verified_at
        datetime registered_at
    }
    GUARDIAN_NOTIFICATION_LOG {
        string log_id PK
        string guardian_id FK
        string reservation_id FK "nullable"
        datetime sent_at
    }
    GUARDIAN_INTERVENTION_LOG {
        string log_id PK
        string guardian_id FK
        string user_id FK
        datetime occurred_at
        string reason
        string result
    }
```

### 2-6. 도메인을 가로지르는 관계 — 여기만 조심하면 된다

레인이 셋으로 갈려 있어 **도메인 경계를 넘는 FK가 실제 협업의 접점**이다. 아래 여덟 개가 전부다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>참조하는 쪽</td>
		<td>참조되는 쪽</td>
		<td>레인</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`TASK_INSTANCE.session_id`</td>
		<td>`CONVERSATION_SESSION.session_id`</td>
		<td>B → A</td>
		<td>어느 대화에서 시작된 업무인지</td>
	</tr>
	<tr>
		<td>`CONVERSATION_MESSAGE.task_instance_id`</td>
		<td>`TASK_INSTANCE.instance_id`</td>
		<td>A → B</td>
		<td>이 말이 어느 업무 맥락에서 오갔는지</td>
	</tr>
	<tr>
		<td>`CONVERSATION_MESSAGE.step_id`</td>
		<td>`TASK_STEP.step_id`</td>
		<td>A → B</td>
		<td>같은 용도, 단계 수준</td>
	</tr>
	<tr>
		<td>`TRANSACTION.task_instance_id`</td>
		<td>`TASK_INSTANCE.instance_id`</td>
		<td>C → B</td>
		<td>어느 업무로 발생한 거래인지</td>
	</tr>
	<tr>
		<td>`TRANSACTION.idempotency_key`</td>
		<td>`TASK_STEP_PROGRESS.progress_id`</td>
		<td>C → B</td>
		<td>**FK가 아니라 값 재사용이다.** 멱등성 키로 쓴다</td>
	</tr>
	<tr>
		<td>`RESERVATION.step_progress_id`</td>
		<td>`TASK_STEP_PROGRESS.progress_id`</td>
		<td>B → B</td>
		<td>예약은 업무 전체가 아니라 **대면 단계 하나**에 붙는다</td>
	</tr>
	<tr>
		<td>`LIFE_SCHEDULE.account_id`</td>
		<td>`ACCOUNT.account_id`</td>
		<td>B → C</td>
		<td>금융 일정 자동 감지의 출처 계좌</td>
	</tr>
	<tr>
		<td>`USER.home_address_id` · `LIFE_SCHEDULE.address_id`</td>
		<td>`ADDRESS.address_id`</td>
		<td>C·B → C</td>
		<td>거주지 · 개인 일정 장소. 방문 최적화의 입력</td>
	</tr>
</table>

<callout icon="⚠️" color="yellow_bg">
	**`PLACE`와 `ADDRESS`는 다른 테이블이다. 가장 헷갈리는 지점이다.**
	- `PLACE` — **여러 사람이 같은 카테고리로 인식하는 장소.** 후보를 검색해 **고르는** 대상이다. `ORGANIZATION` 전용이다.
	- `ADDRESS` — **사람마다 다른 곳을 가리키는 단일 위치.** 말한 그대로 **확정하는** 대상이다. 거주지("우리집")와 개인 일정 장소(병원)가 여기 해당한다.
	같은 이유로 `ORG_WEEKLY_SCHEDULE.schedule_id`와 `LIFE_SCHEDULE.schedule_id`도 **이름만 같고 전혀 다른 것**이다. 조인할 일이 없다.
</callout>
---

## 3. 사용자 · 인증 (레인 C)

각 테이블 절의 컬럼 표는 **컬럼 / 타입 / NULL / 기본값·생성 시 값 / 제약 / 역할** 순서다. 타입은 논리 타입이고, PostgreSQL 타입 매핑은 1-4절과 마지막 절을 참고한다. "기본값"이 `—`인 것은 **정해진 기본값이 없다는 뜻**이지 "값이 들어가지 않는다"는 뜻이 아니다. 스트레치 테이블(11절)만 기본값 열을 생략했다.

### 3-1. `USER` — 서비스 사용자

시니어 사용자 한 명. 이 서비스에는 **액터가 하나뿐**이라 역할 구분 컬럼이 없다.

**언제 생기나**: 회원가입(SMS 인증 통과 후) 시 1건. 해커톤에서는 페르소나 3명이 시드로 들어간다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>컬럼</td>
		<td>타입</td>
		<td>NULL</td>
		<td>기본값</td>
		<td>제약</td>
		<td>역할</td>
	</tr>
	<tr>
		<td>`user_id`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>**PK**</td>
		<td>접두어 `us_`. 모든 사용자 소유 데이터가 이 값을 참조한다</td>
	</tr>
	<tr>
		<td>`phone_number`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>로그인·SMS 인증의 식별자. 시드는 `01011110001` · `01011110002` · `01011110003`</td>
	</tr>
	<tr>
		<td>`signup_at`</td>
		<td>datetime</td>
		<td>N</td>
		<td>가입 시각</td>
		<td>—</td>
		<td>가입 시각. 개인화 점수의 "가입 경과일"은 `PERSONALIZATION_PROFILE.signup_date`를 쓴다</td>
	</tr>
	<tr>
		<td>`representative_account_id`</td>
		<td>string</td>
		<td>**Y**</td>
		<td>—</td>
		<td>**FK** → `ACCOUNT.account_id`</td>
		<td>대표 계좌. 조회·송금에서 계좌 슬롯을 생략할 수 있게 하는 값</td>
	</tr>
	<tr>
		<td>`home_address_id`</td>
		<td>string</td>
		<td>**Y**</td>
		<td>—</td>
		<td>**FK** → `ADDRESS.address_id`</td>
		<td>거주지 주소. **방문 예약 초안이 "집에서 가장 가까운 지점"을 고르는 기준**이다. 없으면 초안 생성이 실패한다</td>
	</tr>
</table>

- **조회 경로**: `phone_number`로 로그인 조회, `user_id`로 전 도메인이 조회.
- **관계**: `DEVICE` · `AUTH_CREDENTIAL` · `AUTH_SESSION` · `ACCOUNT` · `ACCOUNT_CONSENT` · `CARD` · `INSURANCE_POLICY` · `FAVORITE_RECIPIENT` · `AUTOTRANSFER_RULE` · `TASK_INSTANCE` · `CONVERSATION_SESSION` · `LIFE_SCHEDULE` · `RESERVATION` · `PERSONALIZATION_PROFILE` · `TASK_TYPE_SUCCESS_RATE` · `GUARDIAN`이 전부 `user_id`를 참조한다.
- ⚠️ **`representative_account_id`와 `ACCOUNT.is_representative`가 같은 사실을 두 곳에 담는다.** 어느 쪽이 정본인지는 정해지지 않았다 — 마지막 절 참고. 구현할 때는 **한쪽만 읽고 쓰기로 정하고 시작한다.**
- ⚠️ **`USER`와 `ADDRESS`는 서로를 참조하지 않는다.** `USER.home_address_id`가 `ADDRESS`를 가리키는 단방향이다. 주소는 사용자에 종속되지 않는 독립 엔티티다.

### 3-2. `DEVICE` — 등록된 기기

한 사용자가 여러 기기를 쓸 수 있고, **인증 수단은 기기마다 따로 등록된다.**

**언제 생기나**: 로그인·가입 시 그 기기가 처음 등록될 때. 모든 인증 필요 API가 `X-Device-Id` 헤더를 검사하므로, 등록되지 않은 기기는 `401 DEVICE_NOT_REGISTERED`를 받는다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>컬럼</td>
		<td>타입</td>
		<td>NULL</td>
		<td>기본값</td>
		<td>제약</td>
		<td>역할</td>
	</tr>
	<tr>
		<td>`device_id`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>**PK**</td>
		<td>앱이 `X-Device-Id` 헤더로 보내는 값</td>
	</tr>
	<tr>
		<td>`user_id`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>**FK** → `USER.user_id`</td>
		<td>소유자</td>
	</tr>
	<tr>
		<td>`fcm_token`</td>
		<td>string</td>
		<td>**Y**</td>
		<td>null</td>
		<td>—</td>
		<td>★ **푸시 발송 대상 토큰.** 앱이 `POST /devices/fcm-token`으로 갱신하고, `SCHEDULE_NOTIFICATION` 발송 시 이 값을 읽는다. 토큰이 기기 단위로 발급되므로 `DEVICE`가 보관 자리다. 아직 등록 전이면 null</td>
	</tr>
	<tr>
		<td>`registered_at`</td>
		<td>datetime</td>
		<td>N</td>
		<td>등록 시각</td>
		<td>—</td>
		<td>기기 등록 시각</td>
	</tr>
	<tr>
		<td>`last_sensitive_auth_at`</td>
		<td>datetime</td>
		<td>**Y**</td>
		<td>—</td>
		<td>—</td>
		<td>**민감정보 접근 게이트(5분)의 기준 시각.** 조회형 업무에 진입할 때 이 값이 5분 이내인지 보고, 초과면 재인증을 요구한 뒤 갱신한다. 🔲 서버에 저장할지 자체가 미확정 — 정책은 "기기 저장"이라고만 서술한다</td>
	</tr>
</table>

- **조회 경로**: `device_id`(헤더 검증), `user_id`로 그 사용자의 기기 목록, **`user_id` + `fcm_token IS NOT NULL`**(알림 발송 대상 조회).
- **관계**: `AUTH_CREDENTIAL` · `AUTH_SESSION`이 `device_id`를 참조한다.
- ⚠️ **푸시 토큰은 사용자가 아니라 기기에 붙는다.** 한 사용자가 기기 두 대를 쓰면 토큰도 두 개이고, 알림은 토큰이 있는 기기 전부로 나간다. `USER`에 컬럼을 두면 이 사실이 표현되지 않는다.

### 3-3. `AUTH_CREDENTIAL` — 인증 수단

PIN 해시 또는 생체 공개키. **인증 수단마다, 그리고 기기마다 별도 row**를 갖는다.

**언제 생기나**: PIN 등록 시 1건, 생체 등록 시 1건. 생체 해제는 물리 삭제다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>컬럼</td>
		<td>타입</td>
		<td>NULL</td>
		<td>기본값</td>
		<td>제약</td>
		<td>역할</td>
	</tr>
	<tr>
		<td>`credential_id`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>**PK**</td>
		<td>접두어 `cr_`</td>
	</tr>
	<tr>
		<td>`user_id`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>**FK** → `USER.user_id`</td>
		<td>소유자</td>
	</tr>
	<tr>
		<td>`device_id`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>**FK** → `DEVICE.device_id`</td>
		<td>이 수단이 등록된 기기</td>
	</tr>
	<tr>
		<td>`credential_type`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>enum</td>
		<td>`PIN` · `BIOMETRIC` **2개뿐**</td>
	</tr>
	<tr>
		<td>`credential_key`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>`PIN`이면 **BCrypt 해시**, `BIOMETRIC`이면 **공개키**. ★ **원값(PIN 숫자·생체정보)은 어디에도 저장하지 않는다**</td>
	</tr>
	<tr>
		<td>`created_at`</td>
		<td>datetime</td>
		<td>N</td>
		<td>등록 시각</td>
		<td>—</td>
		<td>등록 시각</td>
	</tr>
	<tr>
		<td>`last_used_at`</td>
		<td>datetime</td>
		<td>**Y**</td>
		<td>—</td>
		<td>—</td>
		<td>마지막 사용 시각</td>
	</tr>
</table>

- **조회 경로**: `user_id` + `device_id` + `credential_type`으로 검증 시 조회. 이 기기에 등록된 수단 목록이 곧 `SELF_AUTH`의 `method` 선택지가 된다.
- ⚠️ **실패 카운트 컬럼이 없다. 의도된 것이다.** PIN 오입력·SMS 오입력 재시도는 **전부 무제한**이고 계정을 잠그지 않는다. 몇 번 만에 통과했는지는 `CONVERSATION_MESSAGE.interface_outcome.attempt_count`에 남는다.
- 🧪 **생체는 서버 쪽은 목표대로 간다** — challenge 발급·등록된 공개키로 서명 검증까지 실제로 한다. 축소된 것은 앱 쪽 네이티브 서명(Android Keystore)뿐이다 — FE 이슈 [ieum-mobile-app#16](https://github.com/kb-algorithm-study/ieum-mobile-app/issues/16). 컬럼 구조는 그대로 둔다.

### 3-4. `AUTH_SESSION` — 로그인 세션 (토큰)

Access/Refresh 토큰 한 쌍. **대화 세션(`CONVERSATION_SESSION`)과 전혀 다른 것이다.**

**언제 생기나**: 로그인 성공 시 1건. 토큰 갱신 때마다 새로 발급하고 이전 것을 무효화한다(rotation).

<table header-row="true" fit-page-width="true">
	<tr>
		<td>컬럼</td>
		<td>타입</td>
		<td>NULL</td>
		<td>기본값</td>
		<td>제약</td>
		<td>역할</td>
	</tr>
	<tr>
		<td>`session_id`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>**PK**</td>
		<td>⚠️ **`CONVERSATION_SESSION.session_id`와 이름만 같고 다른 값이다**</td>
	</tr>
	<tr>
		<td>`user_id`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>**FK** → `USER.user_id`</td>
		<td>—</td>
	</tr>
	<tr>
		<td>`device_id`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>**FK** → `DEVICE.device_id`</td>
		<td>어느 기기에 발급한 세션인지</td>
	</tr>
	<tr>
		<td>`access_token_hash`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>Access Token 해시. 유효기간 **30분**</td>
	</tr>
	<tr>
		<td>`refresh_token_hash`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>Refresh Token 해시. 유효기간 **14일**</td>
	</tr>
	<tr>
		<td>`issued_at`</td>
		<td>datetime</td>
		<td>N</td>
		<td>발급 시각</td>
		<td>—</td>
		<td>—</td>
	</tr>
	<tr>
		<td>`expires_at`</td>
		<td>datetime</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>만료 시각</td>
	</tr>
	<tr>
		<td>`revoked_at`</td>
		<td>datetime</td>
		<td>**Y**</td>
		<td>null</td>
		<td>—</td>
		<td>무효화 시각. **로그아웃과 토큰 rotation이 여기에 기록된다.** null이면 살아 있는 세션</td>
	</tr>
</table>

- **조회 경로**: 토큰 해시로 검증 조회, `user_id`로 활성 세션 조회.
- ⚠️ **토큰 원값을 저장하지 않는다.** 해시만 저장한다.

### 3-5. `ADDRESS` — 주소 (좌표 포함)

사람마다 다른 곳을 가리키는 **단일 위치**. 거주지와 개인 일정 장소가 여기 들어간다.

**언제 생기나**: 거주지 등록 시, 그리고 장소가 언급된 생활 일정을 등록할 때.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>컬럼</td>
		<td>타입</td>
		<td>NULL</td>
		<td>기본값</td>
		<td>제약</td>
		<td>역할</td>
	</tr>
	<tr>
		<td>`address_id`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>**PK**</td>
		<td>접두어 `ad_`</td>
	</tr>
	<tr>
		<td>`address_text`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>전체 주소 문자열(도로명·지번) 또는 장소명. 예: `○○정형외과`</td>
	</tr>
	<tr>
		<td>`lat`</td>
		<td>float</td>
		<td>**Y**</td>
		<td>—</td>
		<td>—</td>
		<td>위도. 🧪 **해커톤은 지오코딩 없이 좌표 하드코딩 매핑**이다</td>
	</tr>
	<tr>
		<td>`lng`</td>
		<td>float</td>
		<td>**Y**</td>
		<td>—</td>
		<td>—</td>
		<td>경도</td>
	</tr>
</table>

- **관계**: `USER.home_address_id` · `LIFE_SCHEDULE.address_id`가 참조한다. **소유자 컬럼이 없다** — 참조하는 쪽이 소유자를 안다.
- ⚠️ **좌표가 방문 최적화의 입력이다.** 병원 일정의 좌표가 지점 반경 1.5km 안에 들어와야 최적화 제안이 성립한다. **시드 좌표가 어긋나면 데모 시나리오 5가 안 된다.**

---

## 4. 계좌 · 거래 · 카드 · 보험 (레인 C)

<callout icon="💡" color="blue_bg">
	**금융 연동은 오픈뱅킹 하나로 통일한다.** 조회(잔액·거래내역)와 이체(출금이체)가 모두 오픈뱅킹으로 커버되므로 제도를 둘로 나누지 않는다 — 제도가 둘이면 인증 흐름·동의 관리·토큰 체계가 각각 생겨 설명할 것만 늘어난다. 다만 **계좌 등록과 출금이체 동의는 오픈뱅킹 안에서도 별개 절차**라 `ACCOUNT_CONSENT`가 두 종류의 row를 갖는다.
</callout>

### 4-1. `ACCOUNT_CONSENT` — 계좌 이용 동의

한 사용자가 **조회 동의와 이체 동의 두 row를 각각** 갖는다.

**언제 생기나**: 계좌 연동 온보딩에서 두 동의를 연속으로 받으며 2건 생성.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>컬럼</td>
		<td>타입</td>
		<td>NULL</td>
		<td>기본값</td>
		<td>제약</td>
		<td>역할</td>
	</tr>
	<tr>
		<td>`consent_id`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>**PK**</td>
		<td>—</td>
	</tr>
	<tr>
		<td>`user_id`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>**FK** → `USER.user_id`</td>
		<td>—</td>
	</tr>
	<tr>
		<td>`consent_type`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>enum</td>
		<td>`inquiry` — 계좌 등록, 잔액·거래내역 **조회** 권한 / `transfer` — **출금이체** 동의</td>
	</tr>
	<tr>
		<td>`consented_at`</td>
		<td>datetime</td>
		<td>N</td>
		<td>동의 시각</td>
		<td>—</td>
		<td>—</td>
	</tr>
	<tr>
		<td>`consent_expires_at`</td>
		<td>datetime</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>**최장 1년.** 재동의 안내의 기준</td>
	</tr>
	<tr>
		<td>`status`</td>
		<td>string</td>
		<td>N</td>
		<td>`active`</td>
		<td>enum</td>
		<td>`active` · `expired` · `revoked`</td>
	</tr>
</table>

- **조회 경로**: `user_id` + `consent_type` + `status='active'` — **송금 실행 전 검증 1단계가 정확히 이 쿼리다.**
- ⚠️ **재동의가 필요한 것은 `transfer`뿐이다.** `transfer`가 만료돼도 `inquiry`가 살아 있으면 **조회는 계속 된다.**
- ⚠️ **"계좌 등록만 하고 출금동의는 안 한 상태"가 표현 가능해야 한다.** 화면에서 "이 계좌는 보내기가 아직 안 되어 있어요"를 판단하는 근거가 `consent_type='transfer'` row의 유무다. 두 동의를 한 row에 합치면 이 상태가 사라진다.
- 🧪 해커톤에서는 인증이 SMS로 대체되지만 **화면에는 두 항목을 그대로 노출한다.** 시드는 페르소나 3명 모두 두 동의 다 `active`.

### 4-2. `ACCOUNT` — 계좌

**언제 생기나**: 계좌 연동 시. 🧪 해커톤에서는 페르소나별 계좌 1개를 시드로 넣는다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>컬럼</td>
		<td>타입</td>
		<td>NULL</td>
		<td>기본값</td>
		<td>제약</td>
		<td>역할</td>
	</tr>
	<tr>
		<td>`account_id`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>**PK**</td>
		<td>접두어 `ac_`</td>
	</tr>
	<tr>
		<td>`user_id`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>**FK** → `USER.user_id`</td>
		<td>★ **동의가 아니라 사용자에 직접 종속된다.** 재동의로 연동이 갱신돼도 계좌는 그대로 유지된다</td>
	</tr>
	<tr>
		<td>`last_synced_consent_id`</td>
		<td>string</td>
		<td>**Y**</td>
		<td>—</td>
		<td>**FK** → `ACCOUNT_CONSENT.consent_id`</td>
		<td>이 계좌를 등록한 `inquiry` 동의. **소유가 아니라 "마지막 동기화 출처"의 흔적**이다</td>
	</tr>
	<tr>
		<td>`bank_name`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>은행명. 🧪 해커톤은 `국민은행` 고정</td>
	</tr>
	<tr>
		<td>`account_number_masked`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>**마스킹된 계좌번호.** 화면·음성에 그대로 쓰인다</td>
	</tr>
	<tr>
		<td>`account_type`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>계좌 종류. 허용 값 목록은 정의돼 있지 않다</td>
	</tr>
	<tr>
		<td>`balance`</td>
		<td>decimal</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>잔액. 🧪 목 어댑터가 송금 시 직접 증감시킨다. **시드 320,000원**</td>
	</tr>
	<tr>
		<td>`is_representative`</td>
		<td>boolean</td>
		<td>N</td>
		<td>`false`</td>
		<td>—</td>
		<td>대표계좌 여부. 시드는 `true`</td>
	</tr>
	<tr>
		<td>`created_at`</td>
		<td>datetime</td>
		<td>N</td>
		<td>연동 시각</td>
		<td>—</td>
		<td>—</td>
	</tr>
	<tr>
		<td>`updated_at`</td>
		<td>datetime</td>
		<td>N</td>
		<td>갱신 시각</td>
		<td>—</td>
		<td>잔액 변동 등 갱신 시각. **이 컬럼을 가진 유일한 테이블이다**</td>
	</tr>
</table>

- **조회 경로**: `user_id`로 계좌 목록, `account_id`로 단건.
- ⚠️ **잔액 32만원은 의도된 값이다.** 데모의 5만원 송금이 통과하고 "보내고 나면 27만원 남아요" 문구가 그대로 맞는다. 잔액 부족 분기를 보여주고 싶으면 50만원을 요청하면 된다. **시드 값을 바꾸면 대사가 어긋난다.**

### 4-3. `TRANSACTION` — 거래내역

계좌의 입출금 1건. **성공한 거래만 담는 테이블이 아니다** — 시도했지만 결과를 모르는 상태까지 담는다.

**언제 생기나**: ★ **실행하기 전에 `status='pending'`으로 먼저 insert한다.** 성공한 뒤에 만들면 "모르는" 상태를 적을 곳이 없다. 그 외에 목데이터 시드 거래 3\~5건.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>컬럼</td>
		<td>타입</td>
		<td>NULL</td>
		<td>기본값</td>
		<td>제약</td>
		<td>역할</td>
	</tr>
	<tr>
		<td>`transaction_id`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>**PK**</td>
		<td>접두어 `tx_`</td>
	</tr>
	<tr>
		<td>`account_id`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>**FK** → `ACCOUNT.account_id`</td>
		<td>출금·입금 계좌</td>
	</tr>
	<tr>
		<td>`task_instance_id`</td>
		<td>string</td>
		<td>**Y**</td>
		<td>—</td>
		<td>**FK** → `TASK_INSTANCE.instance_id`</td>
		<td>어느 업무로 발생한 거래인지. **"아까 보낸 거"를 찾을 때 쓴다.** 목데이터 시드 거래는 `null`</td>
	</tr>
	<tr>
		<td>`idempotency_key`</td>
		<td>string</td>
		<td>**Y**</td>
		<td>—</td>
		<td>★ **UNIQUE**</td>
		<td>`TASK_STEP_PROGRESS.progress_id`를 그대로 재사용한다(단계 하나 = 이체 하나라 1:1). **이 UNIQUE 제약이 이중 송금을 insert 단계에서 막는다.** 시드 거래는 `null`</td>
	</tr>
	<tr>
		<td>`status`</td>
		<td>string</td>
		<td>N</td>
		<td>`pending`</td>
		<td>enum</td>
		<td>`pending`(시도 직전) · `completed` · `failed` · **`unknown`**(타임아웃 등 결과 미확정)</td>
	</tr>
	<tr>
		<td>`transaction_type`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>enum</td>
		<td>`입금` · `출금` · `이체` (**한국어 값**)</td>
	</tr>
	<tr>
		<td>`amount`</td>
		<td>decimal</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>금액. 1회 한도 100만원 · 1일 한도 300만원은 **애플리케이션이 검증**한다</td>
	</tr>
	<tr>
		<td>`counterparty_name`</td>
		<td>string</td>
		<td>**Y**</td>
		<td>—</td>
		<td>—</td>
		<td>수취인 예금주명 또는 납부기관명</td>
	</tr>
	<tr>
		<td>`memo`</td>
		<td>string</td>
		<td>**Y**</td>
		<td>—</td>
		<td>—</td>
		<td>메모</td>
	</tr>
	<tr>
		<td>`transacted_at`</td>
		<td>datetime</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>거래 시각. 시드는 **오늘 −3일 · −5일 · −9일** 상대 날짜로 넣는다</td>
	</tr>
	<tr>
		<td>`balance_after`</td>
		<td>decimal</td>
		<td>**Y**</td>
		<td>null</td>
		<td>—</td>
		<td>거래 후 잔액. ★ **`status='completed'`일 때만 채운다.** 실패·불확실이면 null</td>
	</tr>
</table>

- **조회 경로**: `account_id` + `transacted_at` 내림차순(조회 화면), `idempotency_key`(멱등 재요청 판정), `task_instance_id`(업무별 역추적), `transaction_type='입금'` + 연금 키워드(생활 일정 자동 감지).
- **`status`별 후속 처리**:

<table header-row="true" fit-page-width="true">
	<tr>
		<td>결과</td>
		<td>`TRANSACTION.status`</td>
		<td>`TASK_STEP_PROGRESS.status`</td>
		<td>`TASK_INSTANCE.status`</td>
	</tr>
	<tr>
		<td>성공</td>
		<td>`completed`</td>
		<td>`completed`</td>
		<td>`completed`</td>
	</tr>
	<tr>
		<td>명시적 실패 (잔액·한도·계좌오류)</td>
		<td>`failed`</td>
		<td>`failed`</td>
		<td>`in_progress` 유지 — 재시도 가능</td>
	</tr>
	<tr>
		<td>**불확실** (타임아웃·연결 끊김)</td>
		<td>`unknown`</td>
		<td>`pending` 유지</td>
		<td>`in_progress`</td>
	</tr>
</table>

<callout icon="⚠️" color="yellow_bg">
	**`unknown`은 성공도 실패도 아닌 상태다 — 가장 위험한 구간이다.** 요청은 보냈는데 응답을 못 받았으면 돈이 나갔는지 알 수 없다. 실패로 간주하고 자동 재시도하면 **이중 송금**이고, 성공으로 간주하면 안 간 돈을 "보냈어요"라고 말하게 된다. **사용자에게 "다시 해보시겠어요?"라고 묻는 것도 금지**다 — 누르면 이중 송금이 된다. 상태를 `unknown`으로 두고 **거래내역조회로 확정**한 뒤 푸시 알림으로 결과를 전한다. 🧪 목데이터라 실제로는 발생하지 않지만, **목 어댑터에 타임아웃 주입 옵션을 만들어 흐름을 시연할 수 있게 한다.**
</callout>

- 같은 `idempotency_key`로 재요청이 오면: `completed`면 **실행하지 않고 그 결과를 그대로 반환**, `pending`/`unknown`이면 **실행하지 않고 조회로 확인**, `failed`면 **새 단계로 재시작**한다(같은 키로 다시 시도하지 않는다).

### 4-4. `CARD` — 카드 (읽기 전용 목데이터)

**언제 생기나**: 시드만. 🧪 사용자가 만들거나 고칠 수 없다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>컬럼</td>
		<td>타입</td>
		<td>NULL</td>
		<td>기본값</td>
		<td>제약</td>
		<td>역할</td>
	</tr>
	<tr>
		<td>`card_id`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>**PK**</td>
		<td>접두어 `cd_`</td>
	</tr>
	<tr>
		<td>`user_id`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>**FK** → `USER.user_id`</td>
		<td>—</td>
	</tr>
	<tr>
		<td>`card_company`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>카드사. 예: `KB국민카드`</td>
	</tr>
	<tr>
		<td>`card_name`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>카드 이름</td>
	</tr>
	<tr>
		<td>`card_number_masked`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>마스킹된 카드번호</td>
	</tr>
	<tr>
		<td>`payment_due_day`</td>
		<td>int</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>★ **결제일(일자).** 생활 일정 자동 감지가 "카드값 결제일"을 만드는 입력이다. 시드는 **이번 달 남은 날 중 하나**</td>
	</tr>
	<tr>
		<td>`created_at`</td>
		<td>datetime</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>—</td>
	</tr>
</table>

- ⚠️ **`ACCOUNT_CONSENT` FK를 두지 않는다.** 카드는 오픈뱅킹 범위 밖이라 **연결할 동의 row 자체가 없다.** 실 서비스에서는 카드사 별도 제휴가 전제다.
- **"이번 달 카드 이용금액"을 컬럼으로 두지 않는다** — `CARD_TRANSACTION` 집계로 파생시킨다. 저장하면 갱신 주체와 시점이 또 문제가 된다.

### 4-5. `CARD_TRANSACTION` — 카드 이용내역 (읽기 전용 목데이터)

<table header-row="true" fit-page-width="true">
	<tr>
		<td>컬럼</td>
		<td>타입</td>
		<td>NULL</td>
		<td>기본값</td>
		<td>제약</td>
		<td>역할</td>
	</tr>
	<tr>
		<td>`card_tx_id`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>**PK**</td>
		<td>접두어 `ct_`</td>
	</tr>
	<tr>
		<td>`card_id`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>**FK** → `CARD.card_id`</td>
		<td>—</td>
	</tr>
	<tr>
		<td>`merchant_name`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>가맹점명. 예: `○○마트`</td>
	</tr>
	<tr>
		<td>`amount`</td>
		<td>decimal</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>승인 금액</td>
	</tr>
	<tr>
		<td>`approved_at`</td>
		<td>datetime</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>승인 시각</td>
	</tr>
</table>

- **조회 경로**: `card_id` + `approved_at` 내림차순, 그리고 이번 달 합계 집계.
- 🧪 **시드는 1건이면 충분하다** — 조회가 빈 화면을 띄우지만 않으면 목적 달성이다. 시니어 대상 UI에서 목록이 길면 그 자체로 나쁜 데모가 된다.

### 4-6. `INSURANCE_POLICY` — 보험 가입 현황 (읽기 전용 목데이터)

<table header-row="true" fit-page-width="true">
	<tr>
		<td>컬럼</td>
		<td>타입</td>
		<td>NULL</td>
		<td>기본값</td>
		<td>제약</td>
		<td>역할</td>
	</tr>
	<tr>
		<td>`policy_id`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>**PK**</td>
		<td>접두어 `ip_`</td>
	</tr>
	<tr>
		<td>`user_id`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>**FK** → `USER.user_id`</td>
		<td>—</td>
	</tr>
	<tr>
		<td>`insurer_name`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>보험사. 예: `KB손해보험`</td>
	</tr>
	<tr>
		<td>`product_name`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>상품명</td>
	</tr>
	<tr>
		<td>`premium_amount`</td>
		<td>decimal</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>보험료</td>
	</tr>
	<tr>
		<td>`payment_status`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>enum</td>
		<td>`정상납입` · `연체` · `납입완료` (**한국어 값**)</td>
	</tr>
	<tr>
		<td>`next_payment_date`</td>
		<td>date</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>★ **다음 납부일.** 생활 일정 자동 감지가 "보험료 납부일"을 만드는 입력이다. 시드는 **오늘 +19일**</td>
	</tr>
	<tr>
		<td>`created_at`</td>
		<td>datetime</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>—</td>
	</tr>
</table>

- ⚠️ `CARD`와 같은 이유로 **`ACCOUNT_CONSENT` FK를 두지 않는다.**

### 4-7. `FAVORITE_RECIPIENT` — 즐겨찾는 수취인

**언제 생기나**: 사용자가 즐겨찾기를 등록할 때. ★ **등록 시점에 계좌실명조회로 예금주명을 확인**한 뒤 저장한다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>컬럼</td>
		<td>타입</td>
		<td>NULL</td>
		<td>기본값</td>
		<td>제약</td>
		<td>역할</td>
	</tr>
	<tr>
		<td>`favorite_id`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>**PK**</td>
		<td>접두어 `fv_`</td>
	</tr>
	<tr>
		<td>`user_id`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>**FK** → `USER.user_id`</td>
		<td>—</td>
	</tr>
	<tr>
		<td>`alias`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>★ **사용자가 부르는 이름.** 발화 `딸한테 5만원 보내줘`의 "딸"이 이 값과 매칭된다</td>
	</tr>
	<tr>
		<td>`account_number`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>수취 계좌번호</td>
	</tr>
	<tr>
		<td>`bank_name`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>수취 은행</td>
	</tr>
	<tr>
		<td>`holder_name`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>★ **등록 시 계좌실명조회로 확인한 예금주명.** 확인 화면에 반드시 노출되고 음성으로도 되읽어 준다</td>
	</tr>
	<tr>
		<td>`created_at`</td>
		<td>datetime</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>—</td>
	</tr>
</table>

- **조회 경로**: `user_id` + `alias` 매칭 — 송금 실행 전 검증 2단계(수취인 확정).
- ⚠️ **시드에 "딸" 1건이 반드시 있어야 한다.** 즐겨찾기 관리 화면은 데모에서 노출하지 않고 사전 등록됐다고 가정하므로, **시드에 없으면 송금 시연이 막힌다.**
- 💡 **즐겨찾기 별칭은 송금할 때 재확인하지 않는다.** 사용자가 이미 등록해둔 것이라 매번 물으면 "딸에게 보내기"의 편의가 사라진다. 그래서 **확인을 등록 시점으로 옮겼다.**

### 4-8. `AUTOTRANSFER_RULE` — 자동이체 규칙

**언제 생기나**: 자동이체 등록 업무가 완료될 때. 결과물이 **돈의 이동이 아니라 규칙 row**다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>컬럼</td>
		<td>타입</td>
		<td>NULL</td>
		<td>기본값</td>
		<td>제약</td>
		<td>역할</td>
	</tr>
	<tr>
		<td>`rule_id`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>**PK**</td>
		<td>접두어 `at_`</td>
	</tr>
	<tr>
		<td>`user_id`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>**FK** → `USER.user_id`</td>
		<td>—</td>
	</tr>
	<tr>
		<td>`target_org`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>대상기관. **자유 문자열이다** — `ORGANIZATION` 마스터와 무관하다. 예: `한국전력`</td>
	</tr>
	<tr>
		<td>`amount`</td>
		<td>decimal</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>이체 금액</td>
	</tr>
	<tr>
		<td>`cycle`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>주기. 허용 값 목록은 정의돼 있지 않다</td>
	</tr>
	<tr>
		<td>`status`</td>
		<td>string</td>
		<td>N</td>
		<td>`active`</td>
		<td>enum</td>
		<td>`active` · `cancelled`. 해지는 상태 전환이지 삭제가 아니다</td>
	</tr>
	<tr>
		<td>`created_at`</td>
		<td>datetime</td>
		<td>N</td>
		<td>등록 시각</td>
		<td>—</td>
		<td>—</td>
	</tr>
</table>

<callout icon="💡" color="blue_bg">
	**왜 `TRANSACTION`으로 담지 못하는가**: 자동이체는 1회성 거래가 아니라 **지속되는 규칙**이다. 완료된 슬롯 값의 목적지를 정리해보면 대부분 이미 있는 엔티티로 흡수되는데(송금·공과금 → `TRANSACTION`, 일정 → `LIFE_SCHEDULE`, 즐겨찾기 → `FAVORITE_RECIPIENT`, 대표계좌 → `ACCOUNT.is_representative`), **새로 만들어야 하는 건 이것 하나뿐이었다.**
</callout>

- ⚠️ 자동이체 등록은 **출금동의만 확인하고 잔액·한도는 확인하지 않는다** — 미래에 실행될 규칙이라 지금 잔액은 의미가 없다. 다만 **본인 확인은 그대로 요구한다**(지속되는 출금 권한을 만드는 행위라 리스크가 크다).
- 🧪 **실제 주기적 실행은 범위 밖이다.** 규칙 등록까지만 시연한다.
---

## 5. 업무 마스터 (레인 B · `ACTION_MASTER`는 레인 A 소유)

여기 네 테이블이 **"이 업무는 무엇을 요구하는가"의 정의**다. 전부 시드로 들어가고 런타임에 변하지 않는다. **없으면 채널 판정 자체가 돌지 않는다.**

### 5-1. `TASK_TYPE` — 업무유형 마스터

**FIN과 LIFE 전 도메인을 덮는다.** 일정 등록 같은 LIFE 업무도 여기 있어야 개인화 점수가 FIN 이력만 반영하는 문제가 생기지 않는다.

**언제 생기나**: 시드만. 16종.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>컬럼</td>
		<td>타입</td>
		<td>NULL</td>
		<td>기본값</td>
		<td>제약</td>
		<td>역할</td>
	</tr>
	<tr>
		<td>`task_type_id`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>**PK**</td>
		<td>★ **요구사항 ID를 그대로 쓴다**: `FR-S-FIN-04` · `FR-S-LIFE-01`. 생성 ID가 아니다</td>
	</tr>
	<tr>
		<td>`domain`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>enum</td>
		<td>`FIN` · `LIFE`. ★ **채널 판정과 개인화 점수의 진입 조건이 `domain='FIN'`이다.** LIFE 업무는 점수 계산 자체를 하지 않는다</td>
	</tr>
	<tr>
		<td>`bank_name`</td>
		<td>string</td>
		<td>**Y**</td>
		<td>—</td>
		<td>—</td>
		<td>FIN 업무에만 의미가 있다. 🧪 해커톤은 `국민은행` 고정. LIFE는 `null`</td>
	</tr>
	<tr>
		<td>`name`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>업무 이름. 예: `송금` · `통장 재발급` · `생활 일정 등록`</td>
	</tr>
</table>

**시드 16종** — 단계 수와 채널 판정은 `TASK_STEP`이 결정하지만, 시드가 맞는지 확인할 때 이 표를 본다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>`task_type_id`</td>
		<td>이름</td>
		<td>`domain`</td>
		<td>단계</td>
		<td>필요 값(필드)</td>
		<td>게이트</td>
		<td>채널 판정</td>
		<td>난이도</td>
	</tr>
	<tr>
		<td>`FR-S-FIN-01`</td>
		<td>계좌 조회</td>
		<td>FIN</td>
		<td>1</td>
		<td>`account` 0\~1개 (대표계좌면 생략)</td>
		<td>없음</td>
		<td>완전비대면</td>
		<td>0 또는 2</td>
	</tr>
	<tr>
		<td>`FR-S-FIN-02`</td>
		<td>카드 이용내역 조회</td>
		<td>FIN</td>
		<td>1</td>
		<td>`card` 0\~1개</td>
		<td>없음</td>
		<td>완전비대면</td>
		<td>0 또는 2</td>
	</tr>
	<tr>
		<td>`FR-S-FIN-03`</td>
		<td>보험 가입현황 조회</td>
		<td>FIN</td>
		<td>1</td>
		<td>`insurance_product` 0\~1개</td>
		<td>없음</td>
		<td>완전비대면</td>
		<td>0 또는 2</td>
	</tr>
	<tr>
		<td>`FR-S-FIN-04`</td>
		<td>**송금**</td>
		<td>FIN</td>
		<td>1</td>
		<td>`recipient` · `amount`</td>
		<td>`SELF_AUTH`</td>
		<td>완전비대면</td>
		<td>**6**</td>
	</tr>
	<tr>
		<td>`FR-S-FIN-05`</td>
		<td>공과금 납부</td>
		<td>FIN</td>
		<td>1</td>
		<td>`payee` · `amount`</td>
		<td>`SELF_AUTH`</td>
		<td>완전비대면</td>
		<td>6</td>
	</tr>
	<tr>
		<td>`FR-S-FIN-06`</td>
		<td>자동이체 등록/변경/해지</td>
		<td>FIN</td>
		<td>1</td>
		<td>`payee` · `amount` · `cycle`</td>
		<td>`SELF_AUTH`</td>
		<td>완전비대면</td>
		<td>8</td>
	</tr>
	<tr>
		<td>**`FR-S-FIN-07`**</td>
		<td>**통장 재발급**</td>
		<td>FIN</td>
		<td>**2**</td>
		<td>단계1·2 모두 0개</td>
		<td>단계1 `SELF_AUTH`</td>
		<td>**혼합형**</td>
		<td>단계1 = 2</td>
	</tr>
	<tr>
		<td>`FR-S-FIN-08`</td>
		<td>예금만기·상속신탁 상담 예약</td>
		<td>FIN</td>
		<td>1</td>
		<td>`consult_type`(선택) · `preferred_datetime`(선택)</td>
		<td>없음</td>
		<td>**완전대면(고정)**</td>
		<td>—</td>
	</tr>
	<tr>
		<td>`FR-S-FIN-09`</td>
		<td>대출 상담 예약</td>
		<td>FIN</td>
		<td>1</td>
		<td>`loan_type`(선택) · `preferred_datetime`(선택)</td>
		<td>없음</td>
		<td>**완전대면(고정)**</td>
		<td>—</td>
	</tr>
	<tr>
		<td>`FR-S-FIN-10`</td>
		<td>신규 보험 가입 상담 예약</td>
		<td>FIN</td>
		<td>1</td>
		<td>`insurance_product`(선택) · `preferred_datetime`(선택)</td>
		<td>없음</td>
		<td>**완전대면(고정)**</td>
		<td>—</td>
	</tr>
	<tr>
		<td>`FR-S-FIN-11`</td>
		<td>즐겨찾는 수취인 등록/관리</td>
		<td>FIN</td>
		<td>1</td>
		<td>`alias` · `account_number`</td>
		<td>없음</td>
		<td>완전비대면</td>
		<td>4</td>
	</tr>
	<tr>
		<td>`FR-S-FIN-12`</td>
		<td>대표 계좌 등록/변경</td>
		<td>FIN</td>
		<td>1</td>
		<td>`account`</td>
		<td>없음</td>
		<td>완전비대면</td>
		<td>2</td>
	</tr>
	<tr>
		<td>`FR-S-FIN-13`</td>
		<td>대면 업무 예약 취소</td>
		<td>FIN</td>
		<td>1</td>
		<td>`reservation`</td>
		<td>없음</td>
		<td>완전비대면</td>
		<td>2</td>
	</tr>
	<tr>
		<td>`FR-S-FIN-14`</td>
		<td>금융 업무 안내</td>
		<td>FIN</td>
		<td>1</td>
		<td>없음</td>
		<td>없음</td>
		<td>**해당 없음**</td>
		<td>—</td>
	</tr>
	<tr>
		<td>`FR-S-LIFE-01`</td>
		<td>생활 일정 등록</td>
		<td>**LIFE**</td>
		<td>1</td>
		<td>`title` · `date` · `time`(선택) · `place`(선택)</td>
		<td>없음</td>
		<td>**해당 없음**</td>
		<td>해당 없음</td>
	</tr>
	<tr>
		<td>`FR-S-LIFE-04`</td>
		<td>생활 일정 수정/삭제</td>
		<td>**LIFE**</td>
		<td>1</td>
		<td>`schedule`</td>
		<td>없음</td>
		<td>**해당 없음**</td>
		<td>해당 없음</td>
	</tr>
</table>

- ⚠️ **`FR-S-FIN-07`만 2단계다.** 이 하나가 다단계 진행 전체를 검증하는 유일한 케이스이므로 **시드가 틀리면 대면 연계 흐름이 통째로 막힌다.**
- ⚠️ **`FR-S-LIFE-02`(일정 알림)는 이 표에 없다.** 사용자가 요청하는 "업무"가 아니라 스케줄러가 시각에 맞춰 발송하는 동작이라 `TASK_TYPE`을 만들지 않는다.
- ⚠️ **`FR-S-FIN-08~10`은 항상 `완전대면`이다.** 이건 판정 규칙이 계산해낸 결과가 아니라 **서비스 범위의 설계 결정**이고, 그 결정을 **레지스트리에 값으로 적어** 표현한다 — 세 업무의 진입 action은 `feasible = 'N'`이다. 판정 코드에 업무유형 예외 분기를 두지 않는다.

### 5-2. `TASK_STEP` — 업무 단계 마스터

업무 하나를 이루는 단계. **대부분 1단계이고, 다단계는 통장 재발급 하나다.** "단계가 1개뿐인 업무는 이 구조의 특수 사례일 뿐"이다.

**언제 생기나**: 시드만.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>컬럼</td>
		<td>타입</td>
		<td>NULL</td>
		<td>기본값</td>
		<td>제약</td>
		<td>역할</td>
	</tr>
	<tr>
		<td>`step_id`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>**PK**</td>
		<td>접두어 `st_`</td>
	</tr>
	<tr>
		<td>`task_type_id`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>**FK** → `TASK_TYPE.task_type_id`</td>
		<td>어느 업무의 단계인지</td>
	</tr>
	<tr>
		<td>`step_order`</td>
		<td>int</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>단계 순서</td>
	</tr>
	<tr>
		<td>`name`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>단계 이름. 예: `재발급 신청` · `실물 수령`</td>
	</tr>
	<tr>
		<td>`precondition_step_id`</td>
		<td>string</td>
		<td>**Y**</td>
		<td>—</td>
		<td>**FK** → `TASK_STEP.step_id` (self)</td>
		<td>선행 단계. 통장 재발급 단계2가 단계1을 가리킨다</td>
	</tr>
	<tr>
		<td>`action_id`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>**FK** → `ACTION_MASTER.action_id`</td>
		<td>★ **이 단계에서 채워야 할 값의 스키마를 가리킨다.** `family='TASK_STEP'`인 행을 참조한다. ★ **NOT NULL이다 — 조회·상담·안내를 포함해 모든 단계가 action row를 갖는다**</td>
	</tr>
	<tr>
		<td>`physical_delivery_method`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>enum</td>
		<td>`불필요` · `우편가능` · `본인직접수령필수` (**한국어 값**). ★ **채널 판정의 입력**이다 — `본인직접수령필수`면 그 단계는 대면</td>
	</tr>
	<tr>
		<td>`document_signature_requirement`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>enum</td>
		<td>`불필요` · `비대면대체가능` · `실물서명필수` (**한국어 값**). 같은 판정의 입력</td>
	</tr>
	<tr>
		<td>`expected_duration_min`</td>
		<td>int</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>지점에서 실제로 걸리는 시간(분). **예약 슬롯 몇 칸을 잡을지 계산에 쓴다.** 대면 단계만 값이 확정돼 있다</td>
	</tr>
	<tr>
		<td>`channel_verdict`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>enum</td>
		<td>`비대면` · `대면`. ★ **규칙으로 자동 도출한 파생값의 캐시**다. 🔲 컬럼에 저장할지 매번 계산할지 미확정</td>
	</tr>
</table>

**대면 단계의 소요시간과 예약 슬롯 칸 수**:

<table header-row="true" fit-page-width="true">
	<tr>
		<td>대면 단계</td>
		<td>`expected_duration_min`</td>
		<td>필요 예약 슬롯 칸 수 (N)</td>
	</tr>
	<tr>
		<td>`FR-S-FIN-07` 단계2 — 통장 실물 수령</td>
		<td>10</td>
		<td>1</td>
	</tr>
	<tr>
		<td>`FR-S-FIN-08` — 예금만기·상속신탁 상담</td>
		<td>30</td>
		<td>1</td>
	</tr>
	<tr>
		<td>`FR-S-FIN-09` — **대출 상담**</td>
		<td>45</td>
		<td>**2**</td>
	</tr>
	<tr>
		<td>`FR-S-FIN-10` — 신규 보험 가입 상담</td>
		<td>30</td>
		<td>1</td>
	</tr>
</table>

- ⚠️ **N을 컬럼으로 저장하지 않는다.** 소요시간에서 유도한다. 새 컬럼을 만들어 이중 저장하면 어긋난다.
- ⚠️ **필수 필드 개수도 컬럼으로 저장하지 않는다.** `ACTION_MASTER.field_schema`에서 유도한다.
- ★ **`action_id`가 NOT NULL이므로 "값을 받을 것이 없는 단계"도 행을 가리킨다.** 그런 단계는 두 규칙으로 처리된다 — (a) `field_schema`의 **필수 필드가 0개**면 진입 화면 없이 곧바로 게이트·실행으로 간다(계좌 조회·통장 재발급 신청·금융 업무 안내), (b) 그 action의 **`feasible = 'N'`** 이면 클라이언트에 아예 내려보내지 않고 서버가 방문 예약 초안 생성으로 간다(실물 수령·상담 예약). 두 규칙 다 이미 있는 것이라 새 장치가 필요 없다.

### 5-3. `ACTION_MASTER` — action 레지스트리 ★ 이 설계의 중심

**게이트와 업무 단계를 하나의 레지스트리에 담는다.** 둘 다 클라이언트 입장에서 같은 동작이다 — **열고 → 이름 붙은 값을 채우고 → 제출하고 → 성공/실패를 받는다.**

**언제 생기나**: 시드만. **게이트 6행 + 업무 단계 17행.** 업무 단계 17행은 **업무유형 16종의 진입 단계 각 1행 + 통장 재발급 단계2(`FIN_07_REISSUE_PICKUP`) 1행**이다 — `TASK_STEP` 한 행마다 정확히 하나씩 대응한다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>컬럼</td>
		<td>타입</td>
		<td>NULL</td>
		<td>기본값</td>
		<td>제약</td>
		<td>역할</td>
	</tr>
	<tr>
		<td>`action_id`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>**PK**</td>
		<td>★ **게이트와 업무 단계가 같은 네임스페이스를 쓴다**: `SELF_AUTH` · `FIN_04_TRANSFER`. 이 값이 그대로 와이어에 나간다</td>
	</tr>
	<tr>
		<td>`family`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>enum</td>
		<td>`GATE` · `TASK_STEP`. ★ **서버 내부 분류다. 와이어에 나가지 않는다**</td>
	</tr>
	<tr>
		<td>`label`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>사용자 표시용 이름. 예: `송금` · `본인 확인`. **서버가 응답에 실어 보내므로 앱이 갖고 있지 않다**</td>
	</tr>
	<tr>
		<td>`field_schema`</td>
		<td>**JSONB**</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>★ 이 action이 요구하는 필드 정의 배열. 구조는 6-1절</td>
	</tr>
	<tr>
		<td>`difficulty_weight`</td>
		<td>int</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>**게이트 자체의 난이도**(0\~10). `family='TASK_STEP'`인 행은 **전부 0**이다 — 부담은 필드에서 나온다</td>
	</tr>
	<tr>
		<td>`failure_mode`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>enum</td>
		<td>`sync_4xx` · `envelope`. ★ **실패했을 때 응답이 어떤 계열인지를 못박는다**</td>
	</tr>
	<tr>
		<td>`feasible`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>enum</td>
		<td>`Y` · `N`. 해커톤에서 실제로 구현 가능한지. **채널 판정의 입력**이다 — `N`이면 그 단계는 대면으로 넘어간다. ★ **`N`인 action은 와이어에 나가지 않는다** — 서버가 클라이언트에 내려보내지 않고 그 자리에서 `VISIT-02` 방문 예약 초안 생성으로 간다. `VIDEO_CALL` · `E_SIGNATURE`와 같은 "행은 있으나 와이어에 안 나가는" 패턴이다</td>
	</tr>
	<tr>
		<td>`default_duration_sec`</td>
		<td>int</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>이 동작에 걸리는 기본 시간. **단위는 초다**(15 · 40 · 45 · 60 · 120 · 180). 지점 방문 소요시간(`TASK_STEP.expected_duration_min`, 분)과 **다른 개념**이라 단위를 컬럼명에 박아 구분한다</td>
	</tr>
	<tr>
		<td>`voice_confirm`</td>
		<td>boolean</td>
		<td>N</td>
		<td>`false`</td>
		<td>—</td>
		<td>★ **이 action의 진입 화면에서 마이크를 열지 여부.** `true`면 앱이 예/아니오 대답만 받고, 서버는 그 대답으로 그 자리에서 완료 처리한다. **FIN 도메인 action은 전부 `false`** — 금융 업무의 제출은 화면 버튼뿐이다. `true`인 것은 생활 일정 등록·수정 두 행뿐이고, 이 값은 응답의 `next.data.voice_confirm`으로 그대로 나간다</td>
	</tr>
</table>

**시드 23행 전부** — 게이트 6행, 업무 단계 17행:

<table header-row="true" fit-page-width="true">
	<tr>
		<td>`action_id`</td>
		<td>`family`</td>
		<td>필드 키</td>
		<td>`difficulty_weight`</td>
		<td>기본 소요</td>
		<td>`failure_mode`</td>
		<td>`feasible`</td>
		<td>`voice_confirm`</td>
	</tr>
	<tr>
		<td>`SELF_AUTH`</td>
		<td>GATE</td>
		<td>`method` · `secret`</td>
		<td>**2**</td>
		<td>15</td>
		<td>**`sync_4xx`**</td>
		<td>Y</td>
		<td>false</td>
	</tr>
	<tr>
		<td>`PHONE_VERIFY`</td>
		<td>GATE</td>
		<td>`phone_number` · `otp_code`</td>
		<td>**5**</td>
		<td>60</td>
		<td>**`sync_4xx`**</td>
		<td>Y</td>
		<td>false</td>
	</tr>
	<tr>
		<td>`PLACE_SEARCH`</td>
		<td>GATE</td>
		<td>`selected_org_id`</td>
		<td>**0**</td>
		<td>45</td>
		<td>`envelope`</td>
		<td>Y</td>
		<td>false</td>
	</tr>
	<tr>
		<td>`CERT_AUTH`</td>
		<td>GATE</td>
		<td>🔲 보류</td>
		<td>8</td>
		<td>120</td>
		<td>🔲</td>
		<td>**N**</td>
		<td>false</td>
	</tr>
	<tr>
		<td>`E_SIGNATURE`</td>
		<td>GATE</td>
		<td>🔲 보류</td>
		<td>7</td>
		<td>40</td>
		<td>🔲</td>
		<td>**N**</td>
		<td>false</td>
	</tr>
	<tr>
		<td>`VIDEO_CALL`</td>
		<td>GATE</td>
		<td>🔲 보류</td>
		<td>9</td>
		<td>180</td>
		<td>🔲</td>
		<td>**N**</td>
		<td>false</td>
	</tr>
	<tr>
		<td>`FIN_01_INQUIRY_ACCOUNT`</td>
		<td>TASK_STEP</td>
		<td>`account`(선택)</td>
		<td>0</td>
		<td>—</td>
		<td>`envelope`</td>
		<td>Y</td>
		<td>false</td>
	</tr>
	<tr>
		<td>`FIN_02_INQUIRY_CARD`</td>
		<td>TASK_STEP</td>
		<td>`card`(선택)</td>
		<td>0</td>
		<td>—</td>
		<td>`envelope`</td>
		<td>Y</td>
		<td>false</td>
	</tr>
	<tr>
		<td>`FIN_03_INQUIRY_INSURANCE`</td>
		<td>TASK_STEP</td>
		<td>`insurance_product`(선택)</td>
		<td>0</td>
		<td>—</td>
		<td>`envelope`</td>
		<td>Y</td>
		<td>false</td>
	</tr>
	<tr>
		<td>`FIN_04_TRANSFER`</td>
		<td>TASK_STEP</td>
		<td>`recipient` · `amount`</td>
		<td>0</td>
		<td>—</td>
		<td>`envelope`</td>
		<td>Y</td>
		<td>false</td>
	</tr>
	<tr>
		<td>`FIN_05_BILLPAY`</td>
		<td>TASK_STEP</td>
		<td>`payee` · `amount`</td>
		<td>0</td>
		<td>—</td>
		<td>`envelope`</td>
		<td>Y</td>
		<td>false</td>
	</tr>
	<tr>
		<td>`FIN_06_AUTOPAY`</td>
		<td>TASK_STEP</td>
		<td>`payee` · `amount` · `cycle`</td>
		<td>0</td>
		<td>—</td>
		<td>`envelope`</td>
		<td>Y</td>
		<td>false</td>
	</tr>
	<tr>
		<td>`FIN_07_REISSUE_APPLY`</td>
		<td>TASK_STEP</td>
		<td>없음 (0필드)</td>
		<td>0</td>
		<td>—</td>
		<td>`envelope`</td>
		<td>Y</td>
		<td>false</td>
	</tr>
	<tr>
		<td>`FIN_07_REISSUE_PICKUP`</td>
		<td>TASK_STEP</td>
		<td>없음 (0필드)</td>
		<td>0</td>
		<td>—</td>
		<td>`envelope`</td>
		<td>**N**</td>
		<td>false</td>
	</tr>
	<tr>
		<td>`FIN_08_CONSULT_PRODUCT`</td>
		<td>TASK_STEP</td>
		<td>`consult_type`(선택) · `preferred_datetime`(선택)</td>
		<td>0</td>
		<td>—</td>
		<td>`envelope`</td>
		<td>**N**</td>
		<td>false</td>
	</tr>
	<tr>
		<td>`FIN_09_CONSULT_LOAN`</td>
		<td>TASK_STEP</td>
		<td>`loan_type`(선택) · `preferred_datetime`(선택)</td>
		<td>0</td>
		<td>—</td>
		<td>`envelope`</td>
		<td>**N**</td>
		<td>false</td>
	</tr>
	<tr>
		<td>`FIN_10_CONSULT_INSURANCE`</td>
		<td>TASK_STEP</td>
		<td>`insurance_product`(선택) · `preferred_datetime`(선택)</td>
		<td>0</td>
		<td>—</td>
		<td>`envelope`</td>
		<td>**N**</td>
		<td>false</td>
	</tr>
	<tr>
		<td>`FIN_11_FAVORITE`</td>
		<td>TASK_STEP</td>
		<td>`alias` · `account_number`</td>
		<td>0</td>
		<td>—</td>
		<td>`envelope`</td>
		<td>Y</td>
		<td>false</td>
	</tr>
	<tr>
		<td>`FIN_12_MAIN_ACCOUNT`</td>
		<td>TASK_STEP</td>
		<td>`account`</td>
		<td>0</td>
		<td>—</td>
		<td>`envelope`</td>
		<td>Y</td>
		<td>false</td>
	</tr>
	<tr>
		<td>`FIN_13_CANCEL_RESERVATION`</td>
		<td>TASK_STEP</td>
		<td>`reservation`</td>
		<td>0</td>
		<td>—</td>
		<td>`envelope`</td>
		<td>Y</td>
		<td>false</td>
	</tr>
	<tr>
		<td>`FIN_14_GUIDE`</td>
		<td>TASK_STEP</td>
		<td>없음 (0필드)</td>
		<td>0</td>
		<td>—</td>
		<td>`envelope`</td>
		<td>Y</td>
		<td>false</td>
	</tr>
	<tr>
		<td>`LIFE_01_SCHEDULE`</td>
		<td>TASK_STEP</td>
		<td>`title` · `date` · `time`(선택) · `place`(선택)</td>
		<td>0</td>
		<td>—</td>
		<td>`envelope`</td>
		<td>Y</td>
		<td>**true**</td>
	</tr>
	<tr>
		<td>`LIFE_04_SCHEDULE_EDIT`</td>
		<td>TASK_STEP</td>
		<td>`schedule`</td>
		<td>0</td>
		<td>—</td>
		<td>`envelope`</td>
		<td>Y</td>
		<td>**true**</td>
	</tr>
</table>

- **`action_id`는 `FIN_NN_` · `LIFE_NN_` 접두어에 업무유형 번호를 박는다.** `FIN_07_*`이 두 행인 것은 통장 재발급이 유일한 2단계 업무이기 때문이고, 뒤에 붙는 단어가 단계를 구분한다(`APPLY` = 신청, `PICKUP` = 실물 수령).
- **필드 키의 `(선택)`은 `required: false`를 뜻한다.** 조회 3종은 대표계좌·기본 카드가 있으면 값을 묻지 않고, 상담 예약 3종의 필드는 **방문 예약 초안을 만드는 입력으로만** 쓰인다. 어느 쪽도 **필수 필드가 0개**라 진입 화면 없이 곧바로 다음으로 넘어간다.
- **`feasible = 'N'`인 업무 단계 네 행(`FIN_07_REISSUE_PICKUP` · 상담 예약 3종)의 `failure_mode`는 실제로 쓰이지 않는다.** 클라이언트에 내려보내지 않으므로 실패 응답을 만들 일이 없지만, 컬럼이 NOT NULL이라 `envelope`로 채운다. 보류된 게이트 3종이 🔲인 것과 달리 **업무 단계는 시드에 빈칸을 남기지 않는다.**
- **`voice_confirm = true`는 생활 일정 두 행뿐이다.** 나머지는 전부 `false`이고, 특히 **FIN 도메인 action에는 예외가 없다** — 금융 업무의 제출은 언제나 화면 버튼이다.

<callout icon="⚠️" color="yellow_bg">
	**`PLACE_SEARCH`의 `difficulty_weight`가 0인 것은 실수가 아니다.** 이 action은 게이트이면서 필드가 `choice` 하나뿐이라, 난이도를 **필드 타입 쪽(3점)에서만 센다.** 양쪽에 다 넣으면 이중 계산이 된다.
</callout>

- ⚠️ **`domain` 컬럼을 두지 않는다.** `TASK_TYPE.domain`에 이미 있고, 도메인별 카탈로그는 `ACTION_MASTER → TASK_STEP → TASK_TYPE` 조인으로 얻는다. 컬럼을 더하면 **분류와 판정이 서로 다른 출처를 보게 된다.**
- ⚠️ **값을 채우는 필드 타입은 action이 아니다.** 이름·금액을 입력하는 것, 주소를 확정하는 것은 별도 행이 아니라 **필드 타입**(`text` · `place`)으로 표현된다. 레지스트리에 그런 행이 없는 것이 정상이다.
- **조회 경로**: `action_id` 단건(런타임 디스패치), `family='TASK_STEP'` + **그 action을 참조하는 `TASK_STEP.step_order = 1`**(LLM 프롬프트 카탈로그 생성).
- ★ **LLM 카탈로그에는 `step_order = 1`인 단계의 action만 넣는다** — 업무당 한 행이고, 다단계 업무도 진입 단계 하나만 올라간다. `feasible='N'`인 진입 action(상담 예약 3종)도 **카탈로그에는 들어간다**: LLM이 "대출 상담 받고 싶어"를 분류하지 못하면 대면 연계 자체가 시작되지 않기 때문이다. 빠지는 것은 `step_order ≥ 2`인 `FIN_07_REISSUE_PICKUP` 하나뿐이다.

<callout icon="💡" color="blue_bg">
	**왜 게이트와 업무 단계를 한 테이블에 두는가**: 클라이언트 입장에서 두 동작이 구분되지 않으므로 나눌 근거가 구조에 없다. 나누면 "필요한 값의 스키마 → 실제로 채워진 값"이라는 **똑같은 패턴이 두 벌** 생긴다. 자세한 근거는 16절 ①.
</callout>

### 5-4. `TASK_STEP_GATE` — 단계가 요구하는 게이트 (조인 테이블)

**이 단계를 통과하려면 어떤 인증·확인이 필요한가**의 목록. 값 채우기는 `TASK_STEP.action_id`가 담당하므로, 이 테이블은 **게이트 전용**이다.

**언제 생기나**: 시드만.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>컬럼</td>
		<td>타입</td>
		<td>NULL</td>
		<td>기본값</td>
		<td>제약</td>
		<td>역할</td>
	</tr>
	<tr>
		<td>`step_id`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>**PK, FK** → `TASK_STEP.step_id`</td>
		<td>어느 단계인지</td>
	</tr>
	<tr>
		<td>`action_id`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>**PK, FK** → `ACTION_MASTER.action_id`</td>
		<td>★ **`family='GATE'`인 행만 들어간다**</td>
	</tr>
</table>

- ★ **PK는 `(step_id, action_id)` 복합이다.** 한 단계가 같은 게이트를 두 번 요구할 일이 없으므로 이 조합이 곧 자연키이고, 복합 PK가 중복 행을 막는다.
- **시드 실제 내용**: 송금·공과금·자동이체 각 단계에 `SELF_AUTH` 1행, 통장 재발급 단계1에 `SELF_AUTH` 1행. 나머지 업무는 게이트가 없어 행 자체가 없다.

---

## 6. 업무 진행 (레인 B)

앞 절이 "정의"라면 여기는 **"이번에 실제로 어떻게 됐는가"**다. 세 층위가 겹쳐 있는데, 각 층이 담당하는 질문이 다르다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>테이블</td>
		<td>답하는 질문</td>
		<td>생성 시점</td>
	</tr>
	<tr>
		<td>`TASK_INSTANCE`</td>
		<td>이 **업무**가 결국 어떻게 끝났나</td>
		<td>사용자가 하겠다고 확인한 순간 1건</td>
	</tr>
	<tr>
		<td>`TASK_STEP_PROGRESS`</td>
		<td>각 **단계**가 어디까지 갔나</td>
		<td>인스턴스 생성 시 **전 단계를 미리** `pending`으로</td>
	</tr>
	<tr>
		<td>`ACTION_PROGRESS`</td>
		<td>그 단계의 **값**이 무엇이고 검증이 어떻게 끝났나</td>
		<td>action 신호를 내려보낼 때</td>
	</tr>
</table>

### 6-1. `TASK_INSTANCE` — 업무 인스턴스

사용자가 실제로 하겠다고 확인한 업무 1건.

**언제 생기나**: ★ **인메모리 큐 항목이 `pending` → `in_progress`로 전환될 때.** 그 전(발화에서 감지만 된 상태)에는 row가 없다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>컬럼</td>
		<td>타입</td>
		<td>NULL</td>
		<td>기본값</td>
		<td>제약</td>
		<td>역할</td>
	</tr>
	<tr>
		<td>`instance_id`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>**PK**</td>
		<td>접두어 `ti_`. ⚠️ 인메모리 큐 항목의 `queue_item_id`와 **다른 것**이다</td>
	</tr>
	<tr>
		<td>`user_id`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>**FK** → `USER.user_id`</td>
		<td>—</td>
	</tr>
	<tr>
		<td>`task_type_id`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>**FK** → `TASK_TYPE.task_type_id`</td>
		<td>어떤 업무인지</td>
	</tr>
	<tr>
		<td>`session_id`</td>
		<td>string</td>
		<td>**Y**</td>
		<td>—</td>
		<td>**FK** → `CONVERSATION_SESSION.session_id`</td>
		<td>어느 대화에서 시작됐는지</td>
	</tr>
	<tr>
		<td>`status`</td>
		<td>string</td>
		<td>N</td>
		<td>`in_progress`</td>
		<td>enum</td>
		<td>`in_progress`(진행중) · `completed`(완료) · `failed`(실패) · `abandoned`(포기)</td>
	</tr>
	<tr>
		<td>`created_at`</td>
		<td>datetime</td>
		<td>N</td>
		<td>전환 시각</td>
		<td>—</td>
		<td>`in_progress`로 전환된 시각</td>
	</tr>
	<tr>
		<td>`completed_at`</td>
		<td>datetime</td>
		<td>**Y**</td>
		<td>null</td>
		<td>—</td>
		<td>`completed`/`failed`/`abandoned`로 확정된 시각</td>
	</tr>
	<tr>
		<td>`current_step_id`</td>
		<td>string</td>
		<td>**Y**</td>
		<td>첫 단계</td>
		<td>**FK** → `TASK_STEP.step_id`</td>
		<td>지금 어느 단계에 있는지</td>
	</tr>
</table>

**상태 전이표** — 이 표가 곧 구현 명세다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>상황</td>
		<td>처리</td>
		<td>단계 상태</td>
		<td>업무 상태</td>
	</tr>
	<tr>
		<td>인증번호·PIN 오류</td>
		<td>재시도 **무제한** — 잠금 정책 없음</td>
		<td>`pending` 유지</td>
		<td>`in_progress`</td>
	</tr>
	<tr>
		<td>값을 못 알아들음</td>
		<td>무제한. 3회 연속 실패 시 터치 입력 안내</td>
		<td>`pending` 유지</td>
		<td>`in_progress`</td>
	</tr>
	<tr>
		<td>서버·외부 API 오류로 진행 불가</td>
		<td>단계만 실패, 업무는 유지 → 다음 턴에 재개 가능</td>
		<td>`failed`</td>
		<td>`in_progress`</td>
	</tr>
	<tr>
		<td>사용자가 "그만할래" 명시적 중단</td>
		<td>**이미 완료된 것(접수번호 등)은 되돌리지 않고 안내만**</td>
		<td>남은 단계 `pending` 그대로</td>
		<td>**`abandoned`**</td>
	</tr>
	<tr>
		<td>응답 없이 세션 유휴 타임아웃(30분)</td>
		<td>세션만 종료, 업무는 남아 다음에 이어간다</td>
		<td>`pending` 유지</td>
		<td>`in_progress`</td>
	</tr>
	<tr>
		<td>모든 단계 완료</td>
		<td>—</td>
		<td>`completed`</td>
		<td>**`completed`**</td>
	</tr>
</table>

<callout icon="⚠️" color="yellow_bg">
	**★ 인증 실패는 단계 상태를 바꾸지 않는다.** `pending` 그대로 두고 재시도한다. 실패로 찍으면 성공률 통계가 오염되고, 재시도가 무제한이라는 정책과도 어긋난다.
	**★ `failed`와 `abandoned`를 반드시 구분한다.** 성공률 분모에 **`completed`와 `failed`만** 넣고 `abandoned`는 제외한다 — **시스템이 막은 것과 사용자가 스스로 그만둔 것을 같이 세면 안 된다.**
</callout>

- **조회 경로**: `user_id` + `status`(진행 중 업무 조회), `session_id`(세션의 업무 목록), `task_type_id` + `status`(성공률 집계).
- **관계**: `TASK_STEP_PROGRESS`가 이 인스턴스를 참조하고, `TRANSACTION.task_instance_id`와 `CONVERSATION_MESSAGE.task_instance_id`도 여기를 가리킨다.

### 6-2. `TASK_STEP_PROGRESS` — 단계 진행

**언제 생기나**: ★ **인스턴스 생성 시 그 업무의 전 단계를 한꺼번에 `pending`으로 만든다.** 도달할 때 만들지 않는다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>컬럼</td>
		<td>타입</td>
		<td>NULL</td>
		<td>기본값</td>
		<td>제약</td>
		<td>역할</td>
	</tr>
	<tr>
		<td>`progress_id`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>**PK**</td>
		<td>접두어 `pg_`. ★ **`TRANSACTION.idempotency_key`가 이 값을 그대로 쓴다.** 와이어에는 나가지 않고 서버가 `action_progress_id`에서 매핑한다</td>
	</tr>
	<tr>
		<td>`instance_id`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>**FK** → `TASK_INSTANCE.instance_id`</td>
		<td>—</td>
	</tr>
	<tr>
		<td>`step_id`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>**FK** → `TASK_STEP.step_id`</td>
		<td>어느 단계 정의인지</td>
	</tr>
	<tr>
		<td>`status`</td>
		<td>string</td>
		<td>N</td>
		<td>`pending`</td>
		<td>enum</td>
		<td>`pending`(대기) · `completed`(완료) · `failed`(실패). **`abandoned`가 없다** — 포기는 업무 단위 개념이라 `TASK_INSTANCE.status`가 담당한다</td>
	</tr>
	<tr>
		<td>`receipt_number`</td>
		<td>string</td>
		<td>**Y**</td>
		<td>null</td>
		<td>—</td>
		<td>★ **접수번호.** 대면 연계 업무의 신청 단계가 완료될 때 발급된다(`FIN_07_REISSUE_APPLY`). `S-VISIT-PACKAGE` · `S-RESERVATION-DETAIL`에 그대로 표시되고, `GET /reservations/draft` · `GET /reservations` 응답에도 실린다. 접수번호를 발급하지 않는 단계는 null</td>
	</tr>
	<tr>
		<td>`completed_at`</td>
		<td>datetime</td>
		<td>**Y**</td>
		<td>null</td>
		<td>—</td>
		<td>완료 시각</td>
	</tr>
</table>

<callout icon="💡" color="blue_bg">
	**왜 전 단계를 미리 만드는가**: 도달할 때 만들면 예약 목록의 **"예약 미정"** 항목을 조회할 수 없다 — 대면 단계의 row 자체가 없으므로 목록에 뜨지 않고, 사용자가 이어서 예약을 잡을 진입점이 사라진다. 단계가 최대 2개라 미리 만드는 비용도 없다.
</callout>

<callout icon="💡" color="blue_bg">
	**대면 단계의 완료 정의 — 예약이 확정되면 `completed`로 처리한다.** 실물 수령·상담 같은 대면 단계는 **이음이 완료를 알 수 없다**(기관 담당자 계정이 없어 완료를 찍을 주체가 없다). 그대로 두면 모든 대면 업무 인스턴스가 영원히 `in_progress`로 쌓여 성공률 통계가 오염된다. **실제 방문 여부는 추적하지 않는다.**
</callout>

- **조회 경로**: `instance_id`(그 업무의 단계 목록), `progress_id`(멱등성 키 매핑·예약 조회), `status='pending'` + 대면 단계(예약 미정 목록).
- **관계**: `ACTION_PROGRESS`가 참조하고, `RESERVATION.step_progress_id`가 여기를 가리킨다.
- ⚠️ **값(슬롯)을 여기 두지 않는다.** 한 단계가 여러 action을 가질 수 있으므로(값 채우기 → 게이트) 값은 action 단위인 `ACTION_PROGRESS.field_values`에 붙는다.
- ★ **접수번호는 단계에 붙는다.** 신청 단계가 완료되면서 만들어지는 **그 단계의 결과값**이라 업무 인스턴스에도, action에도 두지 않는다. 여기 있으면 화면을 닫았다 다시 열어도 `progress_id` 하나로 복원되고, 뒤따르는 대면 단계의 예약 조회가 같은 인스턴스 안에서 접수번호를 함께 읽는다.

### 6-3. `ACTION_PROGRESS` — action 진행·값 저장소

★ **와이어에 나가는 유일한 진행 식별자를 가진 테이블**이고, **채워진 값이 실제로 저장되는 유일한 곳**이다.

**언제 생기나**: 서버가 `action` 신호를 내려보낼 때. 인스턴스 생성 시점에 **필드 골격을 전부 만들고**(발화에서 파싱된 값은 채우고, 나머지는 `value: null`) 시작한다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>컬럼</td>
		<td>타입</td>
		<td>NULL</td>
		<td>기본값</td>
		<td>제약</td>
		<td>역할</td>
	</tr>
	<tr>
		<td>`action_progress_id`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>**PK**</td>
		<td>접두어 `ap_`. ★ **클라이언트가 들고 다니는 유일한 진행 식별자**. 서버는 이 값 하나로 단계·인스턴스를 전부 조회한다</td>
	</tr>
	<tr>
		<td>`step_progress_id`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>**FK** → `TASK_STEP_PROGRESS.progress_id`</td>
		<td>어느 단계에 속한 action인지</td>
	</tr>
	<tr>
		<td>`action_id`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>**FK** → `ACTION_MASTER.action_id`</td>
		<td>어떤 action인지. **응답 형태(`failure_mode`)가 이 값으로 결정된다**</td>
	</tr>
	<tr>
		<td>`status`</td>
		<td>string</td>
		<td>N</td>
		<td>`pending`</td>
		<td>enum</td>
		<td>`pending` · `completed` · `failed`</td>
	</tr>
	<tr>
		<td>`field_values`</td>
		<td>**JSONB**</td>
		<td>**Y**</td>
		<td>골격</td>
		<td>—</td>
		<td>★ 채워진 값. 구조는 6-2절. **`field_schema[].persist = false`인 필드는 여기 저장하지 않는다**</td>
	</tr>
	<tr>
		<td>`result`</td>
		<td>string</td>
		<td>**Y**</td>
		<td>null</td>
		<td>enum</td>
		<td>`success` · `fail` · null(아직 안 끝남)</td>
	</tr>
	<tr>
		<td>`created_at`</td>
		<td>datetime</td>
		<td>N</td>
		<td>생성 시각</td>
		<td>—</td>
		<td>—</td>
	</tr>
	<tr>
		<td>`completed_at`</td>
		<td>datetime</td>
		<td>**Y**</td>
		<td>null</td>
		<td>—</td>
		<td>완료 시각</td>
	</tr>
</table>

- **조회 경로**: `action_progress_id` 단건이 **압도적으로 많다** — 앱의 조회·필드 갱신·제출·도움 요청이 전부 이 키로 들어온다.
- ⚠️ **PIN·OTP 원값이 `field_values`에 없어야 한다.** `persist: false`인 필드는 검증에만 쓰고 버린다. 남는 것은 `result`뿐이다. **구현 후 실제로 저장되지 않는지 반드시 확인한다.**
- ⚠️ **도움 요청은 이 테이블을 바꾸지 않는다.** `status`는 `pending` 그대로고, 응답은 같은 action을 다시 내려보낸다. 되돌아가지도 새로 생기지도 않는다.

<callout icon="💡" color="blue_bg">
	**부분 값을 영속하는 이유**: 업무 진행이 앱의 전용 진입 화면에서 이뤄지므로 **사용자가 그 화면에 분 단위로 머문다.** 값을 인메모리 세션에만 두면 통화 한 통, 앱 전환 한 번에 프리필이 통째로 날아가고 "발화에서 나온 값을 미리 채워둔다"는 기능 자체가 성립하지 않는다. **영속화는 선택이 아니라 전제다.**
	**골격을 항상 완전하게 만드는 이유**: 빈 필드도 `value: null`로 전부 들어 있으면 **앱이 필드 스키마를 복제하지 않고도 조회 응답만 보고 화면을 그릴 수 있다.** 슬롯 정의를 앱에 두 벌 두지 않는 것이 이 설계의 요점이다.
</callout>

---

## 7. 대화 이력 (레인 A)

<callout icon="💡" color="blue_bg">
	**두 가지를 층위로 나눈다.** "지금 이 순간 처리 중인 작업 상태"(업무 대기열·예약 초안 — 휘발성, 세션 종료 시 폐기)와 "오간 대화 자체의 기록"(영속, 나중에도 조회 가능)은 다른 것이다. 앞의 것은 인메모리, 뒤의 것만 관계형으로 둔다. **두 모델은 `session_id` 값을 공유한다** — 세션이 시작되면 인메모리 객체와 `CONVERSATION_SESSION` row가 동시에 생기고, 세션이 끝나면 인메모리 쪽만 폐기된다.
</callout>

### 7-1. `CONVERSATION_SESSION` — 대화 세션

**언제 생기나**: 대화 세션 시작 시. 유휴 30분이 지나면 `ended`로 전환된다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>컬럼</td>
		<td>타입</td>
		<td>NULL</td>
		<td>기본값</td>
		<td>제약</td>
		<td>역할</td>
	</tr>
	<tr>
		<td>`session_id`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>**PK**</td>
		<td>접두어 `cs_`. ★ **인메모리 세션 객체와 같은 값을 공유한다**. ⚠️ `AUTH_SESSION.session_id`와 다른 것이다</td>
	</tr>
	<tr>
		<td>`user_id`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>**FK** → `USER.user_id`</td>
		<td>—</td>
	</tr>
	<tr>
		<td>`started_at`</td>
		<td>datetime</td>
		<td>N</td>
		<td>시작 시각</td>
		<td>—</td>
		<td>—</td>
	</tr>
	<tr>
		<td>`ended_at`</td>
		<td>datetime</td>
		<td>**Y**</td>
		<td>null</td>
		<td>—</td>
		<td>종료 시각(명시적 종료 또는 유휴 타임아웃)</td>
	</tr>
	<tr>
		<td>`status`</td>
		<td>string</td>
		<td>N</td>
		<td>`active`</td>
		<td>enum</td>
		<td>`active` · `ended`</td>
	</tr>
</table>

- **조회 경로**: `session_id` 단건, `user_id` + `status='active'`.

### 7-2. `CONVERSATION_MESSAGE` — 메시지

**한 행 = 한 사람의 발화 또는 응답 하나.** 발신자를 `sender`로 명시한다.

**언제 생기나**: 사용자 발화가 들어올 때 user 메시지 1건, 응답 생성을 접수할 때 assistant 메시지 1건(`status='processing'`으로 먼저 만들고 완료되면 갱신). 도움 요청은 **assistant 1건만**.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>컬럼</td>
		<td>타입</td>
		<td>NULL</td>
		<td>기본값</td>
		<td>제약</td>
		<td>역할</td>
	</tr>
	<tr>
		<td>`message_id`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>**PK**</td>
		<td>—</td>
	</tr>
	<tr>
		<td>`session_id`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>**FK** → `CONVERSATION_SESSION.session_id`</td>
		<td>—</td>
	</tr>
	<tr>
		<td>`turn_seq`</td>
		<td>int</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>몇 번째 턴(사용자-AI 한 쌍)인지. 번갈아 나오는 것을 전제하지만 **엄격하게 강제하지는 않는다**</td>
	</tr>
	<tr>
		<td>`sender`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>enum</td>
		<td>`user` · `assistant`. **`system`은 아직 없다**</td>
	</tr>
	<tr>
		<td>`content`</td>
		<td>string</td>
		<td>**Y**</td>
		<td>—</td>
		<td>—</td>
		<td>발화·응답 텍스트. ★ **텍스트 전용이다 — 오디오를 저장하지 않는다.** assistant가 `processing`이면 null</td>
	</tr>
	<tr>
		<td>`status`</td>
		<td>string</td>
		<td>N</td>
		<td>`ready`</td>
		<td>enum</td>
		<td>`processing` · `ready` · `failed`. **assistant 전용** — user 메시지는 항상 `ready`. **비동기 폴링이 이 값을 읽는다**</td>
	</tr>
	<tr>
		<td>`requested_at`</td>
		<td>datetime</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>user는 발화 시각, assistant는 생성 요청 시각</td>
	</tr>
	<tr>
		<td>`completed_at`</td>
		<td>datetime</td>
		<td>**Y**</td>
		<td>null</td>
		<td>—</td>
		<td>내용이 확정된 시각. user는 `requested_at`과 같다</td>
	</tr>
	<tr>
		<td>`parsed_input`</td>
		<td>**JSONB**</td>
		<td>**Y**</td>
		<td>null</td>
		<td>—</td>
		<td>**user 전용.** 그 발화에서 파싱된 슬롯 값</td>
	</tr>
	<tr>
		<td>`signals`</td>
		<td>**JSONB**</td>
		<td>**Y**</td>
		<td>null</td>
		<td>—</td>
		<td>**user 전용.** 혼란 표현 등 신호 태그</td>
	</tr>
	<tr>
		<td>`trigger`</td>
		<td>string</td>
		<td>N</td>
		<td>`utterance`</td>
		<td>enum</td>
		<td>**assistant 전용.** `utterance` · `help_request`. ★ **버튼으로 들어온 도움 요청을 대화 이력에 남기는 장치**</td>
	</tr>
	<tr>
		<td>`next_interface`</td>
		<td>**JSONB**</td>
		<td>**Y**</td>
		<td>null</td>
		<td>—</td>
		<td>**assistant 전용.** 서버가 클라이언트에 내려보낸 다음 동작 신호의 기록</td>
	</tr>
	<tr>
		<td>`interface_outcome`</td>
		<td>**JSONB**</td>
		<td>**Y**</td>
		<td>null</td>
		<td>—</td>
		<td>**assistant 전용.** `next_interface`로 요구한 것이 **어떻게 끝났는지를 사후 기록**한다</td>
	</tr>
	<tr>
		<td>`task_instance_id`</td>
		<td>string</td>
		<td>**Y**</td>
		<td>null</td>
		<td>**FK** → `TASK_INSTANCE.instance_id`</td>
		<td>이 말이 어느 업무 맥락에서 오갔는지 **표시하는 용도**</td>
	</tr>
	<tr>
		<td>`step_id`</td>
		<td>string</td>
		<td>**Y**</td>
		<td>null</td>
		<td>**FK** → `TASK_STEP.step_id`</td>
		<td>같은 용도, 단계 수준</td>
	</tr>
</table>

<callout icon="💡" color="blue_bg">
	**이 테이블은 실제 발화·응답만 담는다.** PIN 입력 결과 같은 제출은 **새 메시지 row로 만들지 않는다** — (1) 그것은 발화가 아니라서 `content`에 무엇을 넣어도 대화 재생 시 어색해지고, (2) `ACTION_PROGRESS`가 이미 그 기록을 담당하므로 이중 기록이고, (3) `field_values`가 이미 남아 정보 손실도 없다.
	대신 **신호를 보낸 그 assistant 메시지에 결과를 사후 기록한다** — `next_interface`(무엇을 요구했나)와 `interface_outcome`(어떻게 끝났나)이 **한 row에서 짝을 이룬다.** `attempt_count` 덕분에 대화를 재생하면 **"여기서 세 번 틀리고 통과했다"까지 읽힌다.**
</callout>

<callout icon="💡" color="blue_bg">
	**도움 요청에 `trigger`를 둔 이유 — user 메시지를 만들지 않기 위해서다.** 업무 진행 중에는 마이크가 닫혀 있어 "잘 모르겠어요" **버튼**이 도움 요청을 담당한다. 그런데 이때 서버는 **실제로 말을 한다**("천천히 하셔도 괜찮아요. 송금을 하는 중이었고…"). 이 말이 이력에 없으면 대화를 재생했을 때 중간이 비어 보인다.
	그렇다고 `content`에 `"도와줘"`를 넣으면 **사용자가 하지 않은 말이 이력에 적힌다.** 버튼 탭은 발화가 아니다. 그래서 **assistant 메시지 1건만 남기고, 그것이 버튼에서 왔다는 사실을 `trigger`로 표시한다.**
	**`turn_seq`는 직전 턴과 같다.** 도움 요청은 새 턴을 여는 것이 아니라 **그 턴 안에서 막힌 것**이다. 새 턴으로 세면 "사용자가 뭔가 새로 요청했다"처럼 읽혀 오히려 틀리다. "사용자-AI 한 쌍"이라는 불변식도 유지된다(한 턴에 assistant가 2건).
	★ **이 기록은 다음 턴 LLM의 입력이 된다.** 프롬프트에 최근 3턴이 들어가므로, LLM이 "방금 이 사용자가 막혔었다"를 알고 다음 발화를 해석한다. 도움 요청 처리 자체는 LLM을 태우지 않지만 **그 기록은 다음 턴에 쓰인다.**
</callout>

- **조회 경로**: `session_id` + `turn_seq`(대화 재생, LLM 프롬프트용 최근 3턴), 폴링 식별자로 단건 조회, 그 세션의 **가장 최근 assistant 메시지**(마지막 시스템 질문을 파생시킬 때).
- ⚠️ **"마지막 시스템 질문"을 별도 컬럼·테이블로 두지 않는다.** 그 값은 결국 "해당 세션의 가장 최근 assistant 메시지"와 같아서 필요할 때마다 로그에서 파생시키면 된다. 서버가 재시작돼도 소스가 영속돼 있어 유실되지 않는다 — 성능을 위해 캐싱하는 것은 별개 문제다.
- ⚠️ **발신자에 따라서만 의미 있는 컬럼이 한 테이블에 섞여 있다.** `status`·`trigger`·`next_interface`·`interface_outcome`은 assistant에만, `parsed_input`·`signals`는 user에만 값이 들어간다. 지금은 그대로 두기로 했다 — 마지막 절 참고.
- ⚠️ **STT 정규화 이력은 여기 저장하지 않는다.** 대화 기록을 오염시키지 않기 위해 애플리케이션 로그에만 남긴다.
---

## 8. 기관 · 장소 · 예약 슬롯 · 방문 예약 (레인 B)

### 8-1. `PLACE` — 기관의 위치

★ **`ORGANIZATION` 전용이다.** 개인 주소는 `ADDRESS`가 담당한다(2-6절 참고).

**언제 생기나**: 시드만. 지점 3곳.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>컬럼</td>
		<td>타입</td>
		<td>NULL</td>
		<td>기본값</td>
		<td>제약</td>
		<td>역할</td>
	</tr>
	<tr>
		<td>`place_id`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>**PK**</td>
		<td>—</td>
	</tr>
	<tr>
		<td>`name`</td>
		<td>string</td>
		<td>**Y**</td>
		<td>—</td>
		<td>—</td>
		<td>장소 이름</td>
	</tr>
	<tr>
		<td>`address`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>주소 문자열. 예: `서울 ○○구 ○○로 12`</td>
	</tr>
	<tr>
		<td>`lat`</td>
		<td>float</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>위도. ★ **거리 계산의 입력**(Haversine 직선거리)</td>
	</tr>
	<tr>
		<td>`lng`</td>
		<td>float</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>경도</td>
	</tr>
</table>

- ⚠️ `ADDRESS`와 달리 **좌표가 NOT NULL이다** — 거리 계산이 이 값에 의존하기 때문이다.

### 8-2. `ORGANIZATION` — 기관 (지점)

**언제 생기나**: 시드만. **지점 3곳이 필요하다.**

<table header-row="true" fit-page-width="true">
	<tr>
		<td>컬럼</td>
		<td>타입</td>
		<td>NULL</td>
		<td>기본값</td>
		<td>제약</td>
		<td>역할</td>
	</tr>
	<tr>
		<td>`org_id`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>**PK**</td>
		<td>접두어 `org_`. ⚠️ **최적화 후보가 여럿일 때 마지막 정렬 기준이 `org_id` 오름차순**이다</td>
	</tr>
	<tr>
		<td>`org_type`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>🧪 해커톤은 `bank_branch` 고정. 실 서비스에서는 은행 지점 외로도 확장 가능</td>
	</tr>
	<tr>
		<td>`name`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>지점명</td>
	</tr>
	<tr>
		<td>`place_id`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>**FK** → `PLACE.place_id`</td>
		<td>위치. 🔲 1:1로 뒀으나 한 장소에 여러 조직이 있을 수도 있다</td>
	</tr>
</table>

**시드 3곳** — 셋의 좌표 관계가 데모 시나리오를 결정한다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>지점</td>
		<td>성격</td>
		<td>좌표 조건</td>
	</tr>
	<tr>
		<td>**A지점**</td>
		<td>**거주지에서 가장 가까움** → 예약 초안이 기본으로 여기 잡힌다</td>
		<td>거주지 반경 1km 내</td>
	</tr>
	<tr>
		<td>**B지점**</td>
		<td>**병원 근처** → 방문 최적화가 찾아내는 후보</td>
		<td>병원에서 반경 1.5km 내</td>
	</tr>
	<tr>
		<td>C지점</td>
		<td>둘 다에서 멀다 — 대조군. 목록에는 보이되 제안되지 않는다</td>
		<td>—</td>
	</tr>
</table>

<callout icon="⚠️" color="yellow_bg">
	**"집 근처"와 "병원 근처"가 다른 지점이어야 데모 시나리오 5가 성립한다.** 초안이 A지점에 잡혔다가 병원 일정을 근거로 B지점으로 갱신되는 것이 시연의 핵심이다. **병원 좌표가 B지점 반경 1.5km 밖이면 제안 자체가 나오지 않는다.**
</callout>

### 8-3. `ORG_WEEKLY_SCHEDULE` — 주간 운영 템플릿

지점이 매번 슬롯을 수기로 만들지 않아도 되게 하는 **반복 패턴 정의**다. "할당 가능한 직원 수" 같은 설정값은 여기, "현재 예약 가능한 인원 수"는 슬롯 인스턴스 쪽에 있다.

**언제 생기나**: 시드만. 지점 3곳 × 월\~금.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>컬럼</td>
		<td>타입</td>
		<td>NULL</td>
		<td>기본값</td>
		<td>제약</td>
		<td>역할</td>
	</tr>
	<tr>
		<td>`schedule_id`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>**PK**</td>
		<td>⚠️ **`LIFE_SCHEDULE.schedule_id`와 이름만 같고 전혀 다른 것이다**</td>
	</tr>
	<tr>
		<td>`org_id`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>**FK** → `ORGANIZATION.org_id`</td>
		<td>—</td>
	</tr>
	<tr>
		<td>`day_of_week`</td>
		<td>int</td>
		<td>N</td>
		<td>—</td>
		<td>0\~6</td>
		<td>요일</td>
	</tr>
	<tr>
		<td>`start_time`</td>
		<td>time</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>영업 시작. 시드 `09:00`</td>
	</tr>
	<tr>
		<td>`end_time`</td>
		<td>time</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>영업 종료. 시드 `16:00`</td>
	</tr>
	<tr>
		<td>`assigned_staff_count`</td>
		<td>int</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>이 요일·시간대에 배치되는 직원 수. **설정값이라 슬롯 인스턴스와 분리한다**</td>
	</tr>
	<tr>
		<td>`slot_unit_minutes`</td>
		<td>int</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>슬롯 하나의 길이. 시드 **30**</td>
	</tr>
	<tr>
		<td>`capacity_per_slot`</td>
		<td>int</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>슬롯당 정원. 시드 **2**</td>
	</tr>
</table>

- **시드 규칙**: 세 지점 모두 **월\~금 09:00\~16:00, 점심 12:00\~13:00 제외, 30분 단위, 슬롯당 2명 → 하루 12칸.**

### 8-4. `ORG_SLOT` — 예약 슬롯 인스턴스

특정 날짜·시각의 예약 칸 하나. ★ **가용 인원 카운터가 여기 있다.**

**언제 생기나**: ★ **배치가 만든다. 수기로 넣지 않는다.** 앱 기동 시와 매일 새벽에 템플릿에서 **향후 4주치**를 생성한다. 시드는 템플릿까지만 책임진다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>컬럼</td>
		<td>타입</td>
		<td>NULL</td>
		<td>기본값</td>
		<td>제약</td>
		<td>역할</td>
	</tr>
	<tr>
		<td>`slot_id`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>**PK**</td>
		<td>접두어 `sl_`. 앱이 주고받는 `slot_id`는 항상 **시작 슬롯 하나**다</td>
	</tr>
	<tr>
		<td>`org_id`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>**FK** → `ORGANIZATION.org_id`</td>
		<td>—</td>
	</tr>
	<tr>
		<td>`schedule_id`</td>
		<td>string</td>
		<td>**Y**</td>
		<td>—</td>
		<td>**FK** → `ORG_WEEKLY_SCHEDULE.schedule_id`</td>
		<td>어느 템플릿에서 생성됐는지. **수기 예외 슬롯이면 null**</td>
	</tr>
	<tr>
		<td>`slot_date`</td>
		<td>date</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>날짜. **연속 슬롯 판정은 같은 지점·같은 날 안에서만 한다**</td>
	</tr>
	<tr>
		<td>`start_time`</td>
		<td>time</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>시작 시각</td>
	</tr>
	<tr>
		<td>`end_time`</td>
		<td>time</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>종료 시각. ★ **연속성 판정 기준**: 앞 슬롯의 `end_time` = 뒤 슬롯의 `start_time`</td>
	</tr>
	<tr>
		<td>`capacity`</td>
		<td>int</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>정원(템플릿의 `capacity_per_slot`에서 온다)</td>
	</tr>
	<tr>
		<td>`available_count`</td>
		<td>int</td>
		<td>N</td>
		<td>`capacity`</td>
		<td>—</td>
		<td>★ **현재 예약 가능한 인원 수.** 확정 시 −1, 취소 시 +1. **이 값이 움직이는 지점은 두 곳뿐이다**</td>
	</tr>
</table>

<callout icon="⚠️" color="yellow_bg">
	**슬롯 카운터가 움직이는 지점은 딱 두 곳이다.** 초안 생성·초안 갱신에서는 **차감이 없다.**
	- **예약 확정** → `RESERVATION` + `RESERVATION_SLOT` N행 insert + **N칸의 `available_count` −1** (한 트랜잭션)
	- **예약 취소** → `status='cancelled'` + 그 예약이 점유한 **N칸 전부 +1**
	확정 시 `UPDATE ORG_SLOT SET available_count = available_count - 1 WHERE slot_id IN (…) AND available_count > 0`을 실행하고 **영향받은 행 수가 N과 같은지 검증한다.** 다르면(동시 요청이 일부 칸만 채간 경우) **트랜잭션째 롤백하고 `409 SLOT_UNAVAILABLE`** — 일부 칸만 잠근 채 반쯤 확정되는 상태를 허용하지 않는다.
</callout>

- **조회 경로**: `org_id` + `slot_date` + `available_count > 0`(가용 슬롯 탐색), `slot_id` IN 목록(확정 시 잠금).
- ⚠️ **가용성 판단은 항상 "필요 칸 수(N)만큼 연속"이 기준이다.** 시작 슬롯 하나의 `available_count`만 보면 45분 상담처럼 N이 2인 업무에서 뒤 칸이 다른 예약과 겹친다. 조건 세 가지를 **전부** 만족해야 그 시작 슬롯을 "가용"으로 본다 — (1) 그 날 슬롯이 N개만큼 존재하고, (2) 모든 인접 쌍이 `앞.end_time == 뒤.start_time`이고, (3) 전부 `available_count > 0`.
- 💡 **슬롯이 애초에 영업시간·점심시간을 제외하고만 생성되므로, 연속성 검사 하나로 점심시간·영업종료를 걸치는 조합이 자동으로 빠진다.** 11:45 시작 45분 상담은 12:00 칸이 아예 없어서 탈락하고, 15:30 시작 45분 상담은 16:00 칸이 없어서 탈락한다.
- ⚠️ **데모 당일 날짜가 슬롯 생성 범위 안에 있는지 반드시 확인한다.**

### 8-5. `RESERVATION` — 방문 예약

**언제 생기나**: ★ **사용자가 예약 신청을 누른 그 순간 딱 한 번.** 초안 단계에서는 row가 없다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>컬럼</td>
		<td>타입</td>
		<td>NULL</td>
		<td>기본값</td>
		<td>제약</td>
		<td>역할</td>
	</tr>
	<tr>
		<td>`reservation_id`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>**PK**</td>
		<td>접두어 `rs_`</td>
	</tr>
	<tr>
		<td>`user_id`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>**FK** → `USER.user_id`</td>
		<td>—</td>
	</tr>
	<tr>
		<td>`step_progress_id`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>**FK** → `TASK_STEP_PROGRESS.progress_id`</td>
		<td>★ **예약은 업무 전체가 아니라 대면 "단계" 하나에 붙는다.** 같은 값으로 재요청이 오면 새 예약을 만들지 않고 **기존 예약으로 응답을 재생성한다**(멱등)</td>
	</tr>
	<tr>
		<td>`business_type`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>어느 대면 업무인지. **필요 슬롯 칸 수(N)를 이 값으로 구한다**</td>
	</tr>
	<tr>
		<td>`status`</td>
		<td>string</td>
		<td>N</td>
		<td>`reserved`</td>
		<td>enum</td>
		<td>`reserved`(예약) · `cancelled`(취소) · `completed`(완료). ★ **초안 상태는 없다**</td>
	</tr>
	<tr>
		<td>`reserved_at`</td>
		<td>datetime</td>
		<td>N</td>
		<td>신청 시각</td>
		<td>—</td>
		<td>사용자가 신청한 시각. **이때 슬롯이 차감된다**</td>
	</tr>
	<tr>
		<td>`visit_datetime`</td>
		<td>datetime</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>방문 일시. ★ **점유 슬롯 중 `slot_order = 0`인 칸의 시작 시각**이다</td>
	</tr>
	<tr>
		<td>`optimized_yn`</td>
		<td>boolean</td>
		<td>N</td>
		<td>`false`</td>
		<td>—</td>
		<td>방문 최적화 제안을 거쳐 만들어진 예약인지</td>
	</tr>
	<tr>
		<td>`optimization_reason`</td>
		<td>string</td>
		<td>**Y**</td>
		<td>null</td>
		<td>—</td>
		<td>제안 이유 문구. 예: `화요일 병원 가시는 길에`. **`optimized_yn = true`일 때만 채운다**</td>
	</tr>
	<tr>
		<td>`companion_yn`</td>
		<td>boolean</td>
		<td>N</td>
		<td>`false`</td>
		<td>—</td>
		<td>보호자 동행 여부 (스트레치)</td>
	</tr>
	<tr>
		<td>`companion_contact`</td>
		<td>string</td>
		<td>**Y**</td>
		<td>null</td>
		<td>—</td>
		<td>동행자 연락처. 등록된 보호자가 아니어도 자유 입력 가능 (스트레치)</td>
	</tr>
	<tr>
		<td>`guardian_id`</td>
		<td>string</td>
		<td>**Y**</td>
		<td>null</td>
		<td>**FK** → `GUARDIAN.guardian_id`</td>
		<td>등록된 보호자 중 선택했다면 연결 (스트레치)</td>
	</tr>
	<tr>
		<td>`context_summary`</td>
		<td>string</td>
		<td>**Y**</td>
		<td>null</td>
		<td>—</td>
		<td>AI가 대화에서 요약한 예약 맥락 **또는** 사용자가 남긴 메모</td>
	</tr>
	<tr>
		<td>`organization_notes`</td>
		<td>string</td>
		<td>**Y**</td>
		<td>null</td>
		<td>—</td>
		<td>기관이 업무유형 기본 안내 외에 추가로 남기는 사항. 🔲 **값을 넣을 주체가 시스템상 존재하지 않는다** — 마지막 절 참고</td>
	</tr>
</table>

**예약 생애주기와 슬롯 카운터**:

<table header-row="true" fit-page-width="true">
	<tr>
		<td>단계</td>
		<td>저장 위치</td>
		<td>`RESERVATION` row</td>
		<td>슬롯 차감</td>
	</tr>
	<tr>
		<td>초안 자동 생성 (거주지 최근접 지점)</td>
		<td>**세션 객체**</td>
		<td>없음</td>
		<td>없음</td>
	</tr>
	<tr>
		<td>초안 갱신 (방문 최적화 제안)</td>
		<td>**세션 객체**</td>
		<td>없음</td>
		<td>없음</td>
	</tr>
	<tr>
		<td>**신청 확정**</td>
		<td>**관계형**</td>
		<td>**insert**</td>
		<td>**N칸 −1** ← 유일한 차감 지점</td>
	</tr>
	<tr>
		<td>취소</td>
		<td>**관계형**</td>
		<td>`status = cancelled`</td>
		<td>**N칸 +1**</td>
	</tr>
</table>

<callout icon="💡" color="blue_bg">
	**왜 초안을 테이블로 만들지 않는가**: 초안은 "시스템이 사용자를 대신해 정해둔 후보값"일 뿐 아직 아무것도 확정하지 않은 상태다. `RESERVATION`에 "초안" 상태를 넣으면 (1) **슬롯을 차감하지 않는 예약 row가 생겨 `available_count`의 의미가 흐려지고**, (2) 세션이 끊긴 초안을 정리하는 배치가 따로 필요해진다. 세션이 끝나면 초안은 폐기되지만 **대면 단계 자체는 `TASK_STEP_PROGRESS`에 `pending`으로 남으므로 업무가 사라지지 않는다** — 사용자는 예약 목록의 "예약 미정" 항목에서 다시 시작하고, 그때 초안이 새로 계산된다.
</callout>

- **조회 경로**: `user_id` + `status`(예약 목록), `step_progress_id`(멱등 판정), `reservation_id` 단건(취소).
- ⚠️ **취소는 멱등이다.** 이미 취소된 예약이면 에러 대신 성공으로 처리하고 **복원을 다시 하지 않는다** — 두 번 더하면 정원이 실제보다 커진다.
- ⚠️ **취소하면 슬롯은 복원되지만 `TASK_STEP_PROGRESS`를 되돌리는 규칙은 정의돼 있지 않다.** 대면 단계는 예약 확정 시 `completed`가 되는데, 그 예약을 취소했을 때 단계를 `pending`으로 되돌릴지는 정의돼 있지 않다 — 마지막 절 참고.

### 8-6. `RESERVATION_SLOT` — 예약이 점유하는 슬롯 (조인 테이블)

예약 하나가 **여러 칸**을 점유할 수 있게 하는 테이블.

**언제 생기나**: 예약 확정 시 N행(같은 트랜잭션 안에서).

<table header-row="true" fit-page-width="true">
	<tr>
		<td>컬럼</td>
		<td>타입</td>
		<td>NULL</td>
		<td>기본값</td>
		<td>제약</td>
		<td>역할</td>
	</tr>
	<tr>
		<td>`reservation_id`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>**PK, FK** → `RESERVATION.reservation_id`</td>
		<td>—</td>
	</tr>
	<tr>
		<td>`slot_id`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>**PK, FK** → `ORG_SLOT.slot_id`</td>
		<td>—</td>
	</tr>
	<tr>
		<td>`slot_order`</td>
		<td>int</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>0부터. 예약 안에서의 슬롯 순서. **연속성 검증과 종료시각 계산에 쓴다**</td>
	</tr>
</table>

<callout icon="💡" color="blue_bg">
	**왜 이 조인 테이블이 필요한가**: 45분짜리 대출 상담은 30분 슬롯 **2칸**을 쓴다. 예약이 슬롯 하나만 가리키는 구조에서는 14:00 시작 45분 상담을 잡아도 **14:00 칸만 잠기고 14:30 칸은 그대로 열려 있어 다른 예약이 겹칠 수 있었다.** 예약 하나가 점유하는 슬롯을 전부 적을 자리가 애초에 없었던 것이 원인이다.
	**앱이 주고받는 값은 바뀌지 않는다** — 요청·응답 모두 "시작 슬롯" 하나뿐이고, N칸 계산과 연속 슬롯 확보는 **전부 서버 안에서 일어난다.**
</callout>

---

## 9. 생활 일정 · 알림 (레인 B)

### 9-1. `LIFE_SCHEDULE` — 생활 일정

금융 일정(자동 감지)과 개인 일정(사용자 등록)을 한 테이블에 담는다.

**언제 생기나**: 대화에서 일정 등록 업무가 완료될 때, 또는 계좌·카드·보험 데이터에서 자동 감지될 때. ★ **자동 감지도 조용히 저장하지 않는다 — 등록 전 확인을 거친다.**

<table header-row="true" fit-page-width="true">
	<tr>
		<td>컬럼</td>
		<td>타입</td>
		<td>NULL</td>
		<td>기본값</td>
		<td>제약</td>
		<td>역할</td>
	</tr>
	<tr>
		<td>`schedule_id`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>**PK**</td>
		<td>접두어 `sc_`. ⚠️ `ORG_WEEKLY_SCHEDULE.schedule_id`와 다른 것</td>
	</tr>
	<tr>
		<td>`user_id`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>**FK** → `USER.user_id`</td>
		<td>—</td>
	</tr>
	<tr>
		<td>`category`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>자동감지: `연금` · `카드값` · `공과금` · `예적금만기` · `대출상환` · `보험료` / 수동: `생일` · `병원` · `경조사` 등 (**한국어 값**, 오픈형)</td>
	</tr>
	<tr>
		<td>`title`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>일정 제목. 예: `병원` · `카드값 결제일`</td>
	</tr>
	<tr>
		<td>`event_date`</td>
		<td>date</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>일정 **날짜**. 날짜는 언제나 있다 — 날짜가 없으면 알림을 걸 수도, 목록에 놓을 수도 없다</td>
	</tr>
	<tr>
		<td>`event_time`</td>
		<td>time</td>
		<td>**Y**</td>
		<td>null</td>
		<td>—</td>
		<td>일정 **시각**. ★ **null이 정상값이다** — "화요일에 병원 간다"처럼 날짜만 아는 일정이 흔하다. API 요청·응답도 `event_date`와 `event_time`(null 가능) 두 필드로 주고받는다</td>
	</tr>
	<tr>
		<td>`source`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>enum</td>
		<td>`auto` · `manual`. ★ **`auto`인 일정도 수정 가능하고, 수정하면 `manual`로 바뀐다** — 다음 동기화가 사용자 수정을 덮어쓰지 않게 하기 위해</td>
	</tr>
	<tr>
		<td>`account_id`</td>
		<td>string</td>
		<td>**Y**</td>
		<td>null</td>
		<td>**FK** → `ACCOUNT.account_id`</td>
		<td>자동 감지분의 출처 계좌. 수동 등록이면 null</td>
	</tr>
	<tr>
		<td>`address_id`</td>
		<td>string</td>
		<td>**Y**</td>
		<td>null</td>
		<td>**FK** → `ADDRESS.address_id`</td>
		<td>장소가 있는 개인 일정만. ★ **이 좌표가 방문 최적화의 입력이 된다**</td>
	</tr>
</table>

<callout icon="💡" color="blue_bg">
	**날짜와 시각을 두 컬럼으로 나눈 이유 — "시각 없음"이 방문 시간 확인 분기의 전제다.** `datetime` 한 컬럼으로는 **"날짜는 아는데 시각은 모른다"를 표현할 수 없다.** 자정으로 채우면 "0시 병원"이 되고, 컬럼을 nullable로 만들면 날짜까지 함께 사라진다.
	나눠두면 판정이 값 하나로 끝난다 — 방문 예약 초안을 만들 때 그 날 일정의 `event_time`이 **null이면 "몇 시에 가세요?"를 되묻고**(`VISIT-03`), 값이 있으면 그 시각을 피해 슬롯을 고른다. 알림도 같은 값을 본다: 시각이 없으면 당일 09:00에만, 있으면 **1시간 전** 알림이 하나 더 붙는다.
</callout>

**자동 감지의 입력**:

<table header-row="true" fit-page-width="true">
	<tr>
		<td>카테고리</td>
		<td>소스</td>
	</tr>
	<tr>
		<td>연금 수령일</td>
		<td>`TRANSACTION` 중 연금 입금 이력</td>
	</tr>
	<tr>
		<td>카드값 결제일</td>
		<td>`CARD.payment_due_day`</td>
	</tr>
	<tr>
		<td>보험료 납부일</td>
		<td>`INSURANCE_POLICY.next_payment_date`</td>
	</tr>
	<tr>
		<td>공과금 · 예적금 만기 · 대출 상환일</td>
		<td>`TRANSACTION` / 목데이터</td>
	</tr>
</table>

- **조회 경로**: `user_id` + `event_date`(목록·정렬), `user_id` + 날짜 범위(방문 최적화가 같은 날 일정을 찾을 때), 알림 발송 대상 조회.
- ⚠️ **장소가 바뀌어도 이미 확정된 예약을 자동으로 바꾸지 않는다.** 초안 단계였다면 다음 계산에 반영된다.
- ⚠️ **삭제는 물리 삭제**이고, 예약된 알림도 함께 취소한다.
- 🧪 **시드 주의**: 병원 일정은 **원래 데모에서 대화로 등록하는 장면 자체가 시연**이라 시드에 넣으면 안 된다. 다만 시나리오 5가 그 일정에 의존하므로 **실패 대비용으로 시드에 넣어두고 플래그로 켜고 끌 수 있게** 한다. 이때 **`event_time`은 의도적으로 비워둔다(null)** — 방문 시간 확인 분기가 그 조건에서만 드러나기 때문이다.

### 9-2. `SCHEDULE_NOTIFICATION` — 일정 알림 발송 이력

**언제 생기나**: 알림을 발송할 때마다 1건.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>컬럼</td>
		<td>타입</td>
		<td>NULL</td>
		<td>기본값</td>
		<td>제약</td>
		<td>역할</td>
	</tr>
	<tr>
		<td>`notification_id`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>**PK**</td>
		<td>—</td>
	</tr>
	<tr>
		<td>`schedule_id`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>**FK** → `LIFE_SCHEDULE.schedule_id`</td>
		<td>—</td>
	</tr>
	<tr>
		<td>`sent_at`</td>
		<td>datetime</td>
		<td>N</td>
		<td>발송 시각</td>
		<td>—</td>
		<td>★ **이 row의 존재 자체가 중복 발송 방지 장치다**</td>
	</tr>
</table>

- **발송 시점**: 금융 일정은 **1일 전 09:00 + 당일 09:00**(2회), 개인 일정은 **당일 09:00**, `LIFE_SCHEDULE.event_time`이 채워져 있으면 **1시간 전** 추가.
- **발송 대상**: 그 사용자의 `DEVICE.fcm_token`을 읽어 보낸다. **토큰이 null인 기기는 건너뛴다** — 앱을 아직 한 번도 열지 않은 기기가 여기 해당한다.
- ⚠️ **송금 결과 확정 알림은 이 테이블에 남지 않는다.** 같은 푸시 채널(`DEVICE.fcm_token`)을 쓰지만 일정 알림이 아니다 — 별도 이력 테이블도 없다.

---

## 10. 개인화 (레인 B)

<callout icon="💡" color="blue_bg">
	**정적 프로필만 관계형이다.** 개인화 점수는 정적 프로필(누적 이력)과 실시간 신호(이번 세션의 재시도·혼란·도움 요청)로 계산되는데, **실시간 신호는 세션 인메모리에만 있고 세션 종료 시 폐기된다.** 정적 프로필로 승격하지 않는다 — "지금 이 순간 힘들어하고 있다"는 신호를 영구 낙인으로 만들지 않기 위해서다.
</callout>

### 10-1. `PERSONALIZATION_PROFILE` — 정적 프로필

**언제 생기나**: 🧪 해커톤에서는 **시드 하드코딩**이다. 실제로 이 값을 갱신하는 경로는 구현하지 않는다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>컬럼</td>
		<td>타입</td>
		<td>NULL</td>
		<td>기본값</td>
		<td>제약</td>
		<td>역할</td>
	</tr>
	<tr>
		<td>`user_id`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>**PK, FK** → `USER.user_id`</td>
		<td>사용자당 1행</td>
	</tr>
	<tr>
		<td>`signup_date`</td>
		<td>date</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>가입일. **경과 30일 이상이면 만점 8점**</td>
	</tr>
	<tr>
		<td>`total_sessions`</td>
		<td>int</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>누적 세션 수</td>
	</tr>
	<tr>
		<td>`total_completed_tasks`</td>
		<td>int</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>총 완료 업무 수. **20건 이상이면 만점 12점**</td>
	</tr>
	<tr>
		<td>`recent_30d_frequency`</td>
		<td>int</td>
		<td>N</td>
		<td>—</td>
		<td>—</td>
		<td>최근 30일 이용 빈도. **10회 이상이면 만점 10점**</td>
	</tr>
</table>

**시드 3명** — 이 값이 데모 분기를 결정한다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>페르소나</td>
		<td>`signup_date`</td>
		<td>`total_completed_tasks`</td>
		<td>`recent_30d_frequency`</td>
		<td>송금 시작 점수</td>
	</tr>
	<tr>
		<td>A — 박정순</td>
		<td>180일 전</td>
		<td>42</td>
		<td>14</td>
		<td>**86**</td>
	</tr>
	<tr>
		<td>**B — 김순자**</td>
		<td>60일 전</td>
		<td>9</td>
		<td>4</td>
		<td>**61**</td>
	</tr>
	<tr>
		<td>C — 이말녀</td>
		<td>3일 전</td>
		<td>0</td>
		<td>1</td>
		<td>**58**</td>
	</tr>
</table>

<callout icon="⚠️" color="yellow_bg">
	**페르소나 B의 시작 점수 61이 대면 전환 데모의 전제다.** 재시도 1회(−6) + 혼란 표현 1회(−8) = 47점 → 임계값 55 미만 → 전환 제안이 2\~3턴 안에 뜬다. **시드 값이 어긋나면 데모가 안 된다.** 단위 테스트로 86/61/58과 47을 고정해둔다.
</callout>

### 10-2. `TASK_TYPE_SUCCESS_RATE` — 업무유형별 성공률

**언제 생기나**: 🧪 해커톤에서는 시드. 원래는 `TASK_INSTANCE.status` 집계에서 파생된다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>컬럼</td>
		<td>타입</td>
		<td>NULL</td>
		<td>기본값</td>
		<td>제약</td>
		<td>역할</td>
	</tr>
	<tr>
		<td>`user_id`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>**PK, FK** → `USER.user_id`</td>
		<td>★ **PK는 `(user_id, task_type_id)` 복합이다** — 사용자·업무유형 조합당 한 행</td>
	</tr>
	<tr>
		<td>`task_type_id`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>**PK, FK** → `TASK_TYPE.task_type_id`</td>
		<td>—</td>
	</tr>
	<tr>
		<td>`success_rate`</td>
		<td>float</td>
		<td>N</td>
		<td>—</td>
		<td>0.0\~1.0</td>
		<td>성공률. 점수 배점은 `success_rate × 30`. **이력이 없으면 22점**을 준다</td>
	</tr>
</table>

<callout icon="⚠️" color="yellow_bg">
	**성공률 계산 규칙: 분모에 `completed`와 `failed`만 넣고 `abandoned`는 제외한다.** 시스템이 막은 것과 사용자가 스스로 그만둔 것을 같이 세면 안 된다. **이력 없는 사용자에게 22점을 주는 것**도 같은 취지다 — "처음이라 데이터가 없다"가 "못한다"로 해석되지 않게 하는 하한이다.
</callout>

- 시드: 송금 성공률 A = 0.90, B = 0.60, C = 이력 없음(행 자체가 없다).
- 🔲 **업무유형 단위가 맞는지 확인이 필요하다** — "과거 업무유형별 성공률"이라는 서술에서 분해한 구조다.

---

## 11. 보호자 (스트레치)

<callout icon="🧪" color="gray_bg">
	**보호자 기능은 스트레치다. 테이블은 만들되 화면과 API는 만들지 않는다.** 개인화 점수의 요인 하나("최근 보호자 개입 이력")가 이 로그를 참조하기 때문에 구조만 유지한다 — 요인을 빼면 정적 프로필 만점이 70에서 60으로 바뀌어 다른 배점을 전부 다시 잡아야 한다.
	★ **`GUARDIAN_INTERVENTION_LOG`는 데이터가 쌓일 경로가 아예 없어 개인화 점수에서 항상 만점 10으로 고정된다.** 발표에서 이 항목을 언급하면 "그 데이터가 어디서 오냐"는 질문을 받는다.
</callout>

### 11-1. `GUARDIAN` — 보호자

<table header-row="true" fit-page-width="true">
	<tr>
		<td>컬럼</td>
		<td>타입</td>
		<td>NULL</td>
		<td>제약</td>
		<td>역할</td>
	</tr>
	<tr>
		<td>`guardian_id`</td>
		<td>string</td>
		<td>N</td>
		<td>**PK**</td>
		<td>—</td>
	</tr>
	<tr>
		<td>`user_id`</td>
		<td>string</td>
		<td>N</td>
		<td>**FK** → `USER.user_id`</td>
		<td>보호받는 사용자</td>
	</tr>
	<tr>
		<td>`name`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>보호자 이름</td>
	</tr>
	<tr>
		<td>`relationship`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>관계</td>
	</tr>
	<tr>
		<td>`phone_number`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>연락처. 보호자는 **별도 앱 계정이 아니라 연락처로 축소된 개념**이다</td>
	</tr>
	<tr>
		<td>`verified_at`</td>
		<td>datetime</td>
		<td>**Y**</td>
		<td>—</td>
		<td>번호 확인 시각</td>
	</tr>
	<tr>
		<td>`registered_at`</td>
		<td>datetime</td>
		<td>N</td>
		<td>—</td>
		<td>등록 시각</td>
	</tr>
</table>

### 11-2. `GUARDIAN_NOTIFICATION_LOG` — 보호자 알림 발송 이력

<table header-row="true" fit-page-width="true">
	<tr>
		<td>컬럼</td>
		<td>타입</td>
		<td>NULL</td>
		<td>제약</td>
		<td>역할</td>
	</tr>
	<tr>
		<td>`log_id`</td>
		<td>string</td>
		<td>N</td>
		<td>**PK**</td>
		<td>—</td>
	</tr>
	<tr>
		<td>`guardian_id`</td>
		<td>string</td>
		<td>N</td>
		<td>**FK** → `GUARDIAN.guardian_id`</td>
		<td>수신자</td>
	</tr>
	<tr>
		<td>`reservation_id`</td>
		<td>string</td>
		<td>**Y**</td>
		<td>**FK** → `RESERVATION.reservation_id`</td>
		<td>예약 확정 알림이면 그 예약</td>
	</tr>
	<tr>
		<td>`sent_at`</td>
		<td>datetime</td>
		<td>N</td>
		<td>—</td>
		<td>발송 시각. **일정 알림(푸시)과 다른 채널(SMS)이다**</td>
	</tr>
</table>

### 11-3. `GUARDIAN_INTERVENTION_LOG` — 보호자 개입 이력

<table header-row="true" fit-page-width="true">
	<tr>
		<td>컬럼</td>
		<td>타입</td>
		<td>NULL</td>
		<td>제약</td>
		<td>역할</td>
	</tr>
	<tr>
		<td>`log_id`</td>
		<td>string</td>
		<td>N</td>
		<td>**PK**</td>
		<td>—</td>
	</tr>
	<tr>
		<td>`guardian_id`</td>
		<td>string</td>
		<td>N</td>
		<td>**FK** → `GUARDIAN.guardian_id`</td>
		<td>—</td>
	</tr>
	<tr>
		<td>`user_id`</td>
		<td>string</td>
		<td>N</td>
		<td>**FK** → `USER.user_id`</td>
		<td>—</td>
	</tr>
	<tr>
		<td>`occurred_at`</td>
		<td>datetime</td>
		<td>N</td>
		<td>—</td>
		<td>개입 시각. **최근 30일 개입 횟수가 점수 요인이다**(0회=10점 / 1회=5점 / 2회 이상=0점)</td>
	</tr>
	<tr>
		<td>`reason`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>개입 사유</td>
	</tr>
	<tr>
		<td>`result`</td>
		<td>string</td>
		<td>N</td>
		<td>—</td>
		<td>개입 결과</td>
	</tr>
</table>

---

## 12. 정적 안내 콘텐츠 — 테이블이 필요하지만 아직 정의되지 않았다

<callout icon="⚠️" color="yellow_bg">
	**금융 업무 안내(`FR-S-FIN-14`)는 MVP인데 실제 안내 문구를 담을 테이블이 정의돼 있지 않다.** 지금까지 정해진 것은 아래 네 가지뿐이고, **테이블 이름·컬럼·PK는 정해지지 않았다.**
	- **정적 콘텐츠로 시드 테이블에 넣는다** — 벡터 검색을 쓰지 않는다(스택에 있지만 이번 범위 밖).
	- **업무유형별로 2\~3문장.** 대상은 **설명이 필요한 것만** — 대면 연계 업무(통장 재발급·상담 예약)와 자동이체 정도다. "계좌 조회가 뭐냐"를 설명할 일은 없다.
	- 말투는 대화 설계의 기준을 따르되 **2문장·40자 기준은 완화한다**(설명이 목적이므로). **한자어·업계 용어 금지는 그대로.**
	- 🔲 **실제 문구 작성은 대화 설계 담당자 몫이다.**
	최소한 `task_type_id`(FK)와 문구를 담을 컬럼이 필요하다. **이름과 컬럼 구성은 BE와 대화 설계 담당자가 합의해서 정한다.**
</callout>

문구의 형태는 아래와 같다.

```plain text
FR-S-FIN-07 통장 재발급
  "통장을 잃어버리셨거나 다 쓰셨을 때 새로 만드는 거예요.
   신청은 여기서 제가 해드릴 수 있고, 통장 실물은 지점에서 받으셔야 해요.
   신분증만 챙겨 가시면 되고 10분이면 끝나요."

FR-S-FIN-09 대출 상담
  "대출은 상담을 받으셔야 해서 지점에 예약을 잡아드려요.
   신분증과 소득을 확인할 수 있는 서류가 필요해요."
```
---

## 13. JSONB 스키마 — 각 컬럼 안에 무엇이 들어가는가

DB는 아래 구조를 강제하지 않는다. **애플리케이션이 `ACTION_MASTER.field_schema`를 기준으로 검증한다.**

### 13-1. `ACTION_MASTER.field_schema` — 필드 정의 배열

★ **게이트와 업무 단계가 같은 스키마를 쓴다.** 둘 다 "이름 붙은 값을 채워 제출하는 동작"이기 때문이다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>타입</td>
		<td>필수</td>
		<td>의미</td>
		<td>예시</td>
	</tr>
	<tr>
		<td>`key`</td>
		<td>string</td>
		<td>Y</td>
		<td>필드 키. **영문 스네이크.** 이 값이 그대로 `field_values`의 키가 된다</td>
		<td>`recipient`</td>
	</tr>
	<tr>
		<td>`label`</td>
		<td>string</td>
		<td>Y</td>
		<td>화면에 보여줄 이름. **서버가 응답에 실어 보낸다**</td>
		<td>`받는 분`</td>
	</tr>
	<tr>
		<td>`type`</td>
		<td>string</td>
		<td>Y</td>
		<td>값의 성격. **입력 위젯을 고르는 근거이자 난이도 계산의 입력**</td>
		<td>`money`</td>
	</tr>
	<tr>
		<td>`required`</td>
		<td>boolean</td>
		<td>Y</td>
		<td>필수 여부. ★ **선택 필드는 난이도 계산에서 세지 않는다** — 안 채워도 진행되는 값이 부담으로 잡히면 안 된다</td>
		<td>`true`</td>
	</tr>
	<tr>
		<td>`persist`</td>
		<td>boolean</td>
		<td>Y</td>
		<td>★ **`false`면 `field_values`에 저장하지 않는다.** PIN·OTP가 여기 해당한다 — 검증만 하고 결과만 남긴다</td>
		<td>`false`</td>
	</tr>
</table>

**`type` 카탈로그 (닫힌 집합)** — 난이도 열은 채널 판정의 입력이다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>`type`</td>
		<td>값의 형태</td>
		<td>앱의 입력 수단</td>
		<td>난이도</td>
	</tr>
	<tr>
		<td>`money`</td>
		<td>정수(원)</td>
		<td>큰 숫자 패드</td>
		<td>1</td>
	</tr>
	<tr>
		<td>`ref`</td>
		<td>엔티티 ID</td>
		<td>즐겨찾기·계좌 목록</td>
		<td>1</td>
	</tr>
	<tr>
		<td>`account_no`</td>
		<td>숫자 문자열</td>
		<td>숫자 패드 (★ **음성 부적합**)</td>
		<td>1</td>
	</tr>
	<tr>
		<td>`text`</td>
		<td>문자열</td>
		<td>텍스트</td>
		<td>1</td>
	</tr>
	<tr>
		<td>`date` · `time` · `datetime`</td>
		<td>ISO 8601</td>
		<td>달력 · 시각 선택</td>
		<td>1</td>
	</tr>
	<tr>
		<td>`enum`</td>
		<td>문자열</td>
		<td>선택지 (`options` 동봉)</td>
		<td>1</td>
	</tr>
	<tr>
		<td>`place`</td>
		<td>문자열 + 좌표</td>
		<td>장소 확정</td>
		<td>**2**</td>
	</tr>
	<tr>
		<td>`choice`</td>
		<td>엔티티 ID</td>
		<td>후보 목록에서 선택</td>
		<td>**3** — 목록을 훑고 비교해 고르는 것이 시니어에게 가장 부담되는 조작이다</td>
	</tr>
	<tr>
		<td>`secret`</td>
		<td>—</td>
		<td>PIN 패드 · OS 생체 프롬프트</td>
		<td>—</td>
	</tr>
</table>

⚠️ **`account_number`가 `text`가 아니라 `account_no`인 이유**: 계좌번호는 11\~14자리 숫자라 음성으로 낭독시키면 인식 신뢰도 하한에 걸려 시니어가 반복 낭독하게 된다. **이 필드는 화면 입력이 기본이고 음성이 보조**다 — **값 채움 수단을 타입이 결정한다.**

**실제 값 — 게이트**:

```json
{
  "SELF_AUTH": [
    { "key": "method", "label": "인증 방법", "type": "enum",   "required": true, "persist": true },
    { "key": "secret", "label": "",          "type": "secret", "required": true, "persist": false }
  ],
  "PHONE_VERIFY": [
    { "key": "phone_number", "label": "전화번호", "type": "text", "required": true, "persist": true },
    { "key": "otp_code",     "label": "인증번호", "type": "text", "required": true, "persist": false }
  ],
  "PLACE_SEARCH": [
    { "key": "selected_org_id", "label": "지점", "type": "choice", "required": true, "persist": true }
  ]
}
```

★ `PLACE_SEARCH`의 **후보 목록은 필드가 아니다** — 서버가 채워 내려보내는 읽기 전용 표시값이다.
🔲 `CERT_AUTH` · `VIDEO_CALL` · `E_SIGNATURE`는 **해커톤에서 호출되지 않아 값을 채우지 않았다.** 레지스트리에 자리만 있다.

**실제 값 — 업무 단계**:

```json
{
  "FIN_04_TRANSFER": [
    { "key": "recipient", "label": "받는 분",   "type": "ref",   "required": true, "persist": true },
    { "key": "amount",    "label": "보낼 금액", "type": "money", "required": true, "persist": true }
  ],
  "FIN_11_FAVORITE": [
    { "key": "alias",          "label": "별칭",    "type": "text",       "required": true, "persist": true },
    { "key": "account_number", "label": "계좌번호", "type": "account_no", "required": true, "persist": true }
  ],
  "LIFE_01_SCHEDULE": [
    { "key": "title", "label": "제목", "type": "text",  "required": true,  "persist": true },
    { "key": "date",  "label": "날짜", "type": "date",  "required": true,  "persist": true },
    { "key": "time",  "label": "시각", "type": "time",  "required": false, "persist": true },
    { "key": "place", "label": "장소", "type": "place", "required": false, "persist": true }
  ]
}
```

**필드 키 카탈로그 (단일 출처)** — 이 키가 LLM 출력·세션·DB·API 경계에서 **전부 같다.** 변환 계층을 두지 않는다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>업무</td>
		<td>필드 키 (순서 = 화면 순서)</td>
		<td>라벨</td>
		<td>타입</td>
	</tr>
	<tr>
		<td>`FR-S-FIN-01`</td>
		<td>`account`</td>
		<td>계좌</td>
		<td>`ref`</td>
	</tr>
	<tr>
		<td>`FR-S-FIN-02`</td>
		<td>`card`</td>
		<td>카드</td>
		<td>`ref`</td>
	</tr>
	<tr>
		<td>`FR-S-FIN-03`</td>
		<td>`insurance_product`</td>
		<td>보험상품</td>
		<td>`ref`</td>
	</tr>
	<tr>
		<td>`FR-S-FIN-04`</td>
		<td>`recipient` · `amount`</td>
		<td>받는 분 · 보낼 금액</td>
		<td>`ref` · `money`</td>
	</tr>
	<tr>
		<td>`FR-S-FIN-05`</td>
		<td>`payee` · `amount`</td>
		<td>납부기관 · 금액</td>
		<td>`ref` · `money`</td>
	</tr>
	<tr>
		<td>`FR-S-FIN-06`</td>
		<td>`payee` · `amount` · `cycle`</td>
		<td>대상기관 · 금액 · 주기</td>
		<td>`ref` · `money` · `enum`</td>
	</tr>
	<tr>
		<td>`FR-S-FIN-07`</td>
		<td>없음</td>
		<td>—</td>
		<td>—</td>
	</tr>
	<tr>
		<td>`FR-S-FIN-08`</td>
		<td>`consult_type`(선택) · `preferred_datetime`(선택)</td>
		<td>상담유형 · 희망일시</td>
		<td>`enum` · `datetime`</td>
	</tr>
	<tr>
		<td>`FR-S-FIN-09`</td>
		<td>`loan_type`(선택) · `preferred_datetime`(선택)</td>
		<td>대출유형 · 희망일시</td>
		<td>`enum` · `datetime`</td>
	</tr>
	<tr>
		<td>`FR-S-FIN-10`</td>
		<td>`insurance_product`(선택) · `preferred_datetime`(선택)</td>
		<td>보험상품 · 희망일시</td>
		<td>`ref` · `datetime`</td>
	</tr>
	<tr>
		<td>`FR-S-FIN-11`</td>
		<td>`alias` · `account_number`</td>
		<td>별칭 · 계좌번호</td>
		<td>`text` · `account_no`</td>
	</tr>
	<tr>
		<td>`FR-S-FIN-12`</td>
		<td>`account`</td>
		<td>계좌</td>
		<td>`ref`</td>
	</tr>
	<tr>
		<td>`FR-S-FIN-13`</td>
		<td>`reservation`</td>
		<td>취소할 예약</td>
		<td>`ref`</td>
	</tr>
	<tr>
		<td>`FR-S-FIN-14`</td>
		<td>없음</td>
		<td>—</td>
		<td>—</td>
	</tr>
	<tr>
		<td>`FR-S-LIFE-01`</td>
		<td>`title` · `date` · `time`(선택) · `place`(선택)</td>
		<td>제목 · 날짜 · 시각 · 장소</td>
		<td>`text` · `date` · `time` · `place`</td>
	</tr>
	<tr>
		<td>`FR-S-LIFE-04`</td>
		<td>`schedule`</td>
		<td>대상 일정</td>
		<td>`ref`</td>
	</tr>
</table>

### 13-2. `ACTION_PROGRESS.field_values` — 실제로 채워진 값

`field_schema`의 `key`를 그대로 키로 쓰는 객체다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>타입</td>
		<td>필수</td>
		<td>의미</td>
		<td>예시</td>
	</tr>
	<tr>
		<td>`value`</td>
		<td>원값 또는 null</td>
		<td>Y</td>
		<td>서버·클라이언트가 실제로 주고받는 값. **아직 안 채워졌으면 `null`**</td>
		<td>`50000`</td>
	</tr>
	<tr>
		<td>`display`</td>
		<td>string 또는 null</td>
		<td>Y</td>
		<td>★ **서버가 포맷한 표시 문자열.** 앱은 콤마를 직접 찍지 않는다</td>
		<td>`50,000원`</td>
	</tr>
	<tr>
		<td>`filled_via`</td>
		<td>string 또는 null</td>
		<td>Y</td>
		<td>어떤 경로로 채워졌는지. `voice` · `touch` · `text` · null. ★ **서버가 판정한다** — 화면 입력이면 `touch`, 발화면 `voice`/`text`</td>
		<td>`voice`</td>
	</tr>
	<tr>
		<td>`filled_at`</td>
		<td>datetime 또는 null</td>
		<td>Y</td>
		<td>채워진 시각</td>
		<td>—</td>
	</tr>
</table>

```json
{
  "recipient": {
    "value": "acc_88",
    "display": "딸 (홍○○)",
    "filled_via": "voice",
    "filled_at": "2026-09-12T10:31:04"
  },
  "amount": {
    "value": null,
    "display": null,
    "filled_via": null,
    "filled_at": null
  }
}
```

- ★ **골격이 항상 완전하다.** 인스턴스를 만들 때 그 action의 필드를 **전부** 만들고, 발화에서 파싱된 값만 채운다(프리필). 나머지는 `value: null`.
- ★ **`persist: false`인 필드는 키 자체가 여기 없다.** 위 예시에 `secret`이 없는 것이 정상이다.
- ⚠️ **인식 신뢰도(`confidence`)는 담지 않는다.** 그것은 클라이언트 판정용이고 슬롯 값의 속성이 아니다. 필요하면 `parsed_input`에 남는다.
- ⚠️ **같은 키가 반복 갱신되면 개인화 점수의 재시도 신호로 센다** — 값을 넣었다 지웠다 하는 사용자는 헤매고 있는 것이다. 이 판정은 서버가 필드 갱신 요청에서 직접 세므로 **새 컬럼도 새 API도 필요 없다.**

### 13-3. `CONVERSATION_MESSAGE.next_interface` — 서버가 보낸 다음 동작 신호

assistant 메시지 전용. **서버가 클라이언트에 "다음에 이것을 하라"고 알려준 내용의 기록**이다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>타입</td>
		<td>필수</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`interface_id`</td>
		<td>string</td>
		<td>Y</td>
		<td>무엇을 요구했는지 — `ACTION_MASTER.action_id`</td>
	</tr>
	<tr>
		<td>`task_instance_id`</td>
		<td>string</td>
		<td>Y</td>
		<td>어느 업무 맥락인지</td>
	</tr>
	<tr>
		<td>`step_id`</td>
		<td>string</td>
		<td>Y</td>
		<td>어느 단계인지</td>
	</tr>
	<tr>
		<td>`params`</td>
		<td>object</td>
		<td>Y</td>
		<td>그 신호에 딸려 나간 파라미터</td>
	</tr>
</table>

```json
{
  "interface_id": "SELF_AUTH",
  "task_instance_id": "ti_...",
  "step_id": "st_...",
  "params": {}
}
```

⚠️ **이 JSON 구조와 실제 응답 본문의 `next` 구조가 정렬돼 있지 않다.** 응답은 `kind` · `id` · `data` 형태로 나가는데 저장 구조는 위와 같다. **어느 쪽으로 맞출지는 정해지지 않았다** — 마지막 절 참고.

### 13-4. `CONVERSATION_MESSAGE.interface_outcome` — 그 신호가 어떻게 끝났는지

assistant 메시지 전용. ★ **새 메시지 row를 만들지 않고, 신호를 보낸 그 메시지에 결과를 사후 기록한다.**

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>타입</td>
		<td>필수</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`result`</td>
		<td>string</td>
		<td>Y</td>
		<td>`success` · `fail`</td>
	</tr>
	<tr>
		<td>`attempt_count`</td>
		<td>int</td>
		<td>Y</td>
		<td>★ **몇 번 만에 통과했는지.** 재시도가 무제한이라 이 값에 의미가 있고, 개인화 점수의 재시도 신호와 같은 값을 가리킨다</td>
	</tr>
	<tr>
		<td>`completed_at`</td>
		<td>datetime</td>
		<td>Y</td>
		<td>끝난 시각</td>
	</tr>
	<tr>
		<td>`last_action_progress_id`</td>
		<td>string</td>
		<td>Y</td>
		<td>마지막 시도의 `ACTION_PROGRESS` 참조</td>
	</tr>
</table>

```json
{
  "result": "success",
  "attempt_count": 3,
  "completed_at": "2026-09-12T10:32:18",
  "last_action_progress_id": "ap_..."
}
```

💡 **`attempt_count`가 있으면 대화를 재생할 때 "여기서 세 번 틀리고 통과했다"까지 읽힌다.** 이것이 없으면 "확인만 한 번 부탁드려요" 다음에 바로 "5만원 보냈어요"가 이어져 중간이 비어 보인다.

### 13-5. `CONVERSATION_MESSAGE.parsed_input` — 그 발화에서 파싱된 값

user 메시지 전용. **그 발화 한 번에서 뽑아낸 슬롯 값**이다.

⚠️ **`ACTION_PROGRESS.field_values`와 역할이 다르다.** `field_values`는 **정본**(지금 이 action의 확정된 값 상태)이고, `parsed_input`은 **그 발화의 기록**(그때 이 말에서 무엇이 나왔는지)이다. 어긋나면 DB의 `field_values`가 이긴다.

🔲 **필드 구성이 확정돼 있지 않다.** 필드 키 카탈로그(13-1절)를 따르는 것이 자연스럽지만, `confidence` 같은 파싱 메타를 함께 담을지는 정해지지 않았다.

### 13-6. `CONVERSATION_MESSAGE.signals` — 신호 태그

user 메시지 전용. **혼란 표현 등 그 발화에서 감지된 신호 태그**를 담는다. 태그 종류가 계속 늘어날 수 있는 오픈형 집합이라 컬럼이 아니라 값으로 열어둔 것이다.

<callout icon="⚠️" color="yellow_bg">
	**개인화 점수는 이 컬럼을 읽지 않는다.** 점수 계산에 쓰이는 실시간 신호 카운트는 **세션 인메모리**에 있고 세션 종료 시 폐기된다. 이 컬럼은 **대화 기록의 일부로 영속되는 것**이라 성격이 다르다. 🔲 둘을 계속 따로 둘지 합칠지는 정해지지 않았다.
</callout>

### 13-7. 채널 판정 결과는 JSONB로 저장하지 않는다

혼동하기 쉬운 지점이라 명시해둔다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>판정</td>
		<td>저장 여부</td>
		<td>어디에</td>
	</tr>
	<tr>
		<td>**단계 단위 채널 판정** (`비대면`/`대면`)</td>
		<td>컬럼에 캐시</td>
		<td>`TASK_STEP.channel_verdict`. 🔲 캐시할지 매번 계산할지 미확정</td>
	</tr>
	<tr>
		<td>**업무 전체 판정** (`완전비대면`/`혼합형`/`완전대면`)</td>
		<td>**저장하지 않는다**</td>
		<td>단계 판정들을 모아 매번 계산한다</td>
	</tr>
	<tr>
		<td>**업무 난이도**</td>
		<td>**저장하지 않는다**</td>
		<td>`ACTION_MASTER.field_schema`와 게이트 목록에서 유도한다</td>
	</tr>
	<tr>
		<td>**개인화 점수**</td>
		<td>**저장하지 않는다**</td>
		<td>매 턴 재계산한다. 입력은 `PERSONALIZATION_PROFILE` · `TASK_TYPE_SUCCESS_RATE` + 세션 인메모리 신호</td>
	</tr>
</table>

### 13-8. 관계형이 아닌 구조 — 참고용

DB 스키마가 아니지만, **어느 데이터가 왜 테이블이 아닌지**를 알아야 스키마를 잘못 늘리지 않는다.

**세션 객체** — 사용자별 `session_id`를 키로 하는 인메모리 맵. 유휴 30분에 폐기된다.

```json
{
  "session_id": "cs_...",
  "user_id": "us_...",
  "status": "active",
  "started_at": "datetime",
  "idle_timeout_minutes": 30,

  "task_queue": [
    { "queue_item_id": "세션 로컬 식별자",
      "task_type_id": "FR-S-FIN-04",
      "status": "pending",
      "slots": { "recipient": "딸", "amount": 50000 },
      "confidence": 0.92,
      "created_at": "datetime",
      "mention_order": 1,
      "task_instance_id": null }
  ],
  "in_progress_queue_item_id": null,

  "last_system_question": {
    "target_instance_id": "...",
    "question_type": "confirm",
    "expected_answer_shape": "yes_no",
    "question_text_or_intent_summary": "..."
  },

  "reservation_draft": {
    "task_instance_id": "...",
    "step_progress_id": "...",
    "org_id": "...",
    "slot_id": "...",
    "visit_datetime": "...",
    "source": "visit03_optimized",
    "optimization_reason": "화요일 병원 가시는 길에",
    "time_estimated": true,
    "created_at": "..."
  },

  "realtime_signals": { "retry_count": 0, "confusion_count": 0, "help_count": 0 }
}
```

<table header-row="true" fit-page-width="true">
	<tr>
		<td>구조</td>
		<td>관계형 대응</td>
		<td>왜 테이블이 아닌가</td>
	</tr>
	<tr>
		<td>`task_queue`</td>
		<td>`pending`은 없음 / `in_progress`부터 `TASK_INSTANCE`</td>
		<td>사용자가 하겠다고 한 적 없는 것은 남기지 않는다</td>
	</tr>
	<tr>
		<td>`last_system_question`</td>
		<td>가장 최근 assistant `CONVERSATION_MESSAGE`에서 파생</td>
		<td>같은 값을 두 곳에 두지 않는다</td>
	</tr>
	<tr>
		<td>`reservation_draft`</td>
		<td>확정 시에만 `RESERVATION`</td>
		<td>초안 row가 생기면 슬롯 카운터의 의미가 흐려진다</td>
	</tr>
	<tr>
		<td>`realtime_signals`</td>
		<td>없음</td>
		<td>세션 종료 시 폐기. 정적 프로필로 승격하지 않는다</td>
	</tr>
</table>

⚠️ **`queue_item_id`와 `TASK_INSTANCE.instance_id`는 다른 것이다.** 큐 항목은 세션 로컬 식별자를 갖고, 확정되면 `task_instance_id`가 채워진다.
⚠️ **세션 객체가 인메모리이므로 앱 인스턴스는 1개로 고정한다.** 스케일아웃하려면 별도 저장소로 빼야 한다 — 실 서비스 과제다.

**`stt_meta`** — 발화 요청에 실려 오는 클라이언트 정보. **DB에 저장하지 않는다.** 개인화 점수의 실시간 신호로 쓰이고 버려진다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>타입</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`confidence`</td>
		<td>number 또는 null</td>
		<td>기기 인식기의 신뢰도. 인식기가 주지 않으면 null</td>
	</tr>
	<tr>
		<td>`retry_count`</td>
		<td>int</td>
		<td>이 발화 전까지의 인식 실패 횟수. **클라이언트만 아는 값**이다 — 서버는 오디오를 보지 못한다</td>
	</tr>
	<tr>
		<td>`input_method`</td>
		<td>string</td>
		<td>`voice` · `text`. `text`는 3회 연속 인식 실패 후 터치로 전환한 경우</td>
	</tr>
</table>

```json
{ "confidence": 0.82, "retry_count": 0, "input_method": "voice" }
```

💡 **클라이언트 보고를 신뢰해도 되는 이유**: 이 값을 조작해봐야 **점수가 깎여 대면으로 전환될 뿐** 얻을 이득이 없다.

---

## 14. 주요 데이터 흐름 — 어느 테이블에 어떤 순서로 row가 생기는가

### 14-1. 송금 1건

발화 `딸한테 5만원 보내줘` → 확인 → PIN → 실행.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>#</td>
		<td>일어나는 일</td>
		<td>테이블</td>
		<td>연산</td>
	</tr>
	<tr>
		<td>1</td>
		<td>발화 수신</td>
		<td>`CONVERSATION_MESSAGE`</td>
		<td>insert (`sender=user`, `status=ready`, `parsed_input` 채움)</td>
	</tr>
	<tr>
		<td>2</td>
		<td>응답 생성 접수</td>
		<td>`CONVERSATION_MESSAGE`</td>
		<td>insert (`sender=assistant`, `status=processing`, `content=null`)</td>
	</tr>
	<tr>
		<td>3</td>
		<td>업무 의도 감지 (아직 확인 전)</td>
		<td>**인메모리 큐**</td>
		<td>`queue_item{status=pending, task_instance_id=null}` — **DB에 아무것도 남지 않는다**</td>
	</tr>
	<tr>
		<td>4</td>
		<td>★ 사용자가 "네" — **영속화 경계**</td>
		<td>`TASK_INSTANCE`</td>
		<td>insert (`status=in_progress`, `current_step_id`=첫 단계)</td>
	</tr>
	<tr>
		<td>5</td>
		<td>같은 트랜잭션</td>
		<td>`TASK_STEP_PROGRESS`</td>
		<td>insert — **전 단계를 미리 `pending`으로** (송금은 1단계라 1행)</td>
	</tr>
	<tr>
		<td>6</td>
		<td>같은 트랜잭션</td>
		<td>`ACTION_PROGRESS`</td>
		<td>insert (`action_id=FIN_04_TRANSFER`, `status=pending`, `field_values`에 **프리필 반영** — `recipient`는 채우고 `amount`는 null)</td>
	</tr>
	<tr>
		<td>7</td>
		<td>응답 확정</td>
		<td>`CONVERSATION_MESSAGE`</td>
		<td>update (2번 row: `status=ready`, `content`, `next_interface`, `task_instance_id`, `step_id`)</td>
	</tr>
	<tr>
		<td>8</td>
		<td>사용자가 금액 입력</td>
		<td>`ACTION_PROGRESS`</td>
		<td>update (`field_values.amount`, `filled_via=touch`)</td>
	</tr>
	<tr>
		<td>9</td>
		<td>제출 → 검증 5단계 통과 → 본인 확인 신호</td>
		<td>`ACTION_PROGRESS`</td>
		<td>insert (`action_id=SELF_AUTH`, `status=pending`) — **게이트도 같은 테이블이다**</td>
	</tr>
	<tr>
		<td>10</td>
		<td>PIN 검증 성공</td>
		<td>`ACTION_PROGRESS`</td>
		<td>update (`status=completed`, `result=success`). ★ **PIN 값은 `field_values`에 없다**</td>
	</tr>
	<tr>
		<td>11</td>
		<td>★ **실행 직전**</td>
		<td>`TRANSACTION`</td>
		<td>insert (`status=pending`, `idempotency_key`=그 단계의 `progress_id`)</td>
	</tr>
	<tr>
		<td>12</td>
		<td>이체 성공</td>
		<td>`TRANSACTION`</td>
		<td>update (`status=completed`, `balance_after`)</td>
	</tr>
	<tr>
		<td>13</td>
		<td>같은 흐름</td>
		<td>`ACCOUNT`</td>
		<td>update (`balance` 차감, `updated_at`)</td>
	</tr>
	<tr>
		<td>14</td>
		<td>단계 완료</td>
		<td>`TASK_STEP_PROGRESS`</td>
		<td>update (`status=completed`, `completed_at`). ★ **송금은 접수번호를 발급하지 않는다** — `receipt_number`는 null 그대로다</td>
	</tr>
	<tr>
		<td>15</td>
		<td>남은 단계 없음</td>
		<td>`TASK_INSTANCE`</td>
		<td>update (`status=completed`, `completed_at`)</td>
	</tr>
	<tr>
		<td>16</td>
		<td>결과 사후 기록</td>
		<td>`CONVERSATION_MESSAGE`</td>
		<td>update — **9번 신호를 보낸 assistant row에 `interface_outcome` 기록**(`last_action_progress_id`에 마지막 시도의 `ACTION_PROGRESS`). 새 row를 만들지 않는다</td>
	</tr>
	<tr>
		<td>17</td>
		<td>정리</td>
		<td>**인메모리 큐**</td>
		<td>항목 제거</td>
	</tr>
</table>

```mermaid
sequenceDiagram
    participant 앱
    participant 대화 as 대화 테이블
    participant 진행 as 진행 테이블
    participant 금융 as 금융 테이블
    앱->>대화: 발화 저장 (user)
    앱->>대화: 응답 row 생성 (assistant, processing)
    Note over 진행: 사용자 확인 전에는 아무것도 남기지 않는다
    앱->>진행: 확인 후 INSTANCE + STEP_PROGRESS + ACTION_PROGRESS
    대화-->>앱: 응답 확정 + 다음 동작 신호
    앱->>진행: 필드 갱신 → 제출
    앱->>진행: 게이트 ACTION_PROGRESS 생성 → PIN 검증
    진행->>금융: 실행 직전 TRANSACTION insert "pending"
    금융-->>진행: 성공 → completed + 잔액 갱신
    진행->>진행: STEP_PROGRESS/INSTANCE completed
    진행->>대화: 신호 보낸 메시지에 interface_outcome 기록
```

### 14-2. 통장 재발급 + 예약 확정 (2단계 업무)

발화 `통장 재발급하고 싶어` → 신청은 여기서 즉시 처리 → 실물 수령만 남는다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>#</td>
		<td>일어나는 일</td>
		<td>테이블</td>
		<td>연산</td>
	</tr>
	<tr>
		<td>1</td>
		<td>사용자 확인 → 인스턴스 생성</td>
		<td>`TASK_INSTANCE`</td>
		<td>insert (`status=in_progress`)</td>
	</tr>
	<tr>
		<td>2</td>
		<td>★ **전 단계를 미리** 만든다</td>
		<td>`TASK_STEP_PROGRESS`</td>
		<td>insert **2행** — 단계1(신청) `pending`, **단계2(실물 수령) `pending`**</td>
	</tr>
	<tr>
		<td>3</td>
		<td>단계1의 본인 확인</td>
		<td>`ACTION_PROGRESS`</td>
		<td>insert (`SELF_AUTH`) → `completed` · `result=success`</td>
	</tr>
	<tr>
		<td>4</td>
		<td>신청 완료 — **접수번호 발급**</td>
		<td>`TASK_STEP_PROGRESS`</td>
		<td>update (단계1 `completed` · **`receipt_number` 채움**) — 이 값이 방문 준비물 화면과 예약 상세에 그대로 뜬다</td>
	</tr>
	<tr>
		<td>5</td>
		<td>단계2가 대면 → 예약 초안 자동 생성</td>
		<td>**인메모리 세션**</td>
		<td>`reservation_draft` 채움 — **거주지 최근접 A지점. 슬롯 차감 없음**</td>
	</tr>
	<tr>
		<td>6</td>
		<td>같은 날 병원 일정을 찾아 초안 갱신</td>
		<td>**인메모리 세션**</td>
		<td>`org_id`를 **B지점**으로, `source=visit03_optimized`, `optimization_reason` 채움. **여전히 차감 없음**</td>
	</tr>
	<tr>
		<td>7</td>
		<td>★ **사용자가 신청 — 유일한 차감 지점**</td>
		<td>`ORG_SLOT`</td>
		<td>update — N칸의 `available_count` −1. **영향받은 행 수가 N과 다르면 롤백**</td>
	</tr>
	<tr>
		<td>8</td>
		<td>같은 트랜잭션</td>
		<td>`RESERVATION`</td>
		<td>insert (`status=reserved`, `visit_datetime`=첫 칸 시작 시각, `optimized_yn=true`)</td>
	</tr>
	<tr>
		<td>9</td>
		<td>같은 트랜잭션</td>
		<td>`RESERVATION_SLOT`</td>
		<td>insert **N행** (`slot_order` 0…N−1)</td>
	</tr>
	<tr>
		<td>10</td>
		<td>★ **대면 단계의 완료 정의**</td>
		<td>`TASK_STEP_PROGRESS`</td>
		<td>update (단계2 `completed`) — **실제 방문 여부는 추적하지 않는다**</td>
	</tr>
	<tr>
		<td>11</td>
		<td>남은 단계 없음</td>
		<td>`TASK_INSTANCE`</td>
		<td>update (`status=completed`)</td>
	</tr>
	<tr>
		<td>12</td>
		<td>초안 비움</td>
		<td>**인메모리 세션**</td>
		<td>`reservation_draft = null`</td>
	</tr>
	<tr>
		<td>13</td>
		<td>(스트레치) 보호자 SMS</td>
		<td>`GUARDIAN_NOTIFICATION_LOG`</td>
		<td>insert</td>
	</tr>
</table>

⚠️ **세션이 중간에 끊겨도 업무는 사라지지 않는다.** 초안만 폐기되고 단계2 row가 `pending`으로 남아 예약 목록의 "예약 미정"에서 이어갈 수 있다.

### 14-3. 생활 일정 등록 1건

발화 `화요일에 병원 좀 가야겠어` → 공감 → "적어둘까요?" → 등록.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>#</td>
		<td>일어나는 일</td>
		<td>테이블</td>
		<td>연산</td>
	</tr>
	<tr>
		<td>1</td>
		<td>발화 · 응답</td>
		<td>`CONVERSATION_MESSAGE`</td>
		<td>insert ×2 (user · assistant)</td>
	</tr>
	<tr>
		<td>2</td>
		<td>★ **`domain='LIFE'`라 채널 판정도 개인화 점수도 계산하지 않는다**</td>
		<td>—</td>
		<td>—</td>
	</tr>
	<tr>
		<td>3</td>
		<td>사용자 확인 → 인스턴스</td>
		<td>`TASK_INSTANCE`</td>
		<td>insert — **LIFE 업무도 인스턴스를 만든다**</td>
	</tr>
	<tr>
		<td>4</td>
		<td>단계·action</td>
		<td>`TASK_STEP_PROGRESS` · `ACTION_PROGRESS`</td>
		<td>insert (`LIFE_01_SCHEDULE`, `field_values`에 `title`·`date` 프리필, `time`·`place`는 null). ★ **이 action은 `voice_confirm = true`** — 진입 화면에서 마이크가 열려 있고, 사용자가 "응"이라고 답하면 서버가 그 값 그대로 완료 처리한다</td>
	</tr>
	<tr>
		<td>5</td>
		<td>장소 확정</td>
		<td>`ADDRESS`</td>
		<td>insert (좌표 포함) — ★ **이 좌표가 나중에 방문 최적화의 입력이 된다**</td>
	</tr>
	<tr>
		<td>6</td>
		<td>★ **제출(확인) 전에는 저장하지 않는다**</td>
		<td>`LIFE_SCHEDULE`</td>
		<td>insert (`source=manual`, `address_id` 연결). 필드 `date` → `event_date`, `time` → `event_time`. ★ **시각을 말하지 않았으면 `event_time`은 null 그대로 들어간다**</td>
	</tr>
	<tr>
		<td>7</td>
		<td>단계·업무 완료</td>
		<td>`TASK_STEP_PROGRESS` · `TASK_INSTANCE`</td>
		<td>update (`completed`)</td>
	</tr>
	<tr>
		<td>8</td>
		<td>알림 시각 도래</td>
		<td>`SCHEDULE_NOTIFICATION`</td>
		<td>insert (발송할 때마다 1행 — 중복 발송 방지)</td>
	</tr>
</table>

### 14-4. 대면 전환 제안 (개인화 점수 미달)

<table header-row="true" fit-page-width="true">
	<tr>
		<td>#</td>
		<td>일어나는 일</td>
		<td>테이블</td>
		<td>연산</td>
	</tr>
	<tr>
		<td>1</td>
		<td>재시도·혼란 표현 누적</td>
		<td>**인메모리 세션**</td>
		<td>`realtime_signals` 증가 — **DB에 남지 않는다**</td>
	</tr>
	<tr>
		<td>2</td>
		<td>매 턴 점수 재계산 (55 미만)</td>
		<td>읽기만: `PERSONALIZATION_PROFILE` · `TASK_TYPE_SUCCESS_RATE`</td>
		<td>**점수를 저장하지 않는다**</td>
	</tr>
	<tr>
		<td>3</td>
		<td>전환 제안 응답</td>
		<td>`CONVERSATION_MESSAGE`</td>
		<td>insert (assistant). ★ **응답에 전환 사유를 담는 필드가 없다 — 의도적이다**</td>
	</tr>
	<tr>
		<td>4</td>
		<td>사용자가 "계속 해보기" 선택</td>
		<td>**인메모리 세션**</td>
		<td>인스턴스 단위 플래그 — **같은 업무 안에서는 다시 제안하지 않는다**</td>
	</tr>
	<tr>
		<td>5</td>
		<td>업무 진행 상태</td>
		<td>`TASK_INSTANCE` · `ACTION_PROGRESS`</td>
		<td>**바뀌지 않는다.** 제안은 제안일 뿐이다</td>
	</tr>
</table>

### 14-5. 예약 취소

<table header-row="true" fit-page-width="true">
	<tr>
		<td>#</td>
		<td>일어나는 일</td>
		<td>테이블</td>
		<td>연산</td>
	</tr>
	<tr>
		<td>1</td>
		<td>취소 요청</td>
		<td>`RESERVATION`</td>
		<td>**먼저 `status`를 확인한다** — 이미 `cancelled`면 성공으로 응답하고 **아무것도 하지 않는다**(멱등)</td>
	</tr>
	<tr>
		<td>2</td>
		<td>점유 슬롯 조회</td>
		<td>`RESERVATION_SLOT`</td>
		<td>select — 그 예약의 N행 전부</td>
	</tr>
	<tr>
		<td>3</td>
		<td>복원</td>
		<td>`ORG_SLOT`</td>
		<td>update — **N칸 전부 `available_count` +1**</td>
	</tr>
	<tr>
		<td>4</td>
		<td>상태 전환</td>
		<td>`RESERVATION`</td>
		<td>update (`status=cancelled`). **row를 지우지 않는다**</td>
	</tr>
</table>

⚠️ **복원을 두 번 하면 정원이 실제보다 커진다.** 상태 확인이 먼저인 이유다.

---

## 15. 시드가 필요한 테이블

**시드는 Flyway 마이그레이션에 포함한다.** `docker compose down -v` 후 다시 띄우면 데모가 그대로 복구돼야 한다 — 손으로 스크립트를 돌리는 방식은 **리허설 중에 반드시 사고가 난다.** 분량은 **데모 시나리오를 돌리는 데 필요한 최소한만** 넣는다. 시니어 대상 UI에서 목록이 길면 그 자체로 나쁜 데모가 된다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>테이블</td>
		<td>분량</td>
		<td>소유 레인</td>
		<td>값의 출처</td>
	</tr>
	<tr>
		<td>`ACTION_MASTER`</td>
		<td>**게이트 6행 + 업무 단계 17행**</td>
		<td>**A**</td>
		<td>5-3절 표. LLM 프롬프트 카탈로그와 같은 출처여야 한다</td>
	</tr>
	<tr>
		<td>`TASK_TYPE`</td>
		<td>16행</td>
		<td>B</td>
		<td>5-1절 표</td>
	</tr>
	<tr>
		<td>`TASK_STEP`</td>
		<td>업무당 1행, **통장 재발급만 2행**</td>
		<td>B</td>
		<td>5-1·5-2절 표</td>
	</tr>
	<tr>
		<td>`TASK_STEP_GATE`</td>
		<td>`SELF_AUTH` 4행</td>
		<td>B</td>
		<td>5-4절</td>
	</tr>
	<tr>
		<td>`PLACE` · `ORGANIZATION`</td>
		<td>**지점 3곳**</td>
		<td>B</td>
		<td>8-2절 표. 좌표 조건이 데모를 결정한다</td>
	</tr>
	<tr>
		<td>`ORG_WEEKLY_SCHEDULE`</td>
		<td>3곳 × 월\~금</td>
		<td>B</td>
		<td>8-3절. 09:00\~16:00, 점심 제외, 30분, 2명</td>
	</tr>
	<tr>
		<td>`ORG_SLOT`</td>
		<td>**시드 아님 — 배치가 생성**</td>
		<td>B</td>
		<td>기동 시 향후 4주치</td>
	</tr>
	<tr>
		<td>`USER`</td>
		<td>페르소나 3명</td>
		<td>B</td>
		<td>10-1절 표 + 전화번호 `01011110001`\~`3`</td>
	</tr>
	<tr>
		<td>`PERSONALIZATION_PROFILE`</td>
		<td>3행</td>
		<td>B</td>
		<td>10-1절 표</td>
	</tr>
	<tr>
		<td>`TASK_TYPE_SUCCESS_RATE`</td>
		<td>A·B만 (C는 이력 없음)</td>
		<td>B</td>
		<td>10-2절</td>
	</tr>
	<tr>
		<td>`ACCOUNT` · `ACCOUNT_CONSENT`</td>
		<td>페르소나별 계좌 1개, 동의 2행씩</td>
		<td>C</td>
		<td>국민은행 · **잔액 320,000원** · 대표계좌 true · 둘 다 `active`</td>
	</tr>
	<tr>
		<td>`TRANSACTION`</td>
		<td>3\~5건</td>
		<td>C</td>
		<td>★ **연금 입금 1건 필수** (일정 자동 감지의 근거). 전부 `completed`, 키·업무 참조는 null</td>
	</tr>
	<tr>
		<td>`CARD` · `CARD_TRANSACTION` · `INSURANCE_POLICY`</td>
		<td>각 1건</td>
		<td>C</td>
		<td>결제일·납부일은 **가까운 미래**로</td>
	</tr>
	<tr>
		<td>`FAVORITE_RECIPIENT`</td>
		<td>**"딸" 1건**</td>
		<td>C</td>
		<td>★ **없으면 송금 시연이 막힌다**</td>
	</tr>
	<tr>
		<td>`LIFE_SCHEDULE`</td>
		<td>병원 일정 1건 (**플래그로 켜고 끈다**)</td>
		<td>B</td>
		<td>대화로 등록하는 장면이 데모라 평소엔 끈다. **`event_time`은 비워둔다(null)**</td>
	</tr>
	<tr>
		<td>정적 안내 콘텐츠</td>
		<td>대면 연계 업무 + 자동이체</td>
		<td>—</td>
		<td>🔲 **테이블 자체가 아직 정의되지 않았다** (12절)</td>
	</tr>
	<tr>
		<td>`ADDRESS`</td>
		<td>거주지 + 병원</td>
		<td>C · B</td>
		<td>좌표 하드코딩. **병원은 B지점 반경 1.5km 내**</td>
	</tr>
	<tr>
		<td>`GUARDIAN` 계열</td>
		<td>**시드 없음**</td>
		<td>—</td>
		<td>스트레치. 테이블만 만든다</td>
	</tr>
</table>

<callout icon="⚠️" color="yellow_bg">
	**시드에 절대 날짜를 박지 않는다 — 데모 당일에 과거가 된다.** 전부 기동 시점 기준 상대 날짜로 계산한다.
	거래 시각은 **오늘 −3·−5·−9일**, 카드 결제일은 **이번 달 남은 날 중 하나**, 보험 납부일은 **오늘 +19일**, 병원 일정은 **오늘 이후 가장 가까운 화요일**, 예약 슬롯은 **오늘부터 4주치**.
	SQL에서 요일 계산을 하면 읽기 어려우므로 **기동 시 애플리케이션 코드로 채우는 쪽을 권장한다.**
</callout>

시드 값의 배경과 데모 시나리오 연결은 <mention-page url="https://app.notion.com/p/3d421aaa2bcb8116820cf4d3b1345dc2">6. 시스템 아키텍처</mention-page>에 정리돼 있다.

---

## 16. 설계 근거 — 왜 이렇게 만들었는가

<callout icon="💡" color="blue_bg">
	**① 게이트와 업무 단계를 한 테이블에 둔다 (`ACTION_MASTER` · `ACTION_PROGRESS`)**
	나눠 두면 *"이 동작에 필요한 값의 스키마"* → *"실제로 채워진 값"* 이라는 **똑같은 패턴이 두 벌** 생긴다. 클라이언트 입장에서 본인 확인과 송금은 구분되지 않는 동작이다 — **열고, 이름 붙은 값을 채우고, 제출하고, 성공/실패를 받는다.** 나눌 근거가 구조에 없다.
	합쳐서 얻은 것: 앱의 제출 경로가 **하나**로 줄었고, 슬롯 스키마를 담던 별도 저장소가 사라졌으며, **레지스트리 한 곳이 LLM 프롬프트 카탈로그 · 런타임 필드 스키마 · 앱 화면 필드를 전부 먹인다.** 같은 집합이 두 곳에 있으면 어긋나고, 어긋나면 LLM이 존재하지 않는 ID를 뱉는다.
	나눔이 필요한 지점은 딱 하나 — **실패했을 때의 응답 형태**다. 그것만 `failure_mode` 컬럼으로 못박았다.
</callout>

<callout icon="💡" color="blue_bg">
	**② 도움 요청에 user 메시지를 만들지 않고 `trigger`를 둔다**
	업무 중에는 마이크가 닫혀 "잘 모르겠어요" **버튼**이 도움 요청을 담당하는데, 이때 서버는 **실제로 말을 한다.** 그 말이 이력에 없으면 대화를 재생할 때 중간이 비어 보인다.
	그렇다고 `content`에 `"도와줘"`를 넣으면 **사용자가 하지 않은 말이 이력에 적힌다.** 버튼 탭은 발화가 아니다. 그래서 **assistant 1건만 남기고 그것이 버튼에서 왔다는 사실만 `trigger`로 표시한다.** `turn_seq`가 직전 턴과 같은 것도 같은 이유다 — 도움 요청은 새 턴을 여는 것이 아니라 **그 턴 안에서 막힌 것**이다.
	같은 원칙이 인증 결과에도 적용된다: 새 메시지 row 대신 **신호를 보낸 그 메시지에 결과를 사후 기록한다.** **가짜 발화 row를 만들지 않는다**가 이 테이블의 일관된 규칙이다.
</callout>

<callout icon="💡" color="blue_bg">
	**③ PIN을 저장하지 않는다 (`persist: false`)**
	`field_schema`의 `persist` 플래그 하나가 이 문제를 푼다. 값은 **검증에만 쓰이고 `field_values`에 남지 않는다.** 남는 것은 `ACTION_PROGRESS.result`뿐이다.
	이 설계의 이점은 저장 안 함 자체가 아니라 **저장하지 않는다는 사실이 레지스트리에 데이터로 적혀 있다는 것**이다. 코드에 조건문으로 흩어져 있으면 필드가 하나 늘 때 빠뜨린다. `AUTH_CREDENTIAL`도 같은 원칙이다 — PIN 원값이 아니라 해시, 생체정보가 아니라 공개키만 저장한다.
</callout>

<callout icon="💡" color="blue_bg">
	**④ 감사 로그 테이블을 만들지 않는다**
	두 가지 이유다. 첫째, **어떤 액션을 감사 대상으로 할지 정하는 정책이 아직 없고** 관련 비기능 요구사항도 없어 판단 근거가 없다. 둘째, **필요한 기록이 이미 남는다** — `ACTION_PROGRESS.field_values`가 그 자체로 감사 가능한 호출 기록이고, `field_schema`가 곧 그 스키마이므로 **별도 감사 로깅 스키마를 만들 필요가 없다.**
	다만 실 서비스 전환 시에는 반드시 필요한 항목이라 **"만들지 않기로 했다"고 명시해둔다.** 방향성만 남긴다: 공통 필드(누가·언제·무슨 액션) + 액션별 상세 JSONB.
</callout>

<callout icon="💡" color="blue_bg">
	**⑤ 실행 전에 거래 row를 먼저 만든다**
	성공한 뒤에 만들면 **"시도했는데 결과를 모르는" 상태를 적을 곳이 없다.** 그래서 실행 직전에 `pending`으로 insert하고, `idempotency_key`에 UNIQUE 제약을 걸어 **중복 시도를 insert 단계에서 차단한다.** 새 식별자를 만들지 않고 `TASK_STEP_PROGRESS.progress_id`를 그대로 쓰는 것은 **단계 하나가 이체 하나에 대응해 자연스럽게 1:1**이기 때문이다.
</callout>

<callout icon="💡" color="blue_bg">
	**⑥ 예약을 `RESERVATION_SLOT`으로 다대다 연결한다**
	45분 상담은 30분 슬롯 2칸을 쓴다. 예약이 슬롯 하나만 가리키면 **뒤 칸이 열려 있어 다른 예약과 겹친다** — 예약 하나가 점유하는 슬롯을 전부 적을 자리가 없었던 것이 근본 원인이었다. 조인 테이블 하나로 이 구멍이 닫히고, **앱이 주고받는 값은 그대로다**(시작 슬롯 하나). N칸 계산과 연속성 검증은 전부 서버 안에서 끝난다.
</callout>

<callout icon="💡" color="blue_bg">
	**⑦ 예약을 업무가 아니라 "단계"에 붙인다**
	통장 재발급은 신청(비대면)과 실물 수령(대면) 두 단계인데, 예약이 필요한 것은 **뒤 단계 하나**다. 업무 전체에 붙이면 어느 단계에 대한 예약인지 알 수 없고, 다단계 업무에서 예약이 둘 이상 필요해지면 표현할 방법이 없다.
</callout>

<callout icon="💡" color="blue_bg">
	**⑧ 모든 단계가 action row를 갖는다 (`TASK_STEP.action_id`를 nullable로 만들지 않는다)**
	계좌 조회처럼 받을 값이 없는 단계, 대출 상담처럼 앱에서 처리할 수 없는 단계도 `ACTION_MASTER`에 행이 있다. **컬럼을 nullable로 열면 NULL이 두 가지 뜻을 갖게 된다** — "이 단계는 받을 값이 없다"와 "이 단계의 action을 아직 정하지 않았다"가 같은 값으로 표현되고, 그러면 시드가 빠진 것인지 의도된 것인지 데이터만 봐서는 구분할 수 없다. 코드도 갈린다: `action_id`를 읽는 자리마다 null 분기가 하나씩 붙고, 그 분기가 하는 일은 결국 아래 두 규칙과 같다.
	**필요한 규칙은 이미 다 있다.** (a) `field_schema`의 **필수 필드가 0개**면 진입 화면 없이 곧바로 게이트·실행으로 간다 — 조회 3종·통장 재발급 신청·금융 업무 안내가 이 경로다. (b) **`feasible = 'N'`** 이면 클라이언트에 내려보내지 않고 서버가 방문 예약 초안 생성으로 간다 — 실물 수령·상담 예약 3종이 이 경로이고, `VIDEO_CALL` · `E_SIGNATURE`가 이미 쓰던 패턴 그대로다.
	얻는 것: **레지스트리 한 곳이 모든 단계를 덮는다.** 단계마다 필드 스키마 · 실패 응답 형태 · 마이크 개폐가 같은 경로로 나오고, `TASK_STEP` 시드에 빈칸이 남지 않는다.
</callout>
---

## 17. 아직 정해지지 않은 것

여기 있는 항목은 **지어내지 않고 비워둔 것**이다. 구현하다 마주치면 임의로 채우지 말고 이 표를 갱신한다.

### 17-1. 마이그레이션을 쓰기 전에 정해야 하는 것 (Day 0)

<table header-row="true" fit-page-width="true">
	<tr>
		<td>항목</td>
		<td>무엇이 미정인가</td>
		<td>정하지 않으면</td>
	</tr>
	<tr>
		<td>**논리 타입 → PostgreSQL 매핑**</td>
		<td>`string`의 `varchar` 길이, `decimal`의 `numeric` 정밀도, `datetime`을 `timestamptz`로 할지 `timestamp`로 할지</td>
		<td>세 사람이 다른 타입으로 같은 개념을 만든다. **한 번에 정해서 전 테이블에 같은 선택을 적용한다**</td>
	</tr>
	<tr>
		<td>**enum의 `CHECK` 제약**</td>
		<td>허용 값을 DB 제약으로 강제할지, 애플리케이션 검증에만 맡길지. **DB `ENUM` 타입을 쓰지 않는 것은 정해져 있다**</td>
		<td>일관성만 없어질 뿐 동작에는 문제가 없다. 다만 한쪽으로 통일한다</td>
	</tr>
	<tr>
		<td>**나머지 테이블의 ID 접두어**</td>
		<td>`DEVICE` · `AUTH_SESSION` · `ACCOUNT_CONSENT` · `PLACE` · `ORG_WEEKLY_SCHEDULE` · `CONVERSATION_MESSAGE` · `SCHEDULE_NOTIFICATION` · `GUARDIAN` 계열</td>
		<td>로그에서 어느 엔티티의 ID인지 구분이 안 된다</td>
	</tr>
	<tr>
		<td>**폴링 식별자와 메시지 PK의 관계**</td>
		<td>응답 접수 시 assistant 메시지 row를 만들고 폴링 식별자를 돌려주는데, 그 값이 `message_id`와 같은 값인지 별도 컬럼인지 명시돼 있지 않다 (접두어는 `rq_`로 다르다)</td>
		<td>폴링 조회를 어느 컬럼으로 할지 정할 수 없다</td>
	</tr>
	<tr>
		<td>**정적 안내 콘텐츠 테이블**</td>
		<td>이름·컬럼·PK 전부 미정 (12절)</td>
		<td>금융 업무 안내 기능의 시드를 넣을 곳이 없다</td>
	</tr>
</table>

### 17-2. 논의가 필요한 채로 남아 있는 것

<table header-row="true" fit-page-width="true">
	<tr>
		<td>항목</td>
		<td>내용</td>
	</tr>
	<tr>
		<td>`TASK_STEP.channel_verdict`</td>
		<td>파생 필드를 컬럼에 캐시할지 매번 계산할지. **저장하면 마스터가 바뀔 때 재계산·무효화 로직이 필요해진다**</td>
	</tr>
	<tr>
		<td>`DEVICE.last_sensitive_auth_at`</td>
		<td>정책 문서는 "기기 저장"이라고만 서술한다 — **서버에도 저장해야 하는지 확인되지 않았다**</td>
	</tr>
	<tr>
		<td>`ACCOUNT.last_synced_consent_id`</td>
		<td>매 갱신마다 덮어쓸지, 별도 동기화 이력 테이블로 쌓을지. **지금은 단일 FK(최근 값만)로 단순하게 뒀다**</td>
	</tr>
	<tr>
		<td>`RESERVATION.organization_notes`</td>
		<td>★ **값을 넣을 주체(기관 담당자)가 시스템상 존재하지 않는다.** 기관 담당자 계정·로그인·승인 절차를 두지 않기로 했기 때문이다. 해커톤은 시드로 채우면 되지만, 실 서비스에서는 이 컬럼이 생기는 순간 최소한의 기관측 입력 경로가 필요해진다</td>
	</tr>
	<tr>
		<td>`RESERVATION.companion_contact` + `guardian_id`</td>
		<td>보호자 기능 자체가 스트레치라 **자유 입력과 FK를 둘 다 두는 것이 과할 수 있다.** 필요하면 자유 입력 하나로 단순화 가능</td>
	</tr>
	<tr>
		<td>`RESERVATION.context_summary`</td>
		<td>"AI 요약"과 "사용자 메모" **두 출처가 한 컬럼에 들어간다.** 구분이 필요해지면 출처 컬럼을 하나 추가한다</td>
	</tr>
	<tr>
		<td>`ORGANIZATION.place_id` 카디널리티</td>
		<td>1:1로 뒀으나 **한 장소에 여러 조직**(같은 건물 다른 층)이 있을 수 있다. 해커톤 범위에선 차이가 없다</td>
	</tr>
	<tr>
		<td>`USER.representative_account_id` vs `ACCOUNT.is_representative`</td>
		<td>**같은 사실이 두 곳에 있다.** 어느 쪽이 정본인지 정해지지 않았다 — 대표계좌 변경 시 둘 다 갱신해야 하는지도 마찬가지다</td>
	</tr>
	<tr>
		<td>`CONVERSATION_MESSAGE` 컬럼 혼재</td>
		<td>발신자에 따라서만 의미 있는 컬럼이 한 테이블에 섞여 있다. 컬럼이 더 늘어 부담되면 **발신자별 하위 테이블로 쪼개는 것**을 고려할 수 있다</td>
	</tr>
	<tr>
		<td>`CONVERSATION_MESSAGE.signals` vs 인메모리 신호</td>
		<td>**개인화 점수는 이 컬럼을 읽지 않는다**는 전제로 둘 다 유지하고 있다. 이 전제가 맞는지, 두 구조를 계속 따로 둘지 합칠지 미확정</td>
	</tr>
	<tr>
		<td>`TASK_STEP_PROGRESS.status`의 실패 전이 조건</td>
		<td>정확히 언제 `failed`로 전이되는지(재시도를 몇 번 허용하고 소진 시 실패로 끝낼지 재개 가능하게 둘지)가 정리되지 않았다. **컬럼만 먼저 만들어둔 상태다**</td>
	</tr>
	<tr>
		<td>예약 취소 시 단계 상태</td>
		<td>대면 단계는 예약 확정 시 `completed`가 되는데, **그 예약을 취소했을 때 단계를 `pending`으로 되돌릴지가 정의돼 있지 않다**</td>
	</tr>
	<tr>
		<td>`TASK_TYPE_SUCCESS_RATE`의 단위</td>
		<td>"과거 업무유형별 성공률"이라는 서술에서 분해한 구조다. **업무유형 단위가 맞는지 확인이 필요하다**</td>
	</tr>
	<tr>
		<td>`account_type` · `cycle`의 허용 값</td>
		<td>두 컬럼 모두 문자열인데 **허용 값 목록이 정의돼 있지 않다**</td>
	</tr>
	<tr>
		<td>보류된 게이트 3종의 `field_schema`</td>
		<td>`CERT_AUTH` · `VIDEO_CALL` · `E_SIGNATURE`는 해커톤에서 호출되지 않아 **스키마를 채우지 않았다.** 레지스트리에 자리만 있다</td>
	</tr>
</table>

### 17-3. 표기가 서로 어긋나는 곳

**구조 문제가 아니라 표기 문제**지만, 그대로 두면 구현할 때 갈린다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>항목</td>
		<td>어긋나는 지점</td>
		<td>제안</td>
	</tr>
	<tr>
		<td>`CONVERSATION_MESSAGE.next_interface`</td>
		<td>저장 구조와 실제 응답 구조가 다르다 (13-3절). 컬럼 이름도 지금 용어(`action`)와 어긋난다</td>
		<td>응답 구조를 그대로 저장하는 쪽이 단순하다. 이름도 함께 정리한다</td>
	</tr>
</table>

### 17-4. 범위 밖으로 두기로 한 것 — 만들지 않는다

<callout icon="🧪" color="gray_bg">
	아래는 "아직 안 정했다"가 아니라 **"이번에는 만들지 않기로 정했다"**이다. 실 서비스 전환 시 다시 검토할 항목이다.
	- **감사 로그 · 데이터 보관 기간** — 정책도 없고 관련 요구사항도 없다. 필요한 기록은 `ACTION_PROGRESS`가 이미 담는다 (16절 ④).
	- **상품 지식베이스(벡터 검색)** — 금융 업무 안내는 정적 콘텐츠로 충분하다. 스택에 확장 여지만 남겨둔다.
	- **계좌 동기화 이력 테이블** — 단일 FK(최근 값만)로 둔다.
	- **보호자 화면·API** — 테이블은 만들되 데이터가 쌓일 경로를 만들지 않는다 (11절).
	- **자동이체의 주기적 실행** — 규칙 등록까지만 시연한다.
	- **오픈뱅킹 실제 연동** — 어댑터 인터페이스만 정의하고 구현을 비운다. **제약이지 결함이 아니다.**
	- **카드·보험의 동의 연결** — 오픈뱅킹 범위 밖이라 연결할 동의 row 자체가 없다. 실 서비스는 카드사·보험사 별도 제휴가 전제다.
	- **PIN 잠금 정책** — 재시도를 무제한으로 둔다. 실 서비스라면 성립하지 않는 선택이지만, (a) 전부 목데이터라 자산 위험이 없고 (b) 잠금·해제·복구 흐름을 만들면 화면과 상태가 늘고 (c) **시연 도중 잠기면 데모가 중단된다.** 실 서비스 전환 시 반드시 다시 넣어야 할 항목이다.
</callout>

---

## 18. 함께 보면 좋은 페이지

<table header-row="true" fit-page-width="true">
	<tr>
		<td>페이지</td>
		<td>여기서 찾을 것</td>
	</tr>
	<tr>
		<td><mention-page url="https://app.notion.com/p/3d421aaa2bcb819cb268e6487fb3320c">9. API 명세</mention-page></td>
		<td>이 테이블들이 어떤 요청·응답 필드로 나가는지, 에러 코드</td>
	</tr>
	<tr>
		<td><mention-page url="https://app.notion.com/p/3d421aaa2bcb81d3a113e1359f8ba657">7. 데이터 파이프라인 (STT → 의도 → LLM)</mention-page></td>
		<td>`ACTION_MASTER`가 LLM 프롬프트 카탈로그를 어떻게 먹이는지, 프리필이 어디서 나오는지</td>
	</tr>
	<tr>
		<td><mention-page url="https://app.notion.com/p/3d421aaa2bcb8116820cf4d3b1345dc2">6. 시스템 아키텍처</mention-page></td>
		<td>레인 분배, 모듈 경계, 시드 값의 배경과 데모 시나리오 연결</td>
	</tr>
	<tr>
		<td><mention-page url="https://app.notion.com/p/3d421aaa2bcb814eabbdc91b315ccb5d">3. 정책 (인증·확인·대화 안전)</mention-page></td>
		<td>영속화 경계의 근거인 실행 전 확인 원칙, 인증 세 계층</td>
	</tr>
	<tr>
		<td><mention-page url="https://app.notion.com/p/3d421aaa2bcb81469c63db5cb594cae8">10. 용어집</mention-page></td>
		<td>모든 enum 값의 목록, 자주 섞이는 개념 구분</td>
	</tr>
</table>
