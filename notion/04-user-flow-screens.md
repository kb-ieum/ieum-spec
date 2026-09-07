<callout icon="📌" color="blue_bg">
	**이 페이지에서 알 수 있는 것**
	- 이 앱의 화면 전환은 사용자가 아니라 **서버 응답이 정한다** — `next` 봉투를 화면으로 번역하는 규칙과, 마이크가 열리고 닫히는 시점
	- 화면이 각각 무엇을 하고, 어디서 들어와 어디로 나가며, 어떤 API를 부르는지 (화면 ID를 가진 화면 24개 전부)
	- 온보딩과 데모 시나리오 5개(+3-B)가 화면·API 단위로 어떻게 이어지는지
	- 서버가 대면/비대면을 판정하는 규칙 `CHN-01` · `CHN-02` · `CHN-03`의 공식·가중치·임계값 실값
	- 방문 지점과 시각을 정하는 규칙 `VISIT-02` · `VISIT-03` · `VISIT-04`와, 예약이 실제로 생성되는 단 하나의 지점
</callout>

<table_of_contents/>

---

## 1. 이 앱의 특이점 — 화면 전환은 서버가 지시한다

일반 앱은 사용자가 버튼을 누르면 클라이언트가 다음 화면을 안다. **이 앱은 다르다.** 사용자가 무슨 말을 하느냐에 따라 다음이 달라지므로, 다음 화면은 **서버 응답의 `next`가 정한다.**

```plain text
발화 → POST /conversations/messages → 202 { request_id }
     → GET /conversations/messages/{request_id} 폴링 → 대화 응답
                                                         └ next: { kind, id, data }
                                                              ↓
                                                   NextHandler가 화면으로 번역
```

그래서 **앱의 중심은 화면이 아니라 `NextHandler` 하나다.** 이것을 먼저 만들고 화면을 붙인다 — 화면부터 만들면 각 화면이 다음 화면을 알아야 한다고 착각하게 된다.

<callout icon="💡" color="blue_bg">
	**왜 이렇게 설계했나**
	서버가 말하는 것은 셋 중 하나다 — **어떤 업무인지**, **어떤 게이트가 필요한지**, **무슨 일이 일어났는지**. 그것을 어느 화면으로 여느냐는 전적으로 앱이 정한다.
	덕분에 **화면을 추가·분할·개명해도 서버 코드가 바뀌지 않고**, 반대로 업무 단계 정의를 바꿔도 앱의 매핑표만 손대면 된다. 서버는 화면 ID를 한 번도 말하지 않는다.
</callout>

<callout icon="⚠️" color="yellow_bg">
	**`next`에 `S-`로 시작하는 값이 오면 그건 버그다.** 화면 ID는 FE 내부 표기이고 API 계약에 존재하지 않는다. 그런 값이 오면 경고 로그를 남겨 계약 위반을 탐지한다.
</callout>

### 1-1. `next` 봉투의 두 가지 `kind`

<table header-row="true" fit-page-width="true">
	<tr>
		<td>`kind`</td>
		<td>`id`가 뜻하는 것</td>
		<td>`data`</td>
		<td>앱이 하는 일</td>
	</tr>
	<tr>
		<td>`action`</td>
		<td>`ACTION_MASTER.action_id` — 업무 단계 또는 게이트</td>
		<td>있음 (`label` · `fields` · `submit_label` · `voice_confirm` 등)</td>
		<td>대응하는 화면/위젯을 열고 `fields`를 채워 제출한다</td>
	</tr>
	<tr>
		<td>`state`</td>
		<td>업무 진행 상태 코드</td>
		<td>있음 (상태별 스키마)</td>
		<td>대응하는 표시 화면을 연다</td>
	</tr>
</table>

**업무 단계와 게이트를 나누지 않는다.** 클라이언트 입장에서 `SELF_AUTH`와 `FIN_04_TRANSFER`는 같은 동작이다 — 열고, 값 채우고, 제출하고, 성공/실패를 받는다. 그래서 `NextHandler`의 분기는 `kind` 두 갈래면 충분하다.

표시값은 전부 `[{label, value}]` 배열이고 **순서가 계약에 포함된다.** `value`는 이미 서버가 포맷한 문자열이므로 **클라이언트는 콤마를 찍지 않고 그대로 그린다.**

### 1-2. 매핑표 — `kind: "action"`

업무 단계와 게이트가 같은 네임스페이스라 맵 하나면 된다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>`action_id`</td>
		<td>화면</td>
		<td>라우트</td>
		<td>성격</td>
	</tr>
	<tr>
		<td>`FIN_04_TRANSFER`</td>
		<td>`S-TASK-SLOT`</td>
		<td>`/task/transfer`</td>
		<td>업무 단계</td>
	</tr>
	<tr>
		<td>`FIN_05_BILLPAY`</td>
		<td>`S-TASK-SLOT`</td>
		<td>`/task/bill`</td>
		<td>업무 단계</td>
	</tr>
	<tr>
		<td>`FIN_06_AUTOPAY`</td>
		<td>`S-TASK-SLOT`</td>
		<td>`/task/autopay`</td>
		<td>업무 단계</td>
	</tr>
	<tr>
		<td>`FIN_11_FAVORITE`</td>
		<td>`S-FAVORITE-MANAGE`</td>
		<td>`/settings/favorites`</td>
		<td>업무 단계</td>
	</tr>
	<tr>
		<td>`FIN_12_MAIN_ACCOUNT`</td>
		<td>`S-ACCOUNT-LIST`</td>
		<td>`/account/list`</td>
		<td>업무 단계</td>
	</tr>
	<tr>
		<td>`FIN_13_CANCEL_RESERVATION`</td>
		<td>`S-RESERVATION-LIST`</td>
		<td>`/reservations`</td>
		<td>업무 단계</td>
	</tr>
	<tr>
		<td>`LIFE_01_SCHEDULE`</td>
		<td>`S-SCHEDULE-DETAIL` (신규 등록 모드)</td>
		<td>`/schedules/new`</td>
		<td>업무 단계</td>
	</tr>
	<tr>
		<td>`LIFE_04_SCHEDULE_EDIT`</td>
		<td>`S-SCHEDULE-DETAIL` **(수정 모드)**</td>
		<td>`/schedules/:id`</td>
		<td>업무 단계</td>
	</tr>
	<tr>
		<td>`SELF_AUTH`</td>
		<td>`S-EXEC-CONFIRM` **(시트)**</td>
		<td>— (현재 화면 위)</td>
		<td>게이트</td>
	</tr>
	<tr>
		<td>`PHONE_VERIFY`</td>
		<td>`S-SMS-VERIFY`</td>
		<td>`/sms-verify`</td>
		<td>게이트</td>
	</tr>
	<tr>
		<td>`PLACE_SEARCH`</td>
		<td>`S-BRANCH-SELECT`</td>
		<td>`/reservations/draft/branch`</td>
		<td>게이트</td>
	</tr>
	<tr>
		<td>`CERT_AUTH`</td>
		<td>(해커톤) `S-SMS-VERIFY`로 대체</td>
		<td>`/sms-verify`</td>
		<td>게이트</td>
	</tr>
</table>

**모든 업무 단계는 `ACTION_MASTER` 행을 갖지만, 이 표에는 진입 화면이 필요한 action만 있다.** 두 부류가 표에서 빠진다.

- **필수 필드가 0개인 action** — `FIN_01_INQUIRY_ACCOUNT` · `FIN_02_INQUIRY_CARD` · `FIN_03_INQUIRY_INSURANCE`(조회 3종), `FIN_07_REISSUE_APPLY`(통장 재발급 신청), `FIN_14_GUIDE`(금융 업무 안내). 채울 값이 없으므로 **진입 화면 없이 곧바로 게이트 또는 실행**으로 간다. 앱이 실제로 받는 `next`는 게이트 action(`SELF_AUTH`)이거나 결과 `state`(`INQUIRY_COMPLETED` 등)다.
- **`ACTION_MASTER.feasible = 'N'`인 action** — `FIN_07_REISSUE_PICKUP`(실물 수령), `FIN_08_CONSULT_PRODUCT` · `FIN_09_CONSULT_LOAN` · `FIN_10_CONSULT_GENERAL`(상담 3종). 이음이 처리할 수 없는 대면 단계라 **와이어에 아예 나가지 않고**, 서버가 `VISIT-02` 예약 초안 생성으로 넘어간다. 게이트 쪽의 `VIDEO_CALL` · `E_SIGNATURE`와 같은 **"행은 있으나 클라이언트가 볼 일이 없는"** 패턴이다.

**마이크를 열지 말지는 이 표에 넣지 않는다.** 진입 화면에서 마이크를 여는지는 응답의 `next.data.voice_confirm`(boolean)이 정한다. 라우팅 표에 하드코딩하면 같은 사실이 레지스트리와 앱 두 곳에 생긴다 — 출처는 `ACTION_MASTER` 하나다(1-7절).

`SELF_AUTH`만 유일한 특례로 **전체 화면 전환이 아니라 시트**다. 사용자는 방금 진입 화면에서 값을 보고 제출을 눌렀다 — 여기서 화면이 통째로 바뀌면 시니어에게는 "뭔가 잘못됐나" 신호로 읽힌다. 시트로 올리면 맥락이 유지된 채 서버가 확정한 값과 인증만 얹힌다.

### 1-3. 매핑표 — `kind: "state"`

<table header-row="true" fit-page-width="true">
	<tr>
		<td>`id`</td>
		<td>발생 조건</td>
		<td>화면</td>
		<td>라우트</td>
	</tr>
	<tr>
		<td>`INQUIRY_COMPLETED`</td>
		<td>조회형 업무 완료</td>
		<td>`S-INQUIRY-RESULT`</td>
		<td>`/inquiry`</td>
	</tr>
	<tr>
		<td>`REAUTH_REQUIRED`</td>
		<td>민감정보 게이트 5분 초과</td>
		<td>`S-SENSITIVE-REAUTH`</td>
		<td>(다이얼로그)</td>
	</tr>
	<tr>
		<td>`CHANNEL_SWITCH_SUGGESTED`</td>
		<td>`CHN-02` 점수가 임계값 미만</td>
		<td>`S-CHANNEL-SWITCH-SUGGEST`</td>
		<td>`/talk/switch`</td>
	</tr>
	<tr>
		<td>`VISIT_REQUIRED`</td>
		<td>대면 단계에 도달</td>
		<td>`S-VISIT-PACKAGE`</td>
		<td>`/visit-package`</td>
	</tr>
	<tr>
		<td>`RESERVATION_DRAFT_READY`</td>
		<td>예약 초안 준비 완료</td>
		<td>`S-RESERVATION-DETAIL`</td>
		<td>`/reservations/draft`</td>
	</tr>
</table>

### 1-4. `next: null`

업무가 끝났거나 잡담이다. 화면을 유지할지 홈으로 복귀할지는 **클라이언트가 정한다** — 서버가 "홈으로 가라"를 지시하지 않는다. 사용자가 조회 결과를 보는 중에 다음 발화를 하는 경우가 흔해서, 화면을 강제로 접으면 대화가 끊긴다.

**마이크는 어느 쪽이든 항상 다시 연다.** `next: null`은 "이번 턴이 끝났다"는 뜻이지 "대화가 끝났다"는 뜻이 아니다.

### 1-5. NextHandler가 다루지 **않는** 전환

<table header-row="true" fit-page-width="true">
	<tr>
		<td>전환</td>
		<td>계기</td>
	</tr>
	<tr>
		<td>`S-RESERVATION-DETAIL` → `S-BRANCH-SELECT` / `S-SLOT-SELECT`</td>
		<td>버튼 (클라이언트 내부 이동)</td>
	</tr>
	<tr>
		<td>설정·목록류 화면 전체</td>
		<td>대화 맥락이 없는 리소스 화면</td>
	</tr>
	<tr>
		<td>`401 REAUTH_REQUIRED` → `S-SENSITIVE-REAUTH`</td>
		<td>dio 인터셉터 (리소스 경로)</td>
	</tr>
	<tr>
		<td>FCM 알림 탭 → 딥링크</td>
		<td>go_router</td>
	</tr>
</table>

**알림이 도착하려면 기기 토큰이 먼저 올라가 있어야 한다.** 앱은 로그인 성공 직후와 토큰이 갱신될 때마다 `POST /devices/fcm-token`으로 값을 올리고, 서버는 그것을 `DEVICE.fcm_token`(nullable)에 저장한다. 일정 알림 발송은 이 값을 읽는다 — 값이 비어 있으면 알림이 나가지 않고, 그 사실은 앱에서 보이지 않으므로 **로그인 흐름에 이 호출을 반드시 끼워 넣는다.**

<callout icon="⚠️" color="yellow_bg">
	`S-SENSITIVE-REAUTH`는 **두 경로로 뜬다.**
	**리소스 경로** — dio 인터셉터가 `401 REAUTH_REQUIRED`를 잡는다. 인증 성공 후 **원 요청을 자동 재시도**한다.
	**대화 경로** — 서버가 `next{kind:"state", id:"REAUTH_REQUIRED"}`를 선제로 내려보낸다. 인증 성공 후 **원래 발화를 재전송하지 않는다** — 서버가 진행중 업무를 들고 있다가 이어서 처리한다.
	헷갈리면 같은 요청이 두 번 나간다.
</callout>

### 1-6. `context.action_progress_id` — 되돌려줄 유일한 값

```json
"context": { "action_progress_id": "ap_..." }
```

- 서버가 이것을 멱등성 키로 매핑한다. 제출과 인터페이스 결과 반환에서 **서버가 준 것을 그대로 되돌려준다. 클라이언트가 만들지 않는다.**
- `action_progress_id`만 `secure_storage`에 남기면 **앱이 재시작돼도** `GET /actions/{action_progress_id}`로 진입 화면과 프리필된 값까지 그대로 되살아난다.

### 1-7. 마이크 수명 — 화면과 따로 다룬다

> **턴이 끝나면 마이크를 열고, 업무가 진행되는 동안에는 닫는다.**<br>"말하기" 버튼은 **끊긴 것을 되살리는 용도**이지 매 턴 누르는 것이 아니다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>상황</td>
		<td>화면</td>
		<td>마이크</td>
		<td>이유</td>
	</tr>
	<tr>
		<td>홈 · 턴 종료 후 (`next: null`)</td>
		<td>유지 또는 홈</td>
		<td>**연다**</td>
		<td>다음 발화를 받아야 한다</td>
	</tr>
	<tr>
		<td>잡담 응답</td>
		<td>유지</td>
		<td>**연다**</td>
		<td>이어지는 발화가 흔하다</td>
	</tr>
	<tr>
		<td>`INQUIRY_COMPLETED` 등 표시형 `state`</td>
		<td>결과 화면</td>
		<td>**연다**</td>
		<td>보면서 다음 발화를 하는 경우가 흔하다</td>
	</tr>
	<tr>
		<td>`CHANNEL_SWITCH_SUGGESTED`</td>
		<td>`S-CHANNEL-SWITCH-SUGGEST`</td>
		<td>**연다**</td>
		<td>음성으로도 고를 수 있어야 한다</td>
	</tr>
	<tr>
		<td>**`kind: "action"` 진행 중** — `data.voice_confirm == false`</td>
		<td>업무 화면 (`S-TASK-SLOT` 등)</td>
		<td>**닫는다**</td>
		<td>아래 세 가지</td>
	</tr>
	<tr>
		<td>**`voice_confirm` action의 진입 화면** — `data.voice_confirm == true`</td>
		<td>`S-SCHEDULE-DETAIL` 등록·수정 모드</td>
		<td>**연다**</td>
		<td>예/아니오만 받는다. **값을 바꾸는 경로는 아니다**</td>
	</tr>
	<tr>
		<td>게이트 시트 · PIN 입력</td>
		<td>`S-EXEC-CONFIRM` 시트</td>
		<td>**닫는다**</td>
		<td>숫자 낭독은 어깨너머 노출 위험</td>
	</tr>
	<tr>
		<td>"잘 모르겠어요" 버튼 탭 직후</td>
		<td>업무 화면 유지</td>
		<td>**연다**</td>
		<td>눌러서 열린 마이크. 이 발화는 **슬롯을 갱신하지 않는다**</td>
	</tr>
</table>

**마이크를 여는 action은 레지스트리가 정한다.** `ACTION_MASTER.voice_confirm`(boolean, 기본 `false`)이 그 값이고, 서버는 그것을 `next.data.voice_confirm`으로 그대로 실어 보낸다. 앱은 이 값만 보고 마이크를 연다 — 라우팅 표에 action ID를 나열하지 않는다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>`voice_confirm`</td>
		<td>해당 action</td>
		<td>진입 화면에서</td>
		<td>제출 수단</td>
	</tr>
	<tr>
		<td>`false` (기본)</td>
		<td>**FIN 도메인 action 전부** · 게이트 전부</td>
		<td>마이크 닫힘</td>
		<td>화면의 제출 버튼 — `POST /actions/{action_progress_id}/complete`</td>
	</tr>
	<tr>
		<td>`true`</td>
		<td>`LIFE_01_SCHEDULE` · `LIFE_04_SCHEDULE_EDIT`</td>
		<td>마이크 열림</td>
		<td>화면의 제출 버튼, 또는 **"응" 한 마디**(대화 경로)</td>
	</tr>
</table>

`voice_confirm` action을 열 때 서버가 만드는 `message`는 **반드시 예/아니오 질문으로 끝난다**("화요일 오후 2시 병원, 적어둘까요?"). 이 질문은 LLM이 아니라 **서버 템플릿**이 붙인다 — 물어보지 않은 채 마이크만 열면 사용자는 무슨 말을 해야 할지 모른다.

이 구간에서 온 발화는 서버가 **예/아니오 판정으로만** 처리한다. 값을 바꾸는 경로가 아니다 — 값 수정은 여전히 화면(`PATCH /actions/{action_progress_id}/fields`)뿐이다.

<callout icon="💡" color="blue_bg">
	**업무 중에 마이크를 닫는 이유 셋**
	1. **오인식 사고 방지** — 화면을 보며 한 혼잣말이 금액을 바꾸는 사고. 돈이 걸린 필드에서 실제 위험이다.
	2. **판정 분기가 사라진다** — 업무 중 발화가 오면 서버가 "슬롯 갱신인가 / 새 업무인가 / 잡담인가"를 가려야 했다. 마이크가 닫히면 그 갈래 자체가 없다.
	3. **시연 안정성** — 인식 오작동이 업무 한복판을 망칠 확률이 사라진다.
	값을 채우는 수단이 화면으로 좁아지는 것은 비용이다. 이 프로젝트의 난이도 스케일에서 말하기(1)는 고르기(3)보다 쉽다. **그 비용을 감수하는 대신 도움 요청 경로는 반드시 남긴다** — `S-TASK-SLOT`의 "잘 모르겠어요" 버튼이 `NFR-ACC-03`을 담당한다. 막혔을 때 빠져나갈 길이 없는 것이 훨씬 나쁘다.
	`voice_confirm` action이 이 세 가지를 깨지 않는 이유도 같다 — **열린 마이크가 받는 것은 예/아니오 한 마디뿐**이라 값이 바뀌지 않고, 서버의 분기도 "그 질문에 대한 답인가" 하나로 고정된다.
</callout>

### 1-8. 인식 계층은 클라이언트, 이해 계층부터는 서버

서버는 오디오를 받지 않는다. 온디바이스 인식 결과 텍스트만 올라간다. 그래서 **"제대로 알아들었는가"의 판정은 클라이언트가 갖는다.**

<table header-row="true" fit-page-width="true">
	<tr>
		<td>클라이언트가 갖는 판정</td>
		<td>기준값</td>
	</tr>
	<tr>
		<td>인식 성공/실패</td>
		<td>결과가 없거나 **신뢰도 0.5 미만**</td>
	</tr>
	<tr>
		<td>발화 종료 판정</td>
		<td>무음 **2초** (저속 발화를 끊지 않도록 넉넉히)</td>
	</tr>
	<tr>
		<td>재시도 안내</td>
		<td>실패 시 **서버에 요청을 보내지 않고** 그 자리에서 다시 말해 달라고 한다</td>
	</tr>
	<tr>
		<td>터치 입력 전환</td>
		<td>**연속 3회** 실패 시 텍스트 입력 UI 노출 (`NFR-ACC-01`)</td>
	</tr>
	<tr>
		<td>재시도 횟수 집계</td>
		<td>`stt_meta.retry_count`로 보고 — **전송 성공 시 0으로 리셋**</td>
	</tr>
</table>

이 `retry_count`가 `CHN-02` 개인화 점수의 실시간 신호가 된다(4-7절). 반면 **"혼란 표현"은 텍스트를 보고 서버가 판정하므로 클라이언트가 관여하지 않는다.**

---

## 2. 화면 목록

화면 ID를 가진 화면은 **24개**다. 그 밖에 화면 ID가 없는 **대화 화면 셸**(`/talk`)이 하나 있다 — 발화와 응답 루프의 무대일 뿐이라 ID를 부여하지 않았고, `S-EXEC-CONFIRM`처럼 그 위에 뜨는 시트의 배경이 된다.

<callout icon="💡" color="blue_bg">
	**음성이 기본, 화면은 확인·수정용.** 대부분의 업무는 음성 대화로 진행되고, 화면은 (a) 값을 최종 확인받거나 (b) 음성으로 하기 번거로운 조작(목록에서 고르기·수정)을 대신할 때만 등장한다.
	그래서 "일정 등록"처럼 음성으로 끝나는 동작에는 **전용 등록 화면을 두지 않고**, 그 결과를 나중에 확인·수정하는 화면만 둔다.
	**이 앱은 시니어 전용이다** — 보호자·기관 담당자 계정/로그인/콘솔이 없어 권한 분기가 존재하지 않는다.
</callout>

### 2-1. 한눈에 보기

<table header-row="true" fit-page-width="true">
	<tr>
		<td>화면 ID</td>
		<td>이름</td>
		<td>역할</td>
		<td>진입 경로</td>
		<td>주요 구성 요소</td>
		<td>사용자 액션</td>
		<td>호출 API</td>
		<td>나가는 경로</td>
	</tr>
	<tr>
		<td>`S-LOGIN`</td>
		<td>로그인 · `/login`</td>
		<td>세션이 없을 때의 진입점</td>
		<td>앱 시작 시 세션 없음 / 로그아웃 직후</td>
		<td>생체 프롬프트 또는 PIN 패드 / 없으면 "로그인"·"회원가입" 두 버튼</td>
		<td>생체·PIN 인증, SMS 로그인, 회원가입</td>
		<td>`/auth/login/pin` · `/auth/login/biometric/challenge` · `/auth/login/biometric` · `/auth/sms/send`</td>
		<td>`S-HOME-SENIOR` / `S-SMS-VERIFY`</td>
	</tr>
	<tr>
		<td>`S-SMS-VERIFY`</td>
		<td>SMS 인증 · `/sms-verify`</td>
		<td>전화번호 인증 (로그인·회원가입·계좌연동 3용도 공용)</td>
		<td>`S-LOGIN` 탭 / `S-ACCOUNT-LINK-INTRO` / `S-REAUTH-NOTICE` / `next{action, PHONE_VERIFY}` · `CERT_AUTH`</td>
		<td>전화번호 입력, "인증번호 받기", 인증번호 입력, 재전송 링크</td>
		<td>인증번호 발송·재전송, 인증번호 검증</td>
		<td>`/auth/sms/send` · `/auth/sms/verify` → `/auth/signup` 또는 `/auth/login/sms`</td>
		<td>`S-PIN-SETUP` / `S-ACCOUNT-LIST` / 원래 화면 복귀</td>
	</tr>
	<tr>
		<td>`S-PIN-SETUP`</td>
		<td>PIN·생체 등록 · `/pin-setup`</td>
		<td>이 기기에서 쓸 PIN(4자리) 등록</td>
		<td>`S-SMS-VERIFY` 검증 성공 (회원가입 또는 새 기기 로그인)</td>
		<td>PIN 패드(설정) → 재입력(확인), "생체인증도 등록할까요?"</td>
		<td>PIN 설정·재입력, 생체 등록 동의</td>
		<td>`/auth/credentials/pin` · `/auth/credentials/biometric`</td>
		<td>`S-ACCOUNT-LINK-INTRO`(가입) / `S-HOME-SENIOR`(재로그인)</td>
	</tr>
	<tr>
		<td>`S-ACCOUNT-LINK-INTRO`</td>
		<td>계좌 연동 시작 안내 · `/account/link-intro`</td>
		<td>최초 계좌 연동 전 안내 — **건너뛰기 불가**</td>
		<td>`S-PIN-SETUP`(회원가입 흐름) / `S-INQUIRY-RESULT` 빈 상태</td>
		<td>왜 필요한지 설명, "연동 시작하기" 버튼 (**이탈 경로 없음**)</td>
		<td>"연동 시작하기"</td>
		<td>(화면 전용 — 인증은 `S-SMS-VERIFY`가 담당)</td>
		<td>`S-SMS-VERIFY`(목적=계좌연동) → `S-ACCOUNT-LIST`</td>
	</tr>
	<tr>
		<td>`S-ACCOUNT-LIST`</td>
		<td>연동 가능 계좌 선택 · `/account/list`</td>
		<td>계좌 선택 + **동의 2종** 수집. 대표 계좌 설정에도 재사용</td>
		<td>`S-SMS-VERIFY` 성공 / `S-SETTINGS` / `next{action, FIN_12_MAIN_ACCOUNT}`</td>
		<td>계좌 목록(은행명·마스킹), 계좌별 체크박스, **동의 항목 2개**, "연동하기"</td>
		<td>계좌 선택, 동의 체크, 연동 실행, 대표 계좌 선택</td>
		<td>`/accounts/linkable` · `/accounts/link` · `PUT /accounts/representative`</td>
		<td>실행 전 확인 → `S-HOME-SENIOR`</td>
	</tr>
	<tr>
		<td>`S-REAUTH-NOTICE`</td>
		<td>출금동의 재동의 안내 · `/account/reauth`</td>
		<td>출금동의 만료 시 **이체성 업무 진입 차단** + 재동의 안내</td>
		<td>로그인 또는 금융 업무 진입 시 토큰 만료 감지</td>
		<td>이유 설명, "재동의 진행하기" (**건너뛰기 불가**)</td>
		<td>"재동의 진행하기"</td>
		<td>`/accounts/consents/transfer`</td>
		<td>`S-SMS-VERIFY` → **원래 하려던 화면으로 복귀**</td>
	</tr>
	<tr>
		<td>`S-SENSITIVE-REAUTH`</td>
		<td>민감정보 재인증 (다이얼로그)</td>
		<td>마지막 인증 후 5분 경과 시 조회 결과 표시 전 재인증</td>
		<td>`401 REAUTH_REQUIRED`(인터셉터) / `next{state, REAUTH_REQUIRED}`</td>
		<td>현재 화면 위 다이얼로그 — PIN 패드 또는 생체 프롬프트, `resume_hint` 문구</td>
		<td>PIN 입력 또는 생체 인증, 취소</td>
		<td>`/auth/step-up`</td>
		<td>성공 → 원래 요청 이어짐 / 취소 → 이전 화면 유지</td>
	</tr>
	<tr>
		<td>`S-HOME-SENIOR`</td>
		<td>홈 · `/`</td>
		<td>음성 대화 시작점이자 정보 요약 대시보드</td>
		<td>로그인 성공 / 업무 완료 후 복귀 / 뒤로 가기</td>
		<td>**"말하기" 버튼**(화면의 주역), 일정 요약 카드, 예약 상태 요약 카드, 설정 진입점</td>
		<td>"말하기" 탭, 카드 탭, 설정 탭 — **음성 명령도 같은 목적지**</td>
		<td>`/schedules` · `/reservations` (대화는 첫 발화 시 자동 시작 — 세션 생성 API 없음)</td>
		<td>`/talk` / `S-SCHEDULE-LIST` / `S-RESERVATION-LIST` / `S-SETTINGS`</td>
	</tr>
	<tr>
		<td>`S-SETTINGS`</td>
		<td>설정 · `/settings`</td>
		<td>대화로 처리하기 애매한 계정 단위 관리의 진입점</td>
		<td>`S-HOME-SENIOR`의 설정 탭</td>
		<td>큰 글씨 목록 — 즐겨찾는 수취인 / 대표 계좌 / 로그아웃 / (자리만) 보호자 관리</td>
		<td>항목 탭</td>
		<td>(하위 화면 진입만)</td>
		<td>`S-FAVORITE-MANAGE` / `S-ACCOUNT-LIST` / `S-LOGOUT-CONFIRM`</td>
	</tr>
	<tr>
		<td>`S-LOGOUT-CONFIRM`</td>
		<td>로그아웃 확인 (다이얼로그)</td>
		<td>로그아웃 실행 전 확인</td>
		<td>`S-SETTINGS`의 로그아웃 탭</td>
		<td>"로그아웃 하시겠어요?" + "확인"·"취소"</td>
		<td>확인, 취소</td>
		<td>`/auth/logout`</td>
		<td>확인 → `S-LOGIN` / 취소 → 이전 화면 유지</td>
	</tr>
	<tr>
		<td>`S-FAVORITE-MANAGE`</td>
		<td>즐겨찾는 수취인 관리 · `/settings/favorites`</td>
		<td>별칭("딸")으로 수취인을 등록해 계좌번호 없이 송금 가능하게 함</td>
		<td>`S-SETTINGS` / `next{action, FIN_11_FAVORITE}`</td>
		<td>별칭 목록(별칭·계좌 마스킹·**예금주명**), "추가"(별칭+계좌번호), 항목별 삭제</td>
		<td>추가, 삭제</td>
		<td>`GET/POST/DELETE /favorites`</td>
		<td>`S-SETTINGS` 복귀</td>
	</tr>
	<tr>
		<td>`S-TASK-SLOT`</td>
		<td>업무 진입 화면 · `/task/transfer` `/task/bill` `/task/autopay`</td>
		<td>발화에서 나온 값이 **미리 채워진 채로** 확인·수정·실행하는 무대</td>
		<td>`next{action, FIN_04_TRANSFER}` · `FIN_05_BILLPAY` · `FIN_06_AUTOPAY`</td>
		<td>`fields` 배열 순서대로 한 줄에 하나, 필드별 수정 버튼, `submit_label` 버튼, **"잘 모르겠어요" 버튼**</td>
		<td>필드 수정, "잘 모르겠어요", 제출</td>
		<td>`PATCH /actions/{action_progress_id}/fields` · `POST /actions/{action_progress_id}/complete` · `POST /actions/{action_progress_id}/help` · `GET /actions/{action_progress_id}`</td>
		<td>`S-EXEC-CONFIRM` 시트 / (게이트 없으면) 실행 완료 후 `S-HOME-SENIOR`</td>
	</tr>
	<tr>
		<td>`S-EXEC-CONFIRM`</td>
		<td>실행 전 확인 (시트) · `/talk/confirm`</td>
		<td>서버가 검증한 최종 상태를 보여주고 인증받는 공용 화면</td>
		<td>`next{action, SELF_AUTH}` — **제출 이후에만 온다**</td>
		<td>`data.summary` 읽기 전용 표시값, 인증 수단 선택, PIN 패드/생체, `submit_label`·`cancel_label`</td>
		<td>"확인"(또는 음성 응답), "취소"</td>
		<td>`GET /actions/{action_progress_id}` · `POST /actions/{action_progress_id}/complete`</td>
		<td>대면 단계로 이어지면 `S-VISIT-PACKAGE`, 아니면 `S-HOME-SENIOR`</td>
	</tr>
	<tr>
		<td>`S-CHANNEL-SWITCH-SUGGEST`</td>
		<td>대면 전환 제안 · `/talk/switch`</td>
		<td>`CHN-02` 점수가 임계값 아래일 때 **조용히 전환하지 않고** 먼저 확인받는다</td>
		<td>`next{state, CHANNEL_SWITCH_SUGGESTED}`</td>
		<td>`data.task_summary`, 서버가 만든 `message`, `data.options` 2개 버튼</td>
		<td>"지점에서 도움받기" / "계속 해보기" (음성 응답도 동일)</td>
		<td>선택 결과를 `POST /conversations/messages`로 전송</td>
		<td>`S-VISIT-PACKAGE` 흐름 / 원래 비대면 흐름 재개</td>
	</tr>
	<tr>
		<td>`S-INQUIRY-RESULT`</td>
		<td>조회 결과 (계좌/카드/보험 공용) · `/inquiry`</td>
		<td>조회형 업무 결과를 화면으로도 보여준다</td>
		<td>`next{state, INQUIRY_COMPLETED}` (5분 초과면 `S-SENSITIVE-REAUTH` 먼저)</td>
		<td>`data.summary` 한 줄 요약, `data.items[]`의 `display` 배열 + `sub_items`, "확인" 버튼</td>
		<td>"확인" 탭, 음성으로 다음 요청, 빈 상태의 다음 행동</td>
		<td>대화 응답의 `next.data` — 또는 `/accounts` · `/cards` · `/insurances` 직접</td>
		<td>화면 유지 또는 `S-HOME-SENIOR` / 빈 상태면 `S-ACCOUNT-LINK-INTRO`</td>
	</tr>
	<tr>
		<td>`S-VISIT-PACKAGE`</td>
		<td>방문 패키지 안내 · `/visit-package`</td>
		<td>**"대면이 필요합니다"를 먼저 말하지 않고** 끝난 것부터 묶어 안내</td>
		<td>`next{state, VISIT_REQUIRED}`</td>
		<td>`completed`(`receipt_number`) → `remaining` → `preparation` → `expected_duration_display` 순서</td>
		<td>"방문 예약 확인하기" (초안 준비되면 자동 전환도 가능)</td>
		<td>대화 응답의 `next.data`</td>
		<td>`S-RESERVATION-DETAIL`</td>
	</tr>
	<tr>
		<td>`S-RESERVATION-DETAIL`</td>
		<td>예약 확인·수정·신청 · `/reservations/draft`</td>
		<td>예약 **초안**을 보여주고 신청까지 받는다 — **슬롯이 차감되는 유일한 지점**</td>
		<td>`S-VISIT-PACKAGE` / `next{state, RESERVATION_DRAFT_READY}` / `S-RESERVATION-LIST`의 "예약 미정"</td>
		<td>업무명·접수번호(`receipt_number`), 제안 지점·일시, `reason_display`, `time_estimated_notice`, 준비물·소요시간, 버튼 3개</td>
		<td>"이대로 예약 신청" / "다른 지점으로" / "다른 시간으로"</td>
		<td>`GET/PATCH /reservations/draft` · `POST /reservations`</td>
		<td>신청 → `S-HOME-SENIOR` / 변경 → `S-BRANCH-SELECT` · `S-SLOT-SELECT`</td>
	</tr>
	<tr>
		<td>`S-BRANCH-SELECT`</td>
		<td>지점 선택 · `/reservations/draft/branch`</td>
		<td>`PLACE_SEARCH`의 화면 구현 — **필수 단계가 아니라 우회로**</td>
		<td>`S-RESERVATION-DETAIL`의 "다른 지점으로" / `next{action, PLACE_SEARCH}`</td>
		<td>지점 목록(지점명·주소·`distance_display`·`availability_display`) — **거리순 정렬**</td>
		<td>지점 탭, 뒤로 가기</td>
		<td>`GET /branches?lat=&lng=&date=` · `POST /actions/{action_progress_id}/complete`</td>
		<td>`S-RESERVATION-DETAIL` 복귀 (초안만 갱신)</td>
	</tr>
	<tr>
		<td>`S-SLOT-SELECT`</td>
		<td>방문 시각 선택 · `/reservations/draft/slot`</td>
		<td>지점은 그대로 두고 시각만 변경 — **추정 시각을 사용자가 고치는 수단**</td>
		<td>`S-RESERVATION-DETAIL`의 "다른 시간으로"</td>
		<td>선택된 지점명, 날짜 선택, 그 날짜의 슬롯 목록 (`available: false`는 비활성 표시)</td>
		<td>슬롯 탭, 날짜 변경, 뒤로 가기</td>
		<td>`GET /branches/{org_id}/slots?date=`</td>
		<td>`S-RESERVATION-DETAIL` 복귀 (초안만 갱신)</td>
	</tr>
	<tr>
		<td>`S-RESERVATION-LIST`</td>
		<td>예약 목록 · `/reservations`</td>
		<td>확정 예약과 **"아직 예약을 안 잡은 대면 단계"**를 한 화면에</td>
		<td>홈의 예약 카드 탭 / 음성 "내 예약 알려줘" / `next{action, FIN_13_CANCEL_RESERVATION}`</td>
		<td>항목별 카드 — 업무명·지점·일시·상태(예약 완료 / **예약 미정**)·준비물 요약</td>
		<td>항목 탭, 예약 취소</td>
		<td>`GET /reservations` · `DELETE /reservations/{reservation_id}`</td>
		<td>취소 확인 후 목록 갱신 / "예약 미정" → `S-RESERVATION-DETAIL`</td>
	</tr>
	<tr>
		<td>`S-SCHEDULE-LIST`</td>
		<td>일정 목록 · `/schedules`</td>
		<td>음성으로 등록·수정된 일정이 실제로 어떻게 저장됐는지 확인</td>
		<td>홈의 일정 카드 탭 / 음성 "내 일정 보여줘" / 음성 등록 직후 자동 진입</td>
		<td>다가오는 순 카드 — `event_date`·`event_time`(비어 있으면 "시간 미정"), 제목, 장소, **출처 배지**</td>
		<td>일정 카드 탭, 뒤로 가기</td>
		<td>`GET /schedules`</td>
		<td>`S-SCHEDULE-DETAIL` / `S-HOME-SENIOR`</td>
	</tr>
	<tr>
		<td>`S-SCHEDULE-DETAIL`</td>
		<td>일정 상세·수정·삭제 · `/schedules/:id` · `/schedules/new`</td>
		<td>잘못 인식되기 쉬운 값(시각·장소)을 눈으로 확인하고 고치는 수단</td>
		<td>`S-SCHEDULE-LIST` 탭 / `next{action, LIFE_01_SCHEDULE}` · `LIFE_04_SCHEDULE_EDIT` / FCM 딥링크</td>
		<td>제목·`event_date`·`event_time`·장소·알림 예정 시점·출처, "수정"·"삭제". 등록·수정 모드에서는 **마이크가 열려 있다**</td>
		<td>값 수정 후 저장, 삭제, **"응"으로 제출**</td>
		<td>`GET/PATCH/DELETE /schedules/{schedule_id}` · `POST /actions/{action_progress_id}/complete`(신규 등록)</td>
		<td>실행 전 확인 후 `S-SCHEDULE-LIST` 복귀</td>
	</tr>
</table>

### 2-2. 인증 · 온보딩 화면

#### `S-LOGIN` — 로그인

- **진입 조건**: 로그인 세션이 없다. 앱 최초 실행, 로그아웃 직후, 토큰 만료 후 갱신 실패.
- **진입 전**: 앱을 켜면 로고와 "말 한마디로 간편하게 시작하는 금융 도우미"를 담은 **스플래시**가 잠깐 뜨고, 저장된 토큰이 있으면 `S-HOME-SENIOR`로, 없으면 이 화면으로 온다. 스플래시는 화면 24개에 넣지 않는다 — 사용자가 조작할 것이 없는 전환 화면이다.
- **표시 데이터**: 이 기기에 credential이 등록돼 있는지에 따라 두 갈래로 갈린다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>분기</td>
		<td>화면</td>
	</tr>
	<tr>
		<td>이 기기에 PIN/생체 credential 등록됨</td>
		<td>생체인증 자동 시도 → 실패·미지원이면 **PIN 입력으로 폴백**. PIN은 풀스크린이 아니라 **아래에서 올라오는 시트**로 뜬다. 생체만 등록돼 있어도 "비밀번호 입력"은 항상 열려 있다</td>
	</tr>
	<tr>
		<td>credential 없음 (새 기기·재설치·신규 사용자 전부 포함)</td>
		<td>생체/PIN 시도 자체를 생략하고 **"시작하기"(주 버튼)** 와 **"이음을 처음 시작하시나요?"(보조 버튼)** 를 노출</td>
	</tr>
</table>

- **액션별 동작**: 생체·PIN 성공 → "OO님 반갑습니다" 인사를 잠깐 거쳐 `S-HOME-SENIOR`(계좌가 아직 연동되지 않았으면 `S-ACCOUNT-LINK-INTRO`) / "비밀번호 입력" → PIN 시트 / "시작하기" → `S-SMS-VERIFY`(목적=로그인) / "이음을 처음 시작하시나요?" → **"이음이 처음이신가요?" 확인 다이얼로그** → "가입할래요"면 `S-SMS-VERIFY`(목적=회원가입), "취소"면 이 화면에 머무른다.
- **왜 두 버튼을 나란히 두지 않나**: 기존 계정이 있는지 앱이 미리 알 수 없다는 점은 그대로지만, 대부분은 이미 계정이 있는 사람이다. 그래서 "시작하기" 하나로 받고, **처음 쓰는 사람만 보조 버튼과 확인 다이얼로그를 한 번 더 거쳐** 가입으로 보낸다. 도달하는 곳은 위 표와 같다.
- **예외**: 생체인증 실패는 "지문이 인식되지 못했어요 다시 시도해주세요"로 안내하고 **횟수 제한 없이** 다시 시도하거나 PIN으로 넘어간다. PIN 오입력은 `401 AUTH_FAILED`로 돌아오고 **횟수 제한 없이 재입력한다. 계정을 잠그지 않는다.**
- **관련 요구사항**: `FR-C-AUTH-01` · `FR-C-AUTH-02` · `FR-C-AUTH-03` · `FR-C-AUTH-05`

<callout icon="💡" color="blue_bg">
	**두 버튼을 동등하게 두는 이유**: 앱은 이 전화번호에 기존 계정이 있는지 미리 알 수 없다. 한쪽을 크게 만들면 반대편 사용자가 막힌다. 그래서 판단을 사용자에게 넘긴다. 회원가입에 전용 화면을 새로 만들지 않고 `S-SMS-VERIFY`를 재사용하는 것도 같은 맥락이다 — 가입은 역할 선택 없이 전화번호와 SMS 인증만으로 끝난다.
</callout>

#### `S-SMS-VERIFY` — SMS 인증

- **진입 조건**: 세 가지 목적으로 재사용된다 — **새 기기 로그인 / 회원가입 / 계좌 연동·재동의**(해커톤 대체 인증). 게이트 `next{kind:"action", id:"PHONE_VERIFY"}`도 이 화면으로 온다. `CERT_AUTH`는 해커톤에서 이 화면으로 대체 실행한다.
- **표시 데이터**: 전화번호 입력 필드 → "인증번호 받기" → (탭 후) 인증번호 입력 필드 노출 → "확인". 재전송 링크는 `resend_after_sec` **30초** 카운트다운 후 활성화된다. 인증번호 유효시간은 **3분**.
- **액션별 동작**

<table header-row="true" fit-page-width="true">
	<tr>
		<td>액션</td>
		<td>결과</td>
	</tr>
	<tr>
		<td>"인증번호 받기"</td>
		<td>`POST /auth/sms/send` — SMS 발송, 30초 카운트다운 시작</td>
	</tr>
	<tr>
		<td>인증번호 입력 + "확인" → 성공</td>
		<td>`POST /auth/sms/verify`로 `ticket` 획득 → **호출 맥락별 분기**: 로그인·회원가입 → `S-PIN-SETUP` / 계좌연동·재동의 → `S-ACCOUNT-LIST`</td>
	</tr>
	<tr>
		<td>인증번호 오류</td>
		<td>`401 AUTH_FAILED` → 재입력. **재시도 횟수 제한 없음** (`NFR-ACC-01`)</td>
	</tr>
</table>

- **예외**: 번호 형식 오류는 `400 VALIDATION_ERROR`, SMS 발송 자체 실패는 `502 UPSTREAM_ERROR` — **재시도 없이 즉시 안내**한다(발송 타임아웃 5초).
- **비고**: OTP는 서버가 만들고 서버가 검증한다. 외부 발송 서비스는 문자를 전달하는 채널일 뿐이다. `ticket`이 필요한 이유는 SMS 검증과 가입·로그인이 별개 요청이라 "이 번호는 방금 확인됐다"를 이어줄 것이 필요하기 때문이다 — 전화번호를 다시 받으면 검증을 건너뛴 가입이 가능해진다.

#### `S-SIGNUP` — 회원가입 정보 입력

- **진입 조건**: `S-SMS-VERIFY`(목적=회원가입) 인증 성공 직후. 새 기기 재로그인은 이 화면을 거치지 않고 곧장 `S-PIN-SETUP`으로 간다.
- **표시 데이터**: 상단에 **3단계 진행 표시**. ① 이름 → ② 거주지역(시·도 → 시·군·구 → 읍·면·동) → ③ 동의·권한과 최종 확인. 마지막에 가입 성공 화면.
- **액션별 동작**:

<table header-row="true" fit-page-width="true">
	<tr>
		<td>액션</td>
		<td>결과</td>
	</tr>
	<tr>
		<td>이름을 비운 채 "다음으로"</td>
		<td>넘어가지 않고 "성함을 입력하지 않으셔서 다음으로 넘어갈 수 없어요."를 안내. **버튼을 잠그지 않는다** — 눌러야 이유를 알 수 있다</td>
	</tr>
	<tr>
		<td>지역 — 검색 / 초성 선택</td>
		<td>검색 결과에서 고르면 세 단계를 건너뛰고 확인으로 / 초성을 고르면 그 초성의 시·도 목록으로</td>
	</tr>
	<tr>
		<td>각 단계의 "OO 선택" / "이전 단계"</td>
		<td>다음 단계로 / 한 칸 뒤로</td>
	</tr>
	<tr>
		<td>"네, 맞아요" / "아니에요, 다시 선택할게요"</td>
		<td>동의·권한 단계로 / 지역을 처음부터 다시</td>
	</tr>
	<tr>
		<td>동의 2개 체크 후 "동의하고 계속하기"</td>
		<td>입력 정보 재확인 단계</td>
	</tr>
	<tr>
		<td>"확인했어요" → "시작하기"</td>
		<td>`S-PIN-SETUP`</td>
	</tr>
</table>

- **예외**: 이름과 거주지역은 필수다. **전화번호는 `S-SMS-VERIFY`에서 인증한 값을 그대로 쓰고 다시 받지 않는다** — 재확인 화면에서도 수정할 수 없다. 동의 2개는 하나로 뭉치지 않고 각각 받는다.
- **비고**: 이 화면은 나중에 추가됐다. 처음에는 "가입은 전화번호와 SMS 인증만으로 끝난다"였는데, 이음이 사용자를 이름으로 부르고 거주지 기준으로 가까운 지점을 찾아야 해서 **이름과 거주지역이 가입 시점에 필요**해졌다.
- **아직 정해지지 않은 것**:
    - **동의·권한 화면의 디자인이 없다.** 지금은 체크박스 2개와 권한 안내 문구만 있는 임시 화면이다. 권한은 **안내만 하고 실제 요청은 그 기능을 처음 쓸 때** 한다.
    - **지역 목록을 내려주는 API가 없다.** 지금은 앱에 **시연용 축소 목록**(군 단위 위주 6개 시·도)을 넣어 두었다. 해당 초성의 시·도가 없는 자음은 눌리지 않게 잠근다.

- **확정됨 (2026-09-07)**: `/auth/signup`은 이름·거주지역을 `name`·`home_address`(문자열)로 함께 받는다 — 09. API 명세 A-3. 서버는 `USER.name`과 `ADDRESS.address_text`에 저장한다. **앱은 아직 `ticket`만 보내고 있어 맞춰야 한다.**

#### `S-BIOMETRIC-SETUP` — 생체 인증수단 등록

- **진입 조건**: `S-PIN-SETUP`의 인증수단 선택에서 "생체 인증 등록하기"를 골랐을 때, 또는 PIN 등록을 마친 뒤 "생체인증도 설정할까요?"에 "네"라고 답했을 때.
- **표시 데이터**: 등록 안내와 "등록하기" 버튼. **"지문을 인식해주세요"와 실제 생체정보 입력 UI는 OS가 제공하는 팝업이다** — 앱은 팝업이 뜨기 직전의 배경과 결과(성공·실패·미지원)만 관리한다.
- **액션별 동작**: 성공하면 credential을 저장하고 다른 인증수단(PIN)도 등록할지 묻는다. 실패하면 그 자리에서 다시 시도한다. 미지원 기기면 PIN 등록으로 보낸다. 마지막에는 `S-PIN-SETUP`과 같은 곳으로 나간다 — 회원가입 흐름이면 `S-ACCOUNT-LINK-INTRO`, 새 기기 재로그인이면 `S-HOME-SENIOR`.
- **예외**: 생체 실패도 **횟수를 세거나 잠그지 않는다**(`NFR-ACC-01`).
- **비고**: 서버에는 **공개키만** 올라간다. 원시 생체정보와 매칭 결과는 기기 밖으로 나가지 않는다.

#### `S-PIN-SETUP` — PIN·생체 등록

- **진입 조건**: `S-SMS-VERIFY` 검증 성공 직후. 회원가입 흐름과 새 기기 재로그인 흐름 양쪽에서 온다.
- **표시 데이터**: PIN 입력 패드(설정) → PIN 재입력(확인), 생체 지원 기기라면 "생체인증도 등록할까요?" 옵션.
- **액션별 동작**: PIN 설정과 재입력이 일치하면 credential을 저장하고 — **회원가입 흐름이면 `S-ACCOUNT-LINK-INTRO`**(건너뛰기 불가), **새 기기 재로그인이면 `S-HOME-SENIOR`**. 생체 등록에 동의하면 OS 등록 절차를 진행한 뒤 계속한다.
- **건너뛰기**: 인증수단 선택 화면의 "나중에 설정하기", PIN 입력 중의 "건너뛰기"로 **등록을 완전히 건너뛸 수 있다.** 다만 건너뛰면 이 기기에 credential이 없으므로 **다음 로그인은 다시 문자 인증**을 타게 된다. 그래서 누르면 그 사실을 먼저 알리고 확인을 받는다 — 나중에 왜 또 문자를 받아야 하는지 모르는 상태로 두지 않는다. 건너뛴 뒤 가는 곳은 "아니오"와 같다.
- **예외**: 재입력이 다르면 **처음부터 다시 받는다.** 어디가 틀렸는지 짚어 줄 수 있는 입력이 아니기 때문이다. 이때도 횟수를 세거나 잠그지 않는다. PIN은 서버에 BCrypt 해시로 저장되고, 생체는 공개키만 올라간다 — **원시 생체정보와 매칭 결과는 서버로 오지 않는다.**
- **비고**: 새 기기에서 SMS로 로그인에 성공한 뒤에도 계속 SMS를 쓰게 하면 불편하므로, 로그인 직후 이 기기에 새 credential을 등록하도록 유도한다.

#### `S-ACCOUNT-LINK-INTRO` — 계좌 연동 시작 안내

- **진입 조건**: 회원가입 흐름의 `S-PIN-SETUP` 직후. `S-INQUIRY-RESULT`의 빈 상태에서도 유도된다.
- **표시 데이터**: 계좌 연동이 왜 필요한지 설명하는 문구와 "연동 시작하기" 버튼 하나. **이탈 경로가 없다.**
- **액션별 동작**: "연동 시작하기" → 실 서비스는 오픈뱅킹 계좌 등록 절차, 해커톤 프로토타입은 `S-SMS-VERIFY`(목적=계좌연동)로 대체 → 인증 완료 → `S-ACCOUNT-LIST`.
- **비고**: 계좌 연동 없이는 사실상 모든 금융 기능을 못 쓰므로 **건너뛰기를 두지 않았다.** "나중에 하기"를 만들면 아무것도 못 하는 홈 화면에 사용자를 남기게 된다.

#### `S-ACCOUNT-LIST` — 연동 가능 계좌 선택

- **진입 조건**: `S-SMS-VERIFY`(목적=계좌연동) 성공 / `S-SETTINGS`의 대표 계좌 설정 / `next{kind:"action", id:"FIN_12_MAIN_ACCOUNT"}`.
- **표시 데이터**: 계좌 목록(은행명, 계좌번호 일부 마스킹, 계좌 종류), 계좌별 선택 체크박스, **동의 항목 2개**, "연동하기" 버튼.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>동의 항목</td>
		<td>화면 문구</td>
		<td>끄면</td>
	</tr>
	<tr>
		<td>**계좌 등록**</td>
		<td>"이 계좌의 잔액과 거래내역을 볼 수 있게 합니다"</td>
		<td>끌 수 없다 — `400 VALIDATION_ERROR` (계좌 등록 자체가 조회 권한이라 끄는 게 무의미)</td>
	</tr>
	<tr>
		<td>**출금이체 동의**</td>
		<td>"이 계좌에서 돈을 보낼 수 있게 합니다"</td>
		<td>조회만 활성화. 송금 요청 시 "이 계좌는 보내기가 아직 안 되어 있어요. 지금 설정할까요?"로 재동의 유도</td>
	</tr>
</table>

- **액션별 동작**: 계좌 선택 + 동의 + "연동하기" → **실행 전 확인 화면**(선택한 계좌와 동의 범위 재확인) → 확인 → `POST /accounts/link` → 완료 → `S-HOME-SENIOR`. 연동 계좌가 하나뿐이면 자동으로 대표 계좌가 된다.
- **예외**: 대표 계좌 설정 목적으로 재진입한 경우 `PUT /accounts/representative`만 호출하고 연동 절차를 다시 밟지 않는다.

<callout icon="💡" color="blue_bg">
	**동의 항목을 하나로 뭉치지 않는 이유**: 사용자가 "조회만 되는 줄 알았는데 돈이 나갔다"고 느끼지 않게 하는 것이 실행 전 확인 원칙의 취지다. 해커톤에서도 두 항목을 그대로 노출한다 — 인증 수단은 SMS로 대체되지만 **화면 구성은 실 서비스와 동일**하다. 계좌 연동은 데이터 공유에 해당하는 행동이라 확정 전 재확인 화면도 함께 둔다.
</callout>

#### `S-REAUTH-NOTICE` — 출금동의 재동의 안내

- **진입 조건**: 로그인 또는 금융 업무 진입 시 출금동의 토큰 만료(최장 1년)를 감지했을 때. **이체성 업무(`FR-S-FIN-04~06`) 진입을 차단한다.**
- **표시 데이터**: 재동의가 왜 필요한지 설명, "재동의 진행하기" 버튼. `S-ACCOUNT-LINK-INTRO`와 마찬가지로 **건너뛰기 불가**.
- **액션별 동작**: "재동의 진행하기" → 해커톤은 `S-SMS-VERIFY` → `POST /accounts/consents/transfer`로 토큰 갱신 → **원래 하려던 화면으로 복귀**(없으면 `S-HOME-SENIOR`).
- **비고**: **조회는 계속 가능하다** — 계좌 등록 동의는 살아 있고 만료된 것은 출금이체 동의뿐이다. 조회까지 막으면 사용자는 앱이 고장 났다고 느낀다.

#### `S-SENSITIVE-REAUTH` — 민감정보 재인증 (다이얼로그)

- **진입 조건**: 마지막 민감정보 인증 후 **5분**이 지난 상태에서 조회형 업무를 요청했다. 두 경로로 뜬다 — 리소스 경로의 `401 REAUTH_REQUIRED`(dio 인터셉터)와 대화 경로의 `next{kind:"state", id:"REAUTH_REQUIRED"}`.
- **표시 데이터**: 화면 전환 없이 **현재 화면 위에 뜨는 다이얼로그**. `data.methods`가 주는 순서대로(앞이 우선) PIN 패드 또는 생체 프롬프트를 띄우고, `data.resume_hint`("잔액 확인")를 문구로 표시한다. `S-LOGIN`과 같은 인증 위젯을 재사용한다.
- **액션별 동작**: 인증 성공(`POST /auth/step-up`) → 다이얼로그 닫힘 → 원래 요청이 이어진다. **리소스 경로는 원 요청을 자동 재시도하고, 대화 경로는 원래 발화를 재전송하지 않는다.** 인증 실패·취소 → 조회 취소, 이전 화면 유지.
- **예외**: PIN 오입력은 재시도 무제한이다.

### 2-3. 홈 · 설정 화면

#### `S-HOME-SENIOR` — 홈

- **진입 조건**: 로그인 성공, 업무 완료 후 복귀, 각 화면의 뒤로 가기.
- **표시 데이터**: **"말하기" 버튼이 화면의 주역**이다. 그 아래에 다가오는 생활·금융 일정 요약 카드, 최근 대면 업무 예약 상태 요약 카드, 설정 진입점.
- **액션별 동작**

<table header-row="true" fit-page-width="true">
	<tr>
		<td>액션</td>
		<td>결과</td>
	</tr>
	<tr>
		<td>"말하기" 탭 또는 음성 트리거</td>
		<td>음성 대화 세션 시작 (`/talk`). **세션 생성 API가 없다** — 첫 발화를 보내면 서버가 유휴 30분 이내의 활성 세션에 붙이거나 새로 만든다</td>
	</tr>
	<tr>
		<td>일정 요약 카드 탭 **또는 음성 "내 일정 보여줘"**</td>
		<td>`S-SCHEDULE-LIST` — 두 입구가 **같은 목적지**로 간다</td>
	</tr>
	<tr>
		<td>예약 상태 요약 카드 탭 **또는 음성 "내 예약 알려줘"**</td>
		<td>`S-RESERVATION-LIST`</td>
	</tr>
	<tr>
		<td>설정 탭</td>
		<td>`S-SETTINGS`</td>
	</tr>
</table>

- **예외**: 일정·예약이 없으면 카드는 빈 상태 문구를 띄운다.
- **비고**: 접근성 원칙이 "음성이 메인이지만 항상 시각적·탭 대안을 열어둔다"이므로, **버튼이냐 음성이냐의 양자택일이 아니라 같은 목적지로 가는 두 개의 입구**로 설계했다.

#### `S-SETTINGS` — 설정

- **진입 조건**: `S-HOME-SENIOR`의 설정 진입점.
- **표시 데이터**: 큰 글씨 목록형. 즐겨찾는 수취인 관리 / 대표 계좌 설정 / 로그아웃 / 보호자 관리(**스트레치라 항목 자리만 두고 화면을 정의하지 않았다**).
- **액션별 동작**: 각 항목 탭 → `S-FAVORITE-MANAGE` · `S-ACCOUNT-LIST`(재사용) · `S-LOGOUT-CONFIRM`. 뒤로 가기 → `S-HOME-SENIOR`.

#### `S-LOGOUT-CONFIRM` — 로그아웃 확인 (다이얼로그)

- **진입 조건**: `S-SETTINGS`에서 "로그아웃" 선택.
- **표시 데이터**: "로그아웃 하시겠어요?" + "확인"·"취소".
- **액션별 동작**: 확인 → `POST /auth/logout`으로 세션 무효화 → `S-LOGIN` / 취소 → 다이얼로그 닫힘, 이전 화면 유지.

#### `S-FAVORITE-MANAGE` — 즐겨찾는 수취인 관리

- **진입 조건**: `S-SETTINGS` / `next{kind:"action", id:"FIN_11_FAVORITE"}`.
- **표시 데이터**: 등록된 별칭 목록(별칭, 계좌 마스킹, **예금주명**), "추가" 버튼, 항목별 삭제 버튼.
- **액션별 동작**: "추가" → 별칭·계좌번호 입력 → `POST /favorites` → 목록 반영. 항목 삭제 → `DELETE /favorites/{favorite_id}`.
- **예외**: 없는 계좌면 `404 NOT_FOUND`, 별칭이 겹치면 `409 FAVORITE_ALIAS_DUPLICATE`.
- **비고**: 서버가 **계좌실명조회로 예금주명을 확인한 뒤** 저장한다 — 이후 송금에서 이 별칭이 재확인 없이 쓰이므로 등록 시점에 확인해야 한다. 계좌번호 필드는 11\~14자리 숫자라 음성 낭독이 인식 신뢰도 하한에 걸린다. **이 필드는 화면 입력이 기본이고 음성이 보조다.**

<callout icon="🧪" color="gray_bg">
	발표 데모에서는 이 화면을 노출하지 않고 "딸" 별칭이 **사전에 등록돼 있다고 가정한 상태**에서 송금 시나리오를 시작한다. 다만 실제 시연이 성립하려면 이 화면 자체는 구현이 필요하다.
</callout>

### 2-4. 대화 · 실행 화면

#### 대화 화면 (`/talk`) — 화면 ID가 없는 앱 셸

발화와 응답 루프의 무대다. 말풍선 또는 큰 글씨 한 문장, 대기 인디케이터, **3회 연속 인식 실패 시 나타나는 텍스트 입력 UI**로 구성된다. 화면 ID를 부여하지 않은 이유는 `next`의 목적지가 되지 않기 때문이다 — `S-EXEC-CONFIRM`·`S-CHANNEL-SWITCH-SUGGEST`가 이 위에 얹힌다.

턴 루프는 이렇게 돈다.

```plain text
① 마이크 캡처 시작 ("말하기" 탭 또는 이전 턴 종료 후 자동 재개)
② 온디바이스 인식 → 무음 2초 → 텍스트 확정
   ├─ 실패 → retry_count++ → 재시도 문구 → ①로 (★ 서버 호출 없음)
   └─ 성공 → ③
③ POST /conversations/messages  { text: 정규화 전 원문, stt_meta }
   → 202 { session_id, request_id, poll_after_ms }
   ★ 전송 성공 시 retry_count를 0으로 리셋
④ 1.5초 후부터 대기 피드백 표시 (5초 초과 시 "조금만 기다려 주세요")
⑤ GET /conversations/messages/{request_id} 를 poll_after_ms 간격으로 폴링
   ├─ processing → 계속 (최대 30초)
   ├─ ready      → ⑥
   ├─ failed     → message를 그대로 말하고 ①로 복귀 (★ HTTP 200이다)
   └─ 30초 초과  → 폴링 중단 + 재시도 안내
⑥ TTS 재생 (audio_url) + 말풍선 표시
   └─ audio_url == null → 말풍선만. 대화는 계속된다
⑦ NextHandler.handle(envelope) → 화면 전환 또는 ①로 복귀
```

<callout icon="⚠️" color="yellow_bg">
	**놓치기 쉬운 것 네 가지**
	`text`는 **정규화 전 원문**이다 — 금융 도메인 후처리는 서버 몫이고 앱에서 숫자를 바꾸지 않는다.
	`poll_after_ms`는 **서버가 준 값**을 쓴다. 하드코딩하면 리허설에서 못 고친다.
	`status: "failed"`가 **HTTP 200**이다. 에러 핸들러로 빠지면 안 된다 — `message`가 본문에 있다.
	TTS `audio_url`은 **`Authorization` 헤더를 요구한다.** 헤더를 지원하지 않는 플레이어를 쓰면 재생이 통째로 안 된다. 재생 실패로 대화를 끊지 않는다.
</callout>

#### `S-TASK-SLOT` — 업무 진입 화면 (송금·공과금·자동이체 공유)

세 업무가 슬롯 구조가 같아(대상 + 금액 \[+ 주기\]) 같은 위젯 조합을 쓴다. 라우트만 `/task/transfer` · `/task/bill` · `/task/autopay`로 갈린다.

- **진입 조건**: `next{kind:"action", id:"FIN_04_TRANSFER"}` · `FIN_05_BILLPAY` · `FIN_06_AUTOPAY`. 진입 시점에 서버는 이미 `TASK_INSTANCE` · `TASK_STEP_PROGRESS` · `ACTION_PROGRESS`를 만들었고 발화에서 파싱된 값을 `field_values`에 **프리필**해 둔 상태다.

<callout icon="⚠️" color="yellow_bg">
	**진입 화면을 여는 것 자체가 실행이 아니다.** `TASK_INSTANCE`는 사용자가 하겠다고 확인한 뒤에 생성되고, 실제 실행은 제출과 인증을 거친다. **화면이 떴다고 돈이 움직이지 않는다.**
</callout>

**표시 데이터** — `data.fields`를 **배열 순서 그대로** 한 줄에 하나씩 그린다. 필드마다 `label` + (`display` 또는 빈 칸) + 수정 버튼, 하단에 `submit_label` 버튼과 **"잘 모르겠어요" 버튼**.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드 `type`</td>
		<td>위젯</td>
		<td>비고</td>
	</tr>
	<tr>
		<td>`money`</td>
		<td>큰 숫자 패드</td>
		<td>값은 정수(원). 표시는 서버가 만든 `display`</td>
	</tr>
	<tr>
		<td>`ref`</td>
		<td>즐겨찾기·계좌 목록에서 선택</td>
		<td>값은 엔티티 ID</td>
	</tr>
	<tr>
		<td>`enum`</td>
		<td>선택지 버튼</td>
		<td>`options` 동봉</td>
	</tr>
	<tr>
		<td>`account_no`</td>
		<td>숫자 패드</td>
		<td>**음성 부적합** — 화면 입력이 기본</td>
	</tr>
	<tr>
		<td>`text` · `date` · `time` · `datetime`</td>
		<td>텍스트 · 달력 · 시각 선택</td>
		<td>`LIFE_01_SCHEDULE` 등에서 쓰인다</td>
	</tr>
</table>

`fields` 배열의 규칙 세 가지가 이 화면의 골격을 결정한다.

- **순서가 화면 순서다.** 받는 분이 금액보다 위에 오는 것은 계약이다 — 금액을 먼저 읽으면 누구에게 보내는지 확인이 뒤로 밀린다.
- **빈 필드도 반드시 포함된다**(`value: null`). 골격이 항상 완전하므로 앱은 스키마를 복제하지 않고도 "무엇이 필요한지"를 이 응답만 보고 안다.
- `display`는 서버가 포맷한 문자열, `value`는 원값이다. 화면은 `display`를 그리고 갱신 요청에는 `value`를 싣는다. **앱은 콤마를 찍지 않는다.**

**액션별 동작**

<table header-row="true" fit-page-width="true">
	<tr>
		<td>액션</td>
		<td>호출</td>
		<td>결과</td>
	</tr>
	<tr>
		<td>필드 값 수정 (터치)</td>
		<td>`PATCH /actions/{action_progress_id}/fields`</td>
		<td>서버가 값을 **검증하고 `display`를 만들어** 갱신된 전체 배열과 `all_required_filled`를 돌려준다 → 그대로 다시 그린다. **부분 갱신이라 보낸 키만 바뀐다**</td>
	</tr>
	<tr>
		<td>"잘 모르겠어요" 탭</td>
		<td>`POST /actions/{action_progress_id}/help` (본문 없음)</td>
		<td>도움말 문구 + **같은 화면 유지**. `next`로 **지금 하던 그 action을 그대로 다시** 내려보낸다. 진행 상태는 바뀌지 않는다</td>
	</tr>
	<tr>
		<td>`submit_label` 탭</td>
		<td>`POST /actions/{action_progress_id}/complete`</td>
		<td>202 → 폴링 → `next{action, SELF_AUTH}`로 `S-EXEC-CONFIRM` 시트가 뜨거나, 게이트가 없으면 바로 실행</td>
	</tr>
	<tr>
		<td>앱 재시작·화면 재진입</td>
		<td>`GET /actions/{action_progress_id}`</td>
		<td>`fields` 배열이 대화 응답의 것과 **완전히 같은 스키마**라 프리필까지 그대로 복원된다</td>
	</tr>
</table>

**값이 들어오는 두 경로.** 슬롯 값은 화면 입력(`PATCH`, `filled_via: "touch"`)과 발화(`POST /conversations/messages`, `filled_via: "voice"` 또는 `"text"`) 두 경로로 들어오고 **둘 다 같은 `ACTION_PROGRESS.field_values`에 반영된다.** 진입 발화에서 파싱된 프리필 값이 `filled_via: "voice"`로 표시되는 것이 그 예다. 다만 **이 화면이 떠 있는 동안에는 마이크가 닫혀 있으므로**(1-7절) 그 구간에서 실제로 쓰이는 갱신 경로는 `PATCH` 하나다.

**이 화면의 마이크는 항상 닫힌다.** 이 화면을 여는 action은 전부 FIN 도메인이고, FIN 도메인 action은 `voice_confirm`이 전부 `false`다. 그래서 제출 수단도 화면의 `submit_label` 버튼(`POST /actions/{action_progress_id}/complete`) 하나뿐이다 — 돈이 움직이는 값 위에서 마이크를 열어 두지 않는다.

**예외·에러**

<table header-row="true" fit-page-width="true">
	<tr>
		<td>상황</td>
		<td>응답</td>
		<td>화면 동작</td>
	</tr>
	<tr>
		<td>필수 필드가 덜 찬 채로 제출</td>
		<td>`400 FIELDS_INCOMPLETE` — `detail`에 빈 키 목록</td>
		<td>빈 필드로 포커스 이동</td>
	</tr>
	<tr>
		<td>타입 불일치·범위 위반</td>
		<td>`400 VALIDATION_ERROR`</td>
		<td>그 필드에 안내</td>
	</tr>
	<tr>
		<td>완료된 action 수정·재제출</td>
		<td>`409 ACTION_ALREADY_COMPLETED`</td>
		<td>무시하고 현재 상태 재조회</td>
	</tr>
	<tr>
		<td>잔액 부족 · 출금동의 없음 · 한도 초과</td>
		<td>**필드 갱신 단계에서는 에러가 아니다.** 제출 시점에 **대화 응답**으로 답한다</td>
		<td>서버 문구를 그대로 말한다 (예: "지금 32만원 있어서 50만원은 어려워요. 얼마 보내드릴까요?")</td>
	</tr>
	<tr>
		<td>인식이 안 돼 값을 못 채움</td>
		<td>—</td>
		<td>**"잘 모르겠어요" 버튼**이 유일한 탈출구다</td>
	</tr>
</table>

<callout icon="💡" color="blue_bg">
	**폼이 아니다.** 대부분의 경우 슬롯은 이미 다 채워져 있고 사용자는 확인만 한다. **"확인 화면에 수정 가능한 값이 얹힌 것"**으로 읽혀야지, 빈 입력란이 늘어선 신청서로 보이면 시니어 부담이 오히려 늘어난다 — 이 프로젝트의 난이도 스케일에서 "고르기"(3)는 "말하기"(1)보다 부담이 크다.
	**"잘 모르겠어요" 버튼은 크게, 눈에 띄게 둔다.** 업무 중에는 마이크가 닫혀 있으므로 이것이 `NFR-ACC-03`(상시 도움 요청)의 유일한 경로다. 이 경로는 **LLM을 태우지 않는다** — 버튼이 의도를 이미 확정했으므로 파싱할 것이 없고, 문구는 고정 템플릿이다. 템플릿의 두 자리는 서버가 이미 들고 있는 값에서 나온다: `{지금 하던 일}`은 action의 `label`, `{지금 필요한 것}`은 미충족 필드의 `label`.
</callout>

<callout icon="⚠️" color="yellow_bg">
	**필수 필드가 0개인 업무는 이 화면을 건너뛴다.** 채울 값이 없는데 빈 화면을 띄우지 않는다. action 행은 그대로 있고, 진입 화면만 생략된다.
	`FIN_07_REISSUE_APPLY`(통장 재발급 신청)는 **곧바로 `S-EXEC-CONFIRM` 시트로** 간다 — 확인은 시트의 `summary`("통장 재발급 신청")가 담당한다.
	`FIN_01_INQUIRY_ACCOUNT` · `FIN_02_INQUIRY_CARD` · `FIN_03_INQUIRY_INSURANCE`(조회 3종)는 **화면 없이 민감정보 게이트 → 실행 → `next{kind:"state", id:"INQUIRY_COMPLETED"}`** 로 이어져 `S-INQUIRY-RESULT`만 뜬다. 조회의 계좌·카드 지정 필드는 선택(`required: false`)이라 비어 있어도 대표 계좌로 진행된다.
	`FIN_14_GUIDE`(금융 업무 안내)는 게이트도 없이 곧바로 정적 안내 `state`를 돌려준다.
</callout>

#### `S-EXEC-CONFIRM` — 실행 전 확인 (시트)

- **진입 조건**: `next{kind:"action", id:"SELF_AUTH"}`. **제출 이후에만 온다.** 여러 업무가 이 화면을 공유 재사용한다.
- **표시 데이터**: `data.title`/`data.label` + `data.summary` 배열을 **순서 그대로, 포맷하지 않고** 그린다. 송금이면 받는 분 · 보낼 금액 · **보낸 뒤 잔액**. 인증 수단 필드(`options`가 이 기기에 등록된 수단을 앞이 우선하도록 준다)와 `secret` 필드, `submit_label`·`cancel_label` 버튼.
- **액션별 동작**: "확인" 탭 또는 음성 응답 → PIN 패드·생체 프롬프트(`S-SENSITIVE-REAUTH`와 같은 위젯 재사용) → `POST /actions/{action_progress_id}/complete` → 성공 → 실행 완료 → **대면 단계로 이어지는 업무면 `S-VISIT-PACKAGE`, 아니면 `S-HOME-SENIOR`**. "취소" → 실행하지 않고 `S-HOME-SENIOR`.
- **예외**: PIN·생체 실패는 **동기 `401 AUTH_FAILED`**로 돌아오고 재시도 무제한이다. 단계 상태는 바뀌지 않는다. `secret` 값은 검증에만 쓰이고 **저장되지 않는다.**
- **비고**: 사용자가 확인을 거절하면("아니, 됐어") 되묻지 않는다. 업무 인스턴스는 취소가 아니라 **대기 상태로 큐에 남아** 마음을 바꿔 다시 말하면 이어서 진행할 수 있다.

<callout icon="💡" color="blue_bg">
	**이 화면은 값을 채우는 곳이 아니다.** 값 채우기는 `S-TASK-SLOT`이 하고, 여기는 **서버가 검증한 최종 상태를 보여주고 인증받는 곳**이다. 두 역할을 한 화면에 두면 "확인했는데 왜 또 확인하지"가 된다.
	**전체 화면이 아니라 시트인 이유**도 같다 — 사용자는 방금 값을 보고 제출을 눌렀다. 화면이 통째로 바뀌면 "뭔가 잘못됐나" 신호로 읽힌다. 시트로 올리면 맥락이 유지된 채 서버가 확정한 값과 인증만 얹힌다.
	확정적 발화("5만원 보내줘")든 막연한 발화("송금 좀 해줄 수 있어?")든 **이 화면 자체는 생략되지 않는다.** 막연한 발화는 기능 설명과 의사 확인을 음성으로 먼저 거칠 뿐이다.
</callout>

#### `S-CHANNEL-SWITCH-SUGGEST` — 대면 전환 제안

- **진입 조건**: 비대면으로 판정된 단계를 진행하는 도중 `CHN-02` 점수가 임계값 미만으로 재계산됨 → `next{kind:"state", id:"CHANNEL_SWITCH_SUGGESTED"}`.
- **표시 데이터**: `data.task_summary`("딸에게 5만원 보내기")로 지금까지 진행된 내용을 요약하고, 전환 제안 문구는 **대화 응답의 `message`**(서버가 만든 고정 템플릿)를 그대로 쓴다. `data.options` 2개 버튼 — "지점에서 도움받기" / "계속 해보기".
- **액션별 동작**: 어느 쪽을 골라도 선택 결과를 **`POST /conversations/messages`로 전송**한다. "지점에서 도움받기" → 해당 단계를 대면으로 전환 → `S-VISIT-PACKAGE` 흐름. "계속 해보기" → 원래 비대면 흐름을 그대로 재개하고, **같은 업무 인스턴스 안에서는 다시 제안하지 않는다**(서버가 보장).
- **마이크**: 열려 있다 — 버튼뿐 아니라 "그래, 그게 낫겠다" 같은 음성 응답으로도 고를 수 있어야 한다.

<callout icon="⚠️" color="yellow_bg">
	**점수·가중치 같은 수치를 절대 노출하지 않는다.** 응답 `data`에 **사유 필드 자체가 없고**, 클라이언트가 어떤 이유 문구도 만들지 않는다. 전환 이유는 **사용자 능력이 아니라 업무 난이도**를 주어로 서술한다.
	금지 표현: "어려워하시는 것 같아서" · "여러 번 실패하셔서" · "고객님의 이용 점수가 낮아" · "복잡하실 텐데 괜찮으시겠어요?"
</callout>

<callout icon="💡" color="blue_bg">
	**전용 엔드포인트를 두지 않는 이유**: 버튼 탭도 사용자의 응답이고, "그래, 그게 낫겠다"라는 음성 응답과 **같은 처리를 타야 한다.** 경로를 나누면 두 벌의 처리가 생기고 둘이 어긋난다.
	**거절한 뒤 또 제안하지 않는 이유**: 반복 제안이 오히려 사용자를 위축시킨다.
</callout>

### 2-5. 조회 화면

#### `S-INQUIRY-RESULT` — 조회 결과 (계좌 / 카드 / 보험 공용)

- **진입 조건**: 조회 요청 발화 → 민감정보 접근 게이트 통과 → (5분 초과면 `S-SENSITIVE-REAUTH` 먼저) → `next{kind:"state", id:"INQUIRY_COMPLETED"}`. 조회 3종의 업무 단계 action(`FIN_01_INQUIRY_ACCOUNT` · `FIN_02_INQUIRY_CARD` · `FIN_03_INQUIRY_INSURANCE`)은 **필수 필드가 0개라 진입 화면이 없다** — 앱은 그 action을 받지 않고 게이트와 결과 `state`만 본다.
- **표시 데이터**: `data.inquiry_type`으로 표시 필드만 갈리고 **화면 틀은 공유한다.** 상단에 `data.summary` 한 줄 요약, 가운데에 `data.items[]`의 `display` 배열과 `sub_items`(최근 거래 몇 건), 하단에 "확인" 버튼.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>`inquiry_type`</td>
		<td>표시 필드</td>
	</tr>
	<tr>
		<td>`account`</td>
		<td>은행명 · 계좌번호 마스킹 · 잔액, 최근 거래 몇 건</td>
	</tr>
	<tr>
		<td>`card`</td>
		<td>카드명, 이번 달 이용금액, 최근 이용내역 몇 건</td>
	</tr>
	<tr>
		<td>`insurance`</td>
		<td>가입 상품명, 납입 상태</td>
	</tr>
</table>

- **액션별 동작**: "확인" 탭 또는 음성으로 다음 요청 → 대화 계속. 화면은 유지되거나 `S-HOME-SENIOR`로 복귀하며, **어느 쪽인지는 클라이언트가 정한다.** 마이크는 열려 있다.
- **예외**: 결과가 비어 있으면 `data.empty_action`이 온다 — 그 문구와 버튼을 띄워 `S-ACCOUNT-LINK-INTRO`로 유도한다. **막다른 화면을 만들지 않는다.**
- **비고**: 음성 안내가 기본이지만 **금액·날짜는 귀로만 듣고 확인하기 어려워**, 말하는 내용과 같은 값을 화면에도 띄운다. 큰 글씨·고대비 기본값(`NFR-ACC-02`)이 여기서 특히 중요하다. 상태가 `pending`·`unknown`인 거래도 목록에 포함되며 "확인 중"으로 표시한다.

### 2-6. 방문 · 예약 화면

#### `S-VISIT-PACKAGE` — 방문 패키지 안내

- **진입 조건**: `next{kind:"state", id:"VISIT_REQUIRED"}` — 비대면 단계를 전부 끝내고 대면 단계에 도달했을 때.
- **표시 데이터**: **순서가 데이터에도 반영돼 있다 — 끝난 것 → 남은 것 → 준비물.**

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>내용</td>
	</tr>
	<tr>
		<td>`data.completed`</td>
		<td>"신청 완료" + 접수번호(`receipt_number`) + "통장 재발급 신청은 다 끝났어요"</td>
	</tr>
	<tr>
		<td>`data.remaining`</td>
		<td>"남은 일" + "통장 실물만 받으러 한 번 다녀오시면 돼요"</td>
	</tr>
	<tr>
		<td>`data.preparation`</td>
		<td>준비물 목록 (예: 신분증)</td>
	</tr>
	<tr>
		<td>`data.expected_duration_display`</td>
		<td>걸리는 시간 (예: 10분)</td>
	</tr>
	<tr>
		<td>`data.draft_ready`</td>
		<td>예약 초안이 준비됐는지</td>
	</tr>
</table>

- **액션별 동작**: 화면 진입과 동시에 배경에서 `VISIT-02`(예약 초안 자동 생성) → `VISIT-03`(초안 최적화 검토)이 순서대로 실행된다. `draft_ready == true`면 "방문 예약 확인하기" 탭으로 `S-RESERVATION-DETAIL`로 넘어간다(초안이 준비되면 자동 전환해도 된다).
- **예외**: `draft_ready == false`(거주지 미등록·전 지점 만석 등 초안 생성 자체 실패)면 안내 문구와 함께 `S-RESERVATION-DETAIL`로 이동하되 **지점을 직접 고르는 경로만** 열어둔다.
- **비고**: **방문 지점·일시는 이 화면에서 확정하지 않는다** — 다음 화면의 몫이다. 이 화면의 역할은 **"여기까지 끝났다"를 먼저 체감시키는 것**이고, 예약은 그 뒤에 이어지는 별개의 확인 단계다.

<callout icon="💡" color="blue_bg">
	**말의 순서가 핵심이다.** "대면이 필요합니다"를 먼저 말하지 않는다. ① 끝난 것 → ② 남은 것 → ③ 준비물·소요시간. **이 순서를 바꾸면 같은 정보라도 "안 되는 일"로 들린다.**
</callout>

#### `S-RESERVATION-DETAIL` — 예약 확인 · 수정 · 신청

**이 화면의 "예약 신청"이 예약이 생성되고 슬롯이 차감되는 유일한 지점이다.**

- **진입 조건**: `S-VISIT-PACKAGE`에서 진입, 또는 `next{kind:"state", id:"RESERVATION_DRAFT_READY"}`. 이후 `S-RESERVATION-LIST`의 "예약 미정" 항목에서도 진입 가능하다.
- **표시 데이터**

<table header-row="true" fit-page-width="true">
	<tr>
		<td>요소</td>
		<td>내용</td>
		<td>노출 조건</td>
	</tr>
	<tr>
		<td>업무명 · 접수번호</td>
		<td>예: 통장 재발급 — 실물 수령 / `receipt_number` `2026-0913`</td>
		<td>앞 단계에서 접수번호가 발급된 경우 (`GET /reservations/draft` · `GET /reservations` 응답에 실려 온다)</td>
	</tr>
	<tr>
		<td>제안된 지점 · 일시</td>
		<td>지점명 · 주소 · `distance_display`("걸어서 10분") · 날짜 · 시각</td>
		<td>항상</td>
	</tr>
	<tr>
		<td>`reason_display`</td>
		<td>"화요일 병원 가시는 길에 있어서요"</td>
		<td>**`draft.source == "visit03_optimized"`일 때만** — 최적화 제안이 없으면 이유를 억지로 만들지 않는다</td>
	</tr>
	<tr>
		<td>`time_estimated_notice`</td>
		<td>"병원이 몇 시인지는 몰라서 좀 늦게 잡아뒀어요. 시간 바꾸셔도 돼요."</td>
		<td>**`draft.time_estimated == true`일 때만** — 추정치임을 숨기지 않는다</td>
	</tr>
	<tr>
		<td>준비물 · 예상 소요시간</td>
		<td>`preparation` · `expected_duration_min`</td>
		<td>항상</td>
	</tr>
	<tr>
		<td>버튼 3개</td>
		<td>"이대로 예약 신청" / "다른 지점으로" / "다른 시간으로"</td>
		<td>항상</td>
	</tr>
</table>

- **액션별 동작**

<table header-row="true" fit-page-width="true">
	<tr>
		<td>액션</td>
		<td>결과</td>
	</tr>
	<tr>
		<td>**"이대로 예약 신청"** (또는 음성 확인)</td>
		<td>`POST /reservations` → **예약 생성 + 슬롯 가용 인원 −1** → 완료 안내 → (등록된 보호자가 있으면 SMS 발송 — 스트레치) → `S-HOME-SENIOR`</td>
	</tr>
	<tr>
		<td>"다른 지점으로"</td>
		<td>`S-BRANCH-SELECT` (**클라이언트 내부 이동**) → 복귀 시 `PATCH /reservations/draft`로 **초안만 갱신**, 미확정</td>
	</tr>
	<tr>
		<td>"다른 시간으로"</td>
		<td>`S-SLOT-SELECT` (내부 이동) → 복귀 시 초안만 갱신, 미확정</td>
	</tr>
	<tr>
		<td>신청하지 않고 이탈</td>
		<td>**초안 폐기, 예약 생성 안 됨.** 대면 단계는 "예약 미정" 상태로 남아 `S-RESERVATION-LIST`와 홈 요약 카드에 노출된다</td>
	</tr>
</table>

- **예외**: **신청 순간 그 슬롯이 만석이 된 경우** → `409 SLOT_UNAVAILABLE` → 실패 안내 후 `GET /reservations/draft`로 재조회한다(서버가 초안을 다음 가용 슬롯으로 갱신해 뒀다) → 이 화면을 다시 표시한다. **조용히 다른 시각으로 예약하지 않는다.** 초안 자체가 없으면(세션이 끊겼거나 대면 단계가 없음) `404 NOT_FOUND`가 오고, 클라이언트는 `S-RESERVATION-LIST`의 "예약 미정"에서 다시 시작한다.
- **비고**: 같은 `step_progress_id`로 다시 신청하면 **기존 예약으로 대화 응답을 재생성**한다 — 중복 예약을 만들지 않는다.

<callout icon="💡" color="blue_bg">
	**제안·수정·확정이 이 화면 하나에 모여 있는 이유**: 확정 전에는 초안 하나만 존재하므로 비교할 대상이 없고, 대신 사용자가 그 초안을 **수정할 수 있어야** 한다. 확정이 마지막 한 번뿐이므로 "확정했다가 곧바로 뒤집자고 제안하는" 모양이 생기지 않고, 슬롯 복원·재차감 경로도 필요 없다.
	**제안 이유를 반드시 말하는 이유**: 왜 이 지점·시각인지 모르면 사용자는 판단할 수 없다. 반대로 최적화 결과가 아닐 때는 이유를 만들지 않고 "가장 가까운 곳"이라는 사실만 말한다.
</callout>

#### `S-BRANCH-SELECT` — 지점 선택

- **진입 조건**: `S-RESERVATION-DETAIL`의 "다른 지점으로". 게이트 `next{kind:"action", id:"PLACE_SEARCH"}`로도 온다. **필수 단계가 아니라 우회로다.**
- **표시 데이터**: 지점 목록 — 지점명, 주소, `distance_display`, `availability_display`, 영업시간. **거리순 정렬.**
- **액션별 동작**: 지점 탭 → 초안의 지점을 그 지점으로 갱신하고 **시각은 그 지점의 가장 이른 가용 슬롯으로 자동 재계산** → `S-RESERVATION-DETAIL` 복귀. 뒤로 가기 → 변경 없이 복귀.
- **예외**: **예약 가능 슬롯이 없는 지점도 목록에서 숨기지 않고** "예약 가능한 시간 없음"으로 표시한다 — "가까운 곳이 있는데 왜 안 보이지"를 막고 대신 불가임을 명시한다.
- **위치 권한**: 거리 기준점은 기기 현재 위치다. **권한이 없거나 거부되면 `lat`·`lng`를 생략**하고, 서버가 거주지 좌표로 계산해 `distance_origin: "home"`을 내려보낸다. **권한 거부가 기능 실패로 이어지지 않는다.**

<callout icon="⚠️" color="yellow_bg">
	초안 자동 생성(`VISIT-02`)은 **여전히 거주지 기준**이다 — 사용자가 화면을 보고 있지 않은 백그라운드 계산이라 기기 위치를 쓸 수 없다. **두 기준이 다른 것은 의도된 것이다.**
</callout>

#### `S-SLOT-SELECT` — 방문 시각 선택

- **진입 조건**: `S-RESERVATION-DETAIL`의 "다른 시간으로". 지점은 그대로 두고 시각만 바꾸는 경로이자, **추정 시각이 실제와 맞지 않을 때 사용자가 직접 고치는 수단**이다.
- **표시 데이터**: 선택된 지점명, 날짜 선택, 그 날짜의 슬롯 목록. `available_count: 0`인 슬롯도 반환되며 `available: false`로 **비활성 표시**하되 숨기지 않는다.
- **액션별 동작**: 슬롯 탭 → 초안의 일시 갱신 → `S-RESERVATION-DETAIL` 복귀. 뒤로 가기 → 변경 없이 복귀.
- **예외**: 빈 슬롯이 하나도 없으면 안내 후 다른 날짜 또는 `S-BRANCH-SELECT`로 유도한다.

#### `S-RESERVATION-LIST` — 예약 목록

- **진입 조건**: `S-HOME-SENIOR`의 예약 상태 요약 카드 탭 / 음성 "내 예약 알려줘" / `next{kind:"action", id:"FIN_13_CANCEL_RESERVATION"}`.
- **표시 데이터**: `reservations[]`(확정 예약)와 `pending_visits[]`(아직 예약을 안 잡은 대면 단계) 두 배열을 한 화면에 그린다. 항목별 카드에 업무명, 지점, 일시, **상태(예약 완료 / 예약 미정)**, 준비물 요약.
- **액션별 동작**

<table header-row="true" fit-page-width="true">
	<tr>
		<td>액션</td>
		<td>결과</td>
	</tr>
	<tr>
		<td>"예약 완료" 항목 탭</td>
		<td>상세 보기 + "예약 취소" 버튼 → **취소 확인**(실행 전 확인) → `DELETE /reservations/{reservation_id}` → 예약 취소 + **슬롯 가용 인원 복원**</td>
	</tr>
	<tr>
		<td>"예약 미정" 항목 탭</td>
		<td>초안을 다시 만들어 `S-RESERVATION-DETAIL`로 이동</td>
	</tr>
	<tr>
		<td>항목 없음</td>
		<td>빈 상태 문구</td>
	</tr>
</table>

- **예외**: 이미 취소되었거나 완료된 예약을 다시 취소하면 `409 RESERVATION_ALREADY_CANCELLED`가 온다. 클라이언트는 오류를 띄우지 말고 **목록을 재조회해** 최신 상태를 보여준다. 서버가 상태를 먼저 확인하므로 **슬롯 복원이 두 번 일어나지 않는다.**

<callout icon="⚠️" color="yellow_bg">
	`pending_visits`가 조회되려면 **단계별 진행 row가 인스턴스 생성 시 전 단계 미리 만들어져 있어야 한다.** 도달할 때 만들면 row 자체가 없어 "예약 미정"을 조회할 수 없다(4-9절).
</callout>

### 2-7. 생활 일정 화면

#### `S-SCHEDULE-LIST` — 일정 목록

- **진입 조건**: `S-HOME-SENIOR`의 일정 요약 카드 탭 / 음성 "내 일정 보여줘" / 음성으로 일정을 등록·수정한 직후 확인용 자동 진입.
- **표시 데이터**: 다가오는 순서대로 정렬된 일정 카드 — `event_date`(항상 있다)와 `event_time`(`null`이면 "시간 미정"), 제목, 장소(있으면), **출처 배지(자동 감지 / 직접 등록)**. 금융 일정과 개인 일정을 한 목록에 섞되 배지로 구분한다.
- **액션별 동작**: 일정 카드 탭 → `S-SCHEDULE-DETAIL` / 뒤로 가기 → `S-HOME-SENIOR`.
- **비고**: **등록 자체는 음성 대화로 끝나므로 별도의 "등록 화면"을 두지 않고**, 결과 확인·수정만 화면으로 제공한다.

#### `S-SCHEDULE-DETAIL` — 일정 상세 · 수정 · 삭제

- **진입 조건**: `S-SCHEDULE-LIST`에서 탭 / `next{kind:"action", id:"LIFE_04_SCHEDULE_EDIT"}` / **신규 등록 모드**는 `next{kind:"action", id:"LIFE_01_SCHEDULE"}`로 `/schedules/new` / FCM 일정 알림 탭 딥링크.
- **표시 데이터**: 제목, `event_date`(날짜), `event_time`(시각 — `null`이면 "시간 미정"으로 표시), 장소(좌표까지 확정된 장소명·주소), 알림 예정 시점, 출처, "수정"·"삭제" 버튼.
- **액션별 동작**: 값 수정 후 저장 → **실행 전 확인**("이렇게 바꿀까요?") → `PATCH /schedules/{schedule_id}` → `S-SCHEDULE-LIST` 복귀. "삭제" → 삭제 확인 다이얼로그 → `DELETE` → 목록 복귀(예약된 알림도 함께 취소된다).
- **예외**: 자동 감지된 일정도 수정 가능하고, **수정하면 출처가 "직접 등록"으로 바뀐다** — 다음 동기화가 사용자 수정을 덮어쓰지 않게 하기 위해서다.
- **비고**: 신규 등록 모드도 다른 진입 화면과 같은 규칙을 따른다 — 발화에서 나온 값이 채워진 채로 뜬다. 화면은 값을 **보여주는** 것이지 조작을 **요구하는** 것이 아니다.

**등록·수정 모드 — 이 앱에서 마이크가 열린 채로 뜨는 유일한 업무 화면이다.**

`LIFE_01_SCHEDULE`·`LIFE_04_SCHEDULE_EDIT`는 `voice_confirm`이 `true`라 `next.data.voice_confirm`이 `true`로 오고, 앱은 그 값을 보고 마이크를 연다. 서버 `message`는 예/아니오 질문으로 끝나 있으므로("화요일 오후 2시 병원, 적어둘까요?") 사용자는 **"응" 한 마디로 제출**할 수 있다. 화면의 제출 버튼도 그대로 살아 있다 — 어느 쪽이든 같은 결과다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>이 구간의 발화</td>
		<td>서버가 하는 일</td>
		<td>앱이 보는 것</td>
	</tr>
	<tr>
		<td>**예** ("응" · "적어놔 줘")</td>
		<td>지금 `ACTION_PROGRESS.field_values`에 있는 값 그대로 **그 자리에서 완료 처리**한다 — 앱이 `complete`를 부르지 않는다</td>
		<td>등록 결과 문구 + 다음 `next`(`state` 또는 `null`). 응답에 `context.action_progress_id`가 없으므로 **화면을 닫는다**</td>
	</tr>
	<tr>
		<td>**아니오** ("아니, 됐어")</td>
		<td>이 action을 `abandoned`로 두고 잡담 분기로 돌아간다</td>
		<td>화면을 닫고 대화를 이어간다</td>
	</tr>
	<tr>
		<td>**질문에 대한 답이 아님** (딴 이야기)</td>
		<td>**필드를 바꾸지도, 새 업무를 열지도 않는다.** 같은 action을 그대로 다시 내려보낸다. 이 턴의 업무 후보는 큐에 넣지 않는다</td>
		<td>화면 유지. 서버가 준 고정 문구를 그대로 말한다 — "화면에서 고치시거나, 맞으면 '응'이라고 말씀해 주세요"</td>
	</tr>
</table>

<callout icon="⚠️" color="yellow_bg">
	**음성으로 값을 바꾸는 경로는 없다.** 이 구간의 마이크는 **예/아니오만** 받는다. 시각·장소를 고치는 것은 화면(`PATCH /actions/{action_progress_id}/fields`)뿐이다 — 잘못 인식되기 쉬운 값을 음성으로 다시 받으면 같은 오인식을 반복하게 된다.
</callout>

<callout icon="⚠️" color="yellow_bg">
	**장소가 바뀌어도 이미 확정된 예약을 자동으로 바꾸지 않는다.** 초안 단계였다면 다음 계산에 새 장소가 반영된다. 조용히 예약을 옮기면 사용자가 모르는 사이 다른 시각·다른 지점에 가야 하는 일이 생긴다.
</callout>

---
## 3. 주요 플로우

데모 시나리오 5개(+3-B)가 성공 기준이다. **시나리오 1에서 지나가듯 등록한 병원 일정이 시나리오 5의 입력으로 다시 쓰인다** — 이 셋업과 페이백이 발표의 핵심이다. 아래 다이어그램은 화면 ID와 실제 호출을 노드에 함께 표기했다.

### 3-1. 온보딩 — 회원가입 → PIN 등록 → 계좌 연동 → 출금동의

```mermaid
flowchart TD
    A["앱 실행 · 스플래시"] --> B{"이 기기에 credential 등록됨?"}
    B -->|있음| D["S-LOGIN<br>생체 자동 시도 → 실패 시 PIN 시트"]
    B -->|없음| C["S-LOGIN<br>시작하기 + 이음을 처음 시작하시나요?"]
    D -->|인증 성공| Z["S-HOME-SENIOR"]
    C -->|처음 시작 → 가입할래요| E["S-SMS-VERIFY 목적=회원가입<br>POST /auth/sms/send → /auth/sms/verify → ticket"]
    C -->|시작하기| E2["S-SMS-VERIFY 목적=로그인<br>POST /auth/sms/verify → ticket"]
    E --> F["POST /auth/signup<br>next_step = PIN_SETUP"]
    E2 --> F2["POST /auth/login/sms<br>account_linked 여부 확인"]
    F --> G["S-PIN-SETUP<br>POST /auth/credentials/pin · /credentials/biometric"]
    F2 --> G
    G -->|회원가입 흐름| H["S-ACCOUNT-LINK-INTRO<br>이탈 경로 없음"]
    G -->|새 기기 재로그인| Z
    H --> I["S-SMS-VERIFY 목적=계좌연동<br>해커톤 대체 인증"]
    I --> J["S-ACCOUNT-LIST<br>GET /accounts/linkable"]
    J --> K["계좌 선택 + 동의 2종<br>계좌 등록 · 출금이체 동의"]
    K --> L["실행 전 확인 — 선택 계좌와 동의 범위 재확인"]
    L --> M["POST /accounts/link"]
    M --> Z
    Z --> N{"이후 출금동의 만료 감지"}
    N -->|만료| O["S-REAUTH-NOTICE → S-SMS-VERIFY<br>POST /accounts/consents/transfer"]
    O --> P["토큰 갱신 → 원래 하려던 화면으로 복귀"]
```

### 3-2. 시나리오 1 — 말벗 중 생활 일정 등록

```mermaid
sequenceDiagram
    participant U as 사용자
    participant A as 앱
    participant S as 서버
    U->>A: "아유, 무릎이 안 좋아서 화요일에 병원 좀 가야겠어"
    A->>S: POST /conversations/messages
    S-->>A: 202 request_id
    A->>S: GET /conversations/messages/request_id 폴링
    S-->>A: ready · message "무릎 아프시면 많이 불편하시겠어요. 일정에 적어둘까요?"
    Note over S,A: next kind=action id=LIFE_01_SCHEDULE<br>data.voice_confirm true · fields 제목·날짜 채워짐 · 시각 비어 있음
    A->>U: S-SCHEDULE-DETAIL 신규 등록 모드 · 마이크 열림
    U->>A: "응, 적어놔 줘"
    A->>S: POST /conversations/messages
    S->>S: is_answer_to_question true → 현재 field_values로 그 자리에서 완료
    S-->>A: 202 → 폴링 → "네, 적어뒀어요" · next null · action_progress_id 없음
    A->>U: S-SCHEDULE-LIST 또는 홈 · 마이크 열린 채로
```

서버 `message`가 예/아니오 질문으로 끝나고 마이크가 열려 있으므로 **"응" 한 마디가 곧 제출이다.** 앱은 `complete`를 부르지 않는다 — 서버가 현재 필드 값 그대로 완료 처리하고 응답에서 `action_progress_id`를 빼므로, 앱은 그것을 보고 화면을 닫는다.

일정 등록은 실행성 행동이므로 **반드시 확인을 받는다.** 무심코 흘린 말을 조용히 저장하지 않는다. 장소가 언급된 개인 일정은 좌표까지 확정해 저장하고, **이 좌표가 시나리오 5의 입력이 된다.**

### 3-3. 시나리오 2 — 음성으로 계좌·카드 조회

```mermaid
sequenceDiagram
    participant U as 사용자
    participant A as 앱
    participant S as 서버
    U->>A: "내 통장에 얼마 있어?"
    A->>S: POST /conversations/messages
    S->>S: 민감정보 게이트 확인 — 마지막 인증 후 5분 경과?
    alt 5분 초과
        S-->>A: next kind=state id=REAUTH_REQUIRED · resume_hint "잔액 확인"
        A->>U: S-SENSITIVE-REAUTH 다이얼로그 · PIN 또는 생체
        A->>S: POST /auth/step-up
        S-->>A: verified_at · valid_for_sec 300
        Note over A,S: 대화 경로이므로 원래 발화를 재전송하지 않는다
    end
    S-->>A: next kind=state id=INQUIRY_COMPLETED · summary · items
    A->>U: S-INQUIRY-RESULT · 음성 안내와 같은 값을 화면에도 표시
    Note over A: 마이크 열림 — 보면서 다음 발화가 흔하다
```

조회 결과가 비어 있으면 `empty_action`을 실어 "아직 연결된 계좌가 없네요. 계좌부터 연결해 드릴까요?"와 함께 `S-ACCOUNT-LINK-INTRO`로 가는 버튼을 준다.

### 3-4. 시나리오 3 — 음성 송금 (페르소나 A)

```mermaid
sequenceDiagram
    participant U as 사용자
    participant A as 앱
    participant S as 서버
    U->>A: "딸한테 5만원 보내줘"
    A->>S: POST /conversations/messages · stt_meta
    S->>S: CHN-01 판정 완전비대면 · 난이도 6 / CHN-02 점수 86 ≥ 55
    S-->>A: message "딸한테 5만원 보내는 거 맞으실까요?"
    Note over S,A: next kind=action id=FIN_04_TRANSFER<br>recipient "딸 홍○○" filled · amount "50,000원" filled
    A->>U: S-TASK-SLOT · 두 값 채워진 상태 · 마이크 닫힘
    U->>A: "이대로 보내기" 탭
    A->>S: POST /actions/ap_.../complete
    S->>S: 송금 검증 — 출금동의 · 잔액 · 한도 · 수취계좌
    S-->>A: next kind=action id=SELF_AUTH<br>summary 받는 분 · 보낼 금액 · 보낸 뒤 잔액
    A->>U: S-EXEC-CONFIRM 시트 · "확인만 한 번 부탁드려요"
    U->>A: PIN 입력
    A->>S: POST /actions/ap_.../complete · secret
    S-->>A: 202 → 폴링 → "5만원 보냈어요. 지금 잔액은 32만원이에요" · next null
    A->>U: S-HOME-SENIOR · 마이크 다시 열림
```

<callout icon="⚠️" color="yellow_bg">
	**값이 부족할 때도 되묻기를 반복하지 않는다.** "딸한테 돈 좀 보내줘"처럼 금액이 없으면 **한 번만 묻고**("딸한테 얼마 보내드릴까요?") 곧바로 `S-TASK-SLOT`을 띄운다 — 받는 분은 채워지고 금액만 빈 칸에 숫자 패드 포커스가 간다. 되묻는 문장은 그대로 나가되 값은 화면에서 채운다.
	검증 실패 문구는 **전부 PIN을 받기 전에 나온다.** 잔액 부족·출금동의 없음·한도 초과가 확인 시트 앞에서 걸러지므로, 사용자가 PIN을 누른 뒤에 실패를 겪는 일이 없다.
</callout>

### 3-5. 시나리오 3-B — 개인화 대면 전환 제안 (페르소나 B)

같은 송금 업무를 시작 점수 **61**인 페르소나로 진행한다. 재시도 1회(−6)와 혼란 표현 1회(−8)가 쌓이면 47점이 되어 임계값 55 아래로 떨어진다.

```mermaid
sequenceDiagram
    participant U as 사용자
    participant A as 앱
    participant S as 서버
    Note over S: 대화 시작 시점 — 정적 프로필만으로 61점
    U->>A: 발화 인식 실패 1회 → 재시도
    A->>S: POST /conversations/messages · stt_meta.retry_count = 1
    S->>S: 61 − 6 = 55
    U->>A: "이게 뭐야, 모르겠는데"
    A->>S: POST /conversations/messages
    S->>S: 혼란 표현 판정 → 55 − 8 = 47 · 임계값 55 미만
    S-->>A: next kind=state id=CHANNEL_SWITCH_SUGGESTED<br>task_summary "딸에게 5만원 보내기" · options 2개
    A->>U: S-CHANNEL-SWITCH-SUGGEST · 마이크 열림
    alt "지점에서 도움받기" 선택
        A->>S: POST /conversations/messages — 선택 결과
        S-->>A: 해당 단계를 대면으로 전환 → next VISIT_REQUIRED
        A->>U: S-VISIT-PACKAGE → 3-7 흐름으로 합류
    else "계속 해보기" 선택
        A->>S: POST /conversations/messages — 선택 결과
        S->>S: 이 업무 인스턴스에 재제안 금지 플래그
        S-->>A: "네, 계속 해볼게요. 어려우시면 언제든 말씀하세요"
        A->>U: 원래 비대면 흐름 재개 — 같은 업무에서 다시 제안되지 않는다
    end
```

### 3-6. 시나리오 4 — 대면 업무 판정 + 최대 선처리

```mermaid
sequenceDiagram
    participant U as 사용자
    participant A as 앱
    participant S as 서버
    U->>A: "통장을 잃어버려서 다시 만들어야 하는데"
    A->>S: POST /conversations/messages
    S->>S: CHN-01 — 단계1 신청 비대면 / 단계2 실물 수령 대면 → 혼합형
    Note over S: 최대 선처리 — 비대면 단계를 전부 먼저 실행한다
    S-->>A: next kind=action id=SELF_AUTH · summary "통장 재발급 신청"
    Note over A: 단계1 action FIN_07_REISSUE_APPLY는 필드가 0개라 진입 화면 없이 곧바로 시트
    A->>U: S-EXEC-CONFIRM 시트 · "신청부터 제가 해드릴게요"
    U->>A: PIN 입력
    A->>S: POST /actions/ap_.../complete
    S->>S: 단계1 completed · receipt_number 발급 · 현재 대기 단계 = 단계2
    S->>S: VISIT-02 초안 자동 생성 → VISIT-03 최적화 검토
    S-->>A: next kind=state id=VISIT_REQUIRED<br>completed 접수번호 · remaining · preparation · draft_ready
    A->>U: S-VISIT-PACKAGE — 끝난 것 → 남은 것 → 준비물 순서
    U->>A: "방문 예약 확인하기"
    A->>U: S-RESERVATION-DETAIL → 3-7 흐름
```

말의 순서를 지키면 같은 사실이 이렇게 들린다 — "신청은 다 끝났어요. 접수번호는 2026-0913이에요. 통장 실물만 받으러 한 번 다녀오시면 돼요. 신분증만 챙겨 가시면 되고, 10분이면 끝나요."

### 3-7. 시나리오 5 — 방문 일정 최적화 + 사용자 확정

```mermaid
sequenceDiagram
    participant U as 사용자
    participant A as 앱
    participant S as 서버
    Note over S: 방문 필요 단계 1개 이상 — VISIT-02 진입
    S->>S: 초안 생성 — 거주지 최근접 지점 + 가장 이른 가용 슬롯 · 슬롯 차감 없음
    S->>S: VISIT-03 ① 같은 날 다른 장소 일정 조회 → 시나리오 1의 병원 일정 발견
    S->>S: ② 거리 계산 ③ 병원 반경 1.5km 내 지점 탐색 ④ 연속 N칸 가용 슬롯 확인
    S->>S: 후보가 현재 초안보다 가까움 → 초안 갱신 source=visit03_optimized
    S-->>A: next kind=state id=RESERVATION_DRAFT_READY · draft · display · actions 3개
    A->>U: S-RESERVATION-DETAIL<br>"화요일 병원 가시는 길에 있어서 그날 3시 반으로 같이 잡아뒀어요"
    Note over A,U: 시각이 추정치면 time_estimated_notice도 함께 노출
    alt "이대로 예약 신청"
        A->>S: POST /reservations · step_progress_id · org_id · slot_id
        S->>S: 트랜잭션 — N칸 재검증 → available_count −1 → RESERVATION insert → 단계2 completed
        S-->>A: 202 → 폴링 → "네, ○○지점 9월 15일 오후 3시 반으로 예약했어요"
        A->>U: S-HOME-SENIOR
    else 신청 직전 만석
        A->>S: POST /reservations
        S-->>A: 409 SLOT_UNAVAILABLE · 서버가 초안을 다음 가용 슬롯으로 갱신해 둠
        A->>S: GET /reservations/draft 재조회
        A->>U: "방금 그 시간이 찼네요. 바로 다음 시간은 어떠세요?" → 화면 재표시
    else "다른 지점으로" / "다른 시간으로"
        A->>U: S-BRANCH-SELECT 또는 S-SLOT-SELECT · 클라이언트 내부 이동
        A->>S: PATCH /reservations/draft · org_id 또는 slot_id
        S-->>A: 갱신된 draft · source=user_selected
        A->>U: S-RESERVATION-DETAIL 복귀 — 아직 아무것도 확정되지 않았다
    else 신청하지 않고 이탈
        S->>S: 초안 폐기 · 예약 생성 안 됨
        A->>U: 단계2는 "예약 미정"으로 S-RESERVATION-LIST와 홈 카드에 남는다
    end
```

---
## 4. 채널 판정 — 금융접근실패탐지시스템

세 레이어가 순서대로 돈다. `CHN-01`이 "이 업무, 어디까지 비대면으로 끝낼 수 있나"를 묻고, `CHN-02`가 "지금 이 사람이 실제로 해낼 수 있나"를 묻고, `CHN-03`이 그 결과를 실제 진행 상태로 추적한다. **셋 다 룰 기반이다 — LLM을 쓰지 않는다.** LLM은 발화 파싱에만 쓴다.

```mermaid
flowchart TD
    A["대화 중 금융 요청 감지 — 업무유형 1개 + 슬롯"] --> G{"domain == FIN 이고<br>실행할 단계가 있나?"}
    G -->|아니오| X["채널 판정 없음 · 점수 계산 없음 · 전환 제안 없음"]
    G -->|예| B["CHN-01 단계 분해 + 단계별 채널 판정<br>완전비대면 / 혼합형 / 완전대면"]
    B --> C["비대면 판정 단계"]
    B --> D["대면 판정 단계"]
    C --> E["CHN-02 개인화 점수 · 매 턴 재계산"]
    E -->|점수 55 이상| F["CHN-03으로 단계 실행"]
    E -->|점수 55 미만| H["S-CHANNEL-SWITCH-SUGGEST — 확인 후에만 전환"]
    H -->|지점에서 도움받기| D
    H -->|계속 해보기| F
    D --> I["방문 필요 단계 목록 → VISIT-02"]
```

### 4-1. `CHN-01` — 진입 조건

<callout icon="⚠️" color="yellow_bg">
	**CHN 계층 전체가 금융 업무 전용이다.**
	```plain text
	if task_type.domain != 'FIN':      return   # 생활 일정 — 지점에 갈 일이 아니다
	if task_type.has_no_channel_steps: return   # 금융 업무 안내 — 실행할 단계가 없다
	```
	두 번째 줄이 필요한 이유: `FR-S-FIN-14`(금융 업무 안내)는 금융 도메인이지만 실행할 단계가 없는 **답변**이다. "송금이 뭐야?"에 점수를 매겨 대면 전환을 제안하면 질문에 답하는 대신 지점으로 보내게 된다. 마스터 표에서 **채널 판정 칸이 비어 있는 업무**가 이에 해당한다.
	**왜 규칙으로 못박는가**: 대면 전환의 실체는 "은행 지점에 가서 창구 직원의 도움을 받는 것"이다. 생활 일정 등록이 어렵다고 지점에 갈 일은 없다. 점수가 낮다는 이유로 "지점에서 도움받으시겠어요?"가 뜨면 **사용자에게는 그냥 고장으로 읽힌다.** 난이도 값을 낮춰서 막으려 하면 임계값이 조금만 움직여도 다시 새어 나온다.
</callout>

입력은 감지된 **금융 의도 1개 + 관련 슬롯**이다. 한 발화에 업무가 여러 개 섞여 있으면 상류 의도 분류에서 이미 쪼개져 하나씩 들어온다. 해커톤 범위가 **국민은행 단일 은행**이라 은행을 별도 키로 두지 않는다.

### 4-2. `CHN-01` — 업무 단계 스키마

업무를 통짜로 보지 않고 **1개 이상의 단계**로 분해해 정의한다. 단계가 1개뿐인 업무(조회·송금 등)는 이 구조의 특수 사례일 뿐이다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>설명</td>
	</tr>
	<tr>
		<td>단계 ID · 단계명</td>
		<td>식별자</td>
	</tr>
	<tr>
		<td>선행조건</td>
		<td>이 단계가 시작되려면 먼저 완료돼야 하는 단계</td>
	</tr>
	<tr>
		<td>**필요 필드 목록**</td>
		<td>이 단계가 채워야 하는 named 값과 그 **타입**. 타입이 난이도와 위젯을 결정한다</td>
	</tr>
	<tr>
		<td>**필요 게이트 목록**</td>
		<td>단계 자체를 통과시키는 인증·확인 action (`SELF_AUTH` · `PHONE_VERIFY` · `CERT_AUTH` · `VIDEO_CALL` · `E_SIGNATURE`). 0개 이상</td>
	</tr>
	<tr>
		<td>실물 수령 방식</td>
		<td>`불필요` / `우편가능` / `본인직접수령필수`</td>
	</tr>
	<tr>
		<td>서류·날인 필요</td>
		<td>`불필요` / `비대면대체가능` / `실물서명필수`</td>
	</tr>
	<tr>
		<td>예상 소요시간</td>
		<td>지점에서 실제로 걸리는 시간(분). 예약 슬롯 칸 수 산정에 쓰인다</td>
	</tr>
	<tr>
		<td>단계별 채널 판정</td>
		<td>**아래 규칙으로 자동 도출** — 수동 태그가 아니다</td>
	</tr>
</table>

**필드와 게이트를 나누는 기준.** 필드는 임의의 이름을 가진 값(수취인, 금액, 지점)을 만들어내므로 필드명과 1:1로 짝지을 수 있다. 게이트는 고정된 목적(본인 확인 등)의 관문일 뿐 업무마다 다른 이름의 값을 만들지 않으므로 필드로 취급하지 않는다.

**모든 단계는 `ACTION_MASTER` 행을 하나씩 갖는다** — 단계에서 action으로 가는 참조는 비어 있을 수 없다. 그 단계가 화면을 요구하는지, 이음이 그 단계를 처리할 수 있는지는 전부 그 행의 값으로 갈린다.

- **필수 필드 0개** → 진입 화면 없이 곧바로 게이트·실행으로 간다. `FIN_01_INQUIRY_ACCOUNT` · `FIN_02_INQUIRY_CARD` · `FIN_03_INQUIRY_INSURANCE` · `FIN_07_REISSUE_APPLY` · `FIN_14_GUIDE`가 여기 해당한다.
- **`ACTION_MASTER.feasible = 'N'`** → 이음이 그 단계를 처리할 수 없다는 뜻이다. 서버는 그 action을 **클라이언트에 내려보내지 않고** 해당 단계를 방문 필요 단계 목록에 넣어 `VISIT-02` 초안 생성으로 넘긴다. `FIN_07_REISSUE_PICKUP`(실물 수령)과 `FIN_08_CONSULT_PRODUCT` · `FIN_09_CONSULT_LOAN` · `FIN_10_CONSULT_GENERAL`(상담 3종)이 여기 해당하고, 게이트 쪽의 `VIDEO_CALL` · `E_SIGNATURE`와 같은 패턴이다.

<callout icon="⚠️" color="yellow_bg">
	**방문 지점·일시는 어떤 단계의 필드 목록에도 들어가지 않는다.** 예약 생애주기(`VISIT-02` → `VISIT-04`)가 따로 처리한다. 그래서 `FR-S-FIN-07` 단계1의 필드 개수는 0이다.
</callout>

### 4-3. `CHN-01` — 단계별 채널 판정 규칙

**게이트 action의 이음 충족 가능 여부** (해커톤 기준)

<table header-row="true" fit-page-width="true">
	<tr>
		<td>게이트 action</td>
		<td>성격</td>
		<td>충족 가능</td>
		<td>난이도</td>
		<td>기본 소요(초)</td>
	</tr>
	<tr>
		<td>`SELF_AUTH`</td>
		<td>본인 확인 (PIN·생체)</td>
		<td>Y</td>
		<td>2</td>
		<td>15</td>
	</tr>
	<tr>
		<td>`PHONE_VERIFY`</td>
		<td>전화번호 소유 확인 (SMS)</td>
		<td>Y</td>
		<td>5</td>
		<td>60</td>
	</tr>
	<tr>
		<td>`PLACE_SEARCH`</td>
		<td>후보 목록에서 지점 선택 — 서버가 후보를 만들어야 한다</td>
		<td>Y</td>
		<td>0</td>
		<td>—</td>
	</tr>
	<tr>
		<td>`CERT_AUTH`</td>
		<td>외부 인증기관을 통한 강한 신원확인</td>
		<td>**N** — 요청 시 `PHONE_VERIFY`로 대체 실행</td>
		<td>8</td>
		<td>120</td>
	</tr>
	<tr>
		<td>`E_SIGNATURE`</td>
		<td>터치 기반 전자서명</td>
		<td>**N** — 미구현</td>
		<td>7</td>
		<td>40</td>
	</tr>
	<tr>
		<td>`VIDEO_CALL`</td>
		<td>화상통화 기반 신원확인</td>
		<td>**N** — 미구현</td>
		<td>9</td>
		<td>180</td>
	</tr>
</table>

`PLACE_SEARCH`의 난이도가 0인 것은 **이중 계산 방지**다 — 부담은 그 게이트가 가진 `choice` 필드(난이도 3)에서 이미 세어진다.

**판정 의사코드**

```python
호출_목록 = [필드.type for 필드 in 단계.필수_필드] + 단계.게이트_목록

if 서류_날인 == "실물서명필수":
    채널 = 대면
elif 실물_수령_방식 == "본인직접수령필수":
    채널 = 대면
elif any(충족가능여부(g) == N for g in 단계.게이트_목록):
    채널 = 대면    # 절차상 비대면이 가능해도, 이음이 그 게이트를 처리하지 못한다
else:
    채널 = 비대면
```

**판정 결과는 그 단계 action의 `ACTION_MASTER.feasible`과 같은 값이다** — 대면으로 판정된 단계의 action은 `feasible='N'`, 비대면 단계는 `Y`다. `N`인 action은 와이어에 나가지 않으므로 **앱은 대면 단계 자체를 볼 일이 없고**, 그 단계에 대해 받는 것은 `next{kind:"state", id:"VISIT_REQUIRED"}` 하나다.

**업무 전체 파생 필드**

<table header-row="true" fit-page-width="true">
	<tr>
		<td>파생 필드</td>
		<td>계산</td>
	</tr>
	<tr>
		<td>**전체 채널 판정**</td>
		<td>모든 단계 비대면 → `완전비대면` / 일부만 대면 → `혼합형` / 전부 대면 → `완전대면`</td>
	</tr>
	<tr>
		<td>**전체 난이도**</td>
		<td>`Σ(필수 필드 개수) + Σ(필수 필드 타입 난이도) + Σ(게이트 난이도)`</td>
	</tr>
	<tr>
		<td>**방문 필요 단계 목록**</td>
		<td>혼합형·완전대면일 때 채널이 대면인 단계만 추려 `VISIT-02`로 전달</td>
	</tr>
</table>

<callout icon="⚠️" color="yellow_bg">
	**규칙의 예외 — `FR-S-FIN-08~10`(상담 예약 3종).** "예약 접수" 단계 자체는 위 규칙상 **비대면 판정이 나오지만**, 뒤따르는 실제 상담이 이음의 업무 범위 밖(전문 상담원이 오프라인에서 수행)이라 **업무 전체를 `완전대면`으로 고정한다.**
	이건 규칙이 유도한 결과가 아니라 **서비스 범위의 설계 결정**이다. 구현에서는 판정 로직을 이 3개에 적용하지 않고 항상 `완전대면`을 그대로 반환한다. 세 업무의 단계 action(`FIN_08_CONSULT_PRODUCT` · `FIN_09_CONSULT_LOAN` · `FIN_10_CONSULT_GENERAL`)도 `feasible='N'`으로 두어 **와이어에 나가지 않게** 한다 — 사용자가 보는 것은 방문 패키지와 예약 화면뿐이다. 세 action이 들고 있는 상담 주제·희망 일시 필드는 화면에 뜨는 값이 아니라 **예약 초안을 만드는 입력**으로만 쓰인다.
</callout>

### 4-4. 난이도 — 필드 타입과 게이트 두 층

난이도는 **"시니어가 이 동작을 얼마나 부담스러워하는가"** 0\~10 스케일이다. **기술적 복잡도가 아니라 고령 사용자의 체감 부담**이 기준이라 개발 난이도와 순서가 다르다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드 타입</td>
		<td>난이도</td>
		<td>근거</td>
	</tr>
	<tr>
		<td>`text` `ref` `money` `date` `time` `datetime` `enum` `account_no`</td>
		<td>**1**</td>
		<td>값 하나를 넣는 최소 단위. 난이도 1의 기준점</td>
	</tr>
	<tr>
		<td>`place`</td>
		<td>**2**</td>
		<td>장소를 확정해야 한다</td>
	</tr>
	<tr>
		<td>`choice`</td>
		<td>**3**</td>
		<td>목록을 훑고 비교해 고르기 — 시니어에게 가장 부담되는 조작 유형</td>
	</tr>
</table>

**선택 필드는 세지 않는다** — 안 채워도 진행되는 값이 부담으로 잡히면 안 된다. 조회 업무의 계좌 필드(대표계좌 지정 시 생략)가 여기 해당한다.

**업무별 전체 난이도**

<table header-row="true" fit-page-width="true">
	<tr>
		<td>업무</td>
		<td>필수 필드</td>
		<td>게이트</td>
		<td>계산</td>
		<td>전체 난이도</td>
	</tr>
	<tr>
		<td>`FR-S-FIN-01~03` 조회</td>
		<td>`ref` 0\~1개</td>
		<td>(사전 게이트만)</td>
		<td>0 또는 1+1</td>
		<td>**0 또는 2**</td>
	</tr>
	<tr>
		<td>`FR-S-FIN-04` 송금</td>
		<td>`ref` + `money`</td>
		<td>`SELF_AUTH`</td>
		<td>2 + (1+1) + 2</td>
		<td>**6**</td>
	</tr>
	<tr>
		<td>`FR-S-FIN-05` 공과금 납부</td>
		<td>`ref` + `money`</td>
		<td>`SELF_AUTH`</td>
		<td>2 + (1+1) + 2</td>
		<td>**6**</td>
	</tr>
	<tr>
		<td>`FR-S-FIN-06` 자동이체</td>
		<td>`ref` + `money` + `enum`</td>
		<td>`SELF_AUTH`</td>
		<td>3 + (1+1+1) + 2</td>
		<td>**8**</td>
	</tr>
	<tr>
		<td>`FR-S-FIN-07` 통장 재발급 (단계1)</td>
		<td>없음</td>
		<td>`SELF_AUTH`</td>
		<td>0 + 0 + 2</td>
		<td>**2**</td>
	</tr>
	<tr>
		<td>`FR-S-FIN-11` 즐겨찾기</td>
		<td>`text` + `account_no`</td>
		<td>없음</td>
		<td>2 + (1+1) + 0</td>
		<td>**4**</td>
	</tr>
	<tr>
		<td>`FR-S-FIN-12` 대표 계좌</td>
		<td>`ref`</td>
		<td>없음</td>
		<td>1 + 1 + 0</td>
		<td>**2**</td>
	</tr>
	<tr>
		<td>`FR-S-FIN-13` 예약 취소</td>
		<td>`ref`</td>
		<td>없음</td>
		<td>1 + 1 + 0</td>
		<td>**2**</td>
	</tr>
	<tr>
		<td>`FR-S-FIN-08~10` 상담 예약</td>
		<td>`enum`·`ref` + `datetime`</td>
		<td>없음</td>
		<td>—</td>
		<td>**—** (완전대면 고정이라 계산 대상 아님)</td>
	</tr>
</table>

생활 일정 업무는 이 표에 없다 — **채널 판정도 점수 계산도 하지 않으므로** 난이도 자체가 정의되지 않는다.

### 4-5. `CHN-01` — 다단계 업무 트레이스: `FR-S-FIN-07` 통장 재발급

```plain text
통장 재발급
├── 단계1: 재발급 신청 (선행조건: 없음)
│     action: FIN_07_REISSUE_APPLY   feasible = Y
│     필요 필드: []  (0개 — 지점·일시는 예약 생애주기로)
│     필요 게이트: [SELF_AUTH]
│     실물수령: 불필요 / 서류·날인: 불필요
│     → 판정: 비대면  (게이트 SELF_AUTH 충족 가능 Y)
│     → 필드 0개라 진입 화면 없이 곧바로 S-EXEC-CONFIRM 시트
│     → 완료 시 receipt_number 발급
│
└── 단계2: 실물 수령 (선행조건: 단계1 완료)
      action: FIN_07_REISSUE_PICKUP   feasible = N
      필요 필드: [] / 필요 게이트: []  (신분증 대면 확인으로 대체)
      실물수령: 본인직접수령필수 → 판정: 대면  (규칙 2번째 분기)
      → feasible N이라 와이어에 안 나감. 서버가 VISIT-02로 넘긴다

→ 전체 채널 판정: 혼합형
→ 방문 필요 단계: [단계2. 실물 수령]
   → VISIT-02가 예약 초안을 자동 생성 → VISIT-03에 baseline으로 전달
```

**이 업무가 해커톤에서 2단계 구조가 실제로 구현되는 유일한 사례다.** 나머지 금융 업무는 1단계로 단순화되어 있어 다단계 분기 로직 자체는 이 업무로만 시연된다 — **시드가 틀리면 통합 지점이 통째로 막힌다.**

### 4-6. `CHN-01` — 실행 순서 원칙: 최대 선처리

1. 선행조건을 만족하는 한 **비대면 단계를 전부 먼저 실행한다.** 대면 단계는 항상 뒤로 미룬다.
2. 대면 단계에 도달하면 방문을 **패키지**로 만든다 — 앞 단계에서 발급된 접수번호, 준비물, 예상 소요시간, 방문 제안까지 한 번에 묶어 안내한다.
3. **"대면이 필요합니다"를 먼저 말하지 않는다** — 비대면 단계를 다 끝낸 뒤 "신청은 다 끝났고, 마지막으로 수령만 하시면 돼요"처럼 남은 부담을 최소로 체감하게 만드는 순서로 안내한다.

### 4-7. `CHN-02` — 개인화 오버레이

**적용 대상**: `CHN-01`에서 **비대면으로 판정된 단계에 한해서만** 적용한다. 대면으로 판정된 단계는 이미 개입 여지가 없으므로 오버레이를 거치지 않는다. 진입 조건은 4-1절과 같다 — 금융 도메인이고 실행할 단계가 있어야 한다.

**계산식**

```plain text
score = 기본점수(30)
      + 정적프로필(0~70)
      + 실시간신호(감점, 매 턴 누적)
      − 업무_난이도 × 1.5
      → 0~100으로 clamp

임계값 55:
  score >= 55  → 비대면 계속 진행
  score <  55  → S-CHANNEL-SWITCH-SUGGEST (조용히 전환 금지)
```

**기본점수 +30의 이유**: 신규 사용자가 0점에서 시작하면 첫 업무부터 대면으로 밀려난다. **"처음이라 데이터가 없다"가 "못한다"로 해석되지 않게 하는 하한**이다.

**정적 프로필 — 최대 70점**

<table header-row="true" fit-page-width="true">
	<tr>
		<td>요인</td>
		<td>배점</td>
		<td>산식</td>
		<td>소스</td>
	</tr>
	<tr>
		<td>과거 업무유형별 성공률</td>
		<td>0\~30</td>
		<td>`success_rate × 30`. **이력이 없으면 22**</td>
		<td>업무유형별 성공률 집계 (누적 이력)</td>
	</tr>
	<tr>
		<td>누적 이용 숙련도</td>
		<td>0\~30</td>
		<td>가입 경과일(30일 이상 = 8) + 총 완료 업무(20건 이상 = 12) + 최근 30일 빈도(10회 이상 = 10), 각각 비례 배분</td>
		<td>개인화 프로필 (누적 이력)</td>
	</tr>
	<tr>
		<td>최근 보호자 개입 이력</td>
		<td>0\~10</td>
		<td>최근 30일 0회 = 10 / 1회 = 5 / 2회 이상 = 0</td>
		<td>보호자 개입 로그</td>
	</tr>
</table>

<callout icon="🧪" color="gray_bg">
	**보호자 개입 요인은 해커톤에서 항상 만점(10)이다.** 보호자 기능이 스트레치라 데이터가 쌓일 경로 자체가 없다. 요인을 빼면 만점이 90이 되어 다른 배점을 다시 잡아야 하므로 **"개입 없음 = 10점"으로 고정해두고 구조만 유지한다.**
	발표에서 이 항목을 언급하면 "그 데이터가 어디서 오냐"는 질문을 받는다 — 언급하지 않거나 **실 서비스 확장 요인**으로만 소개한다.
</callout>

**실시간 세션 신호 — 감점, 매 턴 갱신**

<table header-row="true" fit-page-width="true">
	<tr>
		<td>신호</td>
		<td>감점</td>
		<td>판정 주체</td>
	</tr>
	<tr>
		<td>재시도·재확인 1회</td>
		<td>**−6**</td>
		<td>**클라이언트**가 세어 `stt_meta.retry_count`로 보고 (진입 발화) / **서버**가 같은 필드의 반복 갱신을 세어 판정 (업무 진행 중)</td>
	</tr>
	<tr>
		<td>혼란 표현 1회 ("모르겠어", "이게 뭐야")</td>
		<td>**−8**</td>
		<td>서버 — 발화 텍스트 판정</td>
	</tr>
	<tr>
		<td>도움 요청 1회</td>
		<td>**−8**</td>
		<td>대기 중에는 발화 판정, **업무 중에는 "잘 모르겠어요" 버튼** — 분류 오류가 없다</td>
	</tr>
</table>

**업무 난이도 감점**: 전체 난이도 `× 1.5`. 송금이면 `6 × 1.5 = −9`.

<callout icon="💡" color="blue_bg">
	**재시도 신호의 두 출처.**
	**진입 발화** — 서버가 오디오를 보지 못하므로 인식 실패 판정을 대신할 수 없다. 클라이언트 보고값을 그대로 믿는다. **점수를 조작해도 얻을 이득이 없는**(오히려 대면으로 전환될 뿐인) 값이라 신뢰해도 무방하다.
	**업무 진행 중** — 마이크가 닫혀 있어 인식 재시도가 발생하지 않는다. 대신 **같은 필드가 반복 갱신되는 것**이 같은 의미의 신호다. 값을 넣었다 지웠다 하는 사용자는 헤매고 있는 것이다. 서버가 어차피 받는 `PATCH` 요청에서 세므로 **새 API도 새 필드도 필요 없다.**
</callout>

**계산 시점**

1. **대화 시작 시점** — 정적 프로필만으로 초기 점수를 산출한다.
2. **진행 중 매 턴** — 실시간 신호가 쌓일 때마다 재계산한다. 한 업무를 진행하는 도중에도 점수가 임계값 아래로 떨어지면 그 시점에 전환이 제안될 수 있다. **`CHN-02`는 업무 도중 상태가 바뀔 수 있는 유일한 판정 레이어다.**

실시간 신호 카운트는 **세션 인메모리**에 둔다. 세션이 끝나면 폐기하고 **정적 프로필로 승격하지 않는다.** 다만 잡담 중의 재시도가 같은 세션의 다음 금융 업무 점수를 깎는 것은 **의도된 동작**이다 — 같은 세션 안에서 사용자가 계속 힘들어하고 있다는 신호이므로.

**임계값 미만일 때**

- **조용히 대면으로 전환하지 않는다.** 반드시 `S-CHANNEL-SWITCH-SUGGEST`로 먼저 확인한다.
- 전환 이유를 **사용자 능력이 아니라 업무 난이도로** 서술한다. 응답 `data`에 사유 필드 자체를 만들지 않는다 — 이유를 내려보내면 클라이언트가 화면에 그릴 유혹이 생긴다.
- 사용자가 "계속 해보기"를 고르면 **같은 업무 인스턴스 안에서는 다시 제안하지 않는다.** 플래그를 인스턴스 단위로 세션에 둔다.

### 4-8. `CHN-02` — 페르소나별 시작 점수

정적 프로필은 시연용 페르소나 3명으로 하드코딩하고, 실시간 세션 신호는 실제로 동작시킨다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td></td>
		<td>A — 박정순</td>
		<td>B — 김순자</td>
		<td>C — 이말녀</td>
	</tr>
	<tr>
		<td>전화번호 (시드)</td>
		<td>`01011110001`</td>
		<td>`01011110002`</td>
		<td>`01011110003`</td>
	</tr>
	<tr>
		<td>가입 경과</td>
		<td>180일 전</td>
		<td>60일 전</td>
		<td>3일 전</td>
	</tr>
	<tr>
		<td>총 완료 업무</td>
		<td>42</td>
		<td>9</td>
		<td>0</td>
	</tr>
	<tr>
		<td>최근 30일 빈도</td>
		<td>14</td>
		<td>4</td>
		<td>1</td>
	</tr>
	<tr>
		<td>송금 성공률</td>
		<td>0.90</td>
		<td>0.60</td>
		<td>이력 없음 → 22점</td>
	</tr>
	<tr>
		<td>기본점수</td>
		<td>30</td>
		<td>30</td>
		<td>30</td>
	</tr>
	<tr>
		<td>정적 프로필 (성공률 + 숙련도 + 보호자)</td>
		<td>27 + 28 + 10 = **65**</td>
		<td>18 + 12 + 10 = **40**</td>
		<td>22 + 5 + 10 = **37**</td>
	</tr>
	<tr>
		<td>난이도 감점 (송금 6 × 1.5)</td>
		<td>−9</td>
		<td>−9</td>
		<td>−9</td>
	</tr>
	<tr>
		<td>**송금 시작 점수**</td>
		<td>**86**</td>
		<td>**61**</td>
		<td>**58**</td>
	</tr>
	<tr>
		<td>+ 재시도 1회 (−6)</td>
		<td>80</td>
		<td>55</td>
		<td>**52 → 전환 제안**</td>
	</tr>
	<tr>
		<td>+ 혼란 표현 1회 (−8)</td>
		<td>72 (계속)</td>
		<td>**47 → 전환 제안**</td>
		<td>44</td>
	</tr>
	<tr>
		<td>쓰이는 데모</td>
		<td>시나리오 2·3·4·5</td>
		<td>**3-B (대면 전환)**</td>
		<td>예비</td>
	</tr>
</table>

<callout icon="⚠️" color="yellow_bg">
	**이 값들은 단위 테스트로 고정한다.** 페르소나 3명이 각각 **86 / 61 / 58**이 나오는지, B가 "재시도 1 + 혼란 1"에서 **47**로 떨어지는지 확인한다. **시나리오 3-B가 이 값에 의존하므로 시드 값이 어긋나면 데모가 안 된다.**
	난이도 가중치나 임계값을 고치면 이 표부터 다시 검산해야 한다 — B가 2\~3턴 안에 47점에 도달하는지가 판단 기준이다.
</callout>

### 4-9. `CHN-03` — 진행 상태 추적

**상태가 두 층위다.**

<table header-row="true" fit-page-width="true">
	<tr>
		<td>층위</td>
		<td>값</td>
		<td>왜 필요한가</td>
	</tr>
	<tr>
		<td>**업무 단위**</td>
		<td>`in_progress` / `completed` / `failed` / `abandoned`</td>
		<td>단계 상태만으로는 "이 업무가 끝났는지"를 알 수 없다. 성공률 계산의 소스</td>
	</tr>
	<tr>
		<td>**단계 단위**</td>
		<td>`pending` / `completed` / `failed`</td>
		<td>"신청 완료, 수령 대기" 같은 부분 완료 상태를 표현</td>
	</tr>
</table>

이 밖에 현재 대기 중인 단계와, **대면 단계 하나에 붙는 예약 정보**를 함께 추적한다 — 예약은 업무 전체가 아니라 단계에 붙는다.

<callout icon="⚠️" color="yellow_bg">
	**단계 진행 row는 인스턴스 생성 시 전 단계를 미리 `pending`으로 만든다.** 도달할 때 만들면 `S-RESERVATION-LIST`의 "예약 미정"을 조회할 수 없다 — row 자체가 없기 때문이다. 단계가 최대 2개라 비용도 없다.
</callout>

**정상 경로 — 두 층이다.**

```plain text
(가) 필드 채우기 — 앱 주도, 서버 검증
1. 서버 → 앱 : next{kind:"action", id:"FIN_04_TRANSFER"} + 필드 현황(프리필 포함)
2. 앱        : 그 업무의 전용 진입 화면 표시. 빈 필드를 사용자가 채움
3. 앱  → 서버: PATCH /actions/{action_progress_id}/fields
4. 서버      : 값 검증 → 필드 값 갱신 → 남은 필드 반환

(나) 게이트 — 서버 주도
5. 필드가 다 차면 그 단계가 요구하는 게이트를 확인
6. 서버 → 앱 : next{kind:"action", id:"SELF_AUTH", data:{...}}   ← 형태가 1번과 같다
7. 앱        : 그 ID에 대응하는 화면·동작 수행
8. 앱  → 서버: POST /actions/{action_progress_id}/complete
9. 서버      : 검증 → 호출 기록 → 단계 row completed → 다음 단계로
```

**서버는 화면 ID를 한 번도 말하지 않는다.** 1번과 6번이 주는 것은 action ID이고, 그것을 어느 화면으로 여느냐는 앱이 정한다.

**실패 · 취소 · 타임아웃 전이표**

<table header-row="true" fit-page-width="true">
	<tr>
		<td>상황</td>
		<td>처리</td>
		<td>단계 상태</td>
		<td>업무 상태</td>
	</tr>
	<tr>
		<td>`PHONE_VERIFY` 인증번호 오류</td>
		<td>재시도 **무제한**</td>
		<td>`pending` 유지</td>
		<td>`in_progress`</td>
	</tr>
	<tr>
		<td>`SELF_AUTH` PIN 오류</td>
		<td>재시도 **무제한** — 잠금 정책 없음</td>
		<td>`pending` 유지</td>
		<td>`in_progress`</td>
	</tr>
	<tr>
		<td>필드 값을 못 알아들음</td>
		<td>무제한, **연속 3회** 실패 시 터치 입력 안내</td>
		<td>`pending` 유지</td>
		<td>`in_progress`</td>
	</tr>
	<tr>
		<td>서버·외부 API 오류로 단계 진행 불가</td>
		<td>단계만 실패, 업무는 유지 → 다음 턴에 재개 가능</td>
		<td>`failed`</td>
		<td>`in_progress`</td>
	</tr>
	<tr>
		<td>사용자가 "그만할래" 명시적 중단</td>
		<td>**이미 완료된 것(접수번호 등)은 되돌리지 않고 안내만** 한다</td>
		<td>남은 단계 `pending` 그대로</td>
		<td>**`abandoned`**</td>
	</tr>
	<tr>
		<td>응답 없이 세션 유휴 타임아웃 (30분)</td>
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

<callout icon="💡" color="blue_bg">
	**`failed`와 `abandoned`를 나눈 이유**: 성공률 분모에 `completed`와 `failed`만 넣고 **`abandoned`는 제외한다.** 시스템이 막은 것과 사용자가 그만둔 것을 같이 세면 안 된다.
	**대면 단계의 완료 정의**: 실물 수령·상담은 이음이 완료를 알 수 없다 — 기관 담당자 계정이 없어 완료를 찍을 주체가 없다. **예약이 확정되는 시점에 그 단계를 `completed`로 처리하고 실제 방문 여부는 추적하지 않는다.** 그렇게 하지 않으면 모든 대면 업무가 영원히 `in_progress`로 쌓여 성공률이 오염된다.
	**인증 실패는 단계 상태를 바꾸지 않는다** — `pending` 그대로 두고 재시도를 받는다.
</callout>

---
## 5. 방문 최적화

방문 최적화는 세 단계로 나뉜다. **`VISIT-02`가 초안을 만들고, `VISIT-03`이 그 초안을 더 나은 후보로 갱신할지만 판단하고, `VISIT-04`에서 사용자가 신청했을 때 비로소 예약이 생성되고 슬롯이 차감된다.**

<callout icon="⚠️" color="yellow_bg">
	**`VISIT-02`와 `VISIT-03`은 어떤 경우에도 예약을 만들거나 슬롯을 차감하지 않는다.** 확정은 전부 `VISIT-04`의 몫이다. `available_count` 증감이 **확정과 취소 두 지점에서만** 일어나므로 동시성 처리도 그 한 곳만 보면 된다.
</callout>

### 5-1. `VISIT-02` — 예약 초안 자동 생성

**진입 조건**: `CHN-01`이 산출한 "방문 필요 단계 목록"이 1개 이상일 때.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>항목</td>
		<td>규칙</td>
	</tr>
	<tr>
		<td>지점</td>
		<td>사용자 **거주지 좌표**에서 가장 가까운 지점 1개</td>
	</tr>
	<tr>
		<td>일시</td>
		<td>그 지점에서 **필요 슬롯 칸 수(N)만큼 연속으로 빈 가장 이른 시작 슬롯**. 업무에 희망일시 필드가 있으면(상담 예약) 그 일시에 가장 가까운 가용 슬롯</td>
	</tr>
	<tr>
		<td>슬롯 차감</td>
		<td>**하지 않는다** — 초안은 예약이 아니다</td>
	</tr>
	<tr>
		<td>수명</td>
		<td>**세션 범위.** `VISIT-04`에서 신청하지 않고 이탈하면 폐기</td>
	</tr>
	<tr>
		<td>저장 위치</td>
		<td>**세션 인메모리 객체**의 초안 필드 — 관계형 row가 없다</td>
	</tr>
	<tr>
		<td>실패 시</td>
		<td>거주지 미등록·전 지점 만석 → 초안 없이 진행하고 `draft_ready: false`</td>
	</tr>
</table>

```json
// 세션 객체 안의 reservation_draft
{
  "task_instance_id": "...",
  "step_progress_id": "...",   // 어느 대면 단계에 대한 예약인지
  "org_id": "...", "slot_id": "...",
  "visit_datetime": "...",
  "source": "auto_nearest | visit03_optimized | user_selected",
  "optimization_reason": "string | null",   // source=visit03_optimized일 때만
  "time_estimated": true|false,             // '마지막 가용 슬롯'으로 추정했는지
  "created_at": "..."
}
```

<callout icon="💡" color="blue_bg">
	**`source`가 세 값인 이유**: 화면이 (a) 제안 이유를 보여줄지 (b) 추정 시각 경고를 띄울지 (c) **사용자가 이미 직접 고른 값을 덮어쓰지 않을지**를 이 값으로 판단한다.
	**`user_selected` 초안은 `VISIT-03`이 다시 돌아도 덮어쓰지 않는다** — 사용자가 명시적으로 고른 값을 시스템이 되돌리면 안 된다.
</callout>

**슬롯 구성**

<table header-row="true" fit-page-width="true">
	<tr>
		<td>항목</td>
		<td>값</td>
	</tr>
	<tr>
		<td>슬롯 단위</td>
		<td>**30분**</td>
	</tr>
	<tr>
		<td>슬롯당 수용 인원</td>
		<td>**2명**</td>
	</tr>
	<tr>
		<td>영업 요일·시간</td>
		<td>**월\~금 09:00\~16:00** (점심 12:00\~13:00 제외)</td>
	</tr>
	<tr>
		<td>하루 슬롯 수</td>
		<td>**12칸**</td>
	</tr>
	<tr>
		<td>슬롯 사전 생성 범위</td>
		<td>배치가 매일 새벽 **향후 4주치** 생성 (수기로 넣지 않는다)</td>
	</tr>
</table>

**대면 단계별 소요시간과 필요 슬롯 칸**

<table header-row="true" fit-page-width="true">
	<tr>
		<td>대면 단계</td>
		<td>예상 소요시간</td>
		<td>필요 슬롯 칸(N)</td>
	</tr>
	<tr>
		<td>`FR-S-FIN-07` 단계2 — 통장 실물 수령</td>
		<td>10분</td>
		<td>1</td>
	</tr>
	<tr>
		<td>`FR-S-FIN-08` — 예금만기·상속신탁 상담</td>
		<td>30분</td>
		<td>1</td>
	</tr>
	<tr>
		<td>`FR-S-FIN-09` — 대출 상담</td>
		<td>45분</td>
		<td>**2**</td>
	</tr>
	<tr>
		<td>`FR-S-FIN-10` — 신규 보험 가입 상담</td>
		<td>30분</td>
		<td>1</td>
	</tr>
</table>

<callout icon="⚠️" color="yellow_bg">
	**슬롯 가용성 판단은 항상 "필요 칸 수(N)만큼 연속"이 기준이다.** N이 1보다 큰 업무는 시작 슬롯 하나의 가용 인원만 봐서는 안 된다.
	```plain text
	가용 ⟺ 그 날 시작 슬롯부터 N개가 존재하고
	       AND 앞 슬롯의 종료 시각 == 뒤 슬롯의 시작 시각 (연속, 끊김 없음)
	       AND N개 전부 available_count > 0
	```
	슬롯은 애초에 영업시간·점심시간을 제외한 구간에만 생성되므로 **연속성 검사 하나로 점심시간·영업종료를 걸치는 조합이 자동으로 빠진다** — 11:45 시작 45분 상담은 12:00\~12:30 칸이 아예 없어서 탈락하고, 15:30 시작 45분 상담은 16:00\~16:30 칸이 그 날 생성되지 않아 역시 탈락한다.
	**이 판단은 한 곳에서만 구현하고 세 지점이 전부 그것을 호출한다** — 초안 자동 생성, 최적화 후보 탐색, 초안의 슬롯 직접 변경. 로직이 갈라지면 한쪽만 고치고 잊는 사고가 난다.
</callout>

### 5-2. `VISIT-03` — 일정 최적화 4단계

<table header-row="true" fit-page-width="true">
	<tr>
		<td>단계</td>
		<td>하는 일</td>
		<td>필요 데이터</td>
	</tr>
	<tr>
		<td>①</td>
		<td>같은 날 등록된 **다른 장소 방문 일정** 조회</td>
		<td>좌표가 확정된 생활 일정</td>
	</tr>
	<tr>
		<td>②</td>
		<td>대면 단계의 예약 지점과 그 일정 장소 사이 **거리 계산**</td>
		<td>각 장소의 좌표</td>
	</tr>
	<tr>
		<td>③</td>
		<td>그 일정 장소 **근처에 등록된 지점**이 있는지 확인</td>
		<td>지점·장소 마스터 데이터</td>
	</tr>
	<tr>
		<td>④</td>
		<td>그 지점에 방문 시각 근처 **예약 가능 슬롯**이 있는지 (연속 N칸 기준)</td>
		<td>슬롯 가용 인원 카운터</td>
	</tr>
</table>

**⑤ 위치와 시간이 모두 맞을 때만 제안한다. 하나라도 안 맞으면 원래 지점·일정을 유지한다.** 이 "이중 확인"이 방문 최적화의 핵심이다.

```python
if 방문_필요_단계_있음:
    초안 = VISIT_02_예약초안_생성()                # 슬롯 차감 없음
    다른_일정 = 같은_날_다른_장소_일정_조회()      # ①
    if not 다른_일정:
        return 초안                                 # 그대로 ⑤로

    제안_후보 = []
    for 일정 in 다른_일정:
        거리 = haversine(초안.지점, 일정.장소)      # ②
        후보_지점들 = 일정.장소_반경_1.5km_내_지점() # ③
        for 지점 in 후보_지점들:
            if 일정.event_time is not None:
                기준_시각, 시각_추정 = 일정.event_time, False
            else:
                기준_시각 = 지점.해당일_마지막_가용_슬롯_시각   # 늦은 시간으로 추정
                시각_추정 = True
            슬롯 = 예약_가능_슬롯_조회(지점, 기준_시각,
                                       소요시간=단계.예상소요시간)   # ④ 연속 N칸
            if 슬롯:
                제안_후보.추가(지점, 슬롯, 일정, 시각_추정)

    if 제안_후보:
        최선 = 최선_선택(제안_후보)      # 아래 정렬 기준
        초안.갱신(최선)                   # 예약 생성 아님 — 초안만 바뀐다
        return 초안(source="visit03_optimized", 제안이유·시각추정 포함)
    return 초안
```

**임계값과 정렬 기준**

<table header-row="true" fit-page-width="true">
	<tr>
		<td>항목</td>
		<td>값</td>
		<td>근거</td>
	</tr>
	<tr>
		<td>**"같은 날"의 기준**</td>
		<td>당일 00:00\~23:59 **+ 두 방문 예정 시각 간격 4시간 이내**</td>
		<td>자정 기준만 쓰면 "오전 9시 병원, 오후 5시 은행"도 묶여 "가는 길에"라는 명분이 사라진다</td>
	</tr>
	<tr>
		<td>**"가까운 지점"의 거리 임계값**</td>
		<td>다른 일정 장소로부터 **반경 1.5km**</td>
		<td>도보·짧은 이동으로 이어붙일 수 있는 범위</td>
	</tr>
	<tr>
		<td>**제안 조건**</td>
		<td>후보 지점이 다른 일정 장소에 **현재 초안 지점보다 가까울 때만**</td>
		<td>더 나아지지 않는 변경은 제안 자체를 하지 않는다</td>
	</tr>
	<tr>
		<td>**"해당일 마지막 가용 슬롯"**</td>
		<td>영업 종료 **30분 전까지**의 슬롯 중 가장 늦은 것 (16:00 마감이면 15:30 시작 슬롯)</td>
		<td>마감 직전 슬롯은 실제 처리가 어렵다</td>
	</tr>
	<tr>
		<td>**후보가 여러 개일 때 "최선"**</td>
		<td>① 다른 일정 장소로부터 **거리 가까운 순** → ② 다른 일정 **시각과 간격 짧은 순** → ③ 지점 ID 오름차순</td>
		<td>거리가 "가는 길에"의 본질</td>
	</tr>
	<tr>
		<td>**거리 계산 방식**</td>
		<td>**Haversine 직선거리**</td>
		<td>해커톤 범위. 실 서비스는 이동시간 기반으로 교체</td>
	</tr>
</table>

**시각이 없는 일정의 처리.** 생활 일정은 날짜(`event_date`)를 반드시 갖지만 시각(`event_time`)은 비어 있을 수 있고, **이 `null`이 이 분기의 전제다.** 등록은 장소만 확정하면 되고 시각을 필수로 요구하지 않는다 — 등록 시점에 캐묻지 않기로 했기 때문이다("화요일에 병원 좀 가야겠어"도 날짜만 있고 시각이 없다). 시각이 없으면 **그 지점의 해당일 마지막 가용 슬롯**을 기준으로 쓴다. 모르는 시각과 겹칠 위험을 줄이는 방향으로 최대한 늦게 추천하는 것이다. **이 값은 추정치이므로 그대로 실행하지 않고**, `time_estimated: true`를 실어 `S-RESERVATION-DETAIL`에서 사용자가 직접 수정할 수 있게 한다.

**실패·예외 — 전부 "초안 그대로 ⑤로"**

- 다른 방문 일정이 아예 없음 → ①에서 조기 종료
- 다른 일정에 시각이 없음 → **후보에서 제외하지 않고** 추정 규칙을 적용해 계속 진행
- 근처 지점이 없음 / 그 시간대 슬롯이 없음 → 초안 그대로
- **초안 생성 자체가 실패** (거주지 미등록, 전 지점 만석) → 초안 없이 ⑤로 넘어가고 `draft_ready: false`. 사용자가 지점을 직접 고르는 경로만 남는다

<callout icon="💡" color="blue_bg">
	**어느 분기로 끝나든 ⑤로 간다.** "제안이 있을 때만 사용자에게 묻는다"가 아니라 **"제안이 있으면 초안이 더 나은 값으로 바뀐 채로 보인다"**는 차이다. 제안이 없다고 해서 시스템이 조용히 예약을 확정해버리는 경로는 없다.
</callout>

### 5-3. `VISIT-04` — 사용자 확정

**슬롯이 움직이는 유일한 지점이다.**

```plain text
VISIT-02  초안 생성   → 세션 객체        예약 row 없음, 슬롯 차감 없음
VISIT-03  초안 갱신   → 세션 객체 갱신    예약 row 없음, 슬롯 차감 없음
VISIT-04  신청 확정   → RESERVATION insert   슬롯 N칸 가용 인원 1 차감  ← 유일한 차감
FIN-13    취소        → status = cancelled   그 예약이 점유한 N칸 전부 1 복원
```

확정 트랜잭션은 이 순서로 돈다.

```plain text
POST /reservations { step_progress_id, org_id, slot_id }   # slot_id = 시작 슬롯
  → 트랜잭션 시작
  → N = 그 업무의 필요 슬롯 칸 수
  → slot_id부터 같은 지점·같은 날짜 안에서 N개 연속 슬롯 재조회·재검증
     → 연속 N칸을 못 채우면 409 + 초안을 다음 가용 시작 슬롯으로 갱신
  → N칸 전부에 available_count 차감 (available_count > 0 조건)
     → 영향받은 행 수가 N과 다르면 트랜잭션 롤백 + 409 SLOT_UNAVAILABLE
  → RESERVATION insert (최적화 여부·제안 이유·방문 일시 포함)
  → 점유 슬롯 N행 insert
  → 대면 단계를 completed로 (★ 대면 단계의 완료 정의)
  → 남은 단계가 없으면 업무도 completed
  → 세션의 초안 비움
  → 트랜잭션 커밋
  → (스트레치) 등록된 보호자에게 SMS
  → 대화 응답 생성 → 202
```

**확정 시점에 같은 조건을 트랜잭션 안에서 다시 검증한다** — 앞선 조회는 확정 전 시점 기준이라 그 사이 다른 요청이 끼어들 수 있다. **N칸 중 일부만 차감된 채 반쯤 확정되는 상태를 만들지 않는다.**

**멱등성**: 같은 `step_progress_id`로 재요청하면 **기존 예약으로 대화 응답을 재생성한다** — 중복 예약을 만들지 않는다. 취소는 상태를 먼저 확인해, 이미 취소·완료된 예약이면 `409 RESERVATION_ALREADY_CANCELLED`로 거절한다 — **슬롯 복원이 두 번 일어나지 않게** 하는 장치다.

### 5-4. `409 SLOT_UNAVAILABLE` 이후의 흐름

```mermaid
flowchart TD
    A["S-RESERVATION-DETAIL — 이대로 예약 신청"] --> B["POST /reservations"]
    B --> C{"연속 N칸이 전부 비어 있나?"}
    C -->|예| D["슬롯 N칸 차감 · 예약 생성 · 대면 단계 completed"]
    D --> E["'네, ○○지점 9월 15일 오후 3시 반으로 예약했어요'<br>→ S-HOME-SENIOR"]
    C -->|아니오| F["트랜잭션 롤백 · 409 SLOT_UNAVAILABLE<br>서버가 초안을 다음 가용 시작 슬롯으로 갱신해 둔다"]
    F --> G["앱: GET /reservations/draft 재조회"]
    G --> H["'방금 그 시간이 찼네요. 바로 다음 시간은 어떠세요?'<br>→ S-RESERVATION-DETAIL 재표시"]
    H --> A
```

**조용히 다른 시각으로 예약하지 않는다.** 서버가 다음 슬롯을 준비해 두더라도 확정은 사용자가 다시 눌러야 일어난다.

### 5-5. 예약 생애주기

```mermaid
stateDiagram-v2
    state "초안 없음" as None
    state "초안 · auto_nearest" as D1
    state "초안 · visit03_optimized" as D2
    state "초안 · user_selected" as D3
    state "예약 완료 · reserved" as R
    state "예약 취소 · cancelled" as C
    state "예약 미정 · pending_visit" as P
    [*] --> None
    None --> D1 : VISIT-02 초안 생성 · 슬롯 차감 없음
    None --> P : 초안 생성 실패 · draft_ready false
    D1 --> D2 : VISIT-03 · 더 가까운 후보 발견
    D1 --> D3 : 사용자가 지점 또는 시각 변경
    D2 --> D3 : 사용자가 지점 또는 시각 변경
    D3 --> D3 : VISIT-03이 다시 돌아도 덮어쓰지 않는다
    D1 --> R : VISIT-04 신청 · 슬롯 N칸 차감
    D2 --> R : VISIT-04 신청 · 슬롯 N칸 차감
    D3 --> R : VISIT-04 신청 · 슬롯 N칸 차감
    D1 --> P : 신청하지 않고 이탈 · 초안 폐기
    D2 --> P : 신청하지 않고 이탈 · 초안 폐기
    D3 --> P : 신청하지 않고 이탈 · 초안 폐기
    P --> D1 : S-RESERVATION-LIST에서 다시 시작
    R --> C : FIN-13 취소 · 슬롯 N칸 복원
    C --> [*]
```

---
## 6. 설계 근거

<callout icon="💡" color="blue_bg">
	**화면을 한 번씩만 정의하고, 흐름은 화면 ID만 참조한다.**
	플로우 단계마다 화면을 통째로 설명하면 같은 화면이 여러 흐름에 등장할 때마다 설명이 중복되고, 고칠 때 한쪽만 고치고 잊는다. 그래서 화면 정의를 한곳에 모으고 흐름 문서는 ID만 부른다. 화면 전환이 있는 흐름은 **각 화면의 "액션 → 결과"가 이미 그 역할을 하므로** 도메인별 플로우 문서를 따로 만들지 않았고, 화면이 전혀 없는 순수 판정 로직만 따로 다룬다.
</callout>

<callout icon="💡" color="blue_bg">
	**음성이 기본, 화면은 확인·수정용 — 그래서 "등록 화면"이 없다.**
	일정 등록·수정은 음성 대화로 끝나는 동작이라 전용 등록 화면이 필요 없다. 다만 "말한 대로 저장됐는지"를 눈으로 확인하고 고칠 수단은 필요하므로, 등록 화면 대신 **결과 확인·수정 화면**만 둔다. 시각·장소처럼 잘못 인식되기 쉬운 값은 **등록 시점에 눈으로 볼 수단이 없으면 틀린 채로 저장되고 나중에 고쳐야 한다** — 그래서 등록도 진입 화면을 거치되, 화면은 값을 보여줄 뿐 "응" 한 마디로 제출된다.
</callout>

<callout icon="💡" color="blue_bg">
	**지점·슬롯은 시스템이 제안하고 확정은 사용자가 한다.**
	시스템이 초안을 만들어 두고 사용자가 그것을 확인·수정·신청하는 순서라, **확정은 마지막에 단 한 번 일어난다.** 사용자가 먼저 지점을 골라 확정하고 시스템이 나중에 더 나은 후보를 제안하는 순서였다면 확정이 두 번 일어나고, **방금 한 선택을 곧바로 뒤집자고 제안하는** 모양이 된다. 확정이 한 번뿐이므로 슬롯 복원·재차감 경로가 필요 없고, 제안·수정·확정이 `S-RESERVATION-DETAIL` 하나에 모인다. 동시성 처리도 확정 지점 한 곳만 보면 된다.
</callout>

<callout icon="💡" color="blue_bg">
	**등록 시점에도, 계산 도중에도 되묻지 않는다.**
	방문 최적화 ④단계는 다른 일정의 시각이 있어야 계산되는데, 생활 일정 등록은 시각을 필수로 요구하지 않는다. 등록할 때마다 "몇 시에 가세요?"를 캐물으면 방문 최적화와 무관한 모든 일정이 번거로워지고, 계산 도중에 되물으면 "화면 없는 순수 계산"이라는 전제가 깨진다. 그래서 **없으면 마지막 가용 슬롯으로 추정해 계산을 그대로 진행하고, 추정치임을 밝힌 채 확인 화면에서 사용자가 고치게** 했다 — 이미 존재하는 확인 절차에 수정 기능만 얹으면 되므로 새 화면이 필요 없다.
</callout>

<callout icon="💡" color="blue_bg">
	**계좌 연동은 건너뛸 수 없고, 동의는 두 항목으로 나눈다.**
	계좌 연동 없이는 사실상 모든 금융 기능을 쓸 수 없으므로 "나중에 하기"를 만들면 아무것도 못 하는 홈 화면에 사용자를 남기게 된다. 동의를 하나로 뭉치지 않는 것은 **"조회만 되는 줄 알았는데 돈이 나갔다"**고 느끼지 않게 하려는 것이고, 이것이 실행 전 확인 원칙의 취지다. 자세한 인증·동의 규칙은 <mention-page url="https://app.notion.com/p/3d421aaa2bcb814eabbdc91b315ccb5d">3. 정책 (인증·확인·대화 안전)</mention-page>에 있다.
</callout>

<callout icon="💡" color="blue_bg">
	**전환 이유는 사용자 능력이 아니라 업무 난이도로 말한다.**
	`CHN-02`는 점수가 낮아서 전환을 제안하지만, 그 이유를 사용자에게 그대로 설명하면 안 된다. 그래서 응답에 사유 필드 자체를 만들지 않았고, 문구는 서버가 만든 고정 템플릿만 쓴다. 실제 문구와 금지 표현은 <mention-page url="https://app.notion.com/p/3d421aaa2bcb8191877bc54189000726">5. 대화 설계 (VUI)</mention-page>에서 다룬다.
</callout>

<callout icon="💡" color="blue_bg">
	**"고르기"는 "말하기"보다 부담이 크다 — 그래서 진입 화면은 폼이 아니다.**
	난이도 스케일에서 목록을 훑고 고르는 조작(3)이 값 하나를 말하는 것(1)보다 부담이 크다. 그래서 진입 화면은 **대부분 이미 채워진 값을 확인하는 화면**이어야 하고, 빈 입력란이 늘어선 신청서로 보이면 안 된다. 마이크를 닫아 값 채우는 수단이 화면으로 좁아지는 비용은 감수하되, **막힌 사용자를 가두는 것은 감수하지 않는다** — "잘 모르겠어요" 버튼이 그 대가다.
</callout>

---

## 7. 아직 정해지지 않은 것

<table header-row="true" fit-page-width="true">
	<tr>
		<td>항목</td>
		<td>현재 상태</td>
	</tr>
	<tr>
		<td>**보호자 관리 화면**</td>
		<td>보호자 기능이 **스트레치 티어**라 이번 범위 밖이다. `S-SETTINGS`에 **항목 자리만** 두고 화면을 정의하지 않았다 — 지금 정의하면 참조만 있고 정의가 없는 화면이 된다. 스트레치를 실제로 착수할 때 진입점을 붙인다</td>
	</tr>
	<tr>
		<td>**대화 화면의 표현 방식**</td>
		<td>말풍선으로 갈지 큰 글씨 한 문장으로 갈지 **디자인 판단이 남아 있다**</td>
	</tr>
	<tr>
		<td>**`CHN-02`의 보호자 개입 요인**</td>
		<td>데이터가 쌓일 경로가 없어 해커톤에서는 **항상 만점(10) 고정**이다. 구조만 유지하고 실 서비스 확장 요인으로 남긴다</td>
	</tr>
	<tr>
		<td>**`CERT_AUTH` 대체 실행이 채널 판정에 미치는 영향**</td>
		<td>판정 규칙을 문자 그대로 적용하면 `CERT_AUTH`를 호출하는 단계가 (실제로는 `PHONE_VERIFY`로 대체돼 비대면 처리가 가능함에도) **대면으로 오판정**된다. **현재 해커톤 범위의 금융 단계 중 `CERT_AUTH`를 호출하는 단계가 없어 지금 막히는 문제는 아니다**(계좌 연동은 단계 모델 밖의 온보딩 절차다). 실 서비스 확장 시 재검토</td>
	</tr>
	<tr>
		<td>**한 업무에 대면 단계가 2개 이상인 경우**</td>
		<td>같은 방문에 묶어 처리할지 미정. **현재 금융 업무 범위에는 그런 업무가 없어** 후순위</td>
	</tr>
	<tr>
		<td>**방문 일정의 위치 정보 보관 범위·보호자 공유 여부**</td>
		<td>데이터 보관 관련 비기능 요구사항 자체가 아직 없어 정책 쪽 논의가 함께 필요하다</td>
	</tr>
	<tr>
		<td>**단계별 채널 판정 결과의 캐시 여부**</td>
		<td>컬럼에 저장할지 매번 계산할지 미정. **저장하면 마스터 데이터가 바뀔 때 재계산·무효화 로직이 필요하다**</td>
	</tr>
	<tr>
		<td>**한도 초과 문구 택일**</td>
		<td>두 가지가 남아 있다 — "나눠서 보내시거나 지점에서 도와드릴 수 있어요" / "나눠서 보내드릴까요?". 어느 쪽이든 원칙에 어긋나지 않으므로 **리허설에서 들어보고 하나를 고른다**</td>
	</tr>
</table>

---

## 8. 함께 볼 페이지

- 화면에 뜨는 실제 문구, 금지 표현, 인식 실패·도움 요청 문구 — <mention-page url="https://app.notion.com/p/3d421aaa2bcb8191877bc54189000726">5. 대화 설계 (VUI)</mention-page>
- 여기 나온 엔드포인트의 요청·응답 필드와 에러 코드 전부 — <mention-page url="https://app.notion.com/p/3d421aaa2bcb819cb268e6487fb3320c">9. API 명세</mention-page>
- 업무 인스턴스·단계 진행·예약·슬롯이 실제로 어떤 테이블에 저장되는지 — <mention-page url="https://app.notion.com/p/3d421aaa2bcb81678c47d41dcb6b58ef">8. ERD (DB 설계)</mention-page>
- 인증·동의·실행 전 확인 원칙의 전문 — <mention-page url="https://app.notion.com/p/3d421aaa2bcb814eabbdc91b315ccb5d">3. 정책 (인증·확인·대화 안전)</mention-page>
- 여기 나온 화면 ID와 상태값의 정의 — <mention-page url="https://app.notion.com/p/3d421aaa2bcb81469c63db5cb594cae8">10. 용어집</mention-page>
