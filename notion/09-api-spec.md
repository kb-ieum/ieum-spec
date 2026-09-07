<callout icon="📘" color="blue_bg">
	**이 페이지에서 알 수 있는 것**
	1. 이음 서버 API의 **공통 계약** — 헤더·인증 3종·응답 두 계열·폴링·에러 코드·멱등성. FE와 BE가 여기서 어긋나면 통합이 깨진다.
	2. **엔드포인트 전체 목록과 상세** — 메서드·경로·요청/응답 필드의 타입·필수 여부·의미·에러까지. 이 페이지만 보고 양쪽이 구현할 수 있어야 한다.
	3. 대화 응답의 **`next` 스키마** — `action`/`state` 두 종류가 각각 어떤 `data`를 싣는지.
	4. **데모 시나리오별 호출 순서** — 어느 화면에서 어떤 엔드포인트가 어떤 순서로 불리는지.
	5. 클라이언트가 인터셉터·목(Mock)에서 반드시 다뤄야 하는 케이스.
</callout>
<table_of_contents/>

---

## 1. 공통 규약

개별 엔드포인트를 읽기 전에 이 절을 먼저 읽는다. 아래 규칙은 **모든 엔드포인트에 예외 없이 적용**되므로, 3절의 상세에서는 반복하지 않는다.

### 1-1. 기본 규약

<table header-row="true" fit-page-width="true">
	<tr>
		<td>항목</td>
		<td>값</td>
	</tr>
	<tr>
		<td>Base path</td>
		<td>`/api/v1` — 모든 경로 앞에 붙는다. 이 페이지의 경로 표기에서는 생략한다</td>
	</tr>
	<tr>
		<td>프로토콜</td>
		<td>HTTPS (해커톤은 nginx에서 종단)</td>
	</tr>
	<tr>
		<td>인코딩</td>
		<td>UTF-8, `Content-Type: application/json`</td>
	</tr>
	<tr>
		<td>시각</td>
		<td>**ISO 8601 + 오프셋** — `2026-09-16T15:30:00+09:00`. 서버 저장은 UTC, 표현은 KST</td>
	</tr>
	<tr>
		<td>날짜만 / 시각만</td>
		<td>`YYYY-MM-DD` (`2026-09-15`) / `HH:mm` (`15:00`)</td>
	</tr>
	<tr>
		<td>금액</td>
		<td>**정수(원)** — `50000`. 문자열·소수 금지</td>
	</tr>
	<tr>
		<td>식별자</td>
		<td>문자열. **클라이언트는 형식을 가정하지 않는다** (ULID/UUID 중 무엇을 쓸지는 서버 재량)</td>
	</tr>
	<tr>
		<td>목록</td>
		<td>**전량 반환. 페이지네이션 없음** — `?limit`·`?offset`·커서를 두지 않는다</td>
	</tr>
	<tr>
		<td>버전</td>
		<td>경로에 둔다 (`/api/v1`)</td>
	</tr>
</table>

**버전을 경로에 두는 이유**: 시연 기기에 설치된 앱을 재빌드하지 않고 서버만 고쳐야 하는 상황이 리허설 중에 생긴다. 경로 버전이면 구/신 핸들러를 동시에 띄워 앱 재설치 없이 되돌릴 수 있다.

#### 식별자 접두사

식별자는 서버가 만들고 클라이언트는 파싱하지 않는다. 다만 로그를 읽을 때 어떤 종류인지 알아보기 위해 접두사를 붙인다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>접두사</td>
		<td>가리키는 것</td>
		<td>접두사</td>
		<td>가리키는 것</td>
	</tr>
	<tr>
		<td>`us_`</td>
		<td>사용자</td>
		<td>`ap_`</td>
		<td>action 진행 (`ACTION_PROGRESS`)</td>
	</tr>
	<tr>
		<td>`cr_`</td>
		<td>인증수단 (PIN·생체)</td>
		<td>`pg_`</td>
		<td>단계 진행 (멱등성 키의 원본)</td>
	</tr>
	<tr>
		<td>`tk_`</td>
		<td>SMS 인증 티켓</td>
		<td>`ti_`</td>
		<td>업무 인스턴스</td>
	</tr>
	<tr>
		<td>`ch_`</td>
		<td>생체 challenge</td>
		<td>`sc_`</td>
		<td>생활 일정</td>
	</tr>
	<tr>
		<td>`ac_`</td>
		<td>계좌</td>
		<td>`ad_`</td>
		<td>주소</td>
	</tr>
	<tr>
		<td>`tx_`</td>
		<td>계좌 거래</td>
		<td>`rs_`</td>
		<td>예약</td>
	</tr>
	<tr>
		<td>`cd_` / `ct_`</td>
		<td>카드 / 카드 이용내역</td>
		<td>`org_` / `sl_`</td>
		<td>지점 / 예약 슬롯</td>
	</tr>
	<tr>
		<td>`ip_`</td>
		<td>보험 계약</td>
		<td>`fv_` / `at_`</td>
		<td>즐겨찾는 수취인 / 자동이체 규칙</td>
	</tr>
	<tr>
		<td>`cs_` / `rq_`</td>
		<td>대화 세션 / 요청</td>
		<td>`ob_acc_`</td>
		<td>오픈뱅킹 쪽 계좌</td>
	</tr>
</table>

### 1-2. 표시용 문자열은 서버가 만든다

금액·날짜·거리를 **화면에 어떻게 쓸지는 서버가 정해서 내려보낸다.** 클라이언트는 포맷하지 않는다.

```plain text
amount: 50000                 ← 계산·검증용 (정수)
amount_display: "50,000원"    ← 화면·음성용 (서버 생성)
```

`_display`가 붙은 필드는 **그대로 그린다.** 앱에 콤마를 찍는 코드가 생기는 순간, TTS가 말하는 값과 화면에 뜨는 값이 갈라진다 — 같은 값을 음성은 "오만 원", 화면은 "50000"으로 보여주면 안 된다. 거리도 마찬가지로 서버가 `"걸어서 10분"`을 만든다. `"820m"`보다 시니어에게 판단 기준이 된다.

### 1-3. 헤더

<table header-row="true" fit-page-width="true">
	<tr>
		<td>헤더</td>
		<td>필수</td>
		<td>설명</td>
	</tr>
	<tr>
		<td>`Authorization: Bearer <access_token>`</td>
		<td>로그인 후 전부</td>
		<td>로그인 세션 토큰. 별도 표시가 없으면 필수다</td>
	</tr>
	<tr>
		<td>`X-Device-Id`</td>
		<td>**항상** (가입 전 포함)</td>
		<td>기기 식별자. 민감정보 게이트와 생체 인증수단이 기기 단위라 필수다</td>
	</tr>
	<tr>
		<td>`X-Request-Id`</td>
		<td>선택</td>
		<td>클라이언트가 만드는 추적 ID. 로그 상관용이며 **멱등성과는 무관**하다</td>
	</tr>
	<tr>
		<td>`Content-Type: application/json`</td>
		<td>본문이 있는 요청</td>
		<td>—</td>
	</tr>
</table>

`X-Device-Id`가 없거나 그 사용자의 기기가 아니면 `401 DEVICE_NOT_REGISTERED`다.

<callout icon="⚠️" color="yellow_bg">
	`X-Device-Id`는 앱이 **최초 실행 시 한 번 생성해 계속 유지**한다. 재설치하면 새 기기로 취급되어 생체 인증수단을 다시 등록해야 한다.
</callout>

### 1-4. 토큰 수명과 갱신

<table header-row="true" fit-page-width="true">
	<tr>
		<td>토큰</td>
		<td>수명</td>
		<td>만료 시</td>
	</tr>
	<tr>
		<td>Access Token</td>
		<td>**30분** (`access_expires_in: 1800`)</td>
		<td>`401 TOKEN_EXPIRED` → 갱신 후 원 요청 재시도</td>
	</tr>
	<tr>
		<td>Refresh Token</td>
		<td>**14일**</td>
		<td>`401 SESSION_EXPIRED` → `S-LOGIN`</td>
	</tr>
</table>

갱신은 `POST /auth/token/refresh`. **Refresh Token은 갱신 때마다 재발급(rotation)하고 이전 것을 무효화한다** — 탈취 시 창을 줄이는 표준 처리다.

앱 로그인 세션(14일)과 오픈뱅킹 출금동의 유효기간(최장 1년)은 **별개**다. 로그인 세션이 살아 있어도 출금동의가 만료될 수 있다.

### 1-5. "인증"이 세 가지다 — 서로를 대체하지 않는다

이름이 비슷해 섞이기 쉬우므로 한 표로 못 박는다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>무엇</td>
		<td>유효기간</td>
		<td>API에서 보이는 방식</td>
		<td>검증 주체</td>
	</tr>
	<tr>
		<td>**로그인 세션**</td>
		<td>Access 30분 / Refresh 14일</td>
		<td>`Authorization` 헤더. 만료 → `401 TOKEN_EXPIRED`</td>
		<td>JWT 필터</td>
	</tr>
	<tr>
		<td>**민감정보 게이트**</td>
		<td>**5분**</td>
		<td>조회 API가 `401 REAUTH_REQUIRED` / 대화 경로는 **선제 신호** `next{kind:"state", id:"REAUTH_REQUIRED"}`</td>
		<td>각 핸들러가 직접</td>
	</tr>
	<tr>
		<td>**업무 단계 인증** (`SELF_AUTH` · `PHONE_VERIFY`)</td>
		<td>매 건</td>
		<td>대화 응답의 `next{kind:"action"}`으로 요구 → `POST /actions/{action_progress_id}/complete`로 결과 반환</td>
		<td>각 핸들러가 직접</td>
	</tr>
</table>

**셋은 서로를 대체하지 않는다.** 로그인이 살아 있어도 게이트는 따로 걸리고, 게이트를 막 통과했어도 송금은 `SELF_AUTH`를 다시 요구한다 — 실행형 업무는 게이트를 재사용하지 않는다.

#### 어떤 엔드포인트가 어떤 인증을 요구하나

<table header-row="true" fit-page-width="true">
	<tr>
		<td>요구</td>
		<td>엔드포인트</td>
	</tr>
	<tr>
		<td>`Authorization` 없음 (`X-Device-Id`만)</td>
		<td>`POST /auth/sms/send` · `POST /auth/sms/verify` · `POST /auth/signup` · `POST /auth/login/sms` · `POST /auth/token/refresh`</td>
	</tr>
	<tr>
		<td>`Authorization` 필수</td>
		<td>위 5개를 뺀 **나머지 전부**</td>
	</tr>
	<tr>
		<td>`Authorization` + **민감정보 게이트(5분)**</td>
		<td>`GET /accounts` · `GET /accounts/{account_id}/transactions` · `GET /cards` · `GET /cards/{card_id}/transactions` · `GET /insurances` — 5분 초과 시 `401 REAUTH_REQUIRED`</td>
	</tr>
	<tr>
		<td>업무 단계 인증</td>
		<td>`POST /actions/{action_progress_id}/complete` — 단, `action_id`가 `SELF_AUTH`/`PHONE_VERIFY`일 때만. 본문에 인증값을 싣는다</td>
	</tr>
</table>

### 1-6. 응답은 두 계열이다 — 엔드포인트마다 고정

<table header-row="true" fit-page-width="true">
	<tr>
		<td>계열</td>
		<td>쓰는 곳</td>
		<td>본문</td>
	</tr>
	<tr>
		<td>**대화 응답**</td>
		<td>대화 턴, action 제출, 예약 확정·취소, 자동이체 해지 — **업무 진행을 낳는 요청**</td>
		<td>1-7의 봉투 구조 (즉시 `202` + 폴링)</td>
	</tr>
	<tr>
		<td>**리소스**</td>
		<td>목록·상세 조회, 설정 변경, 인증 — **대화 맥락이 없는 요청**</td>
		<td>리소스 JSON 그대로</td>
	</tr>
</table>

<callout icon="💡" color="blue_bg">
	**같은 엔드포인트가 상황에 따라 형태를 바꾸지 않는다.** 일정 목록이나 즐겨찾기 관리는 대화 맥락이 없으므로 그냥 리소스다. 반대로 "딸한테 5만원 보내줘"는 *다음에 무엇을 할지*가 응답의 본체라 대화 응답이다. 이 규칙 때문에 클라이언트에 "응답 형태를 보고 분기하는" 코드가 생기지 않는다.
</callout>

### 1-7. 대화 응답 구조

```jsonc
{
  "message": "딸 계좌로 5만원 보내드릴까요?",   // 사용자에게 말할 문구 (TTS·말풍선 공용)
  "audio_url": "/api/v1/media/tts/8f3a....mp3", // null 가능
  "next": {
    "kind": "action",                           // "action" | "state"
    "id": "FIN_04_TRANSFER",
    "data": { /* id가 스키마를 결정 */ }
  },
  "context": {                                  // 진행 중일 때만
    "action_progress_id": "ap_..."              // ★ 유일한 진행 식별자. 되돌려줄 값
  }
}
```

#### 최상위 필드

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>타입</td>
		<td>필수</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`message`</td>
		<td>string</td>
		<td>**항상**</td>
		<td>사용자에게 말할 문구. TTS와 말풍선이 같은 값을 쓴다. **빈 문자열이 되지 않는다** — 화면만 바뀌고 할 말이 없어도 실제 문구를 담는다. 음성이 기본인 서비스에서 침묵은 고장으로 읽힌다</td>
	</tr>
	<tr>
		<td>`audio_url`</td>
		<td>string \| null</td>
		<td>Y (값은 null 가능)</td>
		<td>`message`를 읽은 TTS 오디오 경로. 합성 실패 시 `null` — 이때 클라이언트는 말풍선만 띄우고 **대화를 계속한다**</td>
	</tr>
	<tr>
		<td>`next`</td>
		<td>object \| null</td>
		<td>Y (값은 null 가능)</td>
		<td>다음에 할 일. `null`이면 더 진행할 것이 없다(업무 완료 또는 잡담)</td>
	</tr>
	<tr>
		<td>`next.kind`</td>
		<td>enum</td>
		<td>`next`가 있으면 Y</td>
		<td>`action` \| `state`. 4절 참고</td>
	</tr>
	<tr>
		<td>`next.id`</td>
		<td>string</td>
		<td>`next`가 있으면 Y</td>
		<td>`kind`가 `action`이면 `ACTION_MASTER.action_id`, `state`면 업무 진행 상태 코드</td>
	</tr>
	<tr>
		<td>`next.data`</td>
		<td>object</td>
		<td>`next`가 있으면 Y</td>
		<td>`id`가 스키마를 결정한다. 4절에 `id`별 표가 있다</td>
	</tr>
	<tr>
		<td>`context`</td>
		<td>object \| null</td>
		<td>업무 진행 중일 때만</td>
		<td>진행 식별자</td>
	</tr>
	<tr>
		<td>`context.action_progress_id`</td>
		<td>string</td>
		<td>`context`가 있으면 Y</td>
		<td>★ **와이어에 나오는 유일한 진행 식별자.** 클라이언트가 그대로 되돌려준다. `voice_confirm` action이 음성으로 완료되면 **그 응답에서 빠진다** — 앱은 그것을 보고 화면을 닫는다</td>
	</tr>
	<tr>
		<td>`status`</td>
		<td>enum</td>
		<td>**폴링 응답에만**</td>
		<td>`processing` \| `ready` \| `failed`. 1-8 참고</td>
	</tr>
</table>

<callout icon="⚠️" color="yellow_bg">
	★ **화면 ID는 어디에도 나오지 않는다.** 서버는 *무엇을 해야 하는지*를 말하고, 그것을 어느 화면으로 여느냐는 앱이 정한다. `next`에 `S-`로 시작하는 값이 오면 그건 계약 위반이고 버그다.
</callout>

#### `context`는 식별자 하나뿐이다

```jsonc
"context": { "action_progress_id": "ap_..." }
```

클라이언트는 업무가 몇 단계인지, 지금 몇 번째인지 알 필요가 없다. 서버가 `action_progress_id` 하나로 나머지를 전부 조회한다. 클라이언트가 지켜야 할 규칙은 **"서버가 준 것을 그대로 되돌려준다"** 하나다.

#### 표시값은 `[{label, value}]` 배열이다

`next.data`에 사용자에게 보여줄 값을 담을 때는 **객체 키가 아니라 순서 있는 배열**을 쓴다.

```json
"display": [
  { "label": "받는 분",      "value": "딸 (홍○○)" },
  { "label": "보낼 금액",    "value": "50,000원" },
  { "label": "보낸 뒤 잔액", "value": "270,000원" }
]
```

배열인 이유는 두 가지다.
1. API 계약에 **한글 키가 생기지 않는다**.
2. **표시 순서가 계약에 포함된다** — 받는 분이 금액 위에 오는 것은 우연이 아니다. 금액을 먼저 읽으면 누구에게 보내는지 확인이 뒤로 밀린다.

`value`는 **이미 서버가 포맷한 문자열**이다. 클라이언트는 그대로 그린다.

#### 대화 응답이 담지 않는 것

**클라이언트 내부 이동은 `next`의 대상이 아니다.** 서버가 지시하는 전환만 대화 응답에 실린다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>전환</td>
		<td>계기</td>
	</tr>
	<tr>
		<td>예약 상세 → 지점 선택 / 시각 선택</td>
		<td>"다른 지점으로" · "다른 시간으로" 버튼 — 서버 왕복 없음</td>
	</tr>
	<tr>
		<td>설정·목록류 화면 전체</td>
		<td>대화 맥락이 없는 리소스 화면</td>
	</tr>
	<tr>
		<td>`401 REAUTH_REQUIRED` → 재인증</td>
		<td>클라이언트 인터셉터 (리소스 경로)</td>
	</tr>
	<tr>
		<td>알림 탭 → 딥링크</td>
		<td>클라이언트 라우터</td>
	</tr>
</table>

### 1-8. 비동기 처리와 폴링

대화 응답 계열의 엔드포인트는 **즉시 결과를 주지 않는다.** 요청을 접수하고 `202`로 `request_id`를 돌려준 뒤, 클라이언트가 폴링해서 받아간다.

```plain text
POST /api/v1/conversations/messages          ← 세션 ID를 보내지 않는다
  → 202 Accepted  { "session_id": "cs_...", "request_id": "rq_...", "poll_after_ms": 500 }

GET  /api/v1/conversations/messages/{request_id}
  → 200 { "status": "processing" }
  → 200 { "status": "ready",  ...1-7의 대화 응답 }
  → 200 { "status": "failed", "message": "죄송해요, 방금 건 잘 이해하지 못했어요...", "next": null }
```

<table header-row="true" fit-page-width="true">
	<tr>
		<td>항목</td>
		<td>값</td>
		<td>지키는 쪽</td>
	</tr>
	<tr>
		<td>폴링 주기</td>
		<td>**500ms** — 서버가 `poll_after_ms`로 내려보낸다. **FE는 서버 값을 쓴다**</td>
		<td>양쪽</td>
	</tr>
	<tr>
		<td>최대 대기</td>
		<td>**30초** — 초과 시 클라이언트가 중단하고 재시도를 안내한다</td>
		<td>FE</td>
	</tr>
	<tr>
		<td>대기 피드백 시작</td>
		<td>**1.5초** 후 대기 소리·애니메이션</td>
		<td>FE</td>
	</tr>
</table>

<table header-row="true" fit-page-width="true">
	<tr>
		<td>`status`</td>
		<td>같이 오는 필드</td>
		<td>클라이언트가 할 일</td>
	</tr>
	<tr>
		<td>`processing`</td>
		<td>없음</td>
		<td>`poll_after_ms` 뒤에 다시 조회. 1.5초를 넘기면 대기 피드백을 띄운다</td>
	</tr>
	<tr>
		<td>`ready`</td>
		<td>`message` · `audio_url` · `next` · `context`</td>
		<td>폴링을 멈추고 대화 응답을 처리한다</td>
	</tr>
	<tr>
		<td>`failed`</td>
		<td>`message` · `next: null`</td>
		<td>폴링을 멈추고 **`message`를 그대로 말한다.** 에러 핸들러로 보내지 않는다</td>
	</tr>
</table>

<callout icon="⚠️" color="yellow_bg">
	★ **`status: "failed"`도 HTTP 200이다.** 응답 생성에 실패해도 사용자에게는 할 말이 있고, 그 문구가 본문에 들어 있다. HTTP 5xx는 **"할 말조차 못 만든"** 경우에만 쓴다. 이 값을 에러 핸들러로 보내면 사용자는 준비된 폴백 문구 대신 일반 오류 문구를 듣게 된다.
</callout>

`poll_after_ms`를 서버가 내려보내는 이유는 리허설 중 주기를 바꿀 때 앱을 재빌드하지 않기 위해서다.

**폴링으로 끝나지 않는 흐름이 하나 있다** — 송금 결과가 `unknown`일 때. 출금이체 API가 10초 안에 답하지 않으면 서버는 실패로 간주하지 않고 `unknown`으로 두며, 확정은 나중에 FCM 알림(`transfer_resolved`)으로 온다.

### 1-9. 에러

#### 대화로 답할 수 있으면 에러가 아니다

<table header-row="true" fit-page-width="true">
	<tr>
		<td>상황</td>
		<td>표현</td>
	</tr>
	<tr>
		<td>잔액 부족 · 한도 초과 · 출금동의 없음/만료 · 수취인 못 찾음</td>
		<td>**대화 응답** — `message`에 사용자 문구, `next`에 다음 행동</td>
	</tr>
	<tr>
		<td>인증 실패 · 권한 없음 · 요청 형식 오류 · 서버 오류</td>
		<td>**HTTP 에러**</td>
	</tr>
</table>

잔액 부족은 오류가 아니라 **대화의 한 갈래**다. 실패 문구는 서버가 이미 갖고 있으므로, 에러 코드만 주고 클라이언트가 문구를 만들면 문구가 두 곳으로 흩어진다.

#### 에러 응답 형식

```json
{
  "error": {
    "code": "REAUTH_REQUIRED",
    "message": "sensitive auth gate expired (last: 2026-09-06T14:02:11+09:00)",
    "detail": null
  }
}
```

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>타입</td>
		<td>필수</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`error.code`</td>
		<td>string (enum)</td>
		<td>Y</td>
		<td>아래 코드 표의 값. 클라이언트가 분기하는 유일한 키</td>
	</tr>
	<tr>
		<td>`error.message`</td>
		<td>string</td>
		<td>Y</td>
		<td>**개발자용.** 사용자에게 그대로 보여주지 않는다</td>
	</tr>
	<tr>
		<td>`error.detail`</td>
		<td>object \| array \| null</td>
		<td>Y (값은 null 가능)</td>
		<td>코드별 부가 정보. 예: `FIELDS_INCOMPLETE`는 덜 찬 필드 키 목록을 싣는다</td>
	</tr>
</table>

<callout icon="⚠️" color="yellow_bg">
	**`error.message`를 화면에 띄우면 안 된다.** 사용자 문구가 필요한 실패는 애초에 대화 응답으로 오기 때문에, 에러 상황에서 클라이언트는 자기 쪽 일반 문구를 쓴다 — **"지금은 잘 안 되네요. 잠시 후에 다시 해볼까요?"**
</callout>

BE 주의: 프레임워크가 기본으로 내보내는 401 응답도 이 형식으로 맞춘다. 안 하면 인증 실패만 응답 모양이 달라진다.

#### 에러 코드 전체

<table header-row="true" fit-page-width="true">
	<tr>
		<td>HTTP</td>
		<td>`code`</td>
		<td>언제</td>
		<td>클라이언트 동작</td>
	</tr>
	<tr>
		<td>400</td>
		<td>`VALIDATION_ERROR`</td>
		<td>필수 필드 누락 · 타입/형식 오류 · 범위 위반</td>
		<td>버그다. 일반 오류 문구</td>
	</tr>
	<tr>
		<td>400</td>
		<td>`FIELDS_INCOMPLETE`</td>
		<td>`complete` 호출 시 필수 필드가 덜 참. `detail`에 빈 키 목록</td>
		<td>덜 찬 필드로 포커스를 옮긴다</td>
	</tr>
	<tr>
		<td>401</td>
		<td>`TOKEN_EXPIRED`</td>
		<td>Access Token 만료</td>
		<td>**인터셉터**: 갱신 후 원 요청 자동 재시도 (1회)</td>
	</tr>
	<tr>
		<td>401</td>
		<td>`SESSION_EXPIRED`</td>
		<td>Refresh Token까지 만료</td>
		<td>`S-LOGIN`으로 강제 이동</td>
	</tr>
	<tr>
		<td>401</td>
		<td>`REAUTH_REQUIRED`</td>
		<td>민감정보 게이트 5분 초과</td>
		<td>**인터셉터**: `S-SENSITIVE-REAUTH` 표시 → `POST /auth/step-up` 성공 후 **원 요청 자동 재시도**</td>
	</tr>
	<tr>
		<td>401</td>
		<td>`DEVICE_NOT_REGISTERED`</td>
		<td>`X-Device-Id` 누락 또는 그 사용자의 기기가 아님</td>
		<td>`S-LOGIN`</td>
	</tr>
	<tr>
		<td>401</td>
		<td>`AUTH_FAILED`</td>
		<td>PIN · 생체 서명 · SMS 인증번호 · 티켓 검증 실패 또는 만료</td>
		<td>★ **재입력. 횟수 제한 없음** — 계정을 잠그지 않고 클라이언트도 세지 않는다. "번호가 맞지 않아요. 다시 눌러 주세요."</td>
	</tr>
	<tr>
		<td>403</td>
		<td>`CONSENT_REQUIRED`</td>
		<td>**계좌 등록 자체가 없음** — 대화를 이어갈 수 없는 경우에만</td>
		<td>`S-ACCOUNT-LINK-INTRO`</td>
	</tr>
	<tr>
		<td>404</td>
		<td>`NOT_FOUND`</td>
		<td>리소스 없음 (예약 초안 없음, 만료된 TTS 오디오 포함)</td>
		<td>일반 오류 문구. 초안 없음이면 `S-RESERVATION-LIST`로 유도</td>
	</tr>
	<tr>
		<td>409</td>
		<td>`SLOT_UNAVAILABLE`</td>
		<td>예약 확정·변경 순간 그 예약 슬롯이 만석</td>
		<td>`GET /reservations/draft` 재조회 → `S-RESERVATION-DETAIL` 재표시</td>
	</tr>
	<tr>
		<td>409</td>
		<td>`ACTION_ALREADY_COMPLETED`</td>
		<td>이미 끝난 action에 값 갱신·제출·도움 요청</td>
		<td>무시하고 현재 상태 재조회</td>
	</tr>
	<tr>
		<td>409</td>
		<td>`RESERVATION_ALREADY_CANCELLED`</td>
		<td>예약이 이미 취소·완료 상태인데 취소를 또 보냄 (`DELETE /reservations/{reservation_id}`)</td>
		<td>목록을 다시 조회한다 (`GET /reservations`)</td>
	</tr>
	<tr>
		<td>409</td>
		<td>`FAVORITE_ALIAS_DUPLICATE`</td>
		<td>`POST /favorites`에서 같은 별칭이 이미 있음</td>
		<td>별칭을 바꾸도록 안내</td>
	</tr>
	<tr>
		<td>502</td>
		<td>`UPSTREAM_ERROR`</td>
		<td>OpenAI · Typecast · SOLAPI · 오픈뱅킹 호출 실패</td>
		<td>일반 오류 문구</td>
	</tr>
	<tr>
		<td>504</td>
		<td>`UPSTREAM_TIMEOUT`</td>
		<td>위의 타임아웃</td>
		<td>일반 오류 문구</td>
	</tr>
	<tr>
		<td>500</td>
		<td>`INTERNAL_ERROR`</td>
		<td>그 외</td>
		<td>일반 오류 문구</td>
	</tr>
</table>

<callout icon="⚠️" color="yellow_bg">
	**`AUTH_FAILED`가 401인데 재시도가 무제한인 점에 주의한다.** PIN 잠금 정책을 두지 않으므로 이 코드는 계정을 잠그지 않는다. 클라이언트도 횟수를 세지 않고, 잠금 UI를 만들지 않는다. 모든 인증·입력 재시도가 무제한이라는 접근성 원칙에 예외를 두지 않기 위해서다.
</callout>

**출금동의 없음/만료는 이 표에 없다.** 대화 응답으로 처리한다("이 계좌는 보내기가 아직 안 되어 있어요. 지금 설정할까요?"). `CONSENT_REQUIRED`(403)는 **계좌 등록 자체가 없어** 대화를 이어갈 수 없을 때만 쓴다.

**공통 실패 코드는 3절의 각 엔드포인트에 반복해 적지 않는다.** 각 엔드포인트의 "에러 케이스" 표에는 그 엔드포인트에만 있는 것만 적는다.

### 1-10. 멱등성

돈이 움직이는 요청과 예약 확정은 **서버가 준 진행 식별자를 되돌려주는 것으로 멱등성을 얻는다.**

<table header-row="true" fit-page-width="true">
	<tr>
		<td>규칙</td>
		<td>내용</td>
	</tr>
	<tr>
		<td>키를 누가 만드나</td>
		<td>**서버.** 클라이언트가 UUID를 만들어 보내지 않는다</td>
	</tr>
	<tr>
		<td>클라이언트가 아는 값</td>
		<td>대화 응답의 `context.action_progress_id`, 예약 초안의 `step_progress_id`</td>
	</tr>
	<tr>
		<td>서버가 하는 일</td>
		<td>`action_progress_id`를 단계 진행 식별자(`progress_id`)로 **매핑**해 거래의 멱등성 키로 쓴다. 클라이언트는 단계 구조를 몰라도 된다</td>
	</tr>
	<tr>
		<td>구현</td>
		<td>실행 직전 거래 row를 `status=pending`으로 insert하고 멱등성 키에 **unique 제약**을 건다</td>
	</tr>
	<tr>
		<td>`X-Request-Id`와의 관계</td>
		<td>**무관하다.** 그것은 로그 상관용 추적 ID일 뿐이다</td>
	</tr>
</table>

같은 키로 재요청이 오면:

<table header-row="true" fit-page-width="true">
	<tr>
		<td>기존 거래 `status`</td>
		<td>처리</td>
	</tr>
	<tr>
		<td>`completed`</td>
		<td>실행하지 않고 **그 결과로 대화 응답을 재생성**한다</td>
	</tr>
	<tr>
		<td>`pending` / `unknown`</td>
		<td>실행하지 않고 조회로 확인 → 대기 문구를 돌려준다</td>
	</tr>
	<tr>
		<td>`failed`</td>
		<td>**새 단계로 재시작.** 같은 키로 다시 시도하지 않는다</td>
	</tr>
</table>

**클라이언트가 키를 들고 있어야 하는 이유**: 대화 세션이 서버 인메모리라, 서버가 "현재 대기 단계"에서 키를 유도하는 방식은 앱 재시작을 견디지 못한다. 실제 위험 시나리오가 정확히 **"PIN 인증 직후 네트워크가 끊겨 사용자가 다시 시도"**이므로, 클라이언트가 `action_progress_id`를 안전 저장소에 남겨두면 재시작 후 재시도에도 멱등성이 유지된다.

### 1-11. `failure_mode` — 실패를 동기 4xx로 줄지 대화 응답으로 줄지

`POST /actions/{action_progress_id}/complete`는 모든 action이 공유하는 하나의 엔드포인트다. 그런데 실패의 성격이 둘로 갈린다. 이 갈림을 요청 상황이 아니라 **`ACTION_MASTER.failure_mode`(action별 고정값)** 가 결정한다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>`failure_mode`</td>
		<td>해당 action</td>
		<td>실패 시</td>
		<td>성공 시</td>
	</tr>
	<tr>
		<td>`sync_4xx`</td>
		<td>`SELF_AUTH` · `PHONE_VERIFY`</td>
		<td>**동기 `401 AUTH_FAILED`** — 재시도 무제한</td>
		<td>`202` + 폴링</td>
	</tr>
	<tr>
		<td>`envelope`</td>
		<td>업무 단계 전부 · `PLACE_SEARCH`</td>
		<td>**대화 응답** (잔액 부족·한도 초과 등)</td>
		<td>`202` + 폴링</td>
	</tr>
</table>

`action_id`가 정해지면 응답 형태가 하나로 고정되므로 **"같은 엔드포인트가 상황에 따라 형태를 바꾸지 않는다"** 는 규칙이 지켜진다.

<callout icon="💡" color="blue_bg">
	**인증 실패만 동기 4xx인 이유**: 재시도가 무제한이라 실패 경로가 자주 돈다. 실패마다 LLM·TTS를 태우면 한 번 틀릴 때마다 2초가 걸리는데, 실패 문구는 고정 템플릿이라 생성이 필요 없다. 반대로 성공 후 다음 문구는 LLM·TTS를 거쳐야 하므로 폴링을 피할 수 없다.
</callout>

### 1-12. TTS 오디오 전달

<table header-row="true" fit-page-width="true">
	<tr>
		<td>항목</td>
		<td>값</td>
	</tr>
	<tr>
		<td>전달 방식</td>
		<td>**URL 참조** — base64 인라인이 아니다</td>
	</tr>
	<tr>
		<td>경로</td>
		<td>`GET /api/v1/media/tts/{audio_id}.mp3`</td>
	</tr>
	<tr>
		<td>포맷</td>
		<td>MP3</td>
	</tr>
	<tr>
		<td>인증</td>
		<td>**`Authorization` 헤더 필요** — 대화 내용이 음성으로 담겨 있어 공개 URL로 두지 않는다</td>
	</tr>
	<tr>
		<td>저장</td>
		<td>해커톤: 앱 컨테이너 로컬 파일시스템 (인스턴스 1개 고정 전제)</td>
	</tr>
	<tr>
		<td>수명</td>
		<td>**30분** 후 삭제. 만료 시 `404 NOT_FOUND`</td>
	</tr>
	<tr>
		<td>합성 실패 시</td>
		<td>`audio_url: null` → 클라이언트는 `message`만 말풍선으로 표시하고 **대화를 계속한다**</td>
	</tr>
</table>

<callout icon="⚠️" color="yellow_bg">
	**FE 주의**: 오디오 URL이 `Authorization`을 요구하므로 **요청 헤더를 지원하는 플레이어**를 써야 한다. 헤더 없이 URL만 넘기는 단순 재생 API로는 404가 아니라 401이 난다.
</callout>

**base64 인라인을 쓰지 않는 이유**: 대화 응답이 커져 폴링 응답이 무거워지고, 재생에 실패했을 때 다시 받을 방법이 없다. URL이면 실패한 오디오만 다시 요청할 수 있다.

---
## 2. 엔드포인트 한눈에 보기

엔드포인트는 아래 **48개**다. 모든 경로 앞에 `/api/v1`이 붙는다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>그룹</td>
		<td>개수</td>
		<td>계열</td>
		<td>담당 영역</td>
	</tr>
	<tr>
		<td>A. 인증 · 계정</td>
		<td>13</td>
		<td>리소스</td>
		<td>인증·금융</td>
	</tr>
	<tr>
		<td>B. 계좌 연동 · 조회</td>
		<td>9</td>
		<td>리소스</td>
		<td>인증·금융</td>
	</tr>
	<tr>
		<td>C. 대화</td>
		<td>3</td>
		<td>대화 응답</td>
		<td>대화·인지</td>
	</tr>
	<tr>
		<td>D. action 진행</td>
		<td>4</td>
		<td>혼합 (`failure_mode`가 결정)</td>
		<td>인증·금융 / 판정·방문</td>
	</tr>
	<tr>
		<td>E. 생활 일정</td>
		<td>4</td>
		<td>리소스</td>
		<td>판정·방문·일정</td>
	</tr>
	<tr>
		<td>F. 예약 · 지점</td>
		<td>7</td>
		<td>혼합</td>
		<td>판정·방문·일정</td>
	</tr>
	<tr>
		<td>G. 설정 · 기타 · 미디어</td>
		<td>8</td>
		<td>혼합</td>
		<td>인증·금융 / 대화(미디어)</td>
	</tr>
	<tr>
		<td>**합계**</td>
		<td>**48**</td>
		<td></td>
		<td></td>
	</tr>
</table>

인증 열의 표기는 이렇게 읽는다 — **없음**: `Authorization` 불필요(`X-Device-Id`는 항상 필수) / **토큰**: `Authorization` 필수 / **토큰+게이트**: 여기에 민감정보 게이트(5분)까지 걸린다.

### A. 인증 · 계정 〔리소스〕

<table header-row="true" fit-page-width="true">
	<tr>
		<td>#</td>
		<td>메서드</td>
		<td>경로</td>
		<td>이름</td>
		<td>인증</td>
		<td>호출하는 화면 · 흐름</td>
	</tr>
	<tr>
		<td>1</td>
		<td>POST</td>
		<td>`/auth/sms/send`</td>
		<td>인증번호 발송</td>
		<td>없음</td>
		<td>`S-LOGIN` · `S-SMS-VERIFY` — 가입·로그인·계좌연동</td>
	</tr>
	<tr>
		<td>2</td>
		<td>POST</td>
		<td>`/auth/sms/verify`</td>
		<td>인증번호 검증</td>
		<td>없음</td>
		<td>`S-SMS-VERIFY`</td>
	</tr>
	<tr>
		<td>3</td>
		<td>POST</td>
		<td>`/auth/signup`</td>
		<td>회원가입</td>
		<td>없음</td>
		<td>`S-SMS-VERIFY` 성공 후 (계정 없음)</td>
	</tr>
	<tr>
		<td>4</td>
		<td>POST</td>
		<td>`/auth/login/sms`</td>
		<td>새 기기 로그인</td>
		<td>없음</td>
		<td>`S-SMS-VERIFY` 성공 후 (계정 있음)</td>
	</tr>
	<tr>
		<td>5</td>
		<td>POST</td>
		<td>`/auth/credentials/pin`</td>
		<td>PIN 등록</td>
		<td>토큰</td>
		<td>`S-PIN-SETUP`</td>
	</tr>
	<tr>
		<td>6</td>
		<td>POST</td>
		<td>`/auth/credentials/biometric`</td>
		<td>생체 공개키 등록</td>
		<td>토큰</td>
		<td>`S-PIN-SETUP`</td>
	</tr>
	<tr>
		<td>7</td>
		<td>DELETE</td>
		<td>`/auth/credentials/biometric`</td>
		<td>생체 등록 해제</td>
		<td>토큰</td>
		<td>`S-SETTINGS`</td>
	</tr>
	<tr>
		<td>8</td>
		<td>POST</td>
		<td>`/auth/login/pin`</td>
		<td>PIN 로그인</td>
		<td>토큰</td>
		<td>`S-LOGIN`</td>
	</tr>
	<tr>
		<td>9</td>
		<td>POST</td>
		<td>`/auth/biometric/challenges`</td>
		<td>생체 challenge 발급 (로그인·재인증·SELF_AUTH 공용, `purpose`로 구분)</td>
		<td>토큰</td>
		<td>`S-LOGIN` (생체 로그인 첫 단계) · `S-SENSITIVE-REAUTH` · `SELF_AUTH`</td>
	</tr>
	<tr>
		<td>10</td>
		<td>POST</td>
		<td>`/auth/login/biometric`</td>
		<td>생체 로그인</td>
		<td>토큰</td>
		<td>`S-LOGIN` (생체 로그인 둘째 단계)</td>
	</tr>
	<tr>
		<td>11</td>
		<td>POST</td>
		<td>`/auth/token/refresh`</td>
		<td>토큰 갱신</td>
		<td>없음</td>
		<td>인터셉터 — `401 TOKEN_EXPIRED` 발생 시</td>
	</tr>
	<tr>
		<td>12</td>
		<td>POST</td>
		<td>`/auth/logout`</td>
		<td>로그아웃</td>
		<td>토큰</td>
		<td>`S-LOGOUT-CONFIRM`</td>
	</tr>
	<tr>
		<td>13</td>
		<td>POST</td>
		<td>`/auth/step-up`</td>
		<td>민감정보 게이트 재인증</td>
		<td>토큰</td>
		<td>`S-SENSITIVE-REAUTH` — 인터셉터 경로와 대화 경로 양쪽</td>
	</tr>
</table>

### B. 계좌 연동 · 조회 〔리소스〕

<table header-row="true" fit-page-width="true">
	<tr>
		<td>#</td>
		<td>메서드</td>
		<td>경로</td>
		<td>이름</td>
		<td>인증</td>
		<td>호출하는 화면 · 흐름</td>
	</tr>
	<tr>
		<td>14</td>
		<td>GET</td>
		<td>`/accounts/linkable`</td>
		<td>연동 가능 계좌 목록</td>
		<td>토큰</td>
		<td>`S-ACCOUNT-LIST`</td>
	</tr>
	<tr>
		<td>15</td>
		<td>POST</td>
		<td>`/accounts/link`</td>
		<td>계좌 등록 + 출금동의</td>
		<td>토큰</td>
		<td>`S-ACCOUNT-LIST`</td>
	</tr>
	<tr>
		<td>16</td>
		<td>POST</td>
		<td>`/accounts/consents/transfer`</td>
		<td>출금동의 재동의</td>
		<td>토큰</td>
		<td>`S-REAUTH-NOTICE`</td>
	</tr>
	<tr>
		<td>17</td>
		<td>GET</td>
		<td>`/accounts/consents`</td>
		<td>동의 상태 조회</td>
		<td>토큰</td>
		<td>`S-SETTINGS` · 송금 전 서버 검증의 참고값</td>
	</tr>
	<tr>
		<td>18</td>
		<td>GET</td>
		<td>`/accounts`</td>
		<td>계좌 목록·잔액</td>
		<td>토큰+게이트</td>
		<td>`S-INQUIRY-RESULT` 직접 조회 · `S-ACCOUNT-LIST`</td>
	</tr>
	<tr>
		<td>19</td>
		<td>GET</td>
		<td>`/accounts/{account_id}/transactions`</td>
		<td>계좌 거래내역</td>
		<td>토큰+게이트</td>
		<td>`S-INQUIRY-RESULT`</td>
	</tr>
	<tr>
		<td>20</td>
		<td>GET</td>
		<td>`/cards`</td>
		<td>카드 목록·이달 사용액</td>
		<td>토큰+게이트</td>
		<td>`S-INQUIRY-RESULT`</td>
	</tr>
	<tr>
		<td>21</td>
		<td>GET</td>
		<td>`/cards/{card_id}/transactions`</td>
		<td>카드 이용내역</td>
		<td>토큰+게이트</td>
		<td>`S-INQUIRY-RESULT`</td>
	</tr>
	<tr>
		<td>22</td>
		<td>GET</td>
		<td>`/insurances`</td>
		<td>보험 가입현황</td>
		<td>토큰+게이트</td>
		<td>`S-INQUIRY-RESULT`</td>
	</tr>
</table>

### C. 대화 〔대화 응답〕

<table header-row="true" fit-page-width="true">
	<tr>
		<td>#</td>
		<td>메서드</td>
		<td>경로</td>
		<td>이름</td>
		<td>인증</td>
		<td>호출하는 화면 · 흐름</td>
	</tr>
	<tr>
		<td>23</td>
		<td>POST</td>
		<td>`/conversations/messages`</td>
		<td>발화 전송</td>
		<td>토큰</td>
		<td>대화 화면 전체 · `S-CHANNEL-SWITCH-SUGGEST`의 선택 결과</td>
	</tr>
	<tr>
		<td>24</td>
		<td>GET</td>
		<td>`/conversations/messages/{request_id}`</td>
		<td>응답 폴링</td>
		<td>토큰</td>
		<td>`202`를 받은 모든 요청의 뒤처리</td>
	</tr>
	<tr>
		<td>25</td>
		<td>POST</td>
		<td>`/conversations/{session_id}/end`</td>
		<td>세션 종료</td>
		<td>토큰</td>
		<td>"그만" 발화 · 홈으로 나가기</td>
	</tr>
</table>

### D. action 진행 — 통합 엔드포인트

<table header-row="true" fit-page-width="true">
	<tr>
		<td>#</td>
		<td>메서드</td>
		<td>경로</td>
		<td>이름</td>
		<td>인증</td>
		<td>호출하는 화면 · 흐름</td>
	</tr>
	<tr>
		<td>26</td>
		<td>GET</td>
		<td>`/actions/{action_progress_id}`</td>
		<td>action 상태 조회 〔리소스〕</td>
		<td>토큰</td>
		<td>`S-TASK-SLOT` 재진입 · 앱 재시작 후 프리필 복원</td>
	</tr>
	<tr>
		<td>27</td>
		<td>PATCH</td>
		<td>`/actions/{action_progress_id}/fields`</td>
		<td>필드 값 갱신 〔리소스〕</td>
		<td>토큰</td>
		<td>`S-TASK-SLOT` — 화면에서 값을 고칠 때마다</td>
	</tr>
	<tr>
		<td>28</td>
		<td>POST</td>
		<td>`/actions/{action_progress_id}/complete`</td>
		<td>제출 〔`failure_mode`에 따름〕</td>
		<td>토큰</td>
		<td>`S-TASK-SLOT` 제출 · `S-EXEC-CONFIRM` PIN · `S-SMS-VERIFY` · `S-BRANCH-SELECT`</td>
	</tr>
	<tr>
		<td>29</td>
		<td>POST</td>
		<td>`/actions/{action_progress_id}/help`</td>
		<td>도움 요청 〔대화 응답〕</td>
		<td>토큰</td>
		<td>`S-TASK-SLOT`의 "잘 모르겠어요" 버튼</td>
	</tr>
</table>

### E. 생활 일정 〔리소스〕

<table header-row="true" fit-page-width="true">
	<tr>
		<td>#</td>
		<td>메서드</td>
		<td>경로</td>
		<td>이름</td>
		<td>인증</td>
		<td>호출하는 화면 · 흐름</td>
	</tr>
	<tr>
		<td>30</td>
		<td>GET</td>
		<td>`/schedules`</td>
		<td>일정 목록</td>
		<td>토큰</td>
		<td>`S-HOME-SENIOR` · `S-SCHEDULE-LIST`</td>
	</tr>
	<tr>
		<td>31</td>
		<td>GET</td>
		<td>`/schedules/{schedule_id}`</td>
		<td>일정 상세</td>
		<td>토큰</td>
		<td>`S-SCHEDULE-DETAIL` · 알림 탭 딥링크</td>
	</tr>
	<tr>
		<td>32</td>
		<td>PATCH</td>
		<td>`/schedules/{schedule_id}`</td>
		<td>일정 수정</td>
		<td>토큰</td>
		<td>`S-SCHEDULE-DETAIL`</td>
	</tr>
	<tr>
		<td>33</td>
		<td>DELETE</td>
		<td>`/schedules/{schedule_id}`</td>
		<td>일정 삭제</td>
		<td>토큰</td>
		<td>`S-SCHEDULE-DETAIL`</td>
	</tr>
</table>

### F. 예약 · 지점

<table header-row="true" fit-page-width="true">
	<tr>
		<td>#</td>
		<td>메서드</td>
		<td>경로</td>
		<td>이름</td>
		<td>인증</td>
		<td>호출하는 화면 · 흐름</td>
	</tr>
	<tr>
		<td>34</td>
		<td>GET</td>
		<td>`/reservations/draft`</td>
		<td>예약 초안 조회 〔리소스〕</td>
		<td>토큰</td>
		<td>`S-RESERVATION-DETAIL` · `409 SLOT_UNAVAILABLE` 후 재조회</td>
	</tr>
	<tr>
		<td>35</td>
		<td>PATCH</td>
		<td>`/reservations/draft`</td>
		<td>초안 지점/시각 변경 〔리소스〕</td>
		<td>토큰</td>
		<td>`S-BRANCH-SELECT` · `S-SLOT-SELECT` 선택 결과</td>
	</tr>
	<tr>
		<td>36</td>
		<td>POST</td>
		<td>`/reservations`</td>
		<td>예약 확정 신청 〔대화 응답〕</td>
		<td>토큰</td>
		<td>`S-RESERVATION-DETAIL`의 "이대로 예약 신청"</td>
	</tr>
	<tr>
		<td>37</td>
		<td>GET</td>
		<td>`/reservations`</td>
		<td>예약 목록 〔리소스〕</td>
		<td>토큰</td>
		<td>`S-HOME-SENIOR` · `S-RESERVATION-LIST`</td>
	</tr>
	<tr>
		<td>38</td>
		<td>DELETE</td>
		<td>`/reservations/{reservation_id}`</td>
		<td>예약 취소 〔대화 응답〕</td>
		<td>토큰</td>
		<td>`S-RESERVATION-LIST`</td>
	</tr>
	<tr>
		<td>39</td>
		<td>GET</td>
		<td>`/branches`</td>
		<td>지점 목록 〔리소스〕</td>
		<td>토큰</td>
		<td>`S-BRANCH-SELECT`</td>
	</tr>
	<tr>
		<td>40</td>
		<td>GET</td>
		<td>`/branches/{org_id}/slots`</td>
		<td>예약 슬롯 목록 〔리소스〕</td>
		<td>토큰</td>
		<td>`S-SLOT-SELECT`</td>
	</tr>
</table>

### G. 설정 · 기타 · 미디어

<table header-row="true" fit-page-width="true">
	<tr>
		<td>#</td>
		<td>메서드</td>
		<td>경로</td>
		<td>이름</td>
		<td>인증</td>
		<td>호출하는 화면 · 흐름</td>
	</tr>
	<tr>
		<td>41</td>
		<td>GET</td>
		<td>`/favorites`</td>
		<td>즐겨찾는 수취인 목록 〔리소스〕</td>
		<td>토큰</td>
		<td>`S-FAVORITE-MANAGE`</td>
	</tr>
	<tr>
		<td>42</td>
		<td>POST</td>
		<td>`/favorites`</td>
		<td>수취인 추가 〔리소스〕</td>
		<td>토큰</td>
		<td>`S-FAVORITE-MANAGE`</td>
	</tr>
	<tr>
		<td>43</td>
		<td>DELETE</td>
		<td>`/favorites/{favorite_id}`</td>
		<td>수취인 삭제 〔리소스〕</td>
		<td>토큰</td>
		<td>`S-FAVORITE-MANAGE`</td>
	</tr>
	<tr>
		<td>44</td>
		<td>GET</td>
		<td>`/autotransfers`</td>
		<td>자동이체 규칙 목록 〔리소스〕</td>
		<td>토큰</td>
		<td>`S-SETTINGS` 하위 목록</td>
	</tr>
	<tr>
		<td>45</td>
		<td>DELETE</td>
		<td>`/autotransfers/{rule_id}`</td>
		<td>자동이체 해지 〔대화 응답〕</td>
		<td>토큰</td>
		<td>자동이체 목록 화면</td>
	</tr>
	<tr>
		<td>46</td>
		<td>PUT</td>
		<td>`/accounts/representative`</td>
		<td>대표 계좌 지정 〔리소스〕</td>
		<td>토큰</td>
		<td>`S-ACCOUNT-LIST`</td>
	</tr>
	<tr>
		<td>47</td>
		<td>POST</td>
		<td>`/devices/fcm-token`</td>
		<td>푸시 토큰 등록·갱신 〔리소스〕</td>
		<td>토큰</td>
		<td>앱 시작 시 · 토큰 갱신 콜백</td>
	</tr>
	<tr>
		<td>48</td>
		<td>GET</td>
		<td>`/media/tts/{audio_id}.mp3`</td>
		<td>TTS 오디오 〔바이너리〕</td>
		<td>토큰</td>
		<td>대화 응답의 `audio_url` 재생</td>
	</tr>
</table>

<callout icon="⚠️" color="yellow_bg">
	**여기 없는 것은 없다.** 세션 시작(`POST /conversations`), 일정 등록, 자동이체 등록·변경, 인터페이스별 결과 반환 경로는 **의도적으로 두지 않았다.** 각각의 이유는 해당 엔드포인트 상세와 7절 설계 근거에 적었다.
</callout>

---
## 3. 엔드포인트 상세

각 절은 **한 줄 설명 → 언제 호출되는지 → 인증·헤더 → 파라미터 → 요청 → 응답 → 에러 → 비고** 순서로 읽는다. 1절의 공통 실패 코드(`401 TOKEN_EXPIRED`, `500 INTERNAL_ERROR` 등)는 각 항목에 반복하지 않는다.

### A. 인증 · 계정

#### A-1. `POST /auth/sms/send` — 인증번호 발송

전화번호로 6자리 인증번호를 문자로 보낸다.

- **언제**: `S-LOGIN`에서 "다른 방법으로 로그인"/"회원가입" 탭 → `S-SMS-VERIFY` 진입 시, 그리고 `S-SMS-VERIFY`의 "다시 보내기" 탭 시.
- **인증**: `Authorization` 불필요. `X-Device-Id` 필수.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>타입</td>
		<td>필수</td>
		<td>제약</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`phone_number`</td>
		<td>string</td>
		<td>Y</td>
		<td>하이픈 없는 숫자 문자열</td>
		<td>인증번호를 받을 번호</td>
	</tr>
	<tr>
		<td>`purpose`</td>
		<td>enum</td>
		<td>Y</td>
		<td>`signup` \| `login` \| `account_link`</td>
		<td>이 인증이 무엇을 위한 것인지. 발급될 티켓의 용도를 고정한다</td>
	</tr>
</table>

```jsonc
// 요청
{ "phone_number": "01012345678",
  "purpose": "signup" }              // "signup" | "login" | "account_link"

// 200
{ "sent_at": "2026-09-06T14:02:11+09:00",
  "expires_in": 180,
  "resend_after_sec": 30 }
```

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>타입</td>
		<td>필수</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`sent_at`</td>
		<td>string (ISO 8601)</td>
		<td>Y</td>
		<td>발송 시각</td>
	</tr>
	<tr>
		<td>`expires_in`</td>
		<td>integer (초)</td>
		<td>Y</td>
		<td>인증번호 유효시간. **180초(3분)**</td>
	</tr>
	<tr>
		<td>`resend_after_sec`</td>
		<td>integer (초)</td>
		<td>Y</td>
		<td>재발송 버튼을 다시 누를 수 있게 되기까지. **30초**</td>
	</tr>
</table>

<table header-row="true" fit-page-width="true">
	<tr>
		<td>에러</td>
		<td>언제</td>
	</tr>
	<tr>
		<td>`400 VALIDATION_ERROR`</td>
		<td>번호 형식 오류</td>
	</tr>
	<tr>
		<td>`502 UPSTREAM_ERROR`</td>
		<td>SMS 발송 실패</td>
	</tr>
</table>

<callout icon="⚠️" color="yellow_bg">
	**인증번호는 서버가 만들고 서버가 검증한다.** 외부 SMS 서비스는 문자를 전달하는 채널일 뿐 인증번호 생성·검증 기능을 제공하지 않는다 — 코드 생성·3분 보관·비교가 전부 우리 서버 몫이다.
</callout>

#### A-2. `POST /auth/sms/verify` — 인증번호 검증

받은 인증번호를 확인하고 **단기 티켓**을 발급한다.

- **언제**: `S-SMS-VERIFY`에서 6자리를 다 입력했을 때.
- **인증**: `Authorization` 불필요. `X-Device-Id` 필수.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>타입</td>
		<td>필수</td>
		<td>제약</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`phone_number`</td>
		<td>string</td>
		<td>Y</td>
		<td>A-1과 같은 값</td>
		<td>인증번호를 받은 번호</td>
	</tr>
	<tr>
		<td>`code`</td>
		<td>string</td>
		<td>Y</td>
		<td>6자리 숫자 문자열</td>
		<td>사용자가 입력한 인증번호</td>
	</tr>
	<tr>
		<td>`purpose`</td>
		<td>enum</td>
		<td>Y</td>
		<td>`signup` \| `login` \| `account_link`</td>
		<td>A-1에서 보낸 값과 같아야 한다</td>
	</tr>
</table>

```jsonc
// 요청
{ "phone_number": "01012345678", "code": "483920", "purpose": "signup" }

// 200
{ "ticket": "tk_...",              // 가입/로그인/계좌연동에 쓰는 단기 티켓
  "expires_in": 300,
  "account_exists": false }        // S-LOGIN에서 어느 화면으로 보낼지 판단
```

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>타입</td>
		<td>필수</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`ticket`</td>
		<td>string</td>
		<td>Y</td>
		<td>다음 요청(가입·로그인·계좌연동)에 그대로 싣는 단기 티켓</td>
	</tr>
	<tr>
		<td>`expires_in`</td>
		<td>integer (초)</td>
		<td>Y</td>
		<td>티켓 유효시간. **300초**</td>
	</tr>
	<tr>
		<td>`account_exists`</td>
		<td>boolean</td>
		<td>Y</td>
		<td>이 번호로 가입된 계정이 있는지. `true`면 `POST /auth/login/sms`, `false`면 `POST /auth/signup`으로 간다</td>
	</tr>
</table>

<table header-row="true" fit-page-width="true">
	<tr>
		<td>에러</td>
		<td>언제</td>
	</tr>
	<tr>
		<td>`401 AUTH_FAILED`</td>
		<td>코드 불일치 또는 3분 만료 — **재시도 횟수 제한 없음**</td>
	</tr>
</table>

<callout icon="💡" color="blue_bg">
	**티켓을 두는 이유**: SMS 검증과 가입/로그인은 별개 요청인데, 그 사이에 "이 번호는 방금 확인됐다"를 이어줄 것이 필요하다. 전화번호를 다시 보내게 하면 **검증을 건너뛴 가입**이 가능해진다.
</callout>

#### A-3. `POST /auth/signup` — 회원가입

티켓과 `S-SIGNUP`에서 받은 프로필(이름·거주지역)로 계정을 만들고 로그인 토큰을 발급한다. 역할 선택 화면은 없다.

- **언제**: `S-SMS-VERIFY` 성공 + `account_exists: false`.
- **인증**: `Authorization` 불필요. `X-Device-Id` 필수.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>타입</td>
		<td>필수</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`ticket`</td>
		<td>string</td>
		<td>Y</td>
		<td>A-2에서 받은 티켓 (`purpose: "signup"`)</td>
	</tr>
	<tr>
		<td>`name`</td>
		<td>string</td>
		<td>Y</td>
		<td>`S-SIGNUP` ①에서 받은 이름. `USER.name`으로 저장한다 — 이음이 사용자를 부를 때 쓴다</td>
	</tr>
	<tr>
		<td>`home_address`</td>
		<td>string</td>
		<td>Y</td>
		<td>`S-SIGNUP` ②에서 받은 거주지역 (시·도 + 시·군·구 + 읍·면·동을 공백으로 이은 한 문자열). `ADDRESS.address_text`로 저장하고 `USER.home_address_id`로 잇는다</td>
	</tr>
</table>

셋 다 필수다 — 하나라도 비면 `400 VALIDATION_ERROR`. 좌표(`lat`·`lng`)는 가입 요청에 넣지 않는다.
주소·일정·방문 기능에서 별도로 확정한다.

```jsonc
// 요청
{ "ticket": "tk_...", "name": "홍길동",
  "home_address": "경상북도 울진군 울진읍" }

// 201
{ "user_id": "us_...",
  "access_token": "...", "refresh_token": "...",
  "access_expires_in": 1800,
  "next_step": "PIN_SETUP" }       // 클라이언트는 S-PIN-SETUP으로
```

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>타입</td>
		<td>필수</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`user_id`</td>
		<td>string</td>
		<td>Y</td>
		<td>생성된 사용자 식별자</td>
	</tr>
	<tr>
		<td>`access_token`</td>
		<td>string</td>
		<td>Y</td>
		<td>이후 요청의 `Authorization`에 싣는다</td>
	</tr>
	<tr>
		<td>`refresh_token`</td>
		<td>string</td>
		<td>Y</td>
		<td>안전 저장소에 보관. 14일</td>
	</tr>
	<tr>
		<td>`access_expires_in`</td>
		<td>integer (초)</td>
		<td>Y</td>
		<td>`1800` (30분)</td>
	</tr>
	<tr>
		<td>`next_step`</td>
		<td>string</td>
		<td>Y</td>
		<td>`"PIN_SETUP"` — 다음에 인증수단을 등록해야 한다는 뜻</td>
	</tr>
</table>

<table header-row="true" fit-page-width="true">
	<tr>
		<td>에러</td>
		<td>언제</td>
	</tr>
	<tr>
		<td>`401 AUTH_FAILED`</td>
		<td>티켓 만료·불일치</td>
	</tr>
	<tr>
		<td>`400 VALIDATION_ERROR`</td>
		<td>이미 가입된 번호 — `account_exists`가 A-2에서 이미 내려가므로 정상 흐름에서는 발생하지 않는다</td>
	</tr>
</table>

**비고**: 응답은 `201 Created`다. 부수효과로 사용자 row와 로그인 세션이 생긴다.

#### A-4. `POST /auth/login/sms` — 새 기기 로그인

기존 계정을 새 기기에서 여는 경로. 그 기기에는 인증수단이 없으므로 등록을 유도한다.

- **언제**: `S-SMS-VERIFY` 성공 + `account_exists: true`.
- **인증**: `Authorization` 불필요. `X-Device-Id` 필수.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>타입</td>
		<td>필수</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`ticket`</td>
		<td>string</td>
		<td>Y</td>
		<td>A-2에서 받은 티켓 (`purpose: "login"`)</td>
	</tr>
</table>

```jsonc
// 요청
{ "ticket": "tk_..." }

// 200
{ "access_token": "...", "refresh_token": "...", "access_expires_in": 1800,
  "next_step": "PIN_SETUP",        // 이 기기에 credential이 없으므로 등록 유도
  "account_linked": true }         // false면 S-ACCOUNT-LINK-INTRO로
```

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>타입</td>
		<td>필수</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`access_token` · `refresh_token` · `access_expires_in`</td>
		<td>string · string · integer</td>
		<td>Y</td>
		<td>A-3과 같다</td>
	</tr>
	<tr>
		<td>`next_step`</td>
		<td>string</td>
		<td>Y</td>
		<td>`"PIN_SETUP"` — 이 기기에 인증수단이 없다</td>
	</tr>
	<tr>
		<td>`account_linked`</td>
		<td>boolean</td>
		<td>Y</td>
		<td>연동된 계좌가 있는지. `false`면 인증수단 등록 후 `S-ACCOUNT-LINK-INTRO`로 보낸다</td>
	</tr>
</table>

#### A-5. `POST /auth/credentials/pin` — PIN 등록

4자리 PIN을 등록한다. 서버가 해시로 저장한다.

- **언제**: `S-PIN-SETUP`.
- **인증**: 토큰 필요.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>타입</td>
		<td>필수</td>
		<td>제약</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`pin`</td>
		<td>string</td>
		<td>Y</td>
		<td>숫자 4자리</td>
		<td>원문으로 전송되고 **서버가 해시로 저장**한다. 평문은 저장되지 않는다</td>
	</tr>
</table>

```jsonc
// 요청
{ "pin": "1234" }                  // 4자리. 서버가 해시 저장

// 201
{ "credential_id": "cr_...", "credential_type": "PIN", "created_at": "..." }
```

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>타입</td>
		<td>필수</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`credential_id`</td>
		<td>string</td>
		<td>Y</td>
		<td>등록된 인증수단 식별자</td>
	</tr>
	<tr>
		<td>`credential_type`</td>
		<td>enum</td>
		<td>Y</td>
		<td>`PIN` \| `BIOMETRIC` — 여기서는 항상 `PIN`</td>
	</tr>
	<tr>
		<td>`created_at`</td>
		<td>string (ISO 8601)</td>
		<td>Y</td>
		<td>등록 시각</td>
	</tr>
</table>

**비고**: 인증수단은 **기기 단위**다. 같은 계정이라도 다른 기기에서는 다시 등록해야 한다.

#### A-6. `POST /auth/credentials/biometric` — 생체 공개키 등록

기기에서 만든 키페어의 **공개키만** 서버에 올린다.

- **언제**: `S-PIN-SETUP`에서 "지문/얼굴로도 열기"를 켰을 때.
- **인증**: 토큰 필요.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>타입</td>
		<td>필수</td>
		<td>제약</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`public_key`</td>
		<td>string</td>
		<td>Y</td>
		<td>Base64 인코딩된 공개키</td>
		<td>기기가 만든 키페어의 공개키</td>
	</tr>
	<tr>
		<td>`algorithm`</td>
		<td>string</td>
		<td>Y</td>
		<td>예: `"ES256"`</td>
		<td>서명 알고리즘</td>
	</tr>
</table>

```jsonc
// 요청
{ "public_key": "MFkwEwYHKoZIzj0CAQ...", "algorithm": "ES256" }

// 201
{ "credential_id": "cr_...", "credential_type": "BIOMETRIC", "algorithm": "ES256", "created_at": "..." }
```

응답 필드는 A-5와 같고 `credential_type`이 `BIOMETRIC`이다. `algorithm`은 PIN 등록 응답(A-5)에는 없다.

<callout icon="⚠️" color="yellow_bg">
	**원시 생체정보나 매칭 결과는 서버로 오지 않는다.** 지문·얼굴 데이터는 기기를 떠나지 않고, 서버가 받는 것은 공개키와 그 공개키로 검증할 서명뿐이다.
</callout>

<callout icon="💡" color="blue_bg">
	**생체 서명 인코딩 규칙** — Android Keystore(앱) ↔ 서버(Java)가 같은 바이트를 검증하도록 고정한다.
	<empty-block/>
	· 알고리즘·곡선: `ES256` / P-256(`secp256r1`), 서버 검증은 `SHA256withECDSA`
	· `public_key`: X.509 SubjectPublicKeyInfo(DER) → Base64URL(패딩 없음)
	· `challenge`(A-9): `SecureRandom` 32바이트 원본 → Base64URL(패딩 없음)로 응답에 실림
	· **서명 대상은 challenge를 Base64URL로 디코딩한 원본 바이트다** — 문자열을 그대로 UTF-8로 서명하면 검증이 실패한다
	· `signature`: DER ASN.1 ECDSA → Base64URL(패딩 없음)
	· 개인키는 Android Keystore 안에서 생성하고 밖으로 반출하지 않는다(서명마다 생체인증 요구)
</callout>

<callout icon="🧪" color="gray_bg">
	**목표는 실제 서명 검증이다 — 등록 여부만 확인하던 이전 축소안을 대체한다.** 서버는 challenge를 발급·60초·1회용으로 관리하고 등록된 공개키로 서명을 검증한다. **다만 앱 쪽 Android Keystore 서명 구현(키 생성·`BiometricPrompt.CryptoObject`·DER 서명)은 아직 안 붙었다** — FE 이슈 [ieum-mobile-app#16](https://github.com/kb-algorithm-study/ieum-mobile-app/issues/16)에서 이어간다. 그때까지 **시연은 PIN 경로를 권장한다.**
</callout>

#### A-7. `DELETE /auth/credentials/biometric` — 생체 등록 해제

이 기기의 생체 인증수단을 지운다.

- **언제**: `S-SETTINGS`.
- **인증**: 토큰 필요.
- **요청 본문**: 없음.
- **응답**: `204 No Content`.

**비고**: PIN은 지울 수 없다. 로그인·업무 인증의 기본 경로이기 때문이다.

#### A-8. `POST /auth/login/pin` — PIN 로그인

- **언제**: `S-LOGIN`에서 PIN 입력.
- **인증**: 1-5의 표 참고 (아래 비고).

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>타입</td>
		<td>필수</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`pin`</td>
		<td>string</td>
		<td>Y</td>
		<td>숫자 4자리</td>
	</tr>
</table>

```jsonc
// 요청
{ "pin": "1234" }

// 200
{ "access_token": "...", "refresh_token": "...", "access_expires_in": 1800,
  "account_linked": true }
```

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>타입</td>
		<td>필수</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`access_token` · `refresh_token` · `access_expires_in`</td>
		<td>string · string · integer</td>
		<td>Y</td>
		<td>새 로그인 세션</td>
	</tr>
	<tr>
		<td>`account_linked`</td>
		<td>boolean</td>
		<td>Y</td>
		<td>`false`면 `S-ACCOUNT-LINK-INTRO`로 보낸다</td>
	</tr>
</table>

<table header-row="true" fit-page-width="true">
	<tr>
		<td>에러</td>
		<td>언제</td>
	</tr>
	<tr>
		<td>`401 AUTH_FAILED`</td>
		<td>PIN 불일치 — **횟수 제한 없이 재입력.** 계정을 잠그지 않는다</td>
	</tr>
</table>

#### A-9. `POST /auth/biometric/challenges` — 생체 challenge 발급 (공용)

서명할 난수를 받는다. 로그인 첫 단계·민감정보 재인증(A-13)·`SELF_AUTH`가 `purpose`로만
갈리는 같은 엔드포인트를 쓴다 — 발급 로직이 셋 다 같아서 나누지 않았다.

- **언제**: `S-LOGIN`에서 생체 버튼을 눌렀을 때(그 외 두 경로는 A-13·`SELF_AUTH` 참고), OS 생체 프롬프트를 띄우기 직전.

```jsonc
// 요청
{ "purpose": "LOGIN" }
// 200
{ "challenge_id": "ch_...", "challenge": "Base64URL 32바이트", "expires_in": 60 }
```

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>타입</td>
		<td>필수</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`purpose`</td>
		<td>enum</td>
		<td>Y</td>
		<td>`LOGIN` \| `STEP_UP` \| `SELF_AUTH`</td>
	</tr>
	<tr>
		<td>`challenge_id`</td>
		<td>string</td>
		<td>Y</td>
		<td>A-10·A-13에 그대로 되돌려주는 식별자</td>
	</tr>
	<tr>
		<td>`challenge`</td>
		<td>string</td>
		<td>Y</td>
		<td>기기 개인키로 서명할 원본(Base64URL, 패딩 없음)</td>
	</tr>
	<tr>
		<td>`expires_in`</td>
		<td>integer (초)</td>
		<td>Y</td>
		<td>**60초, 1회용.** 넘기거나 이미 썼으면 다시 발급받는다</td>
	</tr>
</table>

#### A-10. `POST /auth/login/biometric` — 생체 로그인

challenge에 대한 서명을 보내 로그인한다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>타입</td>
		<td>필수</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`challenge_id`</td>
		<td>string</td>
		<td>Y</td>
		<td>A-9에서 받은 값</td>
	</tr>
	<tr>
		<td>`signature`</td>
		<td>string</td>
		<td>Y</td>
		<td>기기 개인키로 만든 서명 (DER ASN.1 ECDSA, Base64URL)</td>
	</tr>
</table>

```jsonc
// 요청
{ "challenge_id": "ch_...", "signature": "MEUCIQD..." }

// 200  — /auth/login/pin과 동일한 본문
```

응답 필드는 A-8과 완전히 같다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>에러</td>
		<td>언제</td>
	</tr>
	<tr>
		<td>`401 AUTH_FAILED`</td>
		<td>서명 검증 실패 또는 challenge 만료 — 재시도 무제한</td>
	</tr>
</table>

#### A-11. `POST /auth/token/refresh` — 토큰 갱신

Access Token이 만료됐을 때 새로 받는다. **인터셉터가 자동으로 호출한다.**

- **인증**: `Authorization` 불필요 — `refresh_token`이 인증 수단이다. `X-Device-Id`는 필수.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>타입</td>
		<td>필수</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`refresh_token`</td>
		<td>string</td>
		<td>Y</td>
		<td>안전 저장소에 보관 중인 값</td>
	</tr>
</table>

```jsonc
// 요청  (Authorization 불필요 — refresh_token으로 인증)
{ "refresh_token": "..." }

// 200  — rotation: 새 refresh_token 발급 + 이전 것 무효화
{ "access_token": "...", "refresh_token": "...", "access_expires_in": 1800 }
```

<table header-row="true" fit-page-width="true">
	<tr>
		<td>에러</td>
		<td>언제</td>
	</tr>
	<tr>
		<td>`401 SESSION_EXPIRED`</td>
		<td>Refresh Token까지 만료 또는 무효화됨 → `S-LOGIN`</td>
	</tr>
</table>

<callout icon="⚠️" color="yellow_bg">
	**rotation이므로 응답의 새 `refresh_token`을 반드시 저장해야 한다.** 이전 것은 이 시점에 무효화된다. 저장을 빠뜨리면 다음 갱신에서 `SESSION_EXPIRED`가 나고 사용자가 로그아웃된다. 그리고 **갱신 후 재시도는 1회만** 한다 — 그래도 실패하면 `S-LOGIN`으로 보낸다(무한 재시도 방지).
</callout>

#### A-12. `POST /auth/logout` — 로그아웃

- **언제**: `S-LOGOUT-CONFIRM`에서 확인.
- **요청 본문**: 없음.
- **응답**: `204 No Content`.

**비고**: 서버가 로그인 세션을 무효화(`revoked_at` 기록)한다. 클라이언트는 저장된 토큰을 지운다. `X-Device-Id`와 등록된 인증수단은 남는다 — 다시 로그인할 때 PIN을 그대로 쓴다.

#### A-13. `POST /auth/step-up` — 민감정보 게이트 재인증

5분이 지나 잠긴 민감정보 게이트를 다시 연다. **돈을 움직이지 않는다.**

- **언제**: `S-SENSITIVE-REAUTH`. 두 경로로 뜬다 — (a) 인터셉터가 `401 REAUTH_REQUIRED`를 받았을 때, (b) 대화 응답이 `next{kind:"state", id:"REAUTH_REQUIRED"}`를 보냈을 때.
- **인증**: 토큰 필요.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>타입</td>
		<td>필수</td>
		<td>제약</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`method`</td>
		<td>enum</td>
		<td>Y</td>
		<td>`PIN` \| `BIOMETRIC`</td>
		<td>어느 수단으로 확인했는지</td>
	</tr>
	<tr>
		<td>`pin`</td>
		<td>string</td>
		<td>`method == "PIN"`일 때 Y</td>
		<td>숫자 4자리</td>
		<td>입력한 PIN</td>
	</tr>
	<tr>
		<td>`challenge_id`</td>
		<td>string</td>
		<td>`method == "BIOMETRIC"`일 때 Y</td>
		<td>—</td>
		<td>A-9에서 `purpose="STEP_UP"`으로 받은 값</td>
	</tr>
	<tr>
		<td>`signature`</td>
		<td>string</td>
		<td>`method == "BIOMETRIC"`일 때 Y</td>
		<td>—</td>
		<td>기기 개인키 서명</td>
	</tr>
</table>

```jsonc
// 요청 — PIN
{ "method": "PIN", "pin": "1234" }
// 요청 — 생체
{ "method": "BIOMETRIC", "challenge_id": "ch_...", "signature": "..." }

// 200
{ "verified_at": "2026-09-06T14:07:30+09:00", "valid_for_sec": 300 }
```

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>타입</td>
		<td>필수</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`verified_at`</td>
		<td>string (ISO 8601)</td>
		<td>Y</td>
		<td>서버가 기록한 확인 시각</td>
	</tr>
	<tr>
		<td>`valid_for_sec`</td>
		<td>integer (초)</td>
		<td>Y</td>
		<td>**300초(5분)** 동안 게이트가 열려 있다</td>
	</tr>
</table>

<table header-row="true" fit-page-width="true">
	<tr>
		<td>에러</td>
		<td>언제</td>
	</tr>
	<tr>
		<td>`401 AUTH_FAILED`</td>
		<td>PIN 불일치 · 서명 검증 실패 — 재시도 무제한</td>
	</tr>
</table>

**부수효과**: 서버가 그 기기의 마지막 민감정보 인증 시각을 갱신한다. **판정 주체도 갱신 주체도 서버다** — 기기에 캐시할 수는 있으나 그것은 UX용일 뿐 판정 근거가 아니다.

**성공 후 클라이언트가 할 일** — 두 경로가 다르다. 헷갈리면 같은 요청이 두 번 나간다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>어디서 떴나</td>
		<td>성공 후</td>
	</tr>
	<tr>
		<td>인터셉터 (리소스 경로, `401 REAUTH_REQUIRED`)</td>
		<td>**원 요청을 재시도**한다</td>
	</tr>
	<tr>
		<td>대화 응답 (`next{kind:"state", id:"REAUTH_REQUIRED"}`)</td>
		<td>**원래 발화를 재전송하지 않는다.** 서버가 진행 중이던 업무를 들고 있다가 이어서 처리한다</td>
	</tr>
</table>

<callout icon="💡" color="blue_bg">
	**`SELF_AUTH`와 분리한 이유**: 게이트 재인증은 대화 맥락이 없어 리소스 계열이고, 업무 단계 인증은 다음 문구·신호를 낳으므로 대화 응답 계열이다. 더 중요하게는 **송금 실행이 `SELF_AUTH` 안에서 일어나므로**, 한 경로에 두면 *"PIN만 확인하려던 요청이 돈을 움직일 수 있는"* 계약이 된다.
</callout>

---

### B. 계좌 연동 · 조회

<callout icon="⚠️" color="yellow_bg">
	**조회는 들어온 경로에 따라 두 갈래다. 엔드포인트가 두 벌인 것이 아니다.**
	<empty-block/>
	**화면에서 시작하면 REST 조회** — `S-INQUIRY-RESULT`·`S-ACCOUNT-LIST`에서 `GET /accounts`·`GET /cards`·`GET /insurances`를 직접 부른다. 게이트가 만료됐으면 `401 REAUTH_REQUIRED`가 오고 인터셉터가 재인증한 뒤 **원 요청을 재시도**한다.
	<empty-block/>
	**대화에서 시작하면 조회 action** — "통장에 얼마 있어?"는 `FIN_01_INQUIRY_ACCOUNT`(카드는 `FIN_02`, 보험은 `FIN_03`) action으로 열린다. 필수 필드가 0개라 **진입 화면 없이** `SELF_AUTH` 게이트를 거치고, 통과하면 서버가 조회를 실행해 `next{kind:"state", id:"INQUIRY_COMPLETED"}`로 결과를 내려보낸다(앱은 `S-INQUIRY-RESULT`를 연다). 게이트가 만료됐으면 에러가 아니라 **선제 신호** `next{kind:"state", id:"REAUTH_REQUIRED"}`가 먼저 온다.
	<empty-block/>
	**결과 데이터는 같고, 실어 나르는 봉투만 다르다.** 대화 경로에서 앱이 이 절의 엔드포인트를 다시 부를 일은 없다 — 결과가 이미 `state`의 `data`에 들어 있다.
</callout>

#### B-1. `GET /accounts/linkable` — 연동 가능 계좌 목록

오픈뱅킹에서 가져올 수 있는 계좌 후보를 보여준다.

- **언제**: `S-ACCOUNT-LIST` 진입.
- **파라미터**: 없음.

```jsonc
// 200  (해커톤: 목데이터)
{ "accounts": [
    { "external_account_id": "ob_acc_1", "bank_name": "국민은행",
      "account_number_masked": "1234-**-****56", "account_type": "입출금" } ] }
```

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>타입</td>
		<td>필수</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`accounts`</td>
		<td>array</td>
		<td>Y</td>
		<td>후보 목록. 비어 있을 수 있다</td>
	</tr>
	<tr>
		<td>`accounts[].external_account_id`</td>
		<td>string</td>
		<td>Y</td>
		<td>오픈뱅킹 쪽 식별자. `POST /accounts/link`에 그대로 싣는다</td>
	</tr>
	<tr>
		<td>`accounts[].bank_name`</td>
		<td>string</td>
		<td>Y</td>
		<td>은행명</td>
	</tr>
	<tr>
		<td>`accounts[].account_number_masked`</td>
		<td>string</td>
		<td>Y</td>
		<td>마스킹된 계좌번호. **원본 계좌번호는 내려오지 않는다**</td>
	</tr>
	<tr>
		<td>`accounts[].account_type`</td>
		<td>string</td>
		<td>Y</td>
		<td>계좌 종류 (예: `"입출금"`)</td>
	</tr>
</table>

#### B-2. `POST /accounts/link` — 계좌 등록 + 출금동의

고른 계좌를 등록하고 동의 범위를 함께 확정한다.

- **언제**: `S-ACCOUNT-LIST`에서 계좌를 고르고 동의 후 확인.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>타입</td>
		<td>필수</td>
		<td>제약</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`ticket`</td>
		<td>string</td>
		<td>Y</td>
		<td>`purpose: "account_link"`로 받은 티켓</td>
		<td>해커톤에서는 SMS 인증이 인증서 인증을 대체한다</td>
	</tr>
	<tr>
		<td>`external_account_ids`</td>
		<td>array\<string\></td>
		<td>Y</td>
		<td>1개 이상</td>
		<td>B-1에서 받은 식별자들</td>
	</tr>
	<tr>
		<td>`consents`</td>
		<td>object</td>
		<td>Y</td>
		<td>—</td>
		<td>동의 범위</td>
	</tr>
	<tr>
		<td>`consents.inquiry`</td>
		<td>boolean</td>
		<td>Y</td>
		<td>**`false`면 `400`**</td>
		<td>조회 동의. 계좌 등록 자체가 조회 권한이라 끄는 것이 의미 없다</td>
	</tr>
	<tr>
		<td>`consents.transfer`</td>
		<td>boolean</td>
		<td>Y</td>
		<td>—</td>
		<td>출금이체 동의. `false`면 조회만 되는 상태가 된다</td>
	</tr>
</table>

```jsonc
// 요청
{ "ticket": "tk_...",                      // 해커톤: SMS 대체 인증
  "external_account_ids": ["ob_acc_1"],
  "consents": { "inquiry": true, "transfer": true } }

// 200
{ "accounts": [ { "account_id": "ac_...", "bank_name": "국민은행",
                  "account_number_masked": "1234-**-****56",
                  "balance": 320000, "balance_display": "320,000원",
                  "is_representative": true } ],
  "consents": [
    { "consent_type": "inquiry",  "status": "active", "expires_at": null },
    { "consent_type": "transfer", "status": "active", "expires_at": "2027-09-06T..." } ] }
```

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>타입</td>
		<td>필수</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`accounts[].account_id`</td>
		<td>string</td>
		<td>Y</td>
		<td>이음 안에서 쓰는 계좌 식별자</td>
	</tr>
	<tr>
		<td>`accounts[].balance`</td>
		<td>integer (원)</td>
		<td>Y</td>
		<td>잔액 원값</td>
	</tr>
	<tr>
		<td>`accounts[].balance_display`</td>
		<td>string</td>
		<td>Y</td>
		<td>서버가 만든 표시 문자열</td>
	</tr>
	<tr>
		<td>`accounts[].is_representative`</td>
		<td>boolean</td>
		<td>Y</td>
		<td>대표 계좌인지. **연동 계좌가 하나뿐이면 자동으로 대표 계좌가 된다**</td>
	</tr>
	<tr>
		<td>`consents[].consent_type`</td>
		<td>enum</td>
		<td>Y</td>
		<td>`inquiry` \| `transfer`</td>
	</tr>
	<tr>
		<td>`consents[].status`</td>
		<td>enum</td>
		<td>Y</td>
		<td>`active` \| `expired` \| `revoked`</td>
	</tr>
	<tr>
		<td>`consents[].expires_at`</td>
		<td>string \| null</td>
		<td>Y (값은 null 가능)</td>
		<td>만료 시각. `inquiry`는 만료가 없어 `null`, `transfer`는 최장 1년</td>
	</tr>
</table>

<table header-row="true" fit-page-width="true">
	<tr>
		<td>에러</td>
		<td>언제</td>
	</tr>
	<tr>
		<td>`400 VALIDATION_ERROR`</td>
		<td>`consents.inquiry`가 `false`</td>
	</tr>
	<tr>
		<td>`401 AUTH_FAILED`</td>
		<td>티켓 만료·불일치</td>
	</tr>
</table>

**비고**: `transfer: false`로 등록하면 조회는 되고 송금은 안 되는 상태가 된다. 이때 송금을 시도하면 HTTP 에러가 아니라 **대화 응답**으로 "이 계좌는 보내기가 아직 안 되어 있어요. 지금 설정할까요?"가 온다.

#### B-3. `POST /accounts/consents/transfer` — 출금동의 재동의

만료된 출금이체 동의를 다시 받는다.

- **언제**: `S-REAUTH-NOTICE`.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>타입</td>
		<td>필수</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`ticket`</td>
		<td>string</td>
		<td>Y</td>
		<td>`purpose: "account_link"`로 받은 티켓</td>
	</tr>
</table>

```jsonc
// 요청
{ "ticket": "tk_..." }
// 200
{ "consent_type": "transfer", "status": "active", "expires_at": "2027-09-06T..." }
```

응답 필드는 B-2의 `consents[]` 항목 하나와 같다.

#### B-4. `GET /accounts/consents` — 동의 상태 조회

- **파라미터**: 없음.

```jsonc
// 200
{ "consents": [ { "consent_type": "inquiry",  "status": "active",  "expires_at": null },
                { "consent_type": "transfer", "status": "expired", "expires_at": "2026-09-01T..." } ] }
```

응답 필드는 B-2의 `consents`와 같다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>에러</td>
		<td>언제</td>
	</tr>
	<tr>
		<td>`403 CONSENT_REQUIRED`</td>
		<td>계좌 등록 자체가 없음 → `S-ACCOUNT-LINK-INTRO`</td>
	</tr>
</table>

#### B-5. `GET /accounts` — 계좌 목록·잔액 〔민감정보 게이트 대상〕

- **언제**: `S-INQUIRY-RESULT`에서 직접 조회할 때, `S-ACCOUNT-LIST`에서 등록된 계좌를 보여줄 때.
- **인증**: 토큰 + **민감정보 게이트(5분)**.
- **파라미터**: 없음.

```jsonc
// 200
{ "accounts": [
    { "account_id": "ac_...", "bank_name": "국민은행",
      "account_number_masked": "1234-**-****56",
      "balance": 320000, "balance_display": "320,000원",
      "is_representative": true, "transfer_enabled": true } ] }
```

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>타입</td>
		<td>필수</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`accounts[].account_id`</td>
		<td>string</td>
		<td>Y</td>
		<td>계좌 식별자</td>
	</tr>
	<tr>
		<td>`accounts[].bank_name`</td>
		<td>string</td>
		<td>Y</td>
		<td>은행명</td>
	</tr>
	<tr>
		<td>`accounts[].account_number_masked`</td>
		<td>string</td>
		<td>Y</td>
		<td>마스킹 계좌번호</td>
	</tr>
	<tr>
		<td>`accounts[].balance` / `balance_display`</td>
		<td>integer / string</td>
		<td>Y</td>
		<td>잔액 원값 / 표시 문자열</td>
	</tr>
	<tr>
		<td>`accounts[].is_representative`</td>
		<td>boolean</td>
		<td>Y</td>
		<td>대표 계좌 여부</td>
	</tr>
	<tr>
		<td>`accounts[].transfer_enabled`</td>
		<td>boolean</td>
		<td>Y</td>
		<td>출금동의가 `active`인지. 화면에서 "보내기가 아직 안 되어 있어요"를 판단하는 근거다</td>
	</tr>
</table>

<table header-row="true" fit-page-width="true">
	<tr>
		<td>에러</td>
		<td>언제</td>
	</tr>
	<tr>
		<td>`401 REAUTH_REQUIRED`</td>
		<td>게이트 5분 초과 → 인터셉터가 `S-SENSITIVE-REAUTH`를 띄우고 성공 후 재시도</td>
	</tr>
	<tr>
		<td>`403 CONSENT_REQUIRED`</td>
		<td>계좌 등록 자체가 없음</td>
	</tr>
</table>

**비고**: 대화 경로로 들어온 조회는 이 에러 대신 **선제 신호**(`next{kind:"state", id:"REAUTH_REQUIRED"}`)를 받는다. 같은 조건이라 같은 이름을 쓰고, 처리 방식만 다르다.

#### B-6. `GET /accounts/{account_id}/transactions` — 계좌 거래내역 〔민감정보 게이트 대상〕

<table header-row="true" fit-page-width="true">
	<tr>
		<td>파라미터</td>
		<td>위치</td>
		<td>타입</td>
		<td>필수</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`account_id`</td>
		<td>경로</td>
		<td>string</td>
		<td>Y</td>
		<td>조회할 계좌</td>
	</tr>
	<tr>
		<td>`from`</td>
		<td>쿼리</td>
		<td>`YYYY-MM-DD`</td>
		<td>N</td>
		<td>시작일. 생략하면 최근 30일</td>
	</tr>
	<tr>
		<td>`to`</td>
		<td>쿼리</td>
		<td>`YYYY-MM-DD`</td>
		<td>N</td>
		<td>종료일. 생략하면 오늘</td>
	</tr>
</table>

```jsonc
// 200
{ "transactions": [
    { "transaction_id": "tx_...", "transaction_type": "입금",
      "amount": 850000, "amount_display": "+ 850,000원",
      "counterparty_name": "국민연금공단", "memo": null,
      "transacted_at": "2026-09-03T09:12:00+09:00", "transacted_at_display": "9월 3일",
      "balance_after": 320000, "status": "completed" } ] }
```

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>타입</td>
		<td>필수</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`transactions[].transaction_id`</td>
		<td>string</td>
		<td>Y</td>
		<td>거래 식별자</td>
	</tr>
	<tr>
		<td>`transactions[].transaction_type`</td>
		<td>enum</td>
		<td>Y</td>
		<td>`입금` \| `출금` \| `이체`</td>
	</tr>
	<tr>
		<td>`transactions[].amount`</td>
		<td>integer (원)</td>
		<td>Y</td>
		<td>금액 원값 (부호 없음)</td>
	</tr>
	<tr>
		<td>`transactions[].amount_display`</td>
		<td>string</td>
		<td>Y</td>
		<td>부호가 붙은 표시 문자열 (`"+ 850,000원"`)</td>
	</tr>
	<tr>
		<td>`transactions[].counterparty_name`</td>
		<td>string</td>
		<td>Y</td>
		<td>거래 상대</td>
	</tr>
	<tr>
		<td>`transactions[].memo`</td>
		<td>string \| null</td>
		<td>Y (값은 null 가능)</td>
		<td>메모</td>
	</tr>
	<tr>
		<td>`transactions[].transacted_at` / `transacted_at_display`</td>
		<td>string / string</td>
		<td>Y</td>
		<td>거래 시각 / 표시 문자열 (`"9월 3일"`)</td>
	</tr>
	<tr>
		<td>`transactions[].balance_after`</td>
		<td>integer (원)</td>
		<td>Y</td>
		<td>거래 후 잔액</td>
	</tr>
	<tr>
		<td>`transactions[].status`</td>
		<td>enum</td>
		<td>Y</td>
		<td>`pending` \| `completed` \| `failed` \| `unknown`</td>
	</tr>
</table>

<callout icon="⚠️" color="yellow_bg">
	`status`가 `pending`·`unknown`인 거래도 **목록에 포함된다.** 화면에서는 "확인 중"으로 표시한다. 송금 직후 결과가 아직 확정되지 않은 거래가 여기 보인다.
</callout>

#### B-7. `GET /cards` — 카드 목록 〔민감정보 게이트 대상〕

```jsonc
// 200
{ "cards": [
    { "card_id": "cd_...", "card_company": "KB국민카드", "card_name": "굿데이 카드",
      "card_number_masked": "1234-**-****-5678",
      "this_month_amount": 284300, "this_month_amount_display": "284,300원",
      "payment_due_day": 14 } ] }
```

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>타입</td>
		<td>필수</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`cards[].card_id`</td>
		<td>string</td>
		<td>Y</td>
		<td>카드 식별자</td>
	</tr>
	<tr>
		<td>`cards[].card_company` / `card_name`</td>
		<td>string</td>
		<td>Y</td>
		<td>카드사 / 상품명</td>
	</tr>
	<tr>
		<td>`cards[].card_number_masked`</td>
		<td>string</td>
		<td>Y</td>
		<td>마스킹 카드번호</td>
	</tr>
	<tr>
		<td>`cards[].this_month_amount` / `this_month_amount_display`</td>
		<td>integer / string</td>
		<td>Y</td>
		<td>이번 달 사용액. **저장된 컬럼이 아니라 이용내역 집계에서 나오는 파생값이다**</td>
	</tr>
	<tr>
		<td>`cards[].payment_due_day`</td>
		<td>integer</td>
		<td>Y</td>
		<td>결제일 (1\~31)</td>
	</tr>
</table>

#### B-8. `GET /cards/{card_id}/transactions` — 카드 이용내역 〔민감정보 게이트 대상〕

<table header-row="true" fit-page-width="true">
	<tr>
		<td>파라미터</td>
		<td>위치</td>
		<td>타입</td>
		<td>필수</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`card_id`</td>
		<td>경로</td>
		<td>string</td>
		<td>Y</td>
		<td>조회할 카드</td>
	</tr>
</table>

```jsonc
// 200
{ "transactions": [
    { "card_tx_id": "ct_...", "merchant_name": "○○마트",
      "amount": 32400, "amount_display": "32,400원",
      "approved_at": "2026-09-05T11:20:00+09:00", "approved_at_display": "9월 5일" } ] }
```

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>타입</td>
		<td>필수</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`transactions[].card_tx_id`</td>
		<td>string</td>
		<td>Y</td>
		<td>이용내역 식별자</td>
	</tr>
	<tr>
		<td>`transactions[].merchant_name`</td>
		<td>string</td>
		<td>Y</td>
		<td>가맹점명</td>
	</tr>
	<tr>
		<td>`transactions[].amount` / `amount_display`</td>
		<td>integer / string</td>
		<td>Y</td>
		<td>승인 금액 / 표시 문자열</td>
	</tr>
	<tr>
		<td>`transactions[].approved_at` / `approved_at_display`</td>
		<td>string / string</td>
		<td>Y</td>
		<td>승인 시각 / 표시 문자열</td>
	</tr>
</table>

#### B-9. `GET /insurances` — 보험 가입현황 〔민감정보 게이트 대상〕

```jsonc
// 200
{ "policies": [
    { "policy_id": "ip_...", "insurer_name": "KB손해보험", "product_name": "실손의료비보험",
      "premium_amount": 42000, "premium_amount_display": "42,000원",
      "payment_status": "정상납입",
      "next_payment_date": "2026-09-25", "next_payment_date_display": "9월 25일" } ] }
```

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>타입</td>
		<td>필수</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`policies[].policy_id`</td>
		<td>string</td>
		<td>Y</td>
		<td>계약 식별자</td>
	</tr>
	<tr>
		<td>`policies[].insurer_name` / `product_name`</td>
		<td>string</td>
		<td>Y</td>
		<td>보험사 / 상품명</td>
	</tr>
	<tr>
		<td>`policies[].premium_amount` / `premium_amount_display`</td>
		<td>integer / string</td>
		<td>Y</td>
		<td>보험료 / 표시 문자열</td>
	</tr>
	<tr>
		<td>`policies[].payment_status`</td>
		<td>enum</td>
		<td>Y</td>
		<td>`정상납입` \| `연체` \| `납입완료`</td>
	</tr>
	<tr>
		<td>`policies[].next_payment_date` / `next_payment_date_display`</td>
		<td>`YYYY-MM-DD` / string</td>
		<td>Y</td>
		<td>다음 납입일 / 표시 문자열</td>
	</tr>
</table>

<callout icon="🧪" color="gray_bg">
	**카드·보험은 오픈뱅킹 범위 밖이다.** 실 서비스에서는 카드사·보험사 별도 연동이 전제이고, 해커톤에서는 목데이터 어댑터가 이 응답을 만든다. **API 형태는 실 서비스에서도 그대로 유지된다** — 어댑터만 바뀐다.
</callout>

---
### C. 대화 — 이 서비스의 심장

#### C-0. 세션은 명시적으로 시작하지 않는다

**세션을 여는 엔드포인트가 없다.** 클라이언트는 첫 발화를 그냥 보내고, 서버가 유휴 30분 이내의 활성 세션에 붙이거나 새로 만든다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>규칙</td>
		<td>내용</td>
	</tr>
	<tr>
		<td>발화 전송</td>
		<td>클라이언트가 `session_id`를 **보내지 않는다.** 토큰으로 사용자가 식별된다</td>
	</tr>
	<tr>
		<td>폴링</td>
		<td>경로에도 세션 ID가 없다 — `request_id`가 이미 유일하다</td>
	</tr>
	<tr>
		<td>종료</td>
		<td>**명시적 종료만 세션 ID를 받는다** (`POST /conversations/{session_id}/end`)</td>
	</tr>
	<tr>
		<td>새 대화를 시작하고 싶으면</td>
		<td>`/end`를 먼저 호출한다</td>
	</tr>
</table>

<callout icon="💡" color="blue_bg">
	**이렇게 하면 "세션을 언제 시작하나"라는 질문 자체가 사라진다** — 말을 걸면 시작이다. 진입 경로(음성 트리거·알림 탭·홈 버튼)가 몇 개든 클라이언트가 챙길 것이 없고, 말 한 번 안 걸고 앱만 열었다 닫은 사용자의 빈 세션 row가 생기지 않는다. 무엇보다 **앱이 재시작돼도 30분 이내면 진행 중이던 업무 큐가 그대로 이어진다** — 세션은 서버 인메모리라 앱과 무관하게 살아 있는데, 클라이언트가 세션 ID를 들고 있어야 하는 설계에서는 그 이점이 버려진다.
</callout>

#### C-1. `POST /conversations/messages` — 발화 전송 〔대화 응답〕

사용자의 말을 서버에 보낸다. 결과는 즉시 오지 않고 폴링으로 받는다.

- **언제**: 온디바이스 음성 인식이 한 발화를 확정했을 때. 3회 연속 인식 실패 후 터치 입력으로 전환됐을 때. `S-CHANNEL-SWITCH-SUGGEST`에서 버튼을 골랐을 때(버튼 탭도 사용자의 응답이므로 같은 경로를 탄다).
- **인증**: 토큰 필요.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>타입</td>
		<td>필수</td>
		<td>제약</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`text`</td>
		<td>string</td>
		<td>Y</td>
		<td>—</td>
		<td>★ **온디바이스 음성 인식 결과 원문 (정규화 전).** 금융 도메인 후처리는 서버 몫이다</td>
	</tr>
	<tr>
		<td>`stt_meta`</td>
		<td>object</td>
		<td>Y</td>
		<td>—</td>
		<td>인식 관련 메타데이터</td>
	</tr>
	<tr>
		<td>`stt_meta.confidence`</td>
		<td>number \| null</td>
		<td>Y (값은 null 가능)</td>
		<td>0.0 \~ 1.0</td>
		<td>OS 인식기가 준 신뢰도. 값이 없으면 `null`</td>
	</tr>
	<tr>
		<td>`stt_meta.retry_count`</td>
		<td>integer</td>
		<td>Y</td>
		<td>0 이상</td>
		<td>**이 발화 전까지의 인식 실패 횟수.** 클라이언트만 아는 값이다</td>
	</tr>
	<tr>
		<td>`stt_meta.input_method`</td>
		<td>enum</td>
		<td>Y</td>
		<td>`voice` \| `text`</td>
		<td>`text`는 3회 연속 인식 실패 후 터치 입력으로 전환된 경우</td>
	</tr>
</table>

```jsonc
// 요청
{ "text": "딸한테 오만원 보내줘",          // 온디바이스 STT 결과 원문 (정규화 전)
  "stt_meta": {
    "confidence": 0.82,                   // OS 인식기 신뢰도. 없으면 null
    "retry_count": 0,                     // 이 발화 전까지의 인식 실패 횟수
    "input_method": "voice" } }           // "voice" | "text"

// 202
{ "session_id": "cs_...", "request_id": "rq_...", "poll_after_ms": 500 }
```

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>타입</td>
		<td>필수</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`session_id`</td>
		<td>string</td>
		<td>Y</td>
		<td>서버가 붙였거나 만든 세션. `/end`를 부를 때 필요하므로 보관한다</td>
	</tr>
	<tr>
		<td>`request_id`</td>
		<td>string</td>
		<td>Y</td>
		<td>폴링 경로에 넣을 값</td>
	</tr>
	<tr>
		<td>`poll_after_ms`</td>
		<td>integer (ms)</td>
		<td>Y</td>
		<td>다음 폴링까지 기다릴 시간. **클라이언트는 이 값을 쓴다**</td>
	</tr>
</table>

**응답 코드**: `202 Accepted`.

<callout icon="⚠️" color="yellow_bg">
	★ **`text`를 클라이언트가 정규화하지 않는다.** "오만원"을 `50000`으로 바꾸는 일은 서버가 한다. 클라이언트에 두면 사전을 갱신할 때마다 앱을 재배포해야 한다.
	<empty-block/>
	★ **`retry_count`는 서버가 알 수 없는 값이다.** 서버는 오디오를 보지 못하므로 인식 실패 판정이 클라이언트에 있고, 그 횟수가 개인화 판정(`CHN-02`)의 실시간 신호로 쓰인다. **항상 실어 보낸다.**
</callout>

**비고**: 업무 진행 중(`kind: "action"`)에는 **마이크가 닫혀 있어 이 경로로 값이 들어오지 않는다.** 값 갱신은 `PATCH /actions/{action_progress_id}/fields` 하나뿐이다.

**`voice_confirm` action이 열려 있는 동안의 발화** — 마이크가 열려 있는 유일한 action 구간이라 처리 규칙이 따로 있다.

`next.data.voice_confirm`이 `true`인 action(일정 등록·수정)은 진입 화면에서 마이크가 열려 있다. 이 구간에 들어온 발화를 서버는 **새 업무 분류로 보내지 않고 `is_answer_to_question` 하나로만 처리한다.** 값은 셋이다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>`is_answer_to_question`</td>
		<td>발화 예</td>
		<td>서버가 하는 일</td>
		<td>응답</td>
	</tr>
	<tr>
		<td>`true`</td>
		<td>"응" · "그래" · "적어줘"</td>
		<td>지금까지 채워진 값 그대로 **서버가 그 자리에서 완료 처리**한다. 앱의 `POST /actions/{action_progress_id}/complete` 호출을 기다리지 않는다</td>
		<td>등록 결과 문구 + 다음 `next`(`state` 또는 `null`). ★ **`context.action_progress_id`가 응답에서 빠진다** — 앱은 이것을 보고 화면을 닫는다</td>
	</tr>
	<tr>
		<td>`false`</td>
		<td>"아니" · "됐어"</td>
		<td>이 action을 **취소(`abandoned`)** 하고 잡담 분기로 돌아간다</td>
		<td>취소 문구 + `next: null`. `context`도 없다</td>
	</tr>
	<tr>
		<td>`null`</td>
		<td>"오늘 날씨 좋네" — 질문에 대한 답이 아님</td>
		<td>**필드를 바꾸지 않고, 새 업무도 열지 않는다.** 같은 action을 그대로 다시 내려보낸다</td>
		<td>고정 문구 **"화면에서 고치시거나, 맞으면 '응'이라고 말씀해 주세요"** + 같은 `next` + 같은 `context.action_progress_id`</td>
	</tr>
</table>

<callout icon="⚠️" color="yellow_bg">
	★ **열린 마이크로 값을 바꿀 수는 없다.** `voice_confirm` 구간의 발화는 예/아니오 판정에만 쓰이고, **값 수정 경로는 화면의 `PATCH /actions/{action_progress_id}/fields` 하나뿐**이다. 그래서 `is_answer_to_question`이 `null`일 때도 서버는 값을 건드리지 않고 같은 화면을 유지한다.
	<empty-block/>
	★ **`null`인 발화에서는 새 업무를 열지 않는다.** 이 구간에서 나온 업무 후보는 큐에 넣지 않고 버린다 — 확인을 기다리는 중에 다른 업무가 끼어들면 사용자가 무엇에 답한 것인지 알 수 없게 된다.
</callout>

`is_answer_to_question`은 **와이어 필드가 아니라 서버 내부 판정값**이다. 클라이언트는 이 값을 만들지도 보내지도 않고, 결과만 대화 응답으로 받는다. 판정이 쓰이는 구간은 셋이다 — action이 열리기 전, 표시형 `state` 구간, 그리고 `voice_confirm` action이 열린 구간.

#### C-2. `GET /conversations/messages/{request_id}` — 응답 폴링 〔대화 응답〕

`202`를 받은 모든 요청의 결과를 이 경로로 받는다. 발화뿐 아니라 `complete`·`help`·예약 확정·예약 취소·자동이체 해지도 전부 여기로 합류한다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>파라미터</td>
		<td>위치</td>
		<td>타입</td>
		<td>필수</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`request_id`</td>
		<td>경로</td>
		<td>string</td>
		<td>Y</td>
		<td>`202` 응답에서 받은 값. **세션 ID는 경로에 없다**</td>
	</tr>
</table>

```jsonc
// 200 — 처리 중
{ "status": "processing" }

// 200 — 완료
{ "status": "ready",
  "message": "딸 계좌로 5만원 보내드릴까요?",
  "audio_url": "/api/v1/media/tts/8f3a....mp3",
  "next": {
    "kind": "action",
    "id": "FIN_04_TRANSFER",
    "data": { /* id가 스키마를 결정 — 4절 */ }
  },
  "context": { "action_progress_id": "ap_..." } }

// 200 — 응답 생성 실패 (HTTP 200인 점에 주의)
{ "status": "failed",
  "message": "죄송해요, 방금 건 잘 이해하지 못했어요. 다시 말씀해 주시겠어요?",
  "next": null }
```

응답 필드는 1-7의 대화 응답 구조 표와 같고, 여기에 `status`가 얹힌다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>에러</td>
		<td>언제</td>
	</tr>
	<tr>
		<td>`404 NOT_FOUND`</td>
		<td>없는 `request_id`</td>
	</tr>
</table>

**클라이언트가 지킬 것**
1. `poll_after_ms` 간격으로 조회하고, **30초를 넘기면 중단**하고 재시도를 안내한다.
2. **1.5초가 지나면 대기 피드백을 띄운다.** 침묵이 고장으로 읽히면 안 된다.
3. `status: "failed"`를 **에러 핸들러로 보내지 않는다.** 본문의 `message`가 사용자에게 할 말이다.
4. `audio_url`이 `null`이어도 대화를 멈추지 않는다.

#### C-3. `POST /conversations/{session_id}/end` — 세션 종료 〔리소스〕

- **언제**: 사용자가 "그만"이라고 하거나 홈으로 나갈 때.
- **파라미터**: 경로에 `session_id` (C-1 응답에서 받은 값).
- **요청 본문**: 없음.
- **응답**: `204 No Content`.

**부수효과**: 인메모리 세션(업무 대기열·예약 초안·대기 질문)을 폐기하고 세션 종료 시각을 기록한다. **진행 중이던 예약 초안도 함께 사라진다** — 초안은 세션 안에만 있기 때문이다.

---

### D. action 진행 — 통합 엔드포인트

`next{kind:"action"}`을 받은 앱이 쓰는 **유일한 경로**다. 업무 단계든 게이트든 완전히 같다.

<callout icon="💡" color="blue_bg">
	**게이트와 업무 단계를 나누지 않은 이유**: 클라이언트 입장에서 `SELF_AUTH`(PIN 넣고 제출)와 `FIN_04_TRANSFER`(수취인·금액 넣고 제출)는 **같은 동작**이다 — 열고, 값 채우고, 제출하고, 성공/실패를 받는다. 나누면 앱에 거의 같은 코드가 두 벌 생기고, 서버에는 레지스트리와 페이로드 저장소가 두 벌 생긴다.
</callout>

네 엔드포인트는 **같은 리소스(`/actions/{action_progress_id}`)의 네 동사**다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>동사</td>
		<td>하는 일</td>
		<td>계열</td>
		<td>진행 상태를 바꾸나</td>
	</tr>
	<tr>
		<td>`GET`</td>
		<td>현재 값·필드 골격을 읽는다</td>
		<td>리소스</td>
		<td>아니오</td>
	</tr>
	<tr>
		<td>`PATCH .../fields`</td>
		<td>값을 갱신한다</td>
		<td>리소스</td>
		<td>아니오 (값만 바뀐다)</td>
	</tr>
	<tr>
		<td>`POST .../complete`</td>
		<td>제출한다 — **확정적 실행 의사 확인 지점**</td>
		<td>`failure_mode`에 따름</td>
		<td>예 (`completed`로)</td>
	</tr>
	<tr>
		<td>`POST .../help`</td>
		<td>도움을 청한다</td>
		<td>대화 응답</td>
		<td>**아니오** — `pending` 그대로</td>
	</tr>
</table>

#### D-1. `GET /actions/{action_progress_id}` — action 상태 조회 〔리소스〕

지금 진행 중인 action의 상태와 값을 읽는다. **앱 재시작·화면 재진입 시 프리필을 복원하는 경로다.**

- **언제**: `S-TASK-SLOT`에 다시 들어갔을 때, 앱이 재시작됐는데 안전 저장소에 `action_progress_id`가 남아 있을 때.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>파라미터</td>
		<td>위치</td>
		<td>타입</td>
		<td>필수</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`action_progress_id`</td>
		<td>경로</td>
		<td>string</td>
		<td>Y</td>
		<td>대화 응답의 `context.action_progress_id`</td>
	</tr>
</table>

```jsonc
200 {
  "action_progress_id": "ap_...", "action_id": "FIN_04_TRANSFER",
  "label": "송금", "status": "pending",
  "fields": [ /* 4절 1항과 동일한 fields 배열 */ ],
  "submit_label": "이대로 보내기"
}
```

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>타입</td>
		<td>필수</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`action_progress_id`</td>
		<td>string</td>
		<td>Y</td>
		<td>요청한 것과 같은 값</td>
	</tr>
	<tr>
		<td>`action_id`</td>
		<td>string</td>
		<td>Y</td>
		<td>`ACTION_MASTER.action_id` (예: `FIN_04_TRANSFER` · `SELF_AUTH`)</td>
	</tr>
	<tr>
		<td>`label`</td>
		<td>string</td>
		<td>Y</td>
		<td>사용자에게 보여줄 업무명 (예: `"송금"`)</td>
	</tr>
	<tr>
		<td>`status`</td>
		<td>enum</td>
		<td>Y</td>
		<td>`pending` \| `completed` \| `failed`</td>
	</tr>
	<tr>
		<td>`fields`</td>
		<td>array</td>
		<td>Y</td>
		<td>★ `next{kind:"action"}`의 `data.fields`와 **완전히 같은 스키마**다. 필드별 정의는 4절 1-1항</td>
	</tr>
	<tr>
		<td>`submit_label`</td>
		<td>string</td>
		<td>Y</td>
		<td>제출 버튼 문구 (서버가 만든다)</td>
	</tr>
</table>

<callout icon="⚠️" color="yellow_bg">
	★ **`fields`가 대화 응답으로 올 때와 직접 조회할 때 형태가 같다.** 다르면 앱이 두 가지를 다루게 된다. 화면은 `next.data`가 왔든 이 응답이 왔든 **같은 위젯으로 그린다.**
</callout>

<table header-row="true" fit-page-width="true">
	<tr>
		<td>에러</td>
		<td>언제</td>
	</tr>
	<tr>
		<td>`404 NOT_FOUND`</td>
		<td>없는 `action_progress_id`</td>
	</tr>
</table>

**비고**: `secret` 타입 필드의 값은 **응답에 담기지 않는다**(항상 `null`). 저장 자체를 하지 않기 때문이다.

#### D-2. `PATCH /actions/{action_progress_id}/fields` — 필드 값 갱신 〔리소스〕

화면에서 값을 고칠 때마다 호출한다. **부분 갱신이다** — 보낸 키만 바뀐다.

- **언제**: `S-TASK-SLOT`에서 숫자 패드로 금액을 입력했을 때, 목록에서 수취인을 골랐을 때 등.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>파라미터</td>
		<td>위치</td>
		<td>타입</td>
		<td>필수</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`action_progress_id`</td>
		<td>경로</td>
		<td>string</td>
		<td>Y</td>
		<td>진행 식별자</td>
	</tr>
</table>

**요청 본문**: 필드 키를 그대로 최상위 키로 쓴다. 키 집합은 그 `action_id`의 필드 카탈로그(4절 1-4항)에 있는 것만 허용된다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>타입</td>
		<td>필수</td>
		<td>제약</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`\<field_key\>`</td>
		<td>필드 `type`에 따름 (4절 1-2항)</td>
		<td>보낼 것만</td>
		<td>그 `action_id`에 있는 키만</td>
		<td>**원값**을 보낸다. `display`는 서버가 만든다</td>
	</tr>
</table>

```jsonc
요청  { "amount": 30000 }
200   { "fields": [ /* 갱신된 전체 배열 */ ], "all_required_filled": false }
```

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>타입</td>
		<td>필수</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`fields`</td>
		<td>array</td>
		<td>Y</td>
		<td>**갱신된 전체 배열** — 보낸 키만이 아니라 전부 돌려준다. 화면은 이걸로 다시 그린다</td>
	</tr>
	<tr>
		<td>`all_required_filled`</td>
		<td>boolean</td>
		<td>Y</td>
		<td>필수 필드가 전부 찼는지. 제출 버튼 활성화 판단에 쓴다</td>
	</tr>
</table>

<table header-row="true" fit-page-width="true">
	<tr>
		<td>에러</td>
		<td>언제</td>
	</tr>
	<tr>
		<td>`400 VALIDATION_ERROR`</td>
		<td>타입 불일치 · 범위 위반</td>
	</tr>
	<tr>
		<td>`409 ACTION_ALREADY_COMPLETED`</td>
		<td>이미 완료된 action을 수정하려 함</td>
	</tr>
</table>

**비고 — 세 가지를 기억한다.**
1. **서버가 값을 검증하고 `display`를 만들어 돌려준다.** 앱은 콤마를 찍지 않는다.
2. **`filled_via`는 서버가 판정한다** — 이 경로로 들어오면 `"touch"`, 발화 경로면 `"voice"`/`"text"`.
3. **저장하지 않는 필드가 있다.** PIN·인증번호처럼 `persist == false`인 필드는 여기서 보내도 저장되지 않는다 — 검증에만 쓰고 버린다. 그런 값은 `complete`에서만 전달한다.

<callout icon="⚠️" color="yellow_bg">
	**잔액 부족·출금동의 없음은 여기서 에러가 아니다.** 필드 갱신은 *"값이 형식에 맞는가"* 만 본다. 실행 가능성 판정은 `complete` 시점에 대화 응답으로 답한다.
</callout>

**부수효과**: 같은 필드를 반복해서 갱신하면 서버가 그것을 **헤매고 있다는 신호로 세어** 개인화 판정에 반영한다. 클라이언트가 따로 보고할 것은 없다.

#### D-3. `POST /actions/{action_progress_id}/complete` — 제출

**확정적 실행 의사 확인 지점.** 실행 전 확인 원칙이 여기서 걸린다.

- **언제**: `S-TASK-SLOT`의 제출 버튼, `S-EXEC-CONFIRM` 시트에서 PIN 입력 후, `S-SMS-VERIFY`에서 인증번호 입력 후, `S-BRANCH-SELECT`에서 지점을 골랐을 때.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>파라미터</td>
		<td>위치</td>
		<td>타입</td>
		<td>필수</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`action_progress_id`</td>
		<td>경로</td>
		<td>string</td>
		<td>Y</td>
		<td>진행 식별자. **서버가 이것을 멱등성 키로 매핑한다**</td>
	</tr>
</table>

**요청 본문**: 대개 비어 있다. 값은 이미 `PATCH .../fields`로 서버에 있기 때문이다. **저장하지 않는 필드(`persist: false`)만 여기서 전달한다.**

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>타입</td>
		<td>필수</td>
		<td>어느 action에서</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`secret`</td>
		<td>string</td>
		<td>`SELF_AUTH`에서 Y</td>
		<td>`SELF_AUTH`</td>
		<td>PIN 또는 생체 서명. **저장되지 않는다** — 검증 후 버려진다</td>
	</tr>
	<tr>
		<td>`otp_code`</td>
		<td>string</td>
		<td>`PHONE_VERIFY`에서 Y</td>
		<td>`PHONE_VERIFY`</td>
		<td>SMS 인증번호. 저장되지 않는다</td>
	</tr>
</table>

```jsonc
요청  { }                                  // persist:false 필드는 여기서만 전달
      { "secret": "1234" }                 // SELF_AUTH의 PIN — 저장되지 않는다
```

```plain text
202 { "request_id": "rq_...", "poll_after_ms": 500 }
  → 폴링 → 다음 action 또는 state 또는 next:null
```

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>타입</td>
		<td>필수</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`request_id`</td>
		<td>string</td>
		<td>Y</td>
		<td>폴링에 쓸 값</td>
	</tr>
	<tr>
		<td>`poll_after_ms`</td>
		<td>integer (ms)</td>
		<td>Y</td>
		<td>다음 폴링까지</td>
	</tr>
</table>

**응답 계열은 `action_id`가 결정한다** (1-11 참고).

<table header-row="true" fit-page-width="true">
	<tr>
		<td>`failure_mode`</td>
		<td>해당 action</td>
		<td>실패 시</td>
		<td>성공 시</td>
	</tr>
	<tr>
		<td>`sync_4xx`</td>
		<td>`SELF_AUTH` · `PHONE_VERIFY`</td>
		<td>**동기 `401 AUTH_FAILED`** — 화면을 그대로 두고 재입력. 횟수 제한 없음</td>
		<td>`202` + 폴링</td>
	</tr>
	<tr>
		<td>`envelope`</td>
		<td>업무 단계 전부 · `PLACE_SEARCH`</td>
		<td>**대화 응답** — `202` + 폴링 후 `message`에 사유, `next`에 다음 행동</td>
		<td>`202` + 폴링</td>
	</tr>
</table>

<table header-row="true" fit-page-width="true">
	<tr>
		<td>에러</td>
		<td>언제</td>
	</tr>
	<tr>
		<td>`400 FIELDS_INCOMPLETE`</td>
		<td>필수 필드가 덜 참. `detail`에 빈 키 목록이 들어온다</td>
	</tr>
	<tr>
		<td>`401 AUTH_FAILED`</td>
		<td>`failure_mode: sync_4xx`인 action의 검증 실패 — 재시도 무제한</td>
	</tr>
	<tr>
		<td>`409 ACTION_ALREADY_COMPLETED`</td>
		<td>이미 제출된 action에 재제출 → 무시하고 현재 상태 재조회</td>
	</tr>
</table>

**대화 응답으로 오는 실패(`envelope`)** — HTTP 에러가 아니다. `message`에 사용자 문구가 이미 들어 있으므로 **클라이언트가 분기해서 문구를 만들지 않는다.**

<table header-row="true" fit-page-width="true">
	<tr>
		<td>사유</td>
		<td>`message` 예</td>
		<td>이어지는 `next`</td>
	</tr>
	<tr>
		<td>잔액 부족</td>
		<td>"지금 32만원 있어서 50만원은 어려워요. 얼마 보내드릴까요?"</td>
		<td>금액 필드를 비운 같은 action</td>
	</tr>
	<tr>
		<td>한도 초과</td>
		<td>"한 번에 보낼 수 있는 금액을 넘었어요. 나눠서 보내드릴까요?"</td>
		<td>금액 재입력 또는 대면 전환 제안</td>
	</tr>
	<tr>
		<td>수취 계좌 오류</td>
		<td>"그 계좌를 찾을 수 없어요. 번호를 다시 확인해 주시겠어요?"</td>
		<td>수취인 필드를 비운 같은 action</td>
	</tr>
	<tr>
		<td>출금동의 없음/만료</td>
		<td>"이 계좌는 보내기가 아직 안 되어 있어요. 지금 설정할까요?"</td>
		<td>출금동의 단계</td>
	</tr>
</table>

**부수효과 · 멱등성**
- 송금·납부는 이 호출 안에서 실행된다. 서버가 `action_progress_id`를 멱등성 키로 매핑해 거래를 `pending`으로 insert한다. 같은 키로 재요청이 오면 1-10의 표대로 처리한다.
- 자동이체 규칙(`FIN_06_AUTOPAY`)도 **등록 전용 API 없이** 이 호출 안에서 만들어진다.
- 일정 등록(`LIFE_01_SCHEDULE`)도 마찬가지로 여기서 저장된다.
- ★ **`voice_confirm`이 `true`인 action은 음성 "응"으로도 완료될 수 있어 이 호출 없이 끝날 수 있다.** 그때는 서버가 발화를 받은 자리에서 완료 처리하고 응답에서 `context.action_progress_id`를 뺀다(C-1 참고). 앱은 이 호출을 하지 않은 채 화면을 닫으므로, **화면 종료를 `complete` 응답에만 매달아 두면 안 된다.**

<callout icon="💡" color="blue_bg">
	★ **인증이 없는 업무에도 이 지점이 존재한다.** 즐겨찾기 추가·대표 계좌 지정·예약 취소·일정 등록/수정은 게이트가 없어, 인증을 확인 지점으로 삼으면 *"실행 전 확인"* 이 구조적으로 발동할 자리가 없다. `complete`가 그 구멍을 메운다 — **모든 업무가 예외 없이 확인을 거친다.**
</callout>

<callout icon="⚠️" color="yellow_bg">
	**송금 검증은 PIN을 묻기 전에 끝난다.** 출금동의 → 수취인 확정 → 잔액 → 한도 순으로 확인하고, 어느 하나에서 막히면 **PIN을 요구하지 않고** 대화 응답으로 답한다. "확인 화면 → PIN → 실행 시도 → 잔액 부족 → 안 되네요"가 되면 안 된다.
</callout>

#### D-4. `POST /actions/{action_progress_id}/help` — 도움 요청 〔대화 응답〕

업무 진행 중 막힌 사용자가 빠져나가는 길이다. **LLM을 태우지 않는다.**

- **언제**: `S-TASK-SLOT` 하단의 **"잘 모르겠어요" 버튼**. 업무 진행 구간에는 마이크가 닫혀 있으므로 이 버튼이 상시 도움 요청을 담당한다.
- **요청 본문**: 없음 — 버튼이 이미 의도를 확정했다.

```jsonc
요청  { }                                  // 본문 없음 — 의도가 이미 확정돼 있다

202   { "request_id": "rq_...", "poll_after_ms": 500 }
  → 폴링 → {
      "message": "천천히 하셔도 괜찮아요. 송금을 하는 중이었고, 보낼 금액만 알려주시면 돼요.",
      "audio_url": "...",
      "next": { /* ★ 지금 하던 그 action을 그대로 다시 */ },
      "context": { "action_progress_id": "ap_..." }   // 변하지 않는다
    }
```

<table header-row="true" fit-page-width="true">
	<tr>
		<td>응답 요소</td>
		<td>내용</td>
	</tr>
	<tr>
		<td>`message`</td>
		<td>**고정 템플릿.** 두 슬롯을 서버가 이미 들고 있는 값으로 채운다</td>
	</tr>
	<tr>
		<td>`next`</td>
		<td>★ **지금 하던 그 action을 그대로 다시** 내려보낸다. 되돌아가지도 새로 생기지도 않는다</td>
	</tr>
	<tr>
		<td>`context.action_progress_id`</td>
		<td>**변하지 않는다** — 같은 진행이다</td>
	</tr>
</table>

<table header-row="true" fit-page-width="true">
	<tr>
		<td>템플릿 슬롯</td>
		<td>어디서 나오나</td>
	</tr>
	<tr>
		<td>지금 하던 일</td>
		<td>`ACTION_MASTER.label` (예: "송금")</td>
	</tr>
	<tr>
		<td>지금 필요한 것</td>
		<td>미충족 필드의 `label` (예: "보낼 금액")</td>
	</tr>
</table>

<table header-row="true" fit-page-width="true">
	<tr>
		<td>에러</td>
		<td>언제</td>
	</tr>
	<tr>
		<td>`409 ACTION_ALREADY_COMPLETED`</td>
		<td>이미 끝난 action</td>
	</tr>
</table>

**비고**
- ★ **진행 상태를 바꾸지 않는다.** action은 `pending` 그대로다.
- **대화 이력에는 assistant 메시지 1건만 남는다.** 버튼 탭은 발화가 아니므로 **사용자 메시지를 만들지 않는다** — 사용자가 하지 않은 말을 이력에 적지 않기 위해서다. 턴 번호도 직전 턴과 같다(새 턴을 여는 것이 아니라 그 턴 안에서 막힌 것이다).
- **개인화 판정 신호**: 도움 요청은 −8점을 세션 신호에 누적한다. 발화 판정과 달리 **분류 오류가 없어** 신호가 정확하다.
- **응답 직후 마이크를 다시 연다.** 단, 이 발화는 필드를 갱신하지 않는다.

<callout icon="💡" color="blue_bg">
	**왜 LLM을 부르지 않나**: 버튼이 의도를 확정했으므로 파싱할 것이 없고, 문구는 고정 템플릿이며 두 슬롯은 서버가 이미 갖고 있다. 도움 요청 턴에서 LLM 호출이 하나 사라진다. 다만 **그 기록은 다음 턴 LLM의 입력이 된다** — 최근 대화에 들어가 *"방금 막혔었다"* 가 다음 발화 해석에 반영된다.
</callout>

<callout icon="⚠️" color="yellow_bg">
	**"잘 모르겠어요" 버튼은 부가 기능이 아니라 전제 조건이다.** 업무 진행 중 마이크를 닫는 결정은 *"막혔을 때 빠져나갈 길이 확실하다"* 를 전제로 성립한다. 이 버튼이 빠지면 값을 채우지 못하는 사용자가 화면에 갇힌다.
</callout>

---
### E. 생활 일정 〔리소스〕

<callout icon="⚠️" color="yellow_bg">
	**등록 API가 없다.** 일정 등록은 음성 대화로 이뤄지고(`LIFE_01_SCHEDULE` action → 음성 "응" 또는 `POST /actions/{action_progress_id}/complete`), 여기 있는 것은 **결과 확인과 화면에서의 수정**뿐이다. 음성이 기본이고 화면은 확인·수정용이라는 원칙이 API 표면에 그대로 드러난 자리다.
</callout>

#### E-1. `GET /schedules` — 일정 목록

- **언제**: `S-HOME-SENIOR` 진입, `S-SCHEDULE-LIST`.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>파라미터</td>
		<td>위치</td>
		<td>타입</td>
		<td>필수</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`from`</td>
		<td>쿼리</td>
		<td>`YYYY-MM-DD`</td>
		<td>N</td>
		<td>이 날짜부터. 생략하면 **오늘**. 다가오는 순서로 정렬된다</td>
	</tr>
</table>

```jsonc
// 200
{ "schedules": [
    { "schedule_id": "sc_...",
      "title": "병원",
      "category": "병원",
      "source": "manual",                          // "manual" | "auto"
      "event_date": "2026-09-15",
      "event_time": null,                          // 시각은 없을 수 있다
      "event_datetime_display": "9월 15일 (화)",
      "address": { "address_id": "ad_...", "address_text": "○○정형외과",
                   "lat": 37.5012, "lng": 127.0396 },
      "notification": { "scheduled_at": "2026-09-15T09:00:00+09:00", "sent": false } },

    { "schedule_id": "sc_...", "title": "카드값 결제일", "category": "카드값",
      "source": "auto",                            // 계좌 연동에서 자동 감지
      "event_date": "2026-09-14", "event_time": null,
      "event_datetime_display": "9월 14일 (월)",
      "address": null,
      "notification": { "scheduled_at": "2026-09-13T09:00:00+09:00", "sent": false } } ] }
```

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>타입</td>
		<td>필수</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`schedules[].schedule_id`</td>
		<td>string</td>
		<td>Y</td>
		<td>일정 식별자</td>
	</tr>
	<tr>
		<td>`schedules[].title`</td>
		<td>string</td>
		<td>Y</td>
		<td>일정 제목</td>
	</tr>
	<tr>
		<td>`schedules[].category`</td>
		<td>string</td>
		<td>Y</td>
		<td>분류 (예: `"병원"` · `"카드값"`). 알림 시점 규칙이 여기서 갈린다</td>
	</tr>
	<tr>
		<td>`schedules[].source`</td>
		<td>enum</td>
		<td>Y</td>
		<td>`manual` (사용자가 말해서 생긴 것) \| `auto` (계좌 연동에서 자동 감지)</td>
	</tr>
	<tr>
		<td>`schedules[].event_date`</td>
		<td>`YYYY-MM-DD`</td>
		<td>Y</td>
		<td>날짜</td>
	</tr>
	<tr>
		<td>`schedules[].event_time`</td>
		<td>`HH:mm` \| null</td>
		<td>Y (값은 null 가능)</td>
		<td>★ **시각은 없을 수 있다.** 없을 때의 방문 시각 계산은 서버가 처리한다</td>
	</tr>
	<tr>
		<td>`schedules[].event_datetime_display`</td>
		<td>string</td>
		<td>Y</td>
		<td>화면·음성용 표시 문자열</td>
	</tr>
	<tr>
		<td>`schedules[].address`</td>
		<td>object \| null</td>
		<td>Y (값은 null 가능)</td>
		<td>장소. 없으면 `null`</td>
	</tr>
	<tr>
		<td>`schedules[].address.address_id`</td>
		<td>string</td>
		<td>`address`가 있으면 Y</td>
		<td>주소 식별자</td>
	</tr>
	<tr>
		<td>`schedules[].address.address_text`</td>
		<td>string</td>
		<td>`address`가 있으면 Y</td>
		<td>사용자가 말한 장소 그대로</td>
	</tr>
	<tr>
		<td>`schedules[].address.lat` / `lng`</td>
		<td>number</td>
		<td>`address`가 있으면 Y</td>
		<td>좌표. **방문 최적화가 이 값을 쓴다**</td>
	</tr>
	<tr>
		<td>`schedules[].notification`</td>
		<td>object</td>
		<td>Y</td>
		<td>예약된 알림</td>
	</tr>
	<tr>
		<td>`schedules[].notification.scheduled_at`</td>
		<td>string (ISO 8601)</td>
		<td>Y</td>
		<td>알림 예정 시각</td>
	</tr>
	<tr>
		<td>`schedules[].notification.sent`</td>
		<td>boolean</td>
		<td>Y</td>
		<td>이미 보냈는지</td>
	</tr>
</table>

#### E-2. `GET /schedules/{schedule_id}` — 일정 상세

- **언제**: `S-SCHEDULE-DETAIL` 진입, 일정 알림을 탭했을 때의 딥링크.
- **응답**: E-1의 목록 항목과 **같은 스키마 + `created_at`**.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>추가 필드</td>
		<td>타입</td>
		<td>필수</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`created_at`</td>
		<td>string (ISO 8601)</td>
		<td>Y</td>
		<td>등록 시각</td>
	</tr>
</table>

<table header-row="true" fit-page-width="true">
	<tr>
		<td>에러</td>
		<td>언제</td>
	</tr>
	<tr>
		<td>`404 NOT_FOUND`</td>
		<td>없는 일정 (삭제된 일정의 알림을 탭한 경우 포함)</td>
	</tr>
</table>

#### E-3. `PATCH /schedules/{schedule_id}` — 일정 수정

**바꿀 필드만** 보낸다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>타입</td>
		<td>필수</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`title`</td>
		<td>string</td>
		<td>N</td>
		<td>제목</td>
	</tr>
	<tr>
		<td>`category`</td>
		<td>string</td>
		<td>N</td>
		<td>분류</td>
	</tr>
	<tr>
		<td>`event_date`</td>
		<td>`YYYY-MM-DD`</td>
		<td>N</td>
		<td>날짜</td>
	</tr>
	<tr>
		<td>`event_time`</td>
		<td>`HH:mm` \| null</td>
		<td>N</td>
		<td>시각. `null`을 보내면 시각을 지운다</td>
	</tr>
	<tr>
		<td>`address`</td>
		<td>object \| null</td>
		<td>N</td>
		<td>장소</td>
	</tr>
</table>

```jsonc
// 요청 — 바꿀 필드만
{ "title": "○○정형외과", "event_time": "15:00" }

// 200 — 갱신된 일정 전체
{ "schedule_id": "sc_...", "title": "○○정형외과", "event_time": "15:00", ... }
```

**응답**: 갱신된 일정 전체 (E-2와 같은 스키마).

**비고 — 두 가지 규칙**
1. `source: "auto"`인 일정도 **수정할 수 있다**(자동 감지값이 틀릴 수 있으므로). 수정하면 **`source`가 `manual`로 바뀐다** — 다음 동기화가 사용자 수정을 덮어쓰지 않게 하기 위해서다.
2. **장소가 바뀌어도 이미 확정된 예약을 자동으로 바꾸지 않는다.** 초안 단계였다면 다음 계산에 반영된다.

**부수효과**: 날짜·시각이 바뀌면 예약된 알림도 다시 계산된다.

#### E-4. `DELETE /schedules/{schedule_id}` — 일정 삭제

- **응답**: `204 No Content`.
- **부수효과**: 예약된 알림도 함께 취소된다.

---

### F. 예약 · 지점

예약 생애주기 3단계가 그대로 API가 된다 — **초안은 조회·수정만 하고, 확정할 때만 대화 응답이 된다.**

<table header-row="true" fit-page-width="true">
	<tr>
		<td>단계</td>
		<td>어디에 있나</td>
		<td>예약 슬롯 차감</td>
		<td>엔드포인트</td>
	</tr>
	<tr>
		<td>초안 (draft)</td>
		<td>**세션 인메모리** — 관계형 row 없음</td>
		<td>없음</td>
		<td>`GET`/`PATCH /reservations/draft`</td>
	</tr>
	<tr>
		<td>확정 예약</td>
		<td>DB</td>
		<td>**여기서만 일어난다**</td>
		<td>`POST /reservations`</td>
	</tr>
	<tr>
		<td>취소</td>
		<td>DB</td>
		<td>1 복원</td>
		<td>`DELETE /reservations/{reservation_id}`</td>
	</tr>
</table>

<callout icon="💡" color="blue_bg">
	**상담 예약도 이 경로를 그대로 쓴다.** 상담유형·희망일시는 대화로 채우고, 지점·시각은 초안 자동 생성이 만든다. 전용 엔드포인트나 전용 화면이 없고 `business_type`으로만 갈린다.
</callout>

#### F-1. `GET /reservations/draft` — 예약 초안 조회 〔리소스〕

지금 세션에 들고 있는 예약 초안을 읽는다.

- **언제**: `S-RESERVATION-DETAIL` 진입, `409 SLOT_UNAVAILABLE`을 받은 뒤 재조회.
- **파라미터**: 없다 — **초안은 세션 인메모리라 경로에 세션 ID가 없고 토큰으로 식별된다.**

```jsonc
// 200
{ "draft": {
    "task_instance_id": "ti_...",
    "step_progress_id": "pg_...",              // 확정 시 멱등성 키로 되돌려준다
    "business_type": "FR-S-FIN-07",
    "receipt_number": "2026-0913",             // 선처리로 발급된 접수번호. 없으면 null
    "org": { "org_id": "org_...", "name": "○○지점",
             "address": "서울 ○○구 ○○로 12", "lat": 37.5, "lng": 127.0,
             "distance_m": 820, "distance_display": "걸어서 10분" },
    "slot_id": "sl_...",
    "visit_datetime": "2026-09-15T15:30:00+09:00",
    "visit_datetime_display": "9월 15일 (화) 오후 3시 30분",
    "source": "visit03_optimized",             // "auto_nearest" | "visit03_optimized" | "user_selected"
    "optimization_reason": "화요일 병원 가시는 길에 있어서요",   // null 가능
    "time_estimated": true,
    "preparation": ["신분증"],
    "expected_duration_min": 10 } }
```

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>타입</td>
		<td>필수</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`draft.task_instance_id`</td>
		<td>string</td>
		<td>Y</td>
		<td>어느 업무 인스턴스의 방문인지</td>
	</tr>
	<tr>
		<td>`draft.step_progress_id`</td>
		<td>string</td>
		<td>Y</td>
		<td>★ **확정 시 멱등성 키로 그대로 되돌려주는 값**</td>
	</tr>
	<tr>
		<td>`draft.business_type`</td>
		<td>string</td>
		<td>Y</td>
		<td>업무 종류 (요구사항 ID 형태)</td>
	</tr>
	<tr>
		<td>`draft.receipt_number`</td>
		<td>string \| null</td>
		<td>Y (값은 null 가능)</td>
		<td>앞 단계를 비대면으로 끝내면서 발급된 **접수번호**. 통장 재발급처럼 신청을 먼저 처리한 업무에만 값이 있고, 처음부터 대면인 상담 업무는 `null`이다. `S-RESERVATION-DETAIL`이 이 값을 그대로 보여준다</td>
	</tr>
	<tr>
		<td>`draft.org`</td>
		<td>object</td>
		<td>Y</td>
		<td>제안된 지점</td>
	</tr>
	<tr>
		<td>`draft.org.org_id` / `name` / `address`</td>
		<td>string</td>
		<td>Y</td>
		<td>지점 식별자 / 이름 / 주소</td>
	</tr>
	<tr>
		<td>`draft.org.lat` / `lng`</td>
		<td>number</td>
		<td>Y</td>
		<td>좌표</td>
	</tr>
	<tr>
		<td>`draft.org.distance_m`</td>
		<td>integer (m)</td>
		<td>Y</td>
		<td>거리 원값</td>
	</tr>
	<tr>
		<td>`draft.org.distance_display`</td>
		<td>string</td>
		<td>Y</td>
		<td>서버가 만든 표시 문자열 (`"걸어서 10분"`)</td>
	</tr>
	<tr>
		<td>`draft.slot_id`</td>
		<td>string</td>
		<td>Y</td>
		<td>제안된 예약 슬롯</td>
	</tr>
	<tr>
		<td>`draft.visit_datetime` / `visit_datetime_display`</td>
		<td>string / string</td>
		<td>Y</td>
		<td>방문 일시 / 표시 문자열</td>
	</tr>
	<tr>
		<td>`draft.source`</td>
		<td>enum</td>
		<td>Y</td>
		<td>`auto_nearest` (가까운 곳 자동) \| `visit03_optimized` (다른 일정에 맞춰 최적화) \| `user_selected` (사용자가 직접 고름)</td>
	</tr>
	<tr>
		<td>`draft.optimization_reason`</td>
		<td>string \| null</td>
		<td>Y (값은 null 가능)</td>
		<td>왜 이 시각·지점인지. `source`가 `visit03_optimized`일 때만 값이 있다</td>
	</tr>
	<tr>
		<td>`draft.time_estimated`</td>
		<td>boolean</td>
		<td>Y</td>
		<td>시각을 추정했는지. `true`면 화면에서 추정임을 숨기지 않는다</td>
	</tr>
	<tr>
		<td>`draft.preparation`</td>
		<td>array\<string\></td>
		<td>Y</td>
		<td>준비물 (예: `["신분증"]`)</td>
	</tr>
	<tr>
		<td>`draft.expected_duration_min`</td>
		<td>integer (분)</td>
		<td>Y</td>
		<td>예상 소요시간</td>
	</tr>
</table>

<table header-row="true" fit-page-width="true">
	<tr>
		<td>에러</td>
		<td>언제</td>
	</tr>
	<tr>
		<td>`404 NOT_FOUND`</td>
		<td>초안이 없다 — 대면 단계가 없거나 세션이 끊겼다. 클라이언트는 `S-RESERVATION-LIST`의 "예약 미정" 항목에서 다시 시작한다</td>
	</tr>
</table>

**비고**: `source: "user_selected"`인 초안은 이후 최적화 계산이 다시 돌아도 **덮어쓰지 않는다.**

#### F-2. `PATCH /reservations/draft` — 초안 지점/시각 변경 〔리소스〕

**아무것도 확정되지 않는다. 예약 슬롯 차감도 없다.**

- **언제**: `S-BRANCH-SELECT`에서 다른 지점을 골랐을 때, `S-SLOT-SELECT`에서 다른 시각을 골랐을 때.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>타입</td>
		<td>필수</td>
		<td>제약</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`org_id`</td>
		<td>string</td>
		<td>둘 중 하나</td>
		<td>`slot_id`와 함께 보내지 않는다</td>
		<td>지점 변경 → **그 지점의 가장 이른 가용 슬롯으로 시각이 재계산된다**</td>
	</tr>
	<tr>
		<td>`slot_id`</td>
		<td>string</td>
		<td>둘 중 하나</td>
		<td>`org_id`와 함께 보내지 않는다</td>
		<td>같은 지점의 다른 시각으로 변경</td>
	</tr>
</table>

```jsonc
// 요청 — 둘 중 하나만 보낸다
{ "org_id": "org_..." }     // 지점 변경 → 그 지점의 가장 이른 가용 슬롯으로 시각 재계산
{ "slot_id": "sl_..." }     // 같은 지점의 다른 시각으로 변경

// 200 — 갱신된 draft 객체 (GET과 동일 스키마, source는 "user_selected"로 바뀜)
```

**응답**: F-1과 같은 `draft` 객체. **`source`가 `user_selected`로 바뀐다.**

<table header-row="true" fit-page-width="true">
	<tr>
		<td>에러</td>
		<td>언제</td>
	</tr>
	<tr>
		<td>`409 SLOT_UNAVAILABLE`</td>
		<td>고른 예약 슬롯이 그새 만석</td>
	</tr>
	<tr>
		<td>`404 NOT_FOUND`</td>
		<td>초안 없음</td>
	</tr>
</table>

#### F-3. `POST /reservations` — 예약 확정 신청 〔대화 응답〕

<callout icon="⚠️" color="yellow_bg">
	**여기서만 예약이 생성되고 예약 슬롯이 차감된다.** 이 호출 전까지는 아무것도 확정되지 않는다.
</callout>

- **언제**: `S-RESERVATION-DETAIL`의 "이대로 예약 신청".

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>타입</td>
		<td>필수</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`step_progress_id`</td>
		<td>string</td>
		<td>Y</td>
		<td>★ **멱등성 키.** `GET /reservations/draft`에서 받은 값을 그대로 되돌려준다</td>
	</tr>
	<tr>
		<td>`org_id`</td>
		<td>string</td>
		<td>Y</td>
		<td>확정할 지점</td>
	</tr>
	<tr>
		<td>`slot_id`</td>
		<td>string</td>
		<td>Y</td>
		<td>확정할 예약 슬롯</td>
	</tr>
</table>

```jsonc
// 요청
{ "step_progress_id": "pg_...",     // 멱등성 키 (draft에서 받은 값)
  "org_id": "org_...",
  "slot_id": "sl_..." }

// 202 → 폴링 → "네, ○○지점 9월 15일 오후 3시 반으로 예약했어요. 신분증만 챙겨 가세요."
{ "request_id": "rq_...", "poll_after_ms": 500,
  "receipt_number": "2026-0913" }   // 선처리 접수번호. 없으면 null
```

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>타입</td>
		<td>필수</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`request_id`</td>
		<td>string</td>
		<td>Y</td>
		<td>폴링에 쓸 값</td>
	</tr>
	<tr>
		<td>`poll_after_ms`</td>
		<td>integer (ms)</td>
		<td>Y</td>
		<td>다음 폴링까지</td>
	</tr>
	<tr>
		<td>`receipt_number`</td>
		<td>string \| null</td>
		<td>Y (값은 null 가능)</td>
		<td>확정된 예약이 물고 있는 **접수번호** — 초안의 값이 그대로 이어진다. 선처리 없이 처음부터 대면인 업무는 `null`. 확정 직후 화면이 접수번호를 잃지 않도록 `202`에 함께 싣는다</td>
	</tr>
</table>

<table header-row="true" fit-page-width="true">
	<tr>
		<td>에러</td>
		<td>언제 · 클라이언트 동작</td>
	</tr>
	<tr>
		<td>`409 SLOT_UNAVAILABLE`</td>
		<td>신청 순간 만석. **서버가 초안을 다음 가용 슬롯으로 갱신해둔다** → 클라이언트는 `GET /reservations/draft`로 다시 받아 `S-RESERVATION-DETAIL`을 재표시한다</td>
	</tr>
	<tr>
		<td>`404 NOT_FOUND`</td>
		<td>초안이 없거나 지점·슬롯이 없음</td>
	</tr>
</table>

<callout icon="⚠️" color="yellow_bg">
	**만석일 때 조용히 다른 시각으로 예약하지 않는다.** 서버가 다음 슬롯을 초안에 준비해두더라도, **확정은 반드시 사용자가 다시 눌러야** 이뤄진다.
</callout>

**멱등성**: 같은 `step_progress_id`로 재요청이 오면, 이미 확정됐을 경우 **기존 예약으로 대화 응답을 재생성**한다. 중복 예약을 만들지 않는다.

**부수효과**: 등록된 보호자가 있으면 이 시점에 SMS가 발송된다(스트레치 범위). **클라이언트가 트리거하는 API를 두지 않는다** — 보호자 등록 자체가 사전 동의를 겸하므로 매번 확인하지 않고, 서버 부수효과로 처리한다.

#### F-4. `GET /reservations` — 예약 목록 〔리소스〕

확정 예약과 **"예약 미정" 대면 단계**를 함께 반환한다.

- **언제**: `S-HOME-SENIOR`, `S-RESERVATION-LIST`.

```jsonc
// 200
{ "reservations": [
    { "reservation_id": "rs_...", "status": "reserved",
      "business_type": "FR-S-FIN-07", "business_name": "통장 재발급",
      "receipt_number": "2026-0913",          // 선처리 접수번호. 없으면 null
      "org": { "org_id": "org_...", "name": "○○지점", "address": "..." },
      "visit_datetime": "2026-09-15T15:30:00+09:00",
      "visit_datetime_display": "9월 15일 (화) 오후 3시 30분",
      "preparation": ["신분증"],
      "optimized_yn": true, "optimization_reason": "화요일 병원 가시는 길에 있어서요" } ],

  "pending_visits": [                       // 대면 단계인데 아직 예약을 안 잡은 것
    { "task_instance_id": "ti_...", "step_progress_id": "pg_...",
      "business_type": "FR-S-FIN-09", "business_name": "대출 상담",
      "receipt_number": null,
      "description": "예약을 아직 안 잡으셨어요" } ] }
```

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>타입</td>
		<td>필수</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`reservations[].reservation_id`</td>
		<td>string</td>
		<td>Y</td>
		<td>예약 식별자</td>
	</tr>
	<tr>
		<td>`reservations[].status`</td>
		<td>enum</td>
		<td>Y</td>
		<td>`reserved` \| `cancelled` \| `completed` — **초안 상태는 없다**</td>
	</tr>
	<tr>
		<td>`reservations[].business_type` / `business_name`</td>
		<td>string</td>
		<td>Y</td>
		<td>업무 종류 코드 / 사용자에게 보여줄 이름</td>
	</tr>
	<tr>
		<td>`reservations[].receipt_number`</td>
		<td>string \| null</td>
		<td>Y (값은 null 가능)</td>
		<td>앞 단계를 비대면으로 끝내면서 발급된 **접수번호**. 없으면 `null`. `pending_visits[]`의 같은 이름 필드와 **의미도 타입도 같다** — 예약을 잡았는지와 무관하게 그 방문이 물고 있는 값이다</td>
	</tr>
	<tr>
		<td>`reservations[].org`</td>
		<td>object</td>
		<td>Y</td>
		<td>지점 (`org_id` · `name` · `address`)</td>
	</tr>
	<tr>
		<td>`reservations[].visit_datetime` / `visit_datetime_display`</td>
		<td>string / string</td>
		<td>Y</td>
		<td>방문 일시 / 표시 문자열</td>
	</tr>
	<tr>
		<td>`reservations[].preparation`</td>
		<td>array\<string\></td>
		<td>Y</td>
		<td>준비물</td>
	</tr>
	<tr>
		<td>`reservations[].optimized_yn`</td>
		<td>boolean</td>
		<td>Y</td>
		<td>다른 일정에 맞춰 최적화된 예약인지</td>
	</tr>
	<tr>
		<td>`reservations[].optimization_reason`</td>
		<td>string \| null</td>
		<td>Y (값은 null 가능)</td>
		<td>최적화 이유</td>
	</tr>
	<tr>
		<td>`pending_visits[]`</td>
		<td>array</td>
		<td>Y</td>
		<td>대면 단계인데 아직 예약을 잡지 않은 것. 비어 있을 수 있다</td>
	</tr>
	<tr>
		<td>`pending_visits[].task_instance_id` / `step_progress_id`</td>
		<td>string</td>
		<td>Y</td>
		<td>어느 업무의 어느 단계인지</td>
	</tr>
	<tr>
		<td>`pending_visits[].business_type` / `business_name`</td>
		<td>string</td>
		<td>Y</td>
		<td>업무 종류 / 이름</td>
	</tr>
	<tr>
		<td>`pending_visits[].receipt_number`</td>
		<td>string \| null</td>
		<td>Y (값은 null 가능)</td>
		<td>선처리로 발급된 접수번호가 있으면 그 값</td>
	</tr>
	<tr>
		<td>`pending_visits[].description`</td>
		<td>string</td>
		<td>Y</td>
		<td>화면에 그대로 쓸 안내 문구</td>
	</tr>
</table>

**비고**: `pending_visits`가 조회되려면 단계 진행 row가 인스턴스 생성 시점에 미리 만들어져 있어야 한다. BE 구현에서 이 전제가 깨지면 목록이 비어 보인다.

#### F-5. `DELETE /reservations/{reservation_id}` — 예약 취소 〔대화 응답〕

- **언제**: `S-RESERVATION-LIST`.
- **요청 본문**: 없음.

```jsonc
// 202 → 폴링 → "네, 취소했어요."
{ "request_id": "rq_...", "poll_after_ms": 500 }
```

<table header-row="true" fit-page-width="true">
	<tr>
		<td>에러</td>
		<td>언제 · 클라이언트 동작</td>
	</tr>
	<tr>
		<td>`409 RESERVATION_ALREADY_CANCELLED`</td>
		<td>그 예약이 이미 `cancelled` 또는 `completed`다 → **일반 오류 문구를 띄우지 않고** `GET /reservations`로 목록을 다시 조회해 현재 상태를 보여준다</td>
	</tr>
	<tr>
		<td>`404 NOT_FOUND`</td>
		<td>없는 예약 식별자</td>
	</tr>
</table>

**부수효과**: 그 예약 슬롯의 가용 인원이 **1 복원**된다.

**같은 취소가 두 번 눌린 경우**: 두 번째 호출은 `409 RESERVATION_ALREADY_CANCELLED`다. 슬롯이 두 번 복원되지 않도록 상태를 먼저 확인하고 거절한다. 클라이언트는 이 코드를 사용자에게 실패로 보여주지 않는다 — 이미 원하는 상태이므로 목록만 갱신한다.

#### F-6. `GET /branches` — 지점 목록 〔리소스〕

- **언제**: `S-BRANCH-SELECT` 진입. 이 화면은 **클라이언트 내부 이동**이라 서버 신호 없이 열리지만 목록 데이터는 여기서 받는다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>파라미터</td>
		<td>위치</td>
		<td>타입</td>
		<td>필수</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`lat`</td>
		<td>쿼리</td>
		<td>number</td>
		<td>N</td>
		<td>기기 현재 위도. **위치 권한이 없거나 거부됐으면 생략한다**</td>
	</tr>
	<tr>
		<td>`lng`</td>
		<td>쿼리</td>
		<td>number</td>
		<td>N</td>
		<td>기기 현재 경도. `lat`과 함께 생략한다</td>
	</tr>
	<tr>
		<td>`date`</td>
		<td>쿼리</td>
		<td>`YYYY-MM-DD`</td>
		<td>N</td>
		<td>이 날짜의 예약 가능 여부로 `available`을 판단한다</td>
	</tr>
</table>

```jsonc
// 200
{ "branches": [
    { "org_id": "org_1", "name": "○○지점", "address": "서울 ○○구 ○○로 12",
      "lat": 37.5, "lng": 127.0,
      "distance_m": 820, "distance_display": "걸어서 10분",
      "available": true, "availability_display": "이 날 예약 가능",
      "business_hours_display": "평일 09:00~16:00" },
    { "org_id": "org_2", "name": "△△지점", "...": "...",
      "available": false, "availability_display": "예약 가능한 시간 없음" } ],
  "distance_origin": "device" }              // "device" | "home" — 무엇을 기준으로 쟀는지
```

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>타입</td>
		<td>필수</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`branches[].org_id` / `name` / `address`</td>
		<td>string</td>
		<td>Y</td>
		<td>지점 식별자 / 이름 / 주소</td>
	</tr>
	<tr>
		<td>`branches[].lat` / `lng`</td>
		<td>number</td>
		<td>Y</td>
		<td>지점 좌표</td>
	</tr>
	<tr>
		<td>`branches[].distance_m` / `distance_display`</td>
		<td>integer / string</td>
		<td>Y</td>
		<td>거리 원값 / 표시 문자열</td>
	</tr>
	<tr>
		<td>`branches[].available`</td>
		<td>boolean</td>
		<td>Y</td>
		<td>그 날 예약 가능한 슬롯이 있는지</td>
	</tr>
	<tr>
		<td>`branches[].availability_display`</td>
		<td>string</td>
		<td>Y</td>
		<td>가능/불가를 사용자 문구로 (`"예약 가능한 시간 없음"`)</td>
	</tr>
	<tr>
		<td>`branches[].business_hours_display`</td>
		<td>string</td>
		<td>Y</td>
		<td>영업시간 표시 문자열</td>
	</tr>
	<tr>
		<td>`distance_origin`</td>
		<td>enum</td>
		<td>Y</td>
		<td>`device` (기기 위치 기준) \| `home` (거주지 기준). 무엇으로 쟀는지 화면이 알 수 있게</td>
	</tr>
</table>

**비고 — 두 가지 규칙**
1. **거리 기준점은 기기 현재 위치다.** 클라이언트가 `lat`/`lng`를 실어 보내고, **권한이 없으면 두 값을 생략한다** — 그러면 서버가 거주지 좌표로 계산하고 `distance_origin: "home"`을 내려보낸다. **권한 거부가 기능 실패로 이어지지 않는다.**
2. **예약 불가 지점도 목록에서 숨기지 않는다** — "가까운 곳이 있는데 왜 안 보이지"라는 혼란을 막고 대신 불가임을 명시한다.

<callout icon="💡" color="blue_bg">
	**초안 자동 생성은 여전히 거주지 기준이다.** 사용자가 화면을 보고 있지 않은 백그라운드 계산이라 기기 위치를 쓸 수 없다. **두 기준이 다른 것은 의도된 것이다** — 시스템이 알아서 정할 때는 집에서 출발한다고 보고, 사용자가 직접 고를 때는 지금 있는 곳을 기준으로 보여준다.
</callout>

#### F-7. `GET /branches/{org_id}/slots` — 예약 슬롯 목록 〔리소스〕

- **언제**: `S-SLOT-SELECT` 진입.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>파라미터</td>
		<td>위치</td>
		<td>타입</td>
		<td>필수</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`org_id`</td>
		<td>경로</td>
		<td>string</td>
		<td>Y</td>
		<td>지점</td>
	</tr>
	<tr>
		<td>`date`</td>
		<td>쿼리</td>
		<td>`YYYY-MM-DD`</td>
		<td>**Y (필수)**</td>
		<td>조회할 날짜</td>
	</tr>
</table>

```jsonc
// 200
{ "org_id": "org_1", "date": "2026-09-15",
  "slots": [
    { "slot_id": "sl_1", "start_time": "09:00", "end_time": "09:30",
      "start_time_display": "오전 9시", "available_count": 2, "available": true },
    { "slot_id": "sl_2", "start_time": "09:30", "end_time": "10:00",
      "start_time_display": "오전 9시 30분", "available_count": 0, "available": false } ] }
```

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>타입</td>
		<td>필수</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`org_id` / `date`</td>
		<td>string / `YYYY-MM-DD`</td>
		<td>Y</td>
		<td>요청한 값 echo</td>
	</tr>
	<tr>
		<td>`slots[].slot_id`</td>
		<td>string</td>
		<td>Y</td>
		<td>예약 슬롯 식별자. `PATCH /reservations/draft`·`POST /reservations`에 싣는다</td>
	</tr>
	<tr>
		<td>`slots[].start_time` / `end_time`</td>
		<td>`HH:mm`</td>
		<td>Y</td>
		<td>30분 단위 시간대</td>
	</tr>
	<tr>
		<td>`slots[].start_time_display`</td>
		<td>string</td>
		<td>Y</td>
		<td>표시 문자열 (`"오전 9시 30분"`)</td>
	</tr>
	<tr>
		<td>`slots[].available_count`</td>
		<td>integer</td>
		<td>Y</td>
		<td>남은 인원</td>
	</tr>
	<tr>
		<td>`slots[].available`</td>
		<td>boolean</td>
		<td>Y</td>
		<td>`available_count > 0`</td>
	</tr>
</table>

**비고**: `available_count`가 0인 슬롯도 **반환하되** `available: false`로 표시한다 — 클라이언트는 비활성 상태로 그린다.

---

### G. 설정 · 기타 · 미디어

#### G-1. `GET /favorites` — 즐겨찾는 수취인 목록 〔리소스〕

```jsonc
// 200
{ "favorites": [
    { "favorite_id": "fv_...", "alias": "딸",
      "bank_name": "국민은행", "account_number_masked": "1234-**-****78",
      "holder_name": "홍○○",              // 등록 시 계좌실명조회로 확인한 예금주
      "created_at": "..." } ] }
```

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>타입</td>
		<td>필수</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`favorites[].favorite_id`</td>
		<td>string</td>
		<td>Y</td>
		<td>식별자</td>
	</tr>
	<tr>
		<td>`favorites[].alias`</td>
		<td>string</td>
		<td>Y</td>
		<td>사용자가 부르는 이름 (`"딸"`). **발화에서 이 값으로 수취인이 확정된다**</td>
	</tr>
	<tr>
		<td>`favorites[].bank_name` / `account_number_masked`</td>
		<td>string</td>
		<td>Y</td>
		<td>은행 / 마스킹 계좌번호</td>
	</tr>
	<tr>
		<td>`favorites[].holder_name`</td>
		<td>string</td>
		<td>Y</td>
		<td>**등록 시 계좌실명조회로 확인한 예금주명**</td>
	</tr>
	<tr>
		<td>`favorites[].created_at`</td>
		<td>string (ISO 8601)</td>
		<td>Y</td>
		<td>등록 시각</td>
	</tr>
</table>

#### G-2. `POST /favorites` — 수취인 추가 〔리소스〕

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>타입</td>
		<td>필수</td>
		<td>제약</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`alias`</td>
		<td>string</td>
		<td>Y</td>
		<td>사용자 내에서 중복 불가</td>
		<td>부를 이름</td>
	</tr>
	<tr>
		<td>`bank_code`</td>
		<td>string</td>
		<td>Y</td>
		<td>표준 은행 코드 (예: `"004"`)</td>
		<td>수취 은행</td>
	</tr>
	<tr>
		<td>`account_number`</td>
		<td>string</td>
		<td>Y</td>
		<td>하이픈 없는 숫자 문자열</td>
		<td>수취 계좌번호</td>
	</tr>
</table>

```jsonc
// 요청
{ "alias": "딸", "bank_code": "004", "account_number": "123456789012" }

// 201
{ "favorite_id": "fv_...", "alias": "딸", "holder_name": "홍○○", ... }
```

**응답**: `201 Created`. 필드는 G-1의 항목과 같다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>에러</td>
		<td>언제</td>
	</tr>
	<tr>
		<td>`404 NOT_FOUND`</td>
		<td>존재하지 않는 계좌 (계좌실명조회 실패)</td>
	</tr>
	<tr>
		<td>`409 FAVORITE_ALIAS_DUPLICATE`</td>
		<td>같은 별칭이 이미 있음 — 별칭은 사용자 안에서 유일해야 한다. 클라이언트는 별칭을 바꾸도록 안내한다</td>
	</tr>
</table>

<callout icon="⚠️" color="yellow_bg">
	**서버가 계좌실명조회로 예금주명을 확인한 뒤 저장한다.** 이후 송금에서 이 별칭이 **재확인 없이** 쓰이므로 등록 시점에 확인해야 한다. 매번 물으면 "딸에게 보내기"의 편의가 사라지고, 확인하지 않으면 잘못된 계좌가 별칭 뒤에 숨는다.
</callout>

#### G-3. `DELETE /favorites/{favorite_id}` — 수취인 삭제 〔리소스〕

- **응답**: `204 No Content`.

#### G-4. `GET /autotransfers` — 자동이체 규칙 목록 〔리소스〕

```jsonc
// 200
{ "rules": [
    { "rule_id": "at_...", "target_org": "한국전력",
      "amount": 42000, "amount_display": "42,000원",
      "cycle": "매월 25일", "status": "active", "created_at": "..." } ] }
```

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>타입</td>
		<td>필수</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`rules[].rule_id`</td>
		<td>string</td>
		<td>Y</td>
		<td>규칙 식별자</td>
	</tr>
	<tr>
		<td>`rules[].target_org`</td>
		<td>string</td>
		<td>Y</td>
		<td>납부기관명</td>
	</tr>
	<tr>
		<td>`rules[].amount` / `amount_display`</td>
		<td>integer / string</td>
		<td>Y</td>
		<td>금액 / 표시 문자열</td>
	</tr>
	<tr>
		<td>`rules[].cycle`</td>
		<td>string</td>
		<td>Y</td>
		<td>주기 표시 문자열 (`"매월 25일"`)</td>
	</tr>
	<tr>
		<td>`rules[].status`</td>
		<td>enum</td>
		<td>Y</td>
		<td>`active` \| `cancelled`</td>
	</tr>
	<tr>
		<td>`rules[].created_at`</td>
		<td>string (ISO 8601)</td>
		<td>Y</td>
		<td>등록 시각</td>
	</tr>
</table>

#### G-5. `DELETE /autotransfers/{rule_id}` — 자동이체 해지 〔대화 응답〕

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>타입</td>
		<td>필수</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`progress_id`</td>
		<td>string</td>
		<td>Y</td>
		<td>본인 확인(`SELF_AUTH`)을 거쳐 받은 값. **멱등성 키**</td>
	</tr>
</table>

```jsonc
// 요청
{ "progress_id": "pg_..." }        // SELF_AUTH를 거쳐 받은 값
// 202 → 폴링 → "한국전력 자동이체 해지했어요."
```

<callout icon="💡" color="blue_bg">
	**등록·변경 API가 없고 해지만 있는 이유**: 등록은 대화로 필드를 채워 `POST /actions/{action_progress_id}/complete` 안에서 이뤄진다. 그런데 **해지 경로가 없으면 사용자가 나중에 끊을 방법이 없다** — 목록 화면에서 직접 끊을 수 있도록 이 하나만 엔드포인트로 둔다.
</callout>

<callout icon="🧪" color="gray_bg">
	**해커톤 범위**: 자동이체는 **규칙 등록까지만** 만든다. 스케줄러가 매달 실제로 이체를 실행하는 부분은 구현하지 않는다.
</callout>

#### G-6. `PUT /accounts/representative` — 대표 계좌 지정 〔리소스〕

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>타입</td>
		<td>필수</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`account_id`</td>
		<td>string</td>
		<td>Y</td>
		<td>대표로 지정할 계좌</td>
	</tr>
</table>

```jsonc
// 요청
{ "account_id": "ac_..." }
// 200
{ "account_id": "ac_...", "is_representative": true }
```

**비고**: 대표 계좌가 있으면 송금·조회에서 **계좌를 묻는 단계를 생략할 수 있다.** "잔액 얼마야?"에 계좌를 되묻지 않는 근거가 이 값이다.

#### G-7. `POST /devices/fcm-token` — 푸시 토큰 등록·갱신 〔리소스〕

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>타입</td>
		<td>필수</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`fcm_token`</td>
		<td>string</td>
		<td>Y</td>
		<td>푸시 토큰. 서버는 이 값을 **그 기기의 `DEVICE.fcm_token`에 저장한다**</td>
	</tr>
</table>

```jsonc
// 요청
{ "fcm_token": "..." }
// 204
```

**응답**: `204 No Content`. `X-Device-Id` 기준으로 갱신한다 — 같은 기기의 이전 토큰을 덮어쓴다.

**부수효과**: 이 호출이 **`DEVICE.fcm_token`(nullable)을 갱신하는 유일한 경로다.** 일정 알림·송금 결과 확정 푸시를 보낼 때 서버가 그 사용자의 기기에서 이 값을 읽어 쓴다. 값이 비어 있으면 알림이 조용히 사라지므로, 앱은 **최초 실행 시와 OS가 토큰 갱신을 알릴 때마다** 이 경로를 부른다.

#### G-8. `GET /media/tts/{audio_id}.mp3` — TTS 오디오

<table header-row="true" fit-page-width="true">
	<tr>
		<td>파라미터</td>
		<td>위치</td>
		<td>타입</td>
		<td>필수</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`audio_id`</td>
		<td>경로</td>
		<td>string</td>
		<td>Y</td>
		<td>대화 응답의 `audio_url`을 **그대로 요청한다.** 클라이언트가 URL을 조립하지 않는다</td>
	</tr>
</table>

- **응답**: `200`, `Content-Type: audio/mpeg`, 본문은 MP3 바이너리.
- **인증**: **`Authorization` 필요.** 대화 내용이 음성으로 담겨 있어 공개 URL로 두지 않는다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>에러</td>
		<td>언제 · 클라이언트 동작</td>
	</tr>
	<tr>
		<td>`404 NOT_FOUND`</td>
		<td>30분이 지나 삭제됨 → **`message`만 말풍선으로 표시하고 대화를 계속한다.** 오류로 다루지 않는다</td>
	</tr>
</table>

#### G-9. (참고) 서버 → 클라이언트 푸시 페이로드

API가 아니라 **알림 페이로드 계약**이다. 클라이언트가 호출하지 않고 서버가 보낸다. 엔드포인트 개수에 포함되지 않는다.

```jsonc
// schedule_reminder — 일정 알림
{ "type": "schedule_reminder",
  "schedule_id": "sc_...", "title": "병원",
  "body": "내일 병원 가시는 날이에요" }        // 탭 → S-SCHEDULE-DETAIL

// transfer_resolved — unknown이던 거래가 확정됨
{ "type": "transfer_resolved",
  "transaction_id": "tx_...", "status": "completed",
  "body": "아까 보내신 5만원, 잘 전달됐어요" }  // 탭 → S-HOME-SENIOR
```

<table header-row="true" fit-page-width="true">
	<tr>
		<td>`type`</td>
		<td>필드</td>
		<td>언제 오나</td>
		<td>탭하면</td>
	</tr>
	<tr>
		<td>`schedule_reminder`</td>
		<td>`schedule_id` · `title` · `body`</td>
		<td>금융 일정은 1일 전 09:00 + 당일 09:00, 개인 일정은 당일 09:00(시각이 있으면 1시간 전 추가)</td>
		<td>`S-SCHEDULE-DETAIL`</td>
	</tr>
	<tr>
		<td>`transfer_resolved`</td>
		<td>`transaction_id` · `status` · `body`</td>
		<td>`unknown`이던 송금 결과가 확정됐을 때</td>
		<td>`S-HOME-SENIOR`</td>
	</tr>
</table>

<callout icon="⚠️" color="yellow_bg">
	`transfer_resolved`가 **폴링으로 끝나지 않는 유일한 흐름**이다. 출금이체가 10초 안에 답하지 않으면 서버는 실패로 간주하지 않고 `unknown`으로 두며, 5초 뒤 거래내역 재조회로 한 번 더 확인한다. 그래도 미확정이면 대화 응답은 대기 문구를 담고 **결과는 이 푸시로 온다.** 클라이언트가 무한정 폴링하지 않도록 이 경로를 반드시 구현한다.
</callout>

---
## 4. `next` 스키마

대화 응답의 `next`가 이 서비스의 화면 전환을 전부 결정한다. `kind`는 둘뿐이고, `data`의 모양은 `id`가 결정한다.

```jsonc
"next": { "kind": "action" | "state", "id": "...", "data": { ... } }
```

### 4-1. `kind`는 둘뿐이다 — 돌려줄 것이 있느냐 없느냐

<table header-row="true" fit-page-width="true">
	<tr>
		<td>`kind`</td>
		<td>앱이 하는 일</td>
		<td>서버로 돌려주는 것</td>
		<td>`id`의 정체</td>
		<td>마이크</td>
	</tr>
	<tr>
		<td>`action`</td>
		<td>열고 → 값 채우고 → 제출</td>
		<td>**있음** (`POST /actions/{action_progress_id}/complete`)</td>
		<td>`ACTION_MASTER.action_id`</td>
		<td>**닫는다** — 단 `data.voice_confirm`이 `true`면 예/아니오만 받으려고 연다</td>
	</tr>
	<tr>
		<td>`state`</td>
		<td>보여주고, 선택지가 있으면 고르게</td>
		<td>**없음**</td>
		<td>업무 진행 상태 코드</td>
		<td>연다</td>
	</tr>
</table>

**판별 기준은 하나다 — 서버에 돌려줄 것이 있느냐 없느냐.** 업무 단계든 게이트든 값을 채워 제출한다면 `action`이고, 보여주기만 하면 `state`다.

`state`의 코드는 다섯이다: `INQUIRY_COMPLETED` · `REAUTH_REQUIRED` · `CHANNEL_SWITCH_SUGGESTED` · `VISIT_REQUIRED` · `RESERVATION_DRAFT_READY`.

<callout icon="⚠️" color="yellow_bg">
	`REAUTH_REQUIRED`가 에러 코드(`401 REAUTH_REQUIRED`)와 **같은 이름인 것은 의도적이다** — 같은 조건이므로 같은 이름을 쓴다. 리소스 경로에서는 에러로, 대화 경로에서는 선제 신호로 나갈 뿐이다.
</callout>

### 4-2. `kind: "action"` — 열고 · 채우고 · 제출한다

업무 단계든 게이트든 **같은 형태**다. 앱은 `id`에 대응하는 화면/위젯을 열고 `fields`를 채워 제출한다.

```jsonc
{
  "kind": "action", "id": "FIN_04_TRANSFER",
  "data": {
    "label": "송금",
    "voice_confirm": false,                        // ★ 마이크를 닫는다 (FIN 도메인은 전부 false)
    "fields": [
      { "key": "recipient", "label": "받는 분", "type": "ref",
        "value": "acc_88", "display": "딸 (홍○○)", "required": true, "filled_via": "voice" },
      { "key": "amount",    "label": "보낼 금액", "type": "money",
        "value": null,     "display": null,        "required": true, "filled_via": null }
    ],
    "submit_label": "이대로 보내기"
  }
}
```

게이트도 같다 — `id`와 `fields`만 다르다.

```jsonc
{
  "kind": "action", "id": "SELF_AUTH",
  "data": {
    "label": "본인 확인",
    "voice_confirm": false,
    "summary": [                                   // 확인시켜 줄 값 (읽기 전용)
      { "label": "받는 분",      "value": "딸 (홍○○)" },
      { "label": "보낼 금액",    "value": "50,000원" },
      { "label": "보낸 뒤 잔액", "value": "270,000원" }
    ],
    "fields": [
      { "key": "method", "label": "인증 방법", "type": "enum",
        "options": ["BIOMETRIC", "PIN"],           // 이 기기에 등록된 수단. 앞이 우선
        "value": null, "required": true },
      { "key": "secret", "label": "", "type": "secret",
        "value": null, "required": true }          // ★ 저장되지 않는다 (persist:false)
    ],
    "submit_label": "네, 보낼게요",
    "cancel_label": "아니요"
  }
}
```

일정 등록·수정은 **`voice_confirm`이 `true`인 유일한 자리**다. 서버가 이 action을 열 때 `message`는 반드시 예/아니오 질문으로 끝나고, 앱은 진입 화면에서 마이크를 연다.

```jsonc
{
  "kind": "action", "id": "LIFE_01_SCHEDULE",
  "data": {
    "label": "일정 등록",
    "voice_confirm": true,                         // ★ 진입 화면에서 마이크를 연다 (예/아니오만)
    "fields": [
      { "key": "title",      "label": "무엇",   "type": "text",
        "value": "병원",      "display": "병원",              "required": true,  "filled_via": "voice" },
      { "key": "event_date", "label": "날짜",   "type": "date",
        "value": "2026-09-15", "display": "9월 15일 (화)",    "required": true,  "filled_via": "voice" },
      { "key": "event_time", "label": "시각",   "type": "time",
        "value": null,        "display": null,               "required": false, "filled_via": null },
      { "key": "place",      "label": "어디",   "type": "place",
        "value": null,        "display": null,               "required": false, "filled_via": null }
    ],
    "submit_label": "네, 적어주세요",
    "cancel_label": "아니요"
  }
}
```

이때 `message`는 `"화요일 오후 2시 병원, 적어둘까요?"`처럼 **예/아니오로 답할 수 있는 문장**으로 끝난다. 이 질문 문장은 LLM이 아니라 **서버 템플릿**이 붙이므로 문구가 흔들리지 않는다.

#### `data`의 필드

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>타입</td>
		<td>필수</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`label`</td>
		<td>string</td>
		<td>Y</td>
		<td>사용자에게 보여줄 업무명 (`"송금"` · `"본인 확인"`)</td>
	</tr>
	<tr>
		<td>`voice_confirm`</td>
		<td>boolean</td>
		<td>Y</td>
		<td>★ **이 action의 진입 화면에서 마이크를 열지.** `true`면 열고 **예/아니오만 받는다**, `false`면 닫는다. `ACTION_MASTER.voice_confirm`의 값이 그대로 실린다 — **앱이 `action_id`별로 하드코딩하지 않는다.** 값이 `true`인 것은 일정 등록·수정뿐이고, FIN 도메인 action은 전부 `false`다</td>
	</tr>
	<tr>
		<td>`summary`</td>
		<td>array\<\{label, value\}\></td>
		<td>N</td>
		<td>**읽기 전용 표시값.** 확인시켜 줄 것이 있을 때만 온다. 후보 목록처럼 서버가 만들어 내려보내는 데이터도 여기 실린다</td>
	</tr>
	<tr>
		<td>`fields`</td>
		<td>array</td>
		<td>Y</td>
		<td>채워야 할 값들. 아래 4-3 참고</td>
	</tr>
	<tr>
		<td>`submit_label`</td>
		<td>string</td>
		<td>Y</td>
		<td>제출 버튼 문구. **서버가 만든다** — 앱이 "확인"으로 고정하지 않는다</td>
	</tr>
	<tr>
		<td>`cancel_label`</td>
		<td>string</td>
		<td>N</td>
		<td>취소 버튼 문구. 없으면 취소 버튼을 두지 않는다</td>
	</tr>
</table>

### 4-3. `fields` 배열이 이 구조의 핵심이다

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>타입</td>
		<td>필수</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`key`</td>
		<td>string</td>
		<td>Y</td>
		<td>**영문 스네이크.** `PATCH .../fields` 요청 본문의 키가 된다</td>
	</tr>
	<tr>
		<td>`label`</td>
		<td>string</td>
		<td>Y</td>
		<td>화면에 쓸 이름. 빈 문자열일 수 있다(`secret`처럼 라벨이 필요 없을 때)</td>
	</tr>
	<tr>
		<td>`type`</td>
		<td>enum</td>
		<td>Y</td>
		<td>값의 성격. 4-4 참고</td>
	</tr>
	<tr>
		<td>`value`</td>
		<td>`type`에 따름 \| null</td>
		<td>Y (값은 null 가능)</td>
		<td>**원값.** 갱신 요청에 싣는 값이다. 아직 안 채워졌으면 `null`</td>
	</tr>
	<tr>
		<td>`display`</td>
		<td>string \| null</td>
		<td>Y (값은 null 가능)</td>
		<td>**서버가 포맷한 문자열.** 화면은 이것을 그린다</td>
	</tr>
	<tr>
		<td>`required`</td>
		<td>boolean</td>
		<td>Y</td>
		<td>필수 여부. `false`인 필드는 비어 있어도 제출할 수 있다</td>
	</tr>
	<tr>
		<td>`filled_via`</td>
		<td>enum \| null</td>
		<td>Y (값은 null 가능)</td>
		<td>`voice` \| `touch` \| `text` \| `null`(아직 안 채워짐). **서버가 판정한다**</td>
	</tr>
	<tr>
		<td>`options`</td>
		<td>array\<string\></td>
		<td>`type`이 `enum`/`choice`일 때</td>
		<td>선택지. `SELF_AUTH`의 `method`는 **이 기기에 등록된 수단만** 오고 앞이 우선이다</td>
	</tr>
</table>

**규칙 셋을 기억한다.**
1. **순서가 화면 순서다.** 받는 분이 금액보다 위에 오는 것은 계약이다 — 금액을 먼저 읽으면 누구에게 보내는지 확인이 뒤로 밀린다.
2. **빈 필드도 반드시 포함된다** (`value: null`). 골격이 항상 완전하므로 **앱은 스키마를 복제하지 않고도 "무엇이 필요한지"를 이 응답만 보고 안다.**
3. **화면은 `display`를 그리고 갱신 요청에는 `value`를 싣는다.**

<callout icon="⚠️" color="yellow_bg">
	**`secret`은 `value`를 응답에 담지 않고 저장하지도 않는다.** `complete` 요청에만 실려 검증되고 버려진다. `GET /actions/{action_progress_id}`로 복원해도 이 필드는 항상 비어 있다.
</callout>

### 4-4. 필드 `type` — 값 형식과 위젯

<table header-row="true" fit-page-width="true">
	<tr>
		<td>`type`</td>
		<td>`value`의 형식</td>
		<td>위젯</td>
		<td>난이도</td>
	</tr>
	<tr>
		<td>`money`</td>
		<td>정수(원) — `50000`</td>
		<td>큰 숫자 패드</td>
		<td>1</td>
	</tr>
	<tr>
		<td>`ref`</td>
		<td>엔티티 ID 문자열 — `"acc_88"`</td>
		<td>즐겨찾기·계좌 목록</td>
		<td>1</td>
	</tr>
	<tr>
		<td>`account_no`</td>
		<td>숫자 문자열 — `"123456789012"`</td>
		<td>숫자 패드 (★ 음성 부적합)</td>
		<td>1</td>
	</tr>
	<tr>
		<td>`text`</td>
		<td>문자열</td>
		<td>텍스트 입력</td>
		<td>1</td>
	</tr>
	<tr>
		<td>`date`</td>
		<td>ISO 8601 날짜 — `"2026-09-15"`</td>
		<td>달력</td>
		<td>1</td>
	</tr>
	<tr>
		<td>`time`</td>
		<td>ISO 8601 시각 — `"15:00"`</td>
		<td>시각 선택</td>
		<td>1</td>
	</tr>
	<tr>
		<td>`datetime`</td>
		<td>ISO 8601 + 오프셋</td>
		<td>달력 + 시각 선택</td>
		<td>1</td>
	</tr>
	<tr>
		<td>`enum`</td>
		<td>`options` 중 하나의 문자열</td>
		<td>선택지 (`options` 동봉)</td>
		<td>1</td>
	</tr>
	<tr>
		<td>`place`</td>
		<td>문자열 + 좌표</td>
		<td>장소 확정</td>
		<td>2</td>
	</tr>
	<tr>
		<td>`choice`</td>
		<td>엔티티 ID 문자열</td>
		<td>후보 목록에서 선택</td>
		<td>3</td>
	</tr>
	<tr>
		<td>`secret`</td>
		<td>—(응답에 값이 오지 않는다)</td>
		<td>PIN 패드 / OS 생체 프롬프트</td>
		<td>—</td>
	</tr>
</table>

<callout icon="💡" color="blue_bg">
	★ **`type`은 값의 성격을 말하는 것이지 화면을 지시하는 게 아니다.** 위젯 열은 권장일 뿐이고, 어떤 위젯을 쓸지는 앱이 정한다. 난이도 열은 개인화 판정(`CHN-01`) 계산에 쓰이는 값이며, **선택 필드(`required: false`)는 난이도에 세지 않는다.**
</callout>

### 4-5. action 카탈로그

`action_id`별로 어떤 필드가 오고 실패가 어떤 형태로 돌아오는지의 단일 출처다. **시드는 게이트 6 + 업무 단계 17이다** — 업무유형 16종의 진입 action 16개에 `FIN_07_REISSUE_PICKUP`(통장 재발급의 두 번째 단계) 하나가 더해진다.

`feasible` 열은 **비대면으로 끝낼 수 있는 단계인지**를 뜻한다. `N`이면 대면이 필요한 단계다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>`action_id`</td>
		<td>성격</td>
		<td>fields</td>
		<td>`feasible`</td>
		<td>`failure_mode`</td>
		<td>여는 화면(권장)</td>
	</tr>
	<tr>
		<td>`FIN_01_INQUIRY_ACCOUNT`</td>
		<td>업무 단계 (조회)</td>
		<td>`ref`(선택 — 생략하면 대표 계좌)</td>
		<td>Y</td>
		<td>`envelope`</td>
		<td>**진입 화면 없음** — 필수 필드가 0개라 곧바로 `SELF_AUTH` 게이트 → 실행 → `state: INQUIRY_COMPLETED`</td>
	</tr>
	<tr>
		<td>`FIN_02_INQUIRY_CARD`</td>
		<td>업무 단계 (조회)</td>
		<td>`ref`(선택 — 카드)</td>
		<td>Y</td>
		<td>`envelope`</td>
		<td>위와 같다</td>
	</tr>
	<tr>
		<td>`FIN_03_INQUIRY_INSURANCE`</td>
		<td>업무 단계 (조회)</td>
		<td>없음</td>
		<td>Y</td>
		<td>`envelope`</td>
		<td>위와 같다</td>
	</tr>
	<tr>
		<td>`FIN_04_TRANSFER`</td>
		<td>업무 단계</td>
		<td>`recipient` `amount`</td>
		<td>Y</td>
		<td>`envelope`</td>
		<td>`S-TASK-SLOT`</td>
	</tr>
	<tr>
		<td>`FIN_05_BILLPAY`</td>
		<td>업무 단계</td>
		<td>`payee` `amount`</td>
		<td>Y</td>
		<td>`envelope`</td>
		<td>`S-TASK-SLOT`</td>
	</tr>
	<tr>
		<td>`FIN_06_AUTOPAY`</td>
		<td>업무 단계</td>
		<td>`payee` `amount` `cycle`</td>
		<td>Y</td>
		<td>`envelope`</td>
		<td>`S-TASK-SLOT`</td>
	</tr>
	<tr>
		<td>`FIN_07_REISSUE_APPLY`</td>
		<td>업무 단계 — 통장 재발급 **1단계(신청)**</td>
		<td>없음</td>
		<td>Y</td>
		<td>`envelope`</td>
		<td>**진입 화면 없음** — `SELF_AUTH` 게이트만 거치고 실행. 완료 시 **접수번호가 발급된다**</td>
	</tr>
	<tr>
		<td>`FIN_07_REISSUE_PICKUP`</td>
		<td>업무 단계 — 통장 재발급 **2단계(실물 수령)** · **대면**</td>
		<td>없음</td>
		<td>**N**</td>
		<td>—</td>
		<td>**와이어에 나오지 않는다** — 서버가 예약 초안 생성으로 넘어간다</td>
	</tr>
	<tr>
		<td>`FIN_08_CONSULT_PRODUCT`</td>
		<td>업무 단계 — 상품 상담 · **완전 대면**</td>
		<td>`topic`(선택) `preferred_at`(선택)</td>
		<td>**N**</td>
		<td>—</td>
		<td>**와이어에 나오지 않는다** — 필드는 예약 초안 생성의 입력으로만 쓰인다</td>
	</tr>
	<tr>
		<td>`FIN_09_CONSULT_LOAN`</td>
		<td>업무 단계 — 대출 상담 · **완전 대면**</td>
		<td>`topic`(선택) `preferred_at`(선택)</td>
		<td>**N**</td>
		<td>—</td>
		<td>위와 같다</td>
	</tr>
	<tr>
		<td>`FIN_10_CONSULT_GENERAL`</td>
		<td>업무 단계 — 기타 창구 상담 · **완전 대면**</td>
		<td>`topic`(선택) `preferred_at`(선택)</td>
		<td>**N**</td>
		<td>—</td>
		<td>위와 같다</td>
	</tr>
	<tr>
		<td>`FIN_11_FAVORITE`</td>
		<td>업무 단계</td>
		<td>`alias` `account_number`</td>
		<td>Y</td>
		<td>`envelope`</td>
		<td>`S-FAVORITE-MANAGE`</td>
	</tr>
	<tr>
		<td>`FIN_12_MAIN_ACCOUNT`</td>
		<td>업무 단계</td>
		<td>`account`</td>
		<td>Y</td>
		<td>`envelope`</td>
		<td>`S-ACCOUNT-LIST`</td>
	</tr>
	<tr>
		<td>`FIN_13_CANCEL_RESERVATION`</td>
		<td>업무 단계</td>
		<td>`reservation`</td>
		<td>Y</td>
		<td>`envelope`</td>
		<td>`S-RESERVATION-LIST`</td>
	</tr>
	<tr>
		<td>`FIN_14_GUIDE`</td>
		<td>업무 단계 (안내)</td>
		<td>`topic`(선택)</td>
		<td>Y</td>
		<td>`envelope`</td>
		<td>**진입 화면 없음** — 게이트도 없이 안내 문구를 담은 표시형 응답으로 끝난다</td>
	</tr>
	<tr>
		<td>`LIFE_01_SCHEDULE`</td>
		<td>업무 단계 · **`voice_confirm: true`**</td>
		<td>`title` `event_date` `event_time`(선택) `place`(선택)</td>
		<td>Y</td>
		<td>`envelope`</td>
		<td>`S-SCHEDULE-DETAIL` (신규) — **마이크가 열린다**</td>
	</tr>
	<tr>
		<td>`LIFE_04_SCHEDULE_EDIT`</td>
		<td>업무 단계 · **`voice_confirm: true`**</td>
		<td>`schedule`</td>
		<td>Y</td>
		<td>`envelope`</td>
		<td>`S-SCHEDULE-DETAIL` — **마이크가 열린다**</td>
	</tr>
	<tr>
		<td>`SELF_AUTH`</td>
		<td>게이트</td>
		<td>`method` `secret`</td>
		<td>Y</td>
		<td>**`sync_4xx`**</td>
		<td>`S-EXEC-CONFIRM` (시트)</td>
	</tr>
	<tr>
		<td>`PHONE_VERIFY`</td>
		<td>게이트</td>
		<td>`phone_number` `otp_code`</td>
		<td>Y</td>
		<td>**`sync_4xx`**</td>
		<td>`S-SMS-VERIFY`</td>
	</tr>
	<tr>
		<td>`PLACE_SEARCH`</td>
		<td>게이트</td>
		<td>`selected_org_id` (`choice`)</td>
		<td>Y</td>
		<td>`envelope`</td>
		<td>`S-BRANCH-SELECT`</td>
	</tr>
	<tr>
		<td>`CERT_AUTH`</td>
		<td>게이트</td>
		<td>해커톤: `PHONE_VERIFY`로 대체 실행</td>
		<td>Y</td>
		<td>—</td>
		<td>`S-SMS-VERIFY`</td>
	</tr>
	<tr>
		<td>`VIDEO_CALL` · `E_SIGNATURE`</td>
		<td>게이트</td>
		<td>**미구현 — 신호 자체가 발생하지 않는다**</td>
		<td>**N**</td>
		<td>—</td>
		<td>—</td>
	</tr>
</table>

**`voice_confirm`이 `true`인 것은 `LIFE_01_SCHEDULE`·`LIFE_04_SCHEDULE_EDIT` 둘뿐이고, 나머지는 전부 `false`다.** 값은 와이어의 `next.data.voice_confirm`으로 매번 실려 오므로 앱이 이 표를 복제할 필요는 없다.

<callout icon="⚠️" color="yellow_bg">
	★ **`feasible: N`인 action은 `next`로 내려오지 않는다.** 대면이 필요한 단계는 클라이언트가 열 화면이 없으므로, 서버가 그 단계에 도달하면 action을 내려보내는 대신 **예약 초안 생성으로 넘어가** `state: VISIT_REQUIRED` · `RESERVATION_DRAFT_READY`를 보낸다. `VIDEO_CALL`·`E_SIGNATURE`가 "row는 있으나 와이어에 안 나가는" 것과 같은 패턴이다.
	<empty-block/>
	그래서 **모든 업무 단계에 action row가 있다는 것과, 모든 action이 앱에 보인다는 것은 다른 말이다.** 등록부가 완비돼 있어야 서버가 "이 단계는 대면"을 데이터로 판정할 수 있고, 앱은 그 판정 결과만 받는다. 앱이 `FIN_08_CONSULT_PRODUCT` 같은 `action_id`를 화면에 매핑할 일은 없다.
</callout>

<callout icon="⚠️" color="yellow_bg">
	★ **`S-EXEC-CONFIRM`은 시트로 띄운다.** 사용자는 방금 진입 화면에서 값을 보고 제출을 눌렀다. 화면이 통째로 바뀌면 "뭔가 잘못됐나" 신호로 읽힌다. 시트로 올리면 맥락이 유지된 채 서버가 확정한 값(`summary` — 특히 **보낸 뒤 잔액**)과 인증만 얹힌다.
	<empty-block/>
	★ **모르는 `action_id`가 와도 앱을 멈추지 않는다.** 서버가 먼저 배포되는 상황이 리허설 중에 생긴다. 로그만 남기고 대화를 계속한다.
</callout>

#### 필수 필드가 0개인 action

`FIN_01_INQUIRY_ACCOUNT`·`FIN_02_INQUIRY_CARD`·`FIN_03_INQUIRY_INSURANCE`·`FIN_07_REISSUE_APPLY`·`FIN_14_GUIDE`는 채울 것이 없다. **채울 것이 없다고 action row를 없애지 않는다** — 게이트·`failure_mode`·라벨이 전부 같은 등록부에 있어야 서버 처리가 한 갈래로 유지된다. 대신 앱에는 진입 화면이 뜨지 않는다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필수 필드</td>
		<td>서버가 하는 일</td>
		<td>앱이 받는 것</td>
	</tr>
	<tr>
		<td>1개 이상</td>
		<td>진입 화면을 열어 값을 받는다</td>
		<td>`next{kind:"action"}` → 채우고 `complete`</td>
	</tr>
	<tr>
		<td>0개 · 게이트 있음</td>
		<td>게이트 action만 내려보내고, 통과하면 곧바로 실행한다</td>
		<td>`next{kind:"action", id:"SELF_AUTH"}` → 그 다음 `state`</td>
	</tr>
	<tr>
		<td>0개 · 게이트 없음</td>
		<td>그 자리에서 실행한다</td>
		<td>`state` 또는 `next: null`만</td>
	</tr>
</table>

### 4-6. 카탈로그와 `next.data`의 관계

`ACTION_MASTER`는 action마다 **필드 스키마(`field_schema`)** 를 갖고 있다. `next.data.fields`는 그 스키마에 **지금까지 채워진 값을 얹어 만든 것**이다.

```plain text
ACTION_MASTER.field_schema        (정의 — action별 고정)
   [ {key, label, type, required, persist} ]
                │
                │  + ACTION_PROGRESS.field_values (지금까지 채워진 값)
                ▼
next.data.fields                  (와이어 — 매번 완전한 골격)
   [ {key, label, type, required, value, display, filled_via} ]
```

<table header-row="true" fit-page-width="true">
	<tr>
		<td>카탈로그 쪽 속성</td>
		<td>와이어에 나오나</td>
		<td>설명</td>
	</tr>
	<tr>
		<td>`key` · `label` · `type` · `required`</td>
		<td>**나온다**</td>
		<td>그대로 실린다</td>
	</tr>
	<tr>
		<td>`persist`</td>
		<td>나오지 않는다</td>
		<td>서버가 값을 저장할지 말지의 내부 규칙. 클라이언트가 알 필요가 없다 — `secret`·`otp_code`가 `false`다</td>
	</tr>
	<tr>
		<td>`family` (`GATE` / `TASK_STEP`)</td>
		<td>나오지 않는다</td>
		<td>서버 내부 분류. 클라이언트는 게이트와 업무 단계를 구분하지 않는다</td>
	</tr>
	<tr>
		<td>`failure_mode`</td>
		<td>나오지 않는다</td>
		<td>실패 응답의 형태를 정한다. 클라이언트는 `action_id`별로 이 표(4-5)를 보고 안다</td>
	</tr>
	<tr>
		<td>`voice_confirm`</td>
		<td>**나온다** (`next.data.voice_confirm`)</td>
		<td>진입 화면에서 마이크를 열지. 앱이 `action_id`로 판정하지 않도록 값 자체를 실어 보낸다</td>
	</tr>
	<tr>
		<td>`feasible`</td>
		<td>나오지 않는다</td>
		<td>비대면으로 끝낼 수 있는 단계인지. `N`이면 **그 action이 아예 와이어에 나가지 않으므로** 클라이언트가 볼 일이 없다</td>
	</tr>
</table>

<callout icon="💡" color="blue_bg">
	**앱이 스키마를 복제하지 않는 것이 요점이다.** 필드 구성이 바뀌면 서버 카탈로그만 고치면 되고, 앱은 매번 완전한 `fields` 배열을 받아 그대로 그린다. 그래서 빈 필드도 `value: null`로 반드시 포함된다 — 골격이 불완전하면 앱이 "무엇이 더 필요한지"를 자기 코드로 알아야 한다.
</callout>

### 4-7. `kind: "state"` — 업무 진행 상태

<table header-row="true" fit-page-width="true">
	<tr>
		<td>`id`</td>
		<td>발생 조건</td>
		<td>앱이 여는 화면(권장)</td>
	</tr>
	<tr>
		<td>`INQUIRY_COMPLETED`</td>
		<td>조회형 업무 완료</td>
		<td>`S-INQUIRY-RESULT`</td>
	</tr>
	<tr>
		<td>`REAUTH_REQUIRED`</td>
		<td>민감정보 게이트 5분 초과</td>
		<td>`S-SENSITIVE-REAUTH` (다이얼로그)</td>
	</tr>
	<tr>
		<td>`CHANNEL_SWITCH_SUGGESTED`</td>
		<td>`CHN-02` 점수가 임계값 미만</td>
		<td>`S-CHANNEL-SWITCH-SUGGEST`</td>
	</tr>
	<tr>
		<td>`VISIT_REQUIRED`</td>
		<td>대면 단계 도달</td>
		<td>`S-VISIT-PACKAGE`</td>
	</tr>
	<tr>
		<td>`RESERVATION_DRAFT_READY`</td>
		<td>예약 초안 준비 완료</td>
		<td>`S-RESERVATION-DETAIL`</td>
	</tr>
</table>

#### `INQUIRY_COMPLETED`

```jsonc
{
  "kind": "state", "id": "INQUIRY_COMPLETED",
  "data": {
    "inquiry_type": "account",           // "account" | "card" | "insurance"
    "summary": "국민은행 통장 잔액이에요",
    "items": [
      { "title": "국민은행 1234",
        "display": [ { "label": "잔액", "value": "320,000원" } ],
        "sub_items": [
          { "display": [
              { "label": "9월 3일 · 연금",    "value": "+ 850,000원" },
              { "label": "9월 1일 · 전기요금", "value": "- 42,300원" } ] }
        ] }
    ],
    "empty_action": null
  }
}
```

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>타입</td>
		<td>필수</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`inquiry_type`</td>
		<td>enum</td>
		<td>Y</td>
		<td>`account` \| `card` \| `insurance`</td>
	</tr>
	<tr>
		<td>`summary`</td>
		<td>string</td>
		<td>Y</td>
		<td>결과 한 줄 요약</td>
	</tr>
	<tr>
		<td>`items`</td>
		<td>array</td>
		<td>Y</td>
		<td>결과 항목들. **비어 있을 수 있다**</td>
	</tr>
	<tr>
		<td>`items[].title`</td>
		<td>string</td>
		<td>Y</td>
		<td>항목 제목</td>
	</tr>
	<tr>
		<td>`items[].display`</td>
		<td>array\<\{label, value\}\></td>
		<td>Y</td>
		<td>표시값. **순서가 계약이다**</td>
	</tr>
	<tr>
		<td>`items[].sub_items`</td>
		<td>array</td>
		<td>N</td>
		<td>하위 항목 (거래내역 등). 각각 `display` 배열을 갖는다</td>
	</tr>
	<tr>
		<td>`empty_action`</td>
		<td>object \| null</td>
		<td>Y (값은 null 가능)</td>
		<td>`items`가 비었을 때 다음에 할 일. 값이 있으면 화면에 버튼으로 그린다</td>
	</tr>
	<tr>
		<td>`empty_action.message`</td>
		<td>string</td>
		<td>있으면 Y</td>
		<td>안내 문구</td>
	</tr>
	<tr>
		<td>`empty_action.action`</td>
		<td>string</td>
		<td>있으면 Y</td>
		<td>**의미 코드** (예: `LINK_ACCOUNT`). 화면 ID가 아니다</td>
	</tr>
	<tr>
		<td>`empty_action.label`</td>
		<td>string</td>
		<td>있으면 Y</td>
		<td>버튼 문구</td>
	</tr>
</table>

결과가 비어 있을 때:

```jsonc
"items": [],
"empty_action": { "message": "아직 연결된 계좌가 없네요.",
                  "action": "LINK_ACCOUNT", "label": "계좌 연결하기" }
```

<callout icon="💡" color="blue_bg">
	**막다른 화면을 만들지 않는다.** 결과가 비었을 때 "없습니다"로 끝내지 않고 다음에 할 수 있는 일을 함께 준다. `action`은 의미 코드이므로 어느 화면을 열지는 앱이 정한다.
</callout>

#### `REAUTH_REQUIRED`

```jsonc
{
  "kind": "state", "id": "REAUTH_REQUIRED",
  "data": { "methods": ["BIOMETRIC", "PIN"], "resume_hint": "잔액 확인" }
}
```

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>타입</td>
		<td>필수</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`methods`</td>
		<td>array\<enum\></td>
		<td>Y</td>
		<td>`BIOMETRIC` \| `PIN` 중 **이 기기에 등록된 것만.** 앞이 우선이다</td>
	</tr>
	<tr>
		<td>`resume_hint`</td>
		<td>string</td>
		<td>Y</td>
		<td>인증 후 무엇이 이어지는지 (`"잔액 확인"`). 다이얼로그 문구에 쓴다</td>
	</tr>
</table>

<callout icon="⚠️" color="yellow_bg">
	**대화 경로에서는 조회를 실행하지 않고 이 신호를 먼저 내려보낸다.** 인증 성공(`POST /auth/step-up`) 후 클라이언트가 **원래 발화를 재전송하지 않아도** 되도록, 서버가 진행 중 업무를 들고 있다가 이어서 처리한다. 리소스 경로(직접 조회)에서는 신호가 아니라 `401 REAUTH_REQUIRED`가 오고, 이때는 **원 요청을 재시도**한다.
</callout>

#### `CHANNEL_SWITCH_SUGGESTED`

```jsonc
{
  "kind": "state", "id": "CHANNEL_SWITCH_SUGGESTED",
  "data": {
    "task_summary": "딸에게 5만원 보내기",
    "options": [
      { "id": "go_offline", "label": "지점에서 도움받기" },
      { "id": "continue",   "label": "계속 해보기" }
    ]
  }
}
```

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>타입</td>
		<td>필수</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`task_summary`</td>
		<td>string</td>
		<td>Y</td>
		<td>지금 하던 일 한 줄 (`"딸에게 5만원 보내기"`)</td>
	</tr>
	<tr>
		<td>`options`</td>
		<td>array</td>
		<td>Y</td>
		<td>선택지 2개</td>
	</tr>
	<tr>
		<td>`options[].id`</td>
		<td>string</td>
		<td>Y</td>
		<td>**의미 코드** — `go_offline` \| `continue`</td>
	</tr>
	<tr>
		<td>`options[].label`</td>
		<td>string</td>
		<td>Y</td>
		<td>버튼 문구</td>
	</tr>
</table>

<callout icon="⚠️" color="yellow_bg">
	★ **전환 사유를 담는 필드가 없다. 의도적이다.** 점수·가중치·"어려워하시는 것 같아"류는 **어떤 필드에도 담기지 않는다.** 이유를 내려보내면 클라이언트가 그것을 화면에 그릴 유혹이 생기고, "사용자를 주어로 한 부정 표현을 쓰지 않는다"는 문구 원칙이 깨진다. 사용자가 볼 문구는 대화 응답의 `message` 하나뿐이고 그것은 서버가 고정 템플릿으로 만든다.
</callout>

**선택 결과는 `POST /conversations/messages`로 보낸다.** 전용 엔드포인트를 두지 않는다 — 버튼 탭("지점에서 도움받기")과 음성 응답("그래, 그게 낫겠다")은 **같은 의사표시**이므로 같은 처리를 타야 한다. 전용 API를 만들면 음성 경로와 버튼 경로가 갈라져 한쪽에만 있는 버그가 생긴다.

`continue`를 고르면 **같은 업무 인스턴스 안에서는 다시 제안하지 않는다.**

#### `VISIT_REQUIRED`

```jsonc
{
  "kind": "state", "id": "VISIT_REQUIRED",
  "data": {
    "completed": { "label": "신청 완료", "receipt_number": "2026-0913",
                   "description": "통장 재발급 신청은 다 끝났어요" },
    "remaining": { "label": "남은 일", "description": "통장 실물만 받으러 한 번 다녀오시면 돼요" },
    "preparation": ["신분증"],
    "expected_duration_display": "10분",
    "draft_ready": true
  }
}
```

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>타입</td>
		<td>필수</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`completed`</td>
		<td>object</td>
		<td>Y</td>
		<td>**이미 끝난 것.** 최대 선처리 원칙이 데이터에 드러나는 자리다</td>
	</tr>
	<tr>
		<td>`completed.label` / `description`</td>
		<td>string</td>
		<td>Y</td>
		<td>제목 / 설명</td>
	</tr>
	<tr>
		<td>`completed.receipt_number`</td>
		<td>string \| null</td>
		<td>Y (값은 null 가능)</td>
		<td>선처리로 발급된 접수번호</td>
	</tr>
	<tr>
		<td>`remaining`</td>
		<td>object</td>
		<td>Y</td>
		<td>남은 일 (`label` · `description`)</td>
	</tr>
	<tr>
		<td>`preparation`</td>
		<td>array\<string\></td>
		<td>Y</td>
		<td>준비물</td>
	</tr>
	<tr>
		<td>`expected_duration_display`</td>
		<td>string</td>
		<td>Y</td>
		<td>예상 소요시간 표시 문자열</td>
	</tr>
	<tr>
		<td>`draft_ready`</td>
		<td>boolean</td>
		<td>Y</td>
		<td>예약 초안이 준비됐는지. `false`면 초안 생성 실패(거주지 미등록·전 지점 만석)이므로 **지점을 직접 고르는 경로만 연다**</td>
	</tr>
</table>

**끝난 것 → 남은 것 → 준비물** 순서가 데이터에 그대로 반영돼 있다. 화면도 그 순서로 그린다 — "대면이 필요합니다"를 먼저 말하지 않는다.

#### `RESERVATION_DRAFT_READY`

`GET /reservations/draft` 응답과 **같은 draft 스키마**를 쓴다.

```jsonc
{
  "kind": "state", "id": "RESERVATION_DRAFT_READY",
  "data": {
    "draft": { /* F-1의 draft 객체 그대로 */ },
    "display": [
      { "label": "어디서",      "value": "○○지점 (걸어서 10분)" },
      { "label": "언제",        "value": "9월 15일 (화) 오후 3시 30분" },
      { "label": "준비물",      "value": "신분증" },
      { "label": "걸리는 시간", "value": "10분" }
    ],
    "reason_display": "화요일 병원 가시는 길에 있어서요",
    "time_estimated_notice": "병원이 몇 시인지는 몰라서 좀 늦게 잡아뒀어요. 시간 바꾸셔도 돼요.",
    "actions": [
      { "id": "confirm",     "label": "이대로 예약 신청" },
      { "id": "change_org",  "label": "다른 지점으로" },
      { "id": "change_slot", "label": "다른 시간으로" }
    ]
  }
}
```

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>타입</td>
		<td>필수</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`draft`</td>
		<td>object</td>
		<td>Y</td>
		<td>`GET /reservations/draft`의 `draft`와 **같은 스키마** (F-1의 표 참고)</td>
	</tr>
	<tr>
		<td>`display`</td>
		<td>array\<\{label, value\}\></td>
		<td>Y</td>
		<td>화면에 그릴 요약. **순서가 계약이다**</td>
	</tr>
	<tr>
		<td>`reason_display`</td>
		<td>string \| null</td>
		<td>N</td>
		<td>`draft.source == "visit03_optimized"`일 때만 온다. **최적화 제안이 없으면 이유를 억지로 만들지 않는다**</td>
	</tr>
	<tr>
		<td>`time_estimated_notice`</td>
		<td>string \| null</td>
		<td>N</td>
		<td>`draft.time_estimated == true`일 때만 온다. **추정치임을 숨기지 않는다**</td>
	</tr>
	<tr>
		<td>`actions`</td>
		<td>array</td>
		<td>Y</td>
		<td>버튼들</td>
	</tr>
	<tr>
		<td>`actions[].id`</td>
		<td>string</td>
		<td>Y</td>
		<td>`confirm` \| `change_org` \| `change_slot` — **의미 코드**</td>
	</tr>
	<tr>
		<td>`actions[].label`</td>
		<td>string</td>
		<td>Y</td>
		<td>버튼 문구</td>
	</tr>
</table>

<callout icon="⚠️" color="yellow_bg">
	**`confirm`만 서버 왕복이다.** `change_org`·`change_slot`은 클라이언트 내부 이동으로 `S-BRANCH-SELECT`·`S-SLOT-SELECT`를 열고, 선택 결과를 `PATCH /reservations/draft`로 보낸다.
</callout>

### 4-8. `next: null`인 경우

업무가 끝났거나 잡담이면 `next`가 없다.

- 클라이언트는 **현재 화면을 유지하거나 홈으로 돌아간다 — 어느 쪽인지는 클라이언트가 정한다.** 서버는 "홈으로 가라"를 지시하지 않는다. 사용자가 조회 결과를 보면서 다음 발화를 하는 경우가 흔해서, 화면을 강제로 접으면 대화가 끊긴다.
- ★ **마이크는 항상 다시 연다.** `next: null`은 "이번 턴이 끝났다"는 뜻이지 "대화가 끝났다"는 뜻이 아니다. 홈으로 복귀하더라도 듣기 상태로 들어간다 — "말하기" 버튼은 **끊긴 것을 되살리는 용도**이지 매 턴 누르는 것이 아니다.

### 4-9. 마이크 수명 — `next`와 함께 결정된다

> **턴이 끝나면 마이크를 열고, 업무가 진행되는 동안에는 닫는다. 예외는 `voice_confirm`이 `true`인 action 하나뿐이고, 그때도 받는 것은 예/아니오뿐이다.**

마이크를 열지 말지는 **앱이 `action_id`를 보고 판정하지 않는다.** `next.data.voice_confirm` 값 하나로 결정된다 — 어떤 action이 "응"으로 끝날 수 있는지는 서버 레지스트리가 단일 출처다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>상황</td>
		<td>마이크</td>
		<td>도움 요청 경로</td>
	</tr>
	<tr>
		<td>`next: null` (완료·잡담)</td>
		<td>**연다**</td>
		<td>발화 판정</td>
	</tr>
	<tr>
		<td>표시형 `state` (`INQUIRY_COMPLETED` · `VISIT_REQUIRED` 등)</td>
		<td>**연다** — 보면서 다음 발화가 흔하다</td>
		<td>발화 판정</td>
	</tr>
	<tr>
		<td>`CHANNEL_SWITCH_SUGGESTED`</td>
		<td>**연다** — 음성으로 고를 수 있어야 한다</td>
		<td>발화 판정</td>
	</tr>
	<tr>
		<td>**`kind: "action"` 진행 중** (`data.voice_confirm == false`)</td>
		<td>**닫는다** ★</td>
		<td>**"잘 모르겠어요" 버튼** → `POST /actions/{action_progress_id}/help`</td>
	</tr>
	<tr>
		<td>**`kind: "action"` 진행 중** (`data.voice_confirm == true`) — 일정 등록·수정의 진입 화면</td>
		<td>**연다** ★ — **예/아니오만 받는다.** 값을 바꾸는 경로는 아니다</td>
		<td>**"잘 모르겠어요" 버튼** (그대로 있다)</td>
	</tr>
	<tr>
		<td>게이트 시트 · PIN 입력</td>
		<td>**닫는다**</td>
		<td>버튼</td>
	</tr>
	<tr>
		<td>"잘 모르겠어요" 응답 직후</td>
		<td>**연다** — 단, 이 발화는 필드를 갱신하지 않는다</td>
		<td>—</td>
	</tr>
</table>

<callout icon="💡" color="blue_bg">
	**업무 중 마이크를 닫는 이유는 셋이다.** (a) 화면을 보며 한 혼잣말이 금액을 바꾸는 **오인식 사고** — 돈이 걸린 필드에서 실제 위험이다. (b) 업무 중 발화가 오면 서버가 "필드 갱신인가 / 새 업무인가 / 잡담인가"를 매번 가려야 하는 **판정 분기**가 사라진다. (c) 음성 인식 오작동이 업무 한복판을 망치는 **시연 리스크**가 줄어든다.
	<empty-block/>
	말하기(난이도 1)가 고르기(난이도 3)보다 쉬운 서비스에서 값 입력 수단이 화면으로 좁아지는 것은 **명백한 비용**이다. 그래도 이쪽을 택한 이유는 **막혔을 때 빠져나갈 길만 확실하면** 나머지 손실이 오인식 사고보다 작다고 봤기 때문이다.
	<empty-block/>
	**그래서 예외가 `voice_confirm`뿐이다.** 일정 등록·수정은 (a) 돈이 움직이지 않고 (b) 열린 마이크로 받는 것이 값이 아니라 **예/아니오 하나**여서, 마이크를 닫는 이유 셋이 모두 성립하지 않는다. 말벗 중에 나온 "화요일에 병원 가야겠어"를 화면 버튼까지 눌러야 저장되게 만들면 대화가 끊긴다.
</callout>

---
## 5. 흐름별 호출 순서

데모에서 실제로 도는 순서다. **폴링(`GET /conversations/messages/{request_id}`)은 `202`를 받은 뒤 매번 반복되지만, 다이어그램에서는 한 줄로 줄여 그렸다.**

### 5-1. 온보딩 — 가입부터 계좌 연동까지

```mermaid
sequenceDiagram
	autonumber
	participant A as 앱
	participant S as 서버
	Note over A,S: S-LOGIN → "회원가입" → S-SMS-VERIFY
	A->>S: POST /auth/sms/send  purpose=signup
	S-->>A: 200 sent_at, expires_in=180, resend_after_sec=30
	A->>S: POST /auth/sms/verify  code
	S-->>A: 200 ticket, account_exists=false
	A->>S: POST /auth/signup  ticket
	S-->>A: 201 user_id, access_token, refresh_token, next_step=PIN_SETUP
	Note over A: S-PIN-SETUP
	A->>S: POST /auth/credentials/pin  pin
	S-->>A: 201 credential_id, credential_type=PIN
	A->>S: POST /auth/credentials/biometric  public_key
	S-->>A: 201 credential_id, credential_type=BIOMETRIC
	A->>S: POST /devices/fcm-token  fcm_token
	S-->>A: 204
	Note over A: S-ACCOUNT-LINK-INTRO → S-ACCOUNT-LIST
	A->>S: GET /accounts/linkable
	S-->>A: 200 accounts 후보 목록
	Note over A,S: 계좌 연동 본인확인 — 해커톤은 SMS가 인증서를 대체한다
	A->>S: POST /auth/sms/send  purpose=account_link
	A->>S: POST /auth/sms/verify  code
	S-->>A: 200 ticket
	A->>S: POST /accounts/link  ticket, external_account_ids, consents
	S-->>A: 200 accounts, consents
	Note over A: S-HOME-SENIOR
	A->>S: GET /schedules
	A->>S: GET /reservations
```

**새 기기 로그인**은 `POST /auth/sms/verify`에서 `account_exists: true`가 오는 것만 다르다 — `POST /auth/signup` 대신 `POST /auth/login/sms`를 부르고, `account_linked`가 `false`면 계좌 연동으로 이어진다.

### 5-2. 시나리오 1 — 말벗 중 일정 등록

일상 대화 중 흘린 말을 **조용히 저장하지 않고 확인을 받는다.** 이 action은 `voice_confirm`이 `true`라 진입 화면에서도 마이크가 열려 있어, 사용자는 **"응"이라고 말하는 것만으로** 끝낼 수 있다. 이 일정이 시나리오 5의 입력이 된다.

```mermaid
sequenceDiagram
	autonumber
	participant A as 앱
	participant S as 서버
	A->>S: POST /conversations/messages  "화요일에 병원 좀 가야겠어"
	S-->>A: 202 session_id, request_id, poll_after_ms=500
	A->>S: GET /conversations/messages/rq_... 폴링
	S-->>A: 200 ready · "화요일 오후 2시 병원, 적어둘까요?" · next kind=action id=LIFE_01_SCHEDULE · voice_confirm=true · context.action_progress_id
	Note over A: S-SCHEDULE-DETAIL 신규 — title·event_date 채워짐, place 비어 있음, 마이크 열림(예/아니오만)
	alt 음성 확인 — is_answer_to_question=true
		A->>S: POST /conversations/messages  "응"
		S-->>A: 202 request_id
		A->>S: GET /conversations/messages/rq_... 폴링
		S-->>A: 200 ready · "화요일 병원, 적어뒀어요" · next=null · context 없음
		Note over A: action_progress_id가 사라졌으므로 화면을 닫는다
	else 화면에서 고치고 버튼으로 제출
		A->>S: PATCH /actions/ap_.../fields  place
		S-->>A: 200 fields 전체, all_required_filled=true
		A->>S: POST /actions/ap_.../complete  본문 비어 있음
		S-->>A: 202 request_id
		A->>S: GET /conversations/messages/rq_... 폴링
		S-->>A: 200 ready · "화요일 병원, 적어뒀어요" · next=null
	else 답이 아닌 발화 — is_answer_to_question=null
		A->>S: POST /conversations/messages  "오늘 날씨 좋네"
		S-->>A: 200 ready · 고정 문구로 다시 물음 · 같은 action 그대로 · action_progress_id 불변
		Note over S: 필드를 바꾸지 않고 새 업무도 열지 않는다
	end
	Note over A: 마이크 다시 열림
```

### 5-3. 시나리오 2 — 음성 조회와 민감정보 게이트

게이트가 **대화 경로에서는 에러가 아니라 선제 신호**로 온다. 인증 후 **원래 발화를 다시 보내지 않는다.**

```mermaid
sequenceDiagram
	autonumber
	participant A as 앱
	participant S as 서버
	A->>S: POST /conversations/messages  "통장에 얼마 있어?"
	S-->>A: 202 request_id
	A->>S: GET /conversations/messages/rq_... 폴링
	S-->>A: 200 ready · next kind=state id=REAUTH_REQUIRED · methods, resume_hint="잔액 확인"
	Note over A: S-SENSITIVE-REAUTH 다이얼로그
	A->>S: POST /auth/step-up  method=PIN, pin
	S-->>A: 200 verified_at, valid_for_sec=300
	Note over A,S: ★ 발화를 재전송하지 않는다 — 서버가 진행 중 업무를 들고 있다
	A->>S: GET /conversations/messages/rq_... 폴링 재개
	S-->>A: 200 ready · "32만원 있어요" · next kind=state id=INQUIRY_COMPLETED
	Note over A: S-INQUIRY-RESULT — 마이크 열림
```

**리소스 경로는 다르다.** `S-INQUIRY-RESULT`에서 직접 `GET /accounts`를 부르면 `401 REAUTH_REQUIRED`가 오고, 인터셉터가 재인증을 띄운 뒤 **원 요청을 재시도**한다.

### 5-4. 시나리오 3 — 음성 송금

```mermaid
sequenceDiagram
	autonumber
	participant A as 앱
	participant S as 서버
	A->>S: POST /conversations/messages  "딸한테 오만원 보내줘"
	S-->>A: 202 request_id
	A->>S: GET /conversations/messages/rq_... 폴링
	S-->>A: 200 ready · next kind=action id=FIN_04_TRANSFER · recipient·amount 채워짐 · context.action_progress_id
	Note over A: S-TASK-SLOT — 마이크 닫힘. 값을 고치면 PATCH .../fields
	A->>S: POST /actions/ap_.../complete  본문 비어 있음
	Note over S: 출금동의 → 수취인 확정 → 잔액 → 한도 검증. 막히면 PIN을 묻지 않는다
	S-->>A: 202 request_id
	A->>S: GET /conversations/messages/rq_... 폴링
	S-->>A: 200 ready · next kind=action id=SELF_AUTH · summary 받는 분·보낼 금액·보낸 뒤 잔액
	Note over A: S-EXEC-CONFIRM 시트 — PIN 입력
	A->>S: POST /actions/ap_.../complete  secret=PIN
	alt PIN 불일치
		S-->>A: 401 AUTH_FAILED — 시트 유지, 횟수 제한 없이 재입력
	else 검증 성공
		S-->>A: 202 request_id
		A->>S: GET /conversations/messages/rq_... 폴링
		S-->>A: 200 ready · "5만원 보냈어요. 잔액은 27만원이에요." · next=null
	end
	Note over A: 홈 복귀 + 마이크 열림
```

**잔액이 모자랐다면** `complete`가 `401`이 아니라 `202` + 폴링으로 대화 응답을 준다 — `message`에 "지금 32만원 있어서 50만원은 어려워요. 얼마 보내드릴까요?", `next`에 금액을 비운 같은 action이 실린다.

**송금 결과가 10초 안에 확정되지 않으면** 대화 응답은 대기 문구를 담고, 확정은 `transfer_resolved` 푸시로 온다.

### 5-5. 시나리오 3-B — 개인화 대면 전환 제안

같은 송금인데 재시도·혼란 표현이 쌓여 점수가 임계값 아래로 내려간 경우다. **조용히 전환하지 않고 물어본다.**

```mermaid
sequenceDiagram
	autonumber
	participant A as 앱
	participant S as 서버
	A->>S: POST /conversations/messages  stt_meta.retry_count=1
	S-->>A: 202 request_id
	A->>S: GET /conversations/messages/rq_... 폴링
	S-->>A: 200 ready · next kind=action id=FIN_04_TRANSFER
	Note over A: S-TASK-SLOT — 값을 넣었다 지웠다 반복
	A->>S: PATCH /actions/ap_.../fields  amount
	A->>S: PATCH /actions/ap_.../fields  amount 다시
	Note over S: 같은 필드 반복 갱신을 서버가 직접 센다 — 앱이 보고하지 않는다
	A->>S: POST /actions/ap_.../help  "잘 모르겠어요" 버튼
	S-->>A: 202 request_id
	A->>S: GET /conversations/messages/rq_... 폴링
	S-->>A: 200 ready · 도움말 문구 · next 같은 action 그대로 · action_progress_id 불변
	Note over S: 도움 요청 −8 누적 → 점수가 임계값 미만
	A->>S: POST /conversations/messages
	S-->>A: 200 ready · next kind=state id=CHANNEL_SWITCH_SUGGESTED · task_summary, options
	Note over A: S-CHANNEL-SWITCH-SUGGEST — 마이크 열림. 버튼도 음성도 같은 경로
	A->>S: POST /conversations/messages  "계속 해보기" 선택 결과
	Note over S: continue를 고르면 같은 업무 인스턴스에서 다시 제안하지 않는다
	S-->>A: 200 ready · next 원래 action으로 복귀
```

### 5-6. 시나리오 4 — 대면 판정 + 최대 선처리

**"대면이 필요합니다"를 먼저 말하지 않는다.** 신청 단계를 비대면으로 끝내고 접수번호를 발급한 뒤, 남은 것만 안내한다.

```mermaid
sequenceDiagram
	autonumber
	participant A as 앱
	participant S as 서버
	A->>S: POST /conversations/messages  "통장 재발급하고 싶어"
	S-->>A: 202 request_id
	A->>S: GET /conversations/messages/rq_... 폴링
	S-->>A: 200 ready · next kind=action id=SELF_AUTH · 신청 단계 확인
	A->>S: POST /actions/ap_.../complete  secret=PIN
	S-->>A: 202 request_id
	Note over S: 신청 단계를 비대면으로 처리하고 접수번호 발급
	A->>S: GET /conversations/messages/rq_... 폴링
	S-->>A: 200 ready · next kind=state id=VISIT_REQUIRED · completed·remaining·preparation·draft_ready
	Note over A: S-VISIT-PACKAGE — 끝난 것 → 남은 것 → 준비물 순서로 표시
	alt draft_ready=true
		A->>S: GET /conversations/messages/rq_... 다음 턴 폴링
		S-->>A: 200 ready · next kind=state id=RESERVATION_DRAFT_READY
	else draft_ready=false
		Note over A: 초안 생성 실패 — 지점을 직접 고르는 경로만 연다
		A->>S: GET /branches?lat=&lng=&date=
	end
```

### 5-7. 시나리오 5 — 방문 일정 최적화와 사용자 확정

시나리오 1에서 등록한 병원 일정이 여기서 다시 쓰인다. **예약 슬롯 차감은 마지막 한 지점에서만 일어난다.**

```mermaid
sequenceDiagram
	autonumber
	participant A as 앱
	participant S as 서버
	S-->>A: 200 ready · next kind=state id=RESERVATION_DRAFT_READY · draft·display·reason_display·time_estimated_notice
	Note over A: S-RESERVATION-DETAIL — "화요일 병원 가시는 길에 있어서요"
	alt 다른 지점으로 — 클라이언트 내부 이동
		A->>S: GET /branches?lat=&lng=&date=2026-09-15
		S-->>A: 200 branches, distance_origin=device
		A->>S: PATCH /reservations/draft  org_id
		S-->>A: 200 draft 갱신, source=user_selected
	else 다른 시간으로 — 클라이언트 내부 이동
		A->>S: GET /branches/org_1/slots?date=2026-09-15
		S-->>A: 200 slots, available_count 0도 포함
		A->>S: PATCH /reservations/draft  slot_id
		S-->>A: 200 draft 갱신, source=user_selected
	end
	Note over A,S: 여기까지 아무것도 확정되지 않았다. 예약 슬롯 차감도 없다
	A->>S: POST /reservations  step_progress_id, org_id, slot_id
	alt 그새 만석
		S-->>A: 409 SLOT_UNAVAILABLE
		A->>S: GET /reservations/draft 재조회
		S-->>A: 200 다음 가용 슬롯으로 갱신된 draft
		Note over A: 다시 표시하고 사용자가 한 번 더 확인한다 — 조용히 다른 시각으로 예약하지 않는다
	else 성공
		S-->>A: 202 request_id
		Note over S: 예약 생성 + 예약 슬롯 차감. 보호자가 있으면 이 시점에 SMS 발송
		A->>S: GET /conversations/messages/rq_... 폴링
		S-->>A: 200 ready · "9월 15일 오후 3시 반으로 예약했어요. 신분증만 챙겨 가세요." · next=null
	end
```

---

## 6. 클라이언트 구현 지침

### 6-1. 인터셉터가 처리할 것

앱 전역에서 반복되면 안 되는 것들을 **인터셉터 한 곳에** 모은다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>상황</td>
		<td>처리</td>
	</tr>
	<tr>
		<td>**모든 요청**</td>
		<td>`Authorization` · `X-Device-Id` **자동 첨부**</td>
	</tr>
	<tr>
		<td>`401 TOKEN_EXPIRED`</td>
		<td>`POST /auth/token/refresh` 호출 → 새 토큰 저장 → **원 요청 자동 재시도 (1회만)**. 그래도 실패하면 `S-LOGIN`</td>
	</tr>
	<tr>
		<td>`401 SESSION_EXPIRED`</td>
		<td>저장된 토큰을 지우고 `S-LOGIN`으로 **강제 이동**</td>
	</tr>
	<tr>
		<td>`401 REAUTH_REQUIRED`</td>
		<td>`S-SENSITIVE-REAUTH` 표시 → `POST /auth/step-up` 성공 후 **원 요청 자동 재시도**</td>
	</tr>
	<tr>
		<td>`401 DEVICE_NOT_REGISTERED`</td>
		<td>`S-LOGIN`</td>
	</tr>
</table>

<callout icon="⚠️" color="yellow_bg">
	**`REAUTH_REQUIRED`의 두 경로를 구분하는 플래그가 필요하다.**
	<empty-block/>
	**리소스 경로** — 인터셉터가 띄운 재인증. 성공 후 **원 요청을 재시도한다.**
	<empty-block/>
	**대화 경로** — 서버가 `next{kind:"state", id:"REAUTH_REQUIRED"}`로 보낸 선제 신호. 성공 후 **원래 발화를 재전송하지 않는다.** 서버가 진행 중 업무를 들고 있다.
	<empty-block/>
	둘을 헷갈리면 **같은 요청이 두 번 나간다.**
</callout>

### 6-2. 안전 저장소에 두는 것

<table header-row="true" fit-page-width="true">
	<tr>
		<td>값</td>
		<td>왜</td>
	</tr>
	<tr>
		<td>`access_token` · `refresh_token`</td>
		<td>갱신 rotation이므로 **새 refresh를 반드시 덮어쓴다**</td>
	</tr>
	<tr>
		<td>`X-Device-Id`</td>
		<td>★ 최초 실행 시 생성해 **계속 유지한다.** 재설치하면 새 기기로 취급된다</td>
	</tr>
	<tr>
		<td>진행 중인 `context.action_progress_id`</td>
		<td>★ **앱 재시작을 견디기 위해.** 이 값 하나면 `GET /actions/{action_progress_id}`로 진입 화면을 값까지 되살릴 수 있다</td>
	</tr>
	<tr>
		<td>현재 `session_id`</td>
		<td>`POST /conversations/{session_id}/end`를 부르기 위해</td>
	</tr>
</table>

### 6-3. 목 클라이언트가 흉내내야 하는 케이스

<callout icon="🧪" color="gray_bg">
	**성공 응답만 돌려주는 목은 쓸모가 절반이다.** 성공 경로만 만들면 데모 중 예외가 났을 때 화면이 어떻게 되는지 아무도 모른다. 아래 케이스를 옵션으로 켤 수 있어야 한다.
</callout>

<table header-row="true" fit-page-width="true">
	<tr>
		<td>흉내낼 것</td>
		<td>확인하려는 것</td>
	</tr>
	<tr>
		<td>**폴링 지연** — `processing` 2\~3회 후 `ready`</td>
		<td>1.5초 뒤 뜨는 대기 피드백을 **실제로 볼 수 있어야 한다**</td>
	</tr>
	<tr>
		<td>`status: "failed"` (HTTP 200)</td>
		<td>실패해도 200이라는 규약을 화면이 제대로 다루는지 — **에러 핸들러로 안 빠지는지**</td>
	</tr>
	<tr>
		<td>`401 REAUTH_REQUIRED`</td>
		<td>인터셉터가 `S-SENSITIVE-REAUTH`를 띄우고 **원 요청을 재시도하는지**</td>
	</tr>
	<tr>
		<td>`401 AUTH_FAILED` 반복</td>
		<td>PIN 재입력이 **횟수 제한 없이** 도는지, 잠금 UI가 안 뜨는지</td>
	</tr>
	<tr>
		<td>`409 SLOT_UNAVAILABLE`</td>
		<td>예약 확정 실패 후 **초안 재조회 흐름**이 도는지</td>
	</tr>
	<tr>
		<td>`409 RESERVATION_ALREADY_CANCELLED`</td>
		<td>취소가 두 번 눌렸을 때 **오류 문구를 띄우지 않고** 목록만 갱신하는지</td>
	</tr>
	<tr>
		<td>`400 FIELDS_INCOMPLETE`</td>
		<td>덜 찬 필드로 포커스가 옮겨가는지</td>
	</tr>
	<tr>
		<td>`voice_confirm: true`인 action</td>
		<td>진입 화면에서 **마이크가 열리는지**, 그리고 `context`가 빠진 완료 응답이 왔을 때 `complete` 호출 없이 **화면이 닫히는지**</td>
	</tr>
	<tr>
		<td>`audio_url: null`</td>
		<td>TTS 실패 시 **말풍선만 뜨고 대화가 이어지는지**</td>
	</tr>
	<tr>
		<td>`next: null`</td>
		<td>화면 유지/복귀 규칙과 **마이크가 다시 열리는지**</td>
	</tr>
	<tr>
		<td>대화 응답으로 오는 실패 (잔액 부족 등)</td>
		<td>클라이언트가 **문구를 지어내지 않고** `message`를 그대로 쓰는지</td>
	</tr>
	<tr>
		<td>모르는 `action_id`</td>
		<td>앱이 멈추지 않고 로그만 남기고 대화를 계속하는지</td>
	</tr>
</table>

**`next` 분기 전부를 재현해야 한다** — 실제 서버로 `CHANNEL_SWITCH_SUGGESTED`를 유발하려면 점수를 일부러 떨어뜨리는 조작이 필요하지만, 목에서는 응답 하나만 바꾸면 된다.

<callout icon="⚠️" color="yellow_bg">
	**목 응답은 이 페이지의 예시를 그대로 복사해서 만든다.** 새로 지어내면 목과 실제가 갈라져서 통합할 때 **"목에서는 됐는데"** 가 된다.
</callout>

### 6-4. 클라이언트가 하지 말아야 할 것

<table header-row="true" fit-page-width="true">
	<tr>
		<td>하지 않는다</td>
		<td>대신</td>
	</tr>
	<tr>
		<td>금액·날짜·거리 포맷</td>
		<td>`_display` 필드를 그대로 그린다</td>
	</tr>
	<tr>
		<td>발화 텍스트 정규화 ("오만원" → 50000)</td>
		<td>원문을 그대로 보낸다. 서버가 후처리한다</td>
	</tr>
	<tr>
		<td>실패 문구 생성 (잔액 부족 등)</td>
		<td>대화 응답의 `message`를 그대로 말한다</td>
	</tr>
	<tr>
		<td>`error.message`를 사용자에게 노출</td>
		<td>자기 쪽 일반 문구 — "지금은 잘 안 되네요. 잠시 후에 다시 해볼까요?"</td>
	</tr>
	<tr>
		<td>인증 실패 횟수 세기 · 잠금 UI</td>
		<td>제한 없이 재입력받는다</td>
	</tr>
	<tr>
		<td>멱등성 키 직접 생성</td>
		<td>서버가 준 `action_progress_id` / `step_progress_id`를 되돌려준다</td>
	</tr>
	<tr>
		<td>민감정보 게이트 만료 시각을 앱에서 판정</td>
		<td>서버가 판정한다. 기기 캐시는 UX용일 뿐이다</td>
	</tr>
	<tr>
		<td>`S-`로 시작하는 값을 `next.id`에서 기대</td>
		<td>화면 ID는 계약에 없다. 오면 경고 로그를 남긴다</td>
	</tr>
	<tr>
		<td>`action_id`별로 마이크를 열지 말지 앱에 하드코딩</td>
		<td>`next.data.voice_confirm` 값 하나만 본다. 어떤 action이 "응"으로 끝날 수 있는지는 서버 레지스트리가 정한다</td>
	</tr>
	<tr>
		<td>`voice_confirm` 구간의 발화를 값 갱신으로 해석</td>
		<td>그 구간의 발화는 예/아니오 확인이다. 값 수정은 `PATCH /actions/{action_progress_id}/fields`뿐이다</td>
	</tr>
</table>

---

## 7. 설계 근거

<callout icon="💡" color="blue_bg">
	**왜 `next.kind`가 둘뿐인가**
	<empty-block/>
	업무 단계(`FIN_04_TRANSFER`)와 게이트(`SELF_AUTH`·`PHONE_VERIFY`·`PLACE_SEARCH`)는 클라이언트 입장에서 **완전히 같은 동작**이다 — 열고, 이름 붙은 값을 채우고, 제출하고, 성공/실패를 받는다. 둘을 나누면 서버에도 같은 패턴이 두 벌(레지스트리 2벌, 페이로드 저장소 2벌) 생긴다. 하나로 합쳐서 **엔드포인트 1개와 FE 분기 2갈래**로 끝낸다. 판별 기준도 하나다 — **서버에 돌려줄 것이 있느냐 없느냐.**
</callout>

<callout icon="💡" color="blue_bg">
	**왜 화면 ID가 API에 나오지 않는가**
	<empty-block/>
	서버는 *무엇을 해야 하는지*를 말하고, 그것을 어느 화면으로 여느냐는 앱이 정한다. 이 구조 덕분에 **화면을 추가·분할·개명해도 서버 코드가 바뀌지 않고**, 반대로 업무 단계 정의를 바꿔도 앱의 매핑표만 손대면 된다. 결과가 비었을 때 주는 `empty_action.action`도 화면 ID가 아니라 의미 코드(`LINK_ACCOUNT`)인 이유가 같다.
</callout>

<callout icon="💡" color="blue_bg">
	**왜 실패해도 HTTP 200인가**
	<empty-block/>
	이 서비스에서 응답 생성 실패는 **말할 것이 없는 상태가 아니다** — 준비된 폴백 문구가 있다. 그 문구를 본문에 담아 200으로 주면 클라이언트는 평소와 같은 경로로 말하면 된다. HTTP 5xx는 "할 말조차 못 만든" 경우에만 쓴다. 잔액 부족·한도 초과도 같은 이유로 에러가 아니다 — **대화의 한 갈래**이고, 문구는 이미 서버에 있다. 에러 코드만 주고 클라이언트가 문구를 만들면 톤 원칙이 두 곳으로 흩어진다.
</callout>

<callout icon="💡" color="blue_bg">
	**왜 멱등성 키를 서버가 주는가**
	<empty-block/>
	실제 위험 시나리오는 **"PIN 인증 직후 네트워크가 끊겨 사용자가 다시 시도"** 다. 대화 세션이 서버 인메모리라 "현재 대기 단계에서 키를 유도한다"는 방식은 앱 재시작을 못 견딘다. 클라이언트가 서버에서 받은 `action_progress_id`를 들고 있으면 재시작 후 재시도에도 같은 키로 묶인다 — 멱등성이 정확히 그 상황을 위해 도입된 장치라는 점에서 앞뒤가 맞는다. 클라이언트가 단계 구조를 알 필요는 없다. 매핑은 서버가 한다.
</callout>

<callout icon="💡" color="blue_bg">
	**왜 업무 중 마이크를 닫고 도움은 버튼으로 받는가**
	<empty-block/>
	화면을 보며 한 혼잣말이 금액을 바꾸는 **오인식 사고**는 돈이 걸린 필드에서 실제 위험이다. 마이크를 닫으면 그 위험과 함께 서버의 판정 분기("필드 갱신인가/새 업무인가/잡담인가")도 사라진다. 대신 상시 도움 요청은 **"잘 모르겠어요" 버튼**이 담당한다 — 버튼은 발화 판정과 달리 **분류 오류가 없어** 신호가 정확하고, LLM 호출도 한 번 줄어든다. **이 버튼은 마이크를 닫는 결정의 전제 조건이지 부가 기능이 아니다.**
</callout>

<callout icon="💡" color="blue_bg">
	**왜 게이트 재인증(`/auth/step-up`)과 `SELF_AUTH`를 나눴는가**
	<empty-block/>
	게이트 재인증은 대화 맥락이 없어 리소스 계열이고, 업무 단계 인증은 다음 문구·신호를 낳으므로 대화 응답 계열이다. 한 엔드포인트에 두면 `context` 유무에 따라 응답 형태가 갈려 **"같은 엔드포인트가 형태를 바꾸지 않는다"** 는 규칙을 자기 문서 안에서 어기게 된다. 더 중요하게는 **송금 실행이 `SELF_AUTH` 안에서 일어나므로**, 한 경로에 두면 *"PIN만 확인하려던 요청이 돈을 움직일 수 있는"* 계약이 된다.
</callout>

<callout icon="💡" color="blue_bg">
	**왜 표시 문자열을 서버가 만드는가**
	<empty-block/>
	앱에 콤마를 찍는 코드가 생기는 순간 TTS가 말하는 값과 화면 값이 갈라진다. 음성이 기본인 서비스에서 그 불일치는 곧바로 신뢰 문제가 된다. 거리도 마찬가지로 서버가 `"걸어서 10분"`을 만든다 — `"820m"`보다 시니어에게 판단 기준이 된다. 표시값을 객체가 아니라 `[{label, value}]` 배열로 두는 것도 같은 맥락이다. **표시 순서가 계약에 포함되어야** 받는 분이 금액 위에 오는 것이 보장된다.
</callout>

<callout icon="💡" color="blue_bg">
	**왜 `complete`가 모든 업무에 존재하는가**
	<empty-block/>
	즐겨찾기 추가·대표 계좌 지정·예약 취소·일정 등록은 게이트가 없어서, 인증을 확인 지점으로 삼으면 **실행 전 확인이 구조적으로 발동할 자리가 없다.** `complete`가 그 구멍을 메운다 — 인증이 붙든 안 붙든 **모든 실행성 행동이 같은 확인 지점을 지난다.** 확인 원칙에 예외를 만들지 않기 위해 필요한 자리다. 자세한 원칙은 <mention-page url="https://app.notion.com/p/3d421aaa2bcb814eabbdc91b315ccb5d">3. 정책 (인증·확인·대화 안전)</mention-page>에 있다.
</callout>

---

## 8. 아직 정해지지 않은 것

<table header-row="true" fit-page-width="true">
	<tr>
		<td>항목</td>
		<td>상태</td>
	</tr>
	<tr>
		<td>**Rate limit**</td>
		<td>🔲 근거로 삼을 보안 비기능 요구사항 도메인이 없다. 해커톤 범위에서는 두지 않고, 실 서비스 전환 시 함께 정한다</td>
	</tr>
	<tr>
		<td>**감사 로그**</td>
		<td>🔲 API 표면에 나타나지 않아 구현을 막지 않는다. 실 서비스 전환 항목</td>
	</tr>
	<tr>
		<td>`display` 배열의 최대 항목 수</td>
		<td>🔲 큰 글씨로 4\~5개가 한계로 보이지만 확정하지 않았다. 지금은 서버가 적당히 자른다</td>
	</tr>
	<tr>
		<td>`INQUIRY_COMPLETED`의 `sub_items` 깊이</td>
		<td>🔲 지금은 2단까지만 쓴다</td>
	</tr>
	<tr>
		<td>위치 권한 동의 문구</td>
		<td>🔲 해커톤은 권한 요청만 추가하면 되지만, 실 서비스에서는 동의 문구가 필요하다</td>
	</tr>
	<tr>
		<td>`CERT_AUTH` · `VIDEO_CALL` · `E_SIGNATURE`의 필드 스키마</td>
		<td>🔲 비워둔다. `CERT_AUTH`는 `PHONE_VERIFY`로 대체되고, 나머지 둘은 **신호 자체가 발생하지 않는다**</td>
	</tr>
	<tr>
		<td>`SELF_AUTH`에서 `method: "BIOMETRIC"`일 때 `fields` 스키마</td>
		<td>🔲 지금 예시의 `secret`(type `secret`) 필드는 PIN 기준이다. 생체는 `challenge_id`+`signature` 두 값이 필요해 같은 필드 하나로 못 담는다 — BE·FE 합의 전까지 지어내지 않는다. FE 이슈 [ieum-mobile-app#16](https://github.com/kb-algorithm-study/ieum-mobile-app/issues/16)</td>
	</tr>
</table>

**Day 0에 FE·BE가 맞춰야 할 것 하나** — 로그인 계열(`POST /auth/login/pin` · `/auth/biometric/challenges` · `/auth/login/biometric`)은 규약상 `Authorization` 필수 그룹에 들어가지만, **토큰이 없는 상태에서 호출되는 경로**다. 이 세 엔드포인트를 토큰 없이 열지, 만료된 토큰을 허용할지 구현 시작 전에 한 줄로 정한다.

<callout icon="🧪" color="gray_bg">
	**범위 밖 · 축소 구현 (현재 상태)**
	<empty-block/>
	· **오픈뱅킹 실연동 없음** — 어댑터 인터페이스만 정의하고 계좌·거래·송금은 목데이터로 돈다. API 형태는 실 서비스에서도 그대로다.
	· **카드·보험은 오픈뱅킹 범위 밖** — 실 서비스에서는 카드사·보험사 별도 연동이 전제다.
	· **생체 서명 검증(서버)은 목표대로 간다 — 앱 쪽 서명 구현만 아직 없다.** 서버는 challenge 발급·공개키 대조·서명 검증을 실제로 한다(A-6·A-9·A-10·A-13 인코딩 규칙 참고). Android Keystore 서명 자체(앱 네이티브)가 FE 이슈 [ieum-mobile-app#16](https://github.com/kb-algorithm-study/ieum-mobile-app/issues/16)에서 아직 진행 중이라, 그때까지 **PIN은 축소 없이 해시 비교를 한다**는 전제로 **시연은 PIN 경로를 권장한다.**
	· **자동이체는 규칙 등록까지만** — 스케줄러가 매달 실행하는 부분은 만들지 않는다.
	· **보호자 SMS 알림은 스트레치** — `POST /reservations`의 부수효과 자리만 있다.
	· **송금 결과 `unknown`은 목에서 주입해야 발생한다** — 목데이터라 실제로는 나지 않는다. 목 어댑터에 타임아웃 주입 옵션을 둔다.
</callout>

---

## 9. 함께 보면 좋은 페이지

- 화면 24개와 그 안의 이동 규칙 → <mention-page url="https://app.notion.com/p/3d421aaa2bcb81a68399c7e6044a9667">4. 유저 플로우 & 화면</mention-page>
- `message`에 들어갈 문구 원칙과 대본 → <mention-page url="https://app.notion.com/p/3d421aaa2bcb8191877bc54189000726">5. 대화 설계 (VUI)</mention-page>
- 응답을 만드는 파이프라인 → <mention-page url="https://app.notion.com/p/3d421aaa2bcb81d3a113e1359f8ba657">7. 데이터 파이프라인 (STT → 의도 → LLM)</mention-page>
- 여기 나온 값들이 저장되는 테이블 → <mention-page url="https://app.notion.com/p/3d421aaa2bcb81678c47d41dcb6b58ef">8. ERD (DB 설계)</mention-page>
- enum 값·ID 체계의 단일 출처 → <mention-page url="https://app.notion.com/p/3d421aaa2bcb81469c63db5cb594cae8">10. 용어집</mention-page>
