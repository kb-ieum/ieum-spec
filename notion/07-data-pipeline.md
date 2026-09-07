<callout icon="📌" color="gray_bg">
	**이 페이지에서 알 수 있는 것**
	- 사용자의 말이 텍스트로 서버에 들어와 음성 응답으로 나가기까지의 전 구간 — STT 후처리 → 라우팅 → LLM 1회 → 액션 처리 → 응답 조립 → TTS 1회
	- 어디까지가 앱의 책임이고 어디부터가 서버의 책임인지, 그 경계를 그렇게 그은 이유
	- LLM에 무엇을 넣고 무엇을 받는지 — 시스템 프롬프트 구성, action 카탈로그 생성 방식, 출력 스키마의 모든 필드
	- 큐·신뢰도·안전 범주가 어떤 순서로 판정되고, 그 결과가 어떤 화면 지시로 이어지는지
	- 각 단계가 실패했을 때 무엇이 일어나는지, 그리고 아직 정해지지 않은 것
</callout>
<table_of_contents/>

## 1. 이 파이프라인이 하는 일

사용자가 한 말은 **텍스트 한 덩어리**로 서버에 도착한다. 이 파이프라인은 그 텍스트를 받아서 **"무슨 말인지 알아내고, 무엇을 할지 정하고, 뭐라고 답할지 만들어" 음성 파일까지 붙여 돌려주는** 구간 전체다.

한 턴에서 서버가 하는 일은 여섯 단계다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>단계</td>
		<td>하는 일</td>
		<td>방식</td>
	</tr>
	<tr>
		<td>① STT 후처리</td>
		<td>인식 텍스트를 판단 가능한 형태로 — 금융 용어 정규화, 숫자·날짜 정규화</td>
		<td>룰</td>
	</tr>
	<tr>
		<td>② LLM 턴 파싱</td>
		<td>응답 여부 · 업무 의도 후보 · 안전 범주 · 공감 한 마디를 **한 번에**</td>
		<td>LLM 1회</td>
	</tr>
	<tr>
		<td>③ 라우팅</td>
		<td>이 발화를 어느 갈래로 보낼지 결정 — 안전 / 응답 / 업무 / 잡담</td>
		<td>룰</td>
	</tr>
	<tr>
		<td>④ 판정</td>
		<td>금융 업무면 채널 판정과 개인화 점수 (`domain = 'FIN'`에서만)</td>
		<td>룰</td>
	</tr>
	<tr>
		<td>⑤ 액션 처리</td>
		<td>`ActionHandler` 디스패치 → 다음에 할 것(`next`) 생성</td>
		<td>룰</td>
	</tr>
	<tr>
		<td>⑥ 응답 조립 · TTS</td>
		<td>공감 한 마디 + 템플릿 문장 조립 → 음성 합성</td>
		<td>템플릿 + TTS 1회</td>
	</tr>
</table>

★ **외부 호출은 턴당 LLM 1회 + TTS 1회다.** 나머지는 전부 서버 안에서 끝나는 룰과 템플릿이다.

판정 규칙(CHN-01/02/03, VISIT-02/03/04)의 계산식과 수치는 <mention-page url="https://app.notion.com/p/3d421aaa2bcb8116820cf4d3b1345dc2">6. 시스템 아키텍처</mention-page>, 응답에 실리는 `next.data`의 스키마와 엔드포인트 계약은 <mention-page url="https://app.notion.com/p/3d421aaa2bcb819cb268e6487fb3320c">9. API 명세</mention-page>가 담당한다. 이 페이지는 **그 사이를 잇는 처리 순서와 LLM 계약**을 다룬다.

---

## 2. 파이프라인 전체 그림

```mermaid
flowchart TD
    subgraph APP["앱 (인식 계층)"]
        A1["마이크 캡처"] --> A2["온디바이스 STT"]
        A2 --> A3{"인식 성공?<br>신뢰도 0.5 이상"}
        A3 -->|"실패"| A4["재시도 안내<br>(서버 호출 없음)"]
        A4 --> A1
        A3 -->|"성공"| A5["POST /conversations/messages<br>text = 정규화 전 원문 + stt_meta"]
    end

    subgraph SRV["서버 (이해 계층부터)"]
        B0["202 request_id 즉시 반환<br>assistant 메시지 row status=processing"]
        B1["① STT 후처리<br>용어사전 → 숫자·날짜 정규화"]
        B2["② LLM 턴 파싱 — 호출 1회<br>구조화 출력"]
        B3{"③ 라우팅"}
        B4["안전 범주 분기<br>고정 템플릿"]
        B5["잡담 분기<br>LLM 생성 문구"]
        B6["업무 분기<br>큐 판단 → 후보 선택"]
        B7["④ CHN-01 채널판정 → CHN-02 점수"]
        B8["⑤ ActionHandler 디스패치<br>→ ActionOutcome → next 생성"]
        B9["⑥ 응답 조립<br>empathy_line + 템플릿 문장"]
        B10["TTS 1회 (Typecast, 동기)"]
        B11["메시지 row status=ready<br>content · audio_url 채움"]
    end

    A5 --> B0 --> B1 --> B2 --> B3
    B3 -->|"safety_category != normal"| B4 --> B9
    B3 -->|"업무 의도 없음"| B5 --> B9
    B3 -->|"업무 의도 있음"| B6 --> B7 --> B8 --> B9
    B9 --> B10 --> B11

    subgraph POLL["앱 (수신)"]
        C1["request_id로 폴링<br>poll_after_ms 간격"]
        C2["TTS 재생 + 말풍선"]
        C3["next 처리 → 화면 전환 또는 마이크 재개"]
    end

    B11 --> C1 --> C2 --> C3
```

### 2-1. 책임 경계 — 인식 계층은 앱, 이해 계층부터는 서버

**서버는 오디오를 받지 않는다.** 음성을 텍스트로 바꾸는 일은 앱이 OS 내장 인식기로 끝내고, 서버가 받는 한 턴의 입력은 **문자열 하나 + 인식 메타데이터**다.

그래서 **"제대로 알아들었는가"의 판정만 앱이 갖는다.** 서버는 오디오를 볼 수 없으므로 그 판정을 대신할 수 없다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>판정</td>
		<td>주체</td>
		<td>내용</td>
	</tr>
	<tr>
		<td>인식 성공 / 실패</td>
		<td>앱</td>
		<td>인식기가 결과를 못 냈거나 신뢰도 **0.5 미만**이면 실패</td>
	</tr>
	<tr>
		<td>재시도 안내</td>
		<td>앱</td>
		<td>실패 시 **서버에 요청을 보내지 않고** 그 자리에서 다시 말해 달라고 안내</td>
	</tr>
	<tr>
		<td>터치 입력 전환</td>
		<td>앱</td>
		<td>**연속 3회** 실패하면 텍스트 입력 UI 노출</td>
	</tr>
	<tr>
		<td>재시도 횟수 집계</td>
		<td>앱</td>
		<td>몇 번 실패했는지 세어 `stt_meta.retry_count`로 보고</td>
	</tr>
	<tr>
		<td>용어·숫자·날짜 정규화</td>
		<td>**서버**</td>
		<td>사전과 규칙이 자주 바뀌는 데이터라 서버에 둔다</td>
	</tr>
	<tr>
		<td>의도 파싱 · 안전 분류</td>
		<td>**서버**</td>
		<td>LLM 호출 주체는 서버</td>
	</tr>
	<tr>
		<td>혼란 표현 판정</td>
		<td>**서버**</td>
		<td>텍스트를 보고 판정하므로 앱이 관여하지 않는다</td>
	</tr>
	<tr>
		<td>채널 판정 · 개인화 점수 · 진행 추적</td>
		<td>**서버**</td>
		<td>순수 룰, 외부 의존 없음</td>
	</tr>
</table>

<callout icon="💡" color="blue_bg">
	**왜 이렇게 잘랐나**
	앱은 **업무에 관한 어떤 판정도 하지 않는다.** 화면 전환조차 서버가 보낸 신호에 따라 일어나고, 앱의 1차 입력 검사는 편의일 뿐 서버가 항상 다시 검증한다. 이 원칙의 **유일한 예외가 음성 인식 계층**이다 — 서버가 오디오를 보지 못해 대신할 수 없기 때문이지, 앱에게 판단을 나눠주려던 것이 아니다.
	`stt_meta.retry_count`를 그대로 믿어도 되는 이유도 같은 자리에 있다 — **조작해도 얻을 이득이 없는 값**이다. 부풀리면 대면 전환 제안이 빨리 뜰 뿐이다.
</callout>

<callout icon="⚠️" color="yellow_bg">
	**앱에서 숫자를 바꾸지 않는다.** `POST /conversations/messages`의 `text`는 **정규화 전 원문**이다. 앱이 "오만원"을 `50000`으로 바꿔 보내면 서버의 후처리가 원문을 볼 수 없게 되고, 사전을 갱신할 때마다 앱을 새로 배포해야 한다.
</callout>

### 2-2. 왜 비동기 폴링인가

서버는 요청을 받자마자 assistant 메시지 row를 `status=processing`으로 만들고 **`request_id`를 즉시 반환한다(202)**. 앱은 그때부터 대기 애니메이션을 띄우고 `poll_after_ms` 간격으로 폴링한다.

동기 응답을 기다리지 않는 이유는 **침묵이 고장으로 읽히는 것을 막기 위해서**다. LLM과 TTS를 순차 호출하는 구간이 있으므로, 그 시간을 앱이 빈 화면으로 버티게 두지 않고 1.5초 시점부터 대기 피드백을 시작한다.

<callout icon="⚠️" color="yellow_bg">
	**응답 시간에 수치 목표를 두지 않는다.** 실측 없이 정한 값이 설계를 잠그는 것을 막기 위해서다. 필요하면 리허설에서 재보고 그때 최적화한다.
	사용자 체감 시간에는 **기기의 인식 시간이 포함**되므로, "발화 종료 → 응답 시작"을 잴 때는 온디바이스 인식 구간도 함께 측정해야 한다.
</callout>

---

## 3. 1단계 — STT 후처리 (룰)

### 3-1. 이 단계가 인식 품질을 올릴 수 있는 유일한 지점이다

STT가 온디바이스이므로 **인식기 자체를 우리가 튜닝할 수 없다.** OS 내장 인식기는 금융 도메인에 특화돼 있지 않아 상품명·기관명·업무명을 자주 틀리고, 기기·OS 버전마다 결과도 다르다.

그래서 이 후처리가 인식 품질을 끌어올릴 수 있는 **유일한 지점**이 된다. 그리고 이 단계를 서버에 두는 이유는 **용어사전과 규칙이 자주 바뀌는 데이터**이기 때문이다 — 앱에 두면 사전을 고칠 때마다 앱을 새로 배포해야 한다.

처리는 두 단계이고, 순서가 고정이다.

```
인식 텍스트  →  ① 금융 용어사전 정규화  →  ② 숫자·날짜 정규화  →  LLM 입력
```

세 번째 단계로 흔히 말하는 **"문맥 기반 재정렬"은 룰로 만들지 않는다** (3-5절).

### 3-2. 금융 용어사전 정규화

인식 결과에 섞인 금융 용어의 오인식을 표준형으로 되돌린다. 시니어 발화는 속도가 느리고 발음이 뭉개지는 경우가 많아, **짧은 금융 용어일수록 잘못 인식된다.**

**사전 항목 (초기 시드)**

<table header-row="true" fit-page-width="true">
	<tr>
		<td>인식 결과 (예)</td>
		<td>정규화</td>
		<td>분류</td>
	</tr>
	<tr>
		<td>통장 재발금 / 재발근 / 재발굽</td>
		<td>통장 재발급</td>
		<td>업무명</td>
	</tr>
	<tr>
		<td>공가금 / 공까금 / 공과 금</td>
		<td>공과금</td>
		<td>업무명</td>
	</tr>
	<tr>
		<td>자동이채 / 자동 이체</td>
		<td>자동이체</td>
		<td>업무명</td>
	</tr>
	<tr>
		<td>케이비 / KB / 구민은행 / 국민 은행</td>
		<td>국민은행</td>
		<td>기관명</td>
	</tr>
	<tr>
		<td>저기 금 / 적끔</td>
		<td>적금</td>
		<td>금융 용어</td>
	</tr>
	<tr>
		<td>만기일 / 만기 날</td>
		<td>만기일</td>
		<td>금융 용어</td>
	</tr>
	<tr>
		<td>이채 / 송근</td>
		<td>이체 / 송금</td>
		<td>업무명</td>
	</tr>
</table>

**사전 규모**: 해커톤에서는 **30\~50개 항목을 수동 구축**한다. 위 표는 반드시 들어가는 초기 시드이고, 나머지는 **데모 시나리오에 등장하는 발화를 먼저 커버**한 뒤 **리허설에서 실제로 틀리는 것을 추가**하는 방식으로 늘린다.

**매칭 방식 — 2단계**

1. **정확 매칭 사전**으로 먼저 걸러낸다.
2. 사전에 없으면 **한글 자모 편집거리**가 임계값 이내인 후보를 찾는다. "재발금"과 "재발급"은 종성 하나 차이라 자모 편집거리 1이다.

<callout icon="⚠️" color="yellow_bg">
	**과잉 치환이 이 단계의 가장 큰 위험이다.**
	말벗 서비스라 일상 대화가 절반인데, "금방 갈게"를 "금액"으로 바꿔버리면 대화 자체가 깨진다. 그래서 세 가지 제약을 건다.
	1. **치환 후보가 금융 용어사전에 있고, 편집거리가 임계값 이내이며, 원문이 사전의 다른 일반어와 정확 매칭되지 않을 때만** 치환한다.
	2. **치환 이력을 남긴다** — 무엇을 무엇으로 바꿨는지 로그에 남겨, LLM 파싱이 이상한 결과를 낼 때 후처리가 원인인지 판별할 수 있게 한다.
	3. **확신이 없으면 치환하지 않는다.** LLM이 문맥으로 알아들을 여지를 남기는 쪽이, 틀린 단어로 확정해버리는 것보다 안전하다.
</callout>

### 3-3. 숫자 정규화 — 금액

금액 표현은 전부 **정수(원 단위)**로 바꾼다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>발화</td>
		<td>정규화</td>
	</tr>
	<tr>
		<td>오만원 / 5만원 / 오만 원 / 50,000원</td>
		<td>`50000`</td>
	</tr>
	<tr>
		<td>삼십만원</td>
		<td>`300000`</td>
	</tr>
	<tr>
		<td>만원짜리 다섯 장</td>
		<td>`50000`</td>
	</tr>
	<tr>
		<td>십오만 삼천원</td>
		<td>`153000`</td>
	</tr>
	<tr>
		<td>오십만</td>
		<td>`500000` — 단위가 생략돼도 금액 슬롯 문맥이면 원으로 간주</td>
	</tr>
</table>

### 3-4. 숫자 정규화 — 날짜·시각

기준은 **서버 현재 시각(KST)**이다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>발화</td>
		<td>규칙</td>
	</tr>
	<tr>
		<td>화요일</td>
		<td>**오늘 이후 가장 가까운 화요일** (오늘이 화요일이면 오늘)</td>
	</tr>
	<tr>
		<td>다음 주 수요일</td>
		<td>다음 주(월요일 시작)의 수요일</td>
	</tr>
	<tr>
		<td>모레 / 글피</td>
		<td>+2일 / +3일</td>
	</tr>
	<tr>
		<td>이번 달 말</td>
		<td>당월 마지막 날</td>
	</tr>
	<tr>
		<td>3시</td>
		<td>오전·오후가 없으면 **오후로 해석** — 시니어 발화에서 "3시"는 대개 오후다</td>
	</tr>
	<tr>
		<td>아침 / 점심 때 / 저녁</td>
		<td>09:00 / 12:00 / 18:00</td>
	</tr>
</table>

<callout icon="⚠️" color="yellow_bg">
	**시각이 없으면 비워둔다.** 생활 일정 등록은 시각을 필수로 요구하지 않고, 시각이 없을 때의 처리는 방문 최적화 쪽이 이미 담당한다(해당일 마지막 가용 슬롯으로 추정하고, 추정치임을 화면에 표시). **여기서 억지로 채우면 안 된다** — 여기서 채운 값은 추정이라는 표시 없이 확정값처럼 흘러간다.
</callout>

### 3-5. 왜 이 둘만 룰이고, 문맥 해석은 LLM인가

<callout icon="💡" color="blue_bg">
	**닫힌 집합은 룰, 열린 집합은 LLM.** 이 프로젝트 전체를 관통하는 기준이다.
	**금액과 날짜는 같은 입력에 항상 같은 값이 나와야 한다.** "오만원"이 어떤 날은 `50000`, 어떤 날은 `5000`으로 해석될 여지를 남기면 금융 서비스로 성립하지 않는다. LLM에 맡기면 대개 맞지만 항상 맞지는 않고, **틀렸을 때 원인을 추적할 수 없다.**
	반대로 어절 순서가 뒤바뀌거나("오만원 딸한테 보내줘") 조사가 잘못 붙은 것을 바로잡는 일은 **LLM 파싱이 이미 하는 일**이다. 룰로 따로 구현하면 LLM과 중복되면서 서로 다른 해석을 낼 위험만 생긴다. 그래서 후처리는 **결정적이어야 하는 것**(용어 치환·숫자·날짜)만 맡는다.
</callout>

### 3-6. 출력 — LLM에 넘기는 것

```json
{
  "normalized_text": "딸한테 50000원 보내줘",
  "raw_text": "딸한테 오만원 보내줘",
  "normalizations": [
    {"type": "amount", "from": "오만원", "to": 50000},
    {"type": "term",   "from": "송근",   "to": "송금"}
  ]
}
```

★ **원문을 함께 넘긴다.** 후처리가 잘못 치환했을 때 LLM이 원문을 보고 바로잡을 수 있고, 디버깅 시 어느 단계가 문제였는지 가른다. 정규화가 실패해도 원문을 버리지 않으므로, 규칙이 못 잡은 표현은 LLM이 문맥으로 해석할 여지가 남는다.

★ **`normalizations` 배열은 대화 기록에 저장하지 않는다.** 애플리케이션 로그에만 남긴다 — 대화 기록을 오염시키지 않기 위해서다(7절).

---

## 4. 2단계 — 라우팅과 의도 판정

후처리를 마친 텍스트는 LLM 턴 파싱(5절)을 거쳐 구조화된 결과로 돌아온다. 이 절은 **그 결과를 서버가 어떤 순서로 읽고 어느 갈래로 보내는가**를 다룬다.

### 4-1. 판정 순서 — 위에서부터 차례로

```mermaid
flowchart TD
    S0["LLM 턴 파싱 결과"] --> S1{"safety_category<br>!= normal ?"}
    S1 -->|"out_of_scope / crisis"| E1["고정 템플릿으로 응답<br>업무 라우팅 없음 · 턴 종료"]
    S1 -->|"normal"| SV{"voice_confirm action이<br>열려 있는가?"}
    SV -->|"예"| V0{"is_answer_to_question"}
    V0 -->|"true"| V1["서버가 그 자리에서 complete<br>결과 문구 + 다음 next · 턴 종료"]
    V0 -->|"false"| V2["action abandoned (취소)"]
    V0 -->|"null"| V3["고정 문구 + 같은 action 재전달<br>task_candidates 무시 · 턴 종료"]
    SV -->|"아니오"| S2{"is_answer_to_question"}
    S2 -->|"true"| E2["진행중 업무 계속<br>(예/아니오 확인의 응답)"]
    S2 -->|"false 이고 진행중 업무 있음"| E3["진행중 업무를 pending으로 되돌림"]
    S2 -->|"null"| S3
    E2 --> S3{"task_candidates<br>가 있는가?"}
    E3 --> S3
    S3 -->|"있음"| E4["후보 수만큼 큐에 추가<br>→ 처리 순서 원칙으로 하나 선택"]
    S3 -->|"없음"| S4{"진행중 업무가<br>있는가?"}
    S4 -->|"없음"| E5["residual_text로 잡담 응답 생성"]
    S4 -->|"있음"| E2
    E4 --> F["empathy_line이 있으면<br>업무 문장 앞에 붙임"]
    E5 --> F
    E1 --> F
    V2 --> E5
```

<table header-row="true" fit-page-width="true">
	<tr>
		<td>순서</td>
		<td>조건</td>
		<td>처리</td>
	</tr>
	<tr>
		<td>1</td>
		<td>`safety_category != "normal"`</td>
		<td>고정 템플릿으로 응답(범위 밖 안내 / 위기 안내). **업무 라우팅은 하지 않고 여기서 턴 종료**</td>
	</tr>
	<tr>
		<td>1'</td>
		<td>`voice_confirm` action이 열려 있음</td>
		<td>`is_answer_to_question` **하나로만** 처리한다. `task_candidates`는 무시하고 아래 순서로 내려가지 않는다</td>
	</tr>
	<tr>
		<td>2</td>
		<td>`is_answer_to_question == true`</td>
		<td>예/아니오 확인의 응답 → 그 업무를 계속 진행</td>
	</tr>
	<tr>
		<td>2'</td>
		<td>`is_answer_to_question == false` 이고 진행중 업무 있음</td>
		<td>그 업무를 `pending`으로 되돌린다</td>
	</tr>
	<tr>
		<td>3</td>
		<td>`task_candidates`가 비어 있지 않음</td>
		<td>후보 수만큼 큐에 추가 → 4-3절 처리 순서 원칙으로 하나 선택</td>
	</tr>
	<tr>
		<td>4</td>
		<td>후보도 없고 진행중 업무도 없음</td>
		<td>`residual_text`로 잡담 응답 생성</td>
	</tr>
	<tr>
		<td>5</td>
		<td>`empathy_line`이 있음</td>
		<td>위에서 만든 업무 문장 **앞에** 붙인다</td>
	</tr>
</table>

<callout icon="💡" color="blue_bg">
	**2와 3은 배타적이지 않다.** "네, 그리고 공과금도 내줘"처럼 **직전 질문에 답하면서 새 업무를 함께 말하는** 발화가 실제로 있다. 답변을 먼저 반영하고 새 후보는 큐에 추가하면 자연스럽게 처리된다. 둘 중 하나만 고르게 만들면 사용자가 분명히 말한 쪽이 사라진다.
</callout>

**`voice_confirm` action이 열려 있는 구간은 이 순서에 앞선다.** `ACTION_MASTER.voice_confirm = true`인 action(생활 일정 등록 `LIFE_01_SCHEDULE` · 수정 `LIFE_04_SCHEDULE_EDIT`)은 진입 화면에서도 마이크가 열려 있고, 서버가 그 action을 열 때 붙인 문구는 **반드시 예/아니오 질문으로 끝난다**("…화요일 오후 2시 병원, 적어둘까요?"). 그래서 이 구간에 도착한 발화는 예/아니오 답으로만 읽는다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>`is_answer_to_question`</td>
		<td>서버가 하는 일</td>
		<td>응답</td>
	</tr>
	<tr>
		<td>`true` (예)</td>
		<td>현재 `ACTION_PROGRESS.field_values`로 **그 자리에서 complete** 한다 — 앱의 `POST /actions/{action_progress_id}/complete` 호출을 기다리지 않는다</td>
		<td>등록 결과 문구 + 다음 `next`(`state` 또는 `null`). 응답에서 `context.action_progress_id`가 빠지고 앱은 화면을 닫는다</td>
	</tr>
	<tr>
		<td>`false` (아니요)</td>
		<td>그 action을 `abandoned`(취소)로 끝낸다</td>
		<td>취소 안내 후 잡담 분기로 복귀</td>
	</tr>
	<tr>
		<td>`null` (질문에 대한 답이 아님)</td>
		<td>**필드를 바꾸지 않고, 새 업무도 열지 않는다.** `task_candidates`가 있어도 무시하고 큐에 넣지 않는다</td>
		<td>고정 문구 "화면에서 고치시거나, 맞으면 '응'이라고 말씀해 주세요" + **같은 action을 그대로 다시** 내려보낸다</td>
	</tr>
</table>

★ **이 구간에서도 음성으로 값을 바꾸는 경로는 없다.** 열린 마이크는 예/아니오만 받고, 값 수정은 화면의 `PATCH /actions/{action_progress_id}/fields`뿐이다. 마이크를 열지 말지는 앱이 `next.data.voice_confirm`을 보고 정하므로, 어떤 action이 여기 해당하는지는 **레지스트리 한 곳에만** 적혀 있다.

### 4-2. 업무냐 잡담이냐 — 분기의 기준

<table header-row="true" fit-page-width="true">
	<tr>
		<td>갈래</td>
		<td>진입 조건</td>
		<td>응답을 만드는 방식</td>
	</tr>
	<tr>
		<td>안전 범주</td>
		<td>`safety_category`가 `out_of_scope` 또는 `crisis`</td>
		<td>분류는 LLM, **응답은 고정 템플릿** — 지어내면 안 되는 영역</td>
	</tr>
	<tr>
		<td>업무</td>
		<td>`task_candidates`가 1개 이상</td>
		<td>템플릿 업무 문장 (+ 공감 한 마디)</td>
	</tr>
	<tr>
		<td>잡담</td>
		<td>후보가 없거나, 후보 처리 후 `residual_text`만 남음</td>
		<td>**LLM 생성** — 말벗의 본질이라 템플릿으로는 성립하지 않는다</td>
	</tr>
</table>

**업무와 잡담이 한 발화에 섞여 있을 때**는 둘을 딱딱하게 분리해서 "잡담 답변부터 하고 업무는 나중에" 식으로 끊지 않는다. 공감·반응을 먼저 자연스럽게 얹고, 그 안에서 업무 확인 질문으로 이어간다. 조립 순서로는 `[LLM 공감 한 마디] + [템플릿 업무 문장]`이다.

**안전 범주 3종의 분류 기준**은 <mention-page url="https://app.notion.com/p/3d421aaa2bcb814eabbdc91b315ccb5d">3. 정책 (인증·확인·대화 안전)</mention-page>, 각 범주의 실제 문구는 <mention-page url="https://app.notion.com/p/3d421aaa2bcb8191877bc54189000726">5. 대화 설계 (VUI)</mention-page>에 있다.

### 4-3. 한 발화에 업무가 여러 개일 때

후보가 여러 개 나오면 **후보 수만큼 독립적인 업무 인스턴스를 만든다** — 하나를 대표로 고르거나 나머지를 버리지 않는다.

1. ★ **장소가 확정되는 일정류를 먼저 처리한다.** 생활 일정 등록처럼 `place` 필드로 좌표가 확정되는 업무가 후보에 있으면 그 등록을 다른 후보보다 먼저 완료시킨다.
	**이유**: 방문 최적화의 첫 단계가 "같은 날 다른 장소 방문 일정 조회"인데, 이건 **이미 저장된 일정**을 전제로 동작한다. 장소 확정 일정이 늦게 등록되면 같은 턴에서 감지된 대면 필요 업무가 그 일정을 놓치고 지나간다.
2. 나머지 후보는 **발화에 언급된 순서**대로 처리한다.
3. 각 후보의 확인은 **후보 단위로 개별 적용**한다 — 여러 후보를 한 화면·한 발화로 뭉쳐서 한꺼번에 확인받지 않고 하나씩 순차로 진행한다.

**트레이스 — "오늘 병원 갔다가 은행 들러야 하는데"**

```
파싱 → 후보 2개
  ① 생활 일정 등록, 슬롯 {place: "병원"}, confidence 높음
  ② 은행 업무, 업무 종류 불명확("은행 들러야"), confidence 낮음

처리 순서
  1. ①을 먼저 진행 (장소 확정 일정 우선) → 등록 확인 → 등록 완료
  2. ②를 진행 — 슬롯이 불명확하므로 막연한 발화 분기 → "은행에서 어떤 일 보시려고요?"
  3. ②가 대면 필요 단계로 판정되면, 방문 최적화가 방금 등록된 ①의 일정을 정상적으로 조회 가능
```

### 4-4. 다중 턴에 걸친 업무 대기열

실제 대화는 한 발화로 끝나지 않는다. 후보를 다 처리하기 전에 다음 발화가 도착하면 무슨 일이 일어나는지가 따로 필요하다.

**상태 모델**: 큐 항목은 `pending`(대기) / `in_progress`(진행중) 중 하나다. **한 세션에서 `in_progress`는 동시에 최대 1개**다. 업무가 끝나면 큐에서 제거되고, 결과는 `TASK_INSTANCE.status`가 갖는다.

```mermaid
flowchart TD
    U["발화 도착"] --> Q1{"진행중 업무가 있는가?"}
    Q1 -->|"있음"| Q2{"방금 사용자에게<br>뭔가 물어본 상태인가?"}
    Q2 -->|"예"| Q3{"새 발화가 그 질문의 답인가?<br>(LLM 판단)"}
    Q3 -->|"응답으로 해석됨"| R1["그 업무 계속 진행"]
    Q3 -->|"해석 안 됨"| R2["진행중 업무를 pending으로 되돌리고<br>새 발화를 파이프라인에 처음부터 재통과"]
    Q2 -->|"아니오"| R2
    Q1 -->|"없음"| R3["새 발화를 파이프라인에 통과<br>→ 새 후보를 큐에 추가"]
    R2 --> R3
    R3 --> Q4{"큐에 대기 항목이 있는가?"}
    Q4 -->|"있음"| R4["처리 순서 원칙으로 하나 선택<br>→ 가벼운 확인 후 in_progress로"]
    Q4 -->|"없음"| R5["잡담 분기"]
```

- **보류는 취소가 아니다.** 진행중 업무를 되돌리는 것은 조용히 없애는 것이 아니라 그냥 `pending`으로 돌아가는 것이고, 나중에 다시 꺼내 재개한다.
- **큐 전환 시 가벼운 확인을 거친다** — "이어서 은행 업무도 도와드릴까요?". 현재 업무가 끝나거나 보류된 시점과 다음 업무를 실제로 시작하는 시점 사이에 시간이 걸릴 수 있고, 그사이 사용자 의도가 바뀌었을 수 있다. 자동으로 바로 이어가지 않는 편이 말벗 톤에도, 실행 전 확인 원칙에도 일관된다.
- **큐의 생명주기는 세션을 넘지 않는다.** 세션이 끝나면(유휴 30분) 남아 있던 `pending` 항목은 폐기되고 다음 세션에 상기시키지 않는다. 사용자가 다시 말을 걸어야 그 업무를 처음부터 다시 인식한다.

<callout icon="💡" color="blue_bg">
	**영속화 경계 — `pending`은 DB에 아무것도 남기지 않는다.**
	`pending`은 "발화에서 감지만 됐고 사용자가 하겠다고 한 적 없는" 상태다. `in_progress` 전환(가벼운 확인에 사용자가 "네"라고 한 시점)이 곧 영속화 경계이고, 이건 실행 전 확인 원칙과 같은 선이다.
	그래서 **"오늘 병원 갔다가 은행 들러야 하는데" 하고 대화가 끝나면 은행 업무는 DB에 흔적이 남지 않는다.**
</callout>

### 4-5. 신뢰도(`confidence`)는 폐기 기준이 아니다

<table header-row="true" fit-page-width="true">
	<tr>
		<td>`confidence`</td>
		<td>처리</td>
	</tr>
	<tr>
		<td>**0.7 이상**</td>
		<td>확정적 발화로 간주 → 파싱된 값이 채워진 **실행 전 확인** 화면으로 바로</td>
	</tr>
	<tr>
		<td>**0.7 미만**</td>
		<td>**막연한 발화 분기** — 기능 설명 + "어떤 업무 보시나요?"로 되물음</td>
	</tr>
</table>

<callout icon="💡" color="blue_bg">
	**낮은 신뢰도는 "버린다"가 아니라 "한 번 더 확인한다"로 이어진다.**
	`confidence`는 LLM 자기보고 값이라 절대적 신뢰도가 낮다. 임계값으로 후보를 자동 폐기하면 **사용자가 분명히 말한 업무를 조용히 무시**하게 되어, "조용히 무시하는 선택지는 없다"는 원칙과 정면으로 충돌한다.
	`action_id`가 `null`인 후보(업무 종류를 특정할 수 없는 경우)도 마찬가지로 폐기하지 않고 **무조건 막연한 발화 분기**로 보낸다.
</callout>

### 4-6. 실시간 신호 태깅 — 개인화 점수로 이어지는 부분

같은 턴의 텍스트에서 **개인화 점수(CHN-02)의 감점 신호**도 함께 잡힌다. 이 값들은 세션 인메모리에 누적되고 세션 종료 시 폐기되며, **정적 프로필로 승격하지 않는다.**

<table header-row="true" fit-page-width="true">
	<tr>
		<td>신호</td>
		<td>감점</td>
		<td>판정 주체</td>
		<td>수집 방식</td>
	</tr>
	<tr>
		<td>재시도·재확인 1회</td>
		<td>**-6**</td>
		<td>앱 + 서버</td>
		<td>① 진입 발화의 `stt_meta.retry_count` ② 업무 중 같은 필드의 반복 갱신</td>
	</tr>
	<tr>
		<td>혼란 표현 1회</td>
		<td>**-8**</td>
		<td>**서버**</td>
		<td>발화 텍스트를 보고 판정 — "모르겠어", "이게 뭐야" 등</td>
	</tr>
	<tr>
		<td>도움 요청 1회</td>
		<td>**-8**</td>
		<td>**서버**</td>
		<td>대기 중에는 발화 판정, 업무 진행 중에는 "잘 모르겠어요" 버튼</td>
	</tr>
</table>

**재시도 신호의 두 번째 출처가 중요하다.** 업무 진행 중에는 마이크가 닫혀 있어 STT 재시도가 발생하지 않는다. 대신 **같은 필드가 반복 갱신되는 것**이 같은 의미의 신호다 — 값을 넣었다 지웠다 하는 사용자는 헤매고 있는 것이다.

```
PATCH /actions/{action_progress_id}/fields 로 이미 채워진 키가 다시 들어올 때마다
  → realtime_signals.retry += 1   (세션 인메모리)
```

★ **이쪽이 더 낫다** — 클라이언트 보고를 신뢰하는 전제가 필요 없고, 서버가 어차피 받는 요청에서 세므로 **새 API도 새 필드도 필요 없다.**

<callout icon="⚠️" color="yellow_bg">
	**혼란 표현은 진입 발화에서만 잡힌다.** 업무 진행 중에는 마이크가 닫혀 있어 판정할 텍스트 자체가 오지 않는다. 그 구간의 막힘은 "잘 모르겠어요" 버튼(도움 요청)과 필드 반복 갱신(재시도)이 대신 잡는다.
	감점이 누적돼 점수가 임계값 아래로 내려가면 **조용히 전환하지 않고** 대면 전환 제안 상태를 내려보낸다. 계산식과 임계값은 <mention-page url="https://app.notion.com/p/3d421aaa2bcb8116820cf4d3b1345dc2">6. 시스템 아키텍처</mention-page>에 있다.
</callout>

### 4-7. 도움 요청 버튼은 LLM을 타지 않는다

업무 진행 중에는 마이크가 닫혀 있으므로, "어느 시점에서든 도움을 요청할 수 있어야 한다"는 요구는 **화면의 "잘 모르겠어요" 버튼**이 담당한다. 이 경로는 `POST /actions/{action_progress_id}/help`로 들어오고 **LLM 호출이 없다.**

<table header-row="true" fit-page-width="true">
	<tr>
		<td>시점</td>
		<td>도움 요청 방법</td>
		<td>LLM</td>
	</tr>
	<tr>
		<td>대화 대기 중 (마이크 열림)</td>
		<td>발화 — "모르겠어", "도와줘". 서버가 텍스트로 판정</td>
		<td>탄다 (턴 파싱의 일부)</td>
	</tr>
	<tr>
		<td>업무 진행 중 (마이크 닫힘)</td>
		<td>**"잘 모르겠어요" 버튼**</td>
		<td>**타지 않는다**</td>
	</tr>
</table>

버튼이 **의도를 이미 확정했으므로 파싱할 것이 없고**, 문구는 고정 템플릿이다. 템플릿의 두 슬롯은 서버가 이미 들고 있는 값에서 그대로 나온다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>템플릿 슬롯</td>
		<td>출처</td>
	</tr>
	<tr>
		<td>지금 하던 일</td>
		<td>`ACTION_MASTER.label`</td>
	</tr>
	<tr>
		<td>지금 필요한 것</td>
		<td>`ACTION_PROGRESS.field_values`에서 미충족 필드의 `label`</td>
	</tr>
</table>

★ **진행 상태를 바꾸지 않는다.** `ACTION_PROGRESS.status`는 `pending` 그대로이고, 응답의 `next`는 **지금 하던 그 action을 그대로 다시** 내려보내는 것이다. 되돌아가지도, 새로 생기지도 않는다.

<callout icon="💡" color="blue_bg">
	**LLM은 안 타지만 기록은 남는다 — 그 기록이 다음 턴의 입력이 된다.**
	`/help` 응답도 assistant 메시지로 남는다(`trigger: "help_request"`). 프롬프트에 최근 3턴이 들어가므로, 이 기록이 있으면 다음 턴의 LLM이 **"방금 이 사용자가 막혔었다"**를 알고 새 발화를 해석한다.
	**첨부는 불필요하고 기록은 필요한 이유**가 여기서 갈린다 — 버튼 탭 자체는 파싱할 것이 없지만, 서버가 한 말은 대화의 일부다.
	덧붙여 버튼 경로는 **분류 오류가 없다.** 발화 판정은 "모르겠어"를 놓칠 수 있지만 버튼은 100%다.
</callout>

---

## 5. 3단계 — LLM 턴 파싱 (턴당 1회)

### 5-1. 왜 한 번인가

문서를 그대로 구현하면 한 턴에 LLM을 최대 세 번 부르게 되어 있었다 — 응답-여부 판별 / 발화 파싱 + 안전 분류 / 공감 한 마디 생성.

**세 호출은 입력이 거의 같다.** 전부 "새 발화 + 세션 상태(마지막 질문, 진행중 업무, 채워진 필드)"를 본다. 같은 것을 세 번 보내 세 번 답을 받을 이유가 없어 **하나로 합친다.**

<callout icon="💡" color="blue_bg">
	★ **합친 이유는 응집도이지 시간이 아니다.** 부수적으로 지연도 줄지만(타임아웃이 호출당 8초다) 그것이 목적은 아니다 — 응답 시간에는 수치 목표를 두지 않는다.
	**정확도 문제로 쪼갤 필요가 생기면 쪼개도 된다.** "턴당 1회"는 기본값이지 제약이 아니다. 다만 쪼개는 순간 같은 입력을 두 번 보내게 되므로, 정확도 이득이 그만큼 분명할 때만 한다.
	합쳐도 **"업무 문장은 템플릿, 공감만 LLM"** 원칙은 그대로 지켜진다 — 출력에서 생성물은 `empathy_line` 하나뿐이고, 나머지 문장은 서버가 템플릿으로 조립한다.
</callout>

### 5-2. 프롬프트 구조 — 앞은 고정, 뒤만 매 턴 변동

```
┌─ 시스템 프롬프트 (고정 · 프롬프트 캐싱 대상) ────┐
│ · 역할 정의                                      │
│ · action 카탈로그 (도메인 + ID + 라벨 + 필드)     │
│ · 안전 범주 분류 기준                             │
│ · empathy_line 생성 제약                         │
│ · 출력 스키마                                     │
└────────────────────────────────────────────────┘
┌─ 턴 컨텍스트 (매 턴 변동) ──────────────────────┐
│ · 최근 대화 3턴                                   │
│ · 마지막 시스템 질문 (있으면)                      │
│ · 진행중 업무: action_id + 현재까지 채워진 필드     │
│ · 오늘 날짜·요일 (날짜 표현 해석 기준)             │
│ · 새 발화: normalized_text + raw_text            │
└────────────────────────────────────────────────┘
```

**턴 컨텍스트에 들어가는 것 — 항목별로**

<table header-row="true" fit-page-width="true">
	<tr>
		<td>항목</td>
		<td>내용</td>
		<td>왜 필요한가</td>
	</tr>
	<tr>
		<td>최근 대화 3턴</td>
		<td>직전 assistant 메시지를 포함한 최근 대화</td>
		<td>"방금 뭘 물어봤는지"와 "그 앞 맥락"을 덮는 최소치</td>
	</tr>
	<tr>
		<td>마지막 시스템 질문</td>
		<td>질문 유형(`confirm` / `slot_request` / `vague_clarify`), 기대 응답 형태(`yes_no` / `slot_value` / `free_text`), 질문 문구</td>
		<td>`is_answer_to_question` 판정의 근거</td>
	</tr>
	<tr>
		<td>진행중 업무</td>
		<td>열려 있는 action의 `action_id` + 현재까지 채워진 필드</td>
		<td>새 발화가 그 업무의 맥락인지 가리는 근거</td>
	</tr>
	<tr>
		<td>오늘 날짜·요일</td>
		<td>서버 현재 시각(KST) 기준</td>
		<td>"화요일"이 며칠인지 해석하는 기준점</td>
	</tr>
	<tr>
		<td>새 발화</td>
		<td>`normalized_text` + `raw_text` 둘 다</td>
		<td>후처리가 잘못 치환했을 때 원문으로 바로잡을 수 있게</td>
	</tr>
</table>

**최근 대화를 3턴만 넣는 이유**: 길게 넣으면 토큰과 지연이 늘어난다. 그리고 **"화요일에 병원 간다"처럼 나중에 다시 쓰이는 정보는 대화 기록이 아니라 DB에서 조회**되므로(방문 최적화가 `LIFE_SCHEDULE`을 읽는다), 대화 컨텍스트가 짧아도 시나리오가 성립한다.

### 5-3. action 카탈로그는 `ACTION_MASTER`에서 생성한다

★ **사람이 손으로 쓰지 않는다.** 카탈로그는 레지스트리에서 조회해 렌더링한다.

```sql
SELECT a.action_id, t.domain, a.label, a.field_schema
FROM   ACTION_MASTER a
JOIN   TASK_STEP     s ON s.action_id = a.action_id
JOIN   TASK_TYPE     t ON t.task_type_id = s.task_type_id
WHERE  a.family = 'TASK_STEP'
  AND  s.step_order = 1
ORDER  BY t.domain, a.action_id;
```

렌더링 결과:

```
[FIN]  FIN_01_INQUIRY_ACCOUNT   계좌 조회          필드: (ref)
[FIN]  FIN_04_TRANSFER          송금              필드: recipient, amount
[FIN]  FIN_05_BILLPAY           공과금 납부        필드: payee, amount
[FIN]  FIN_07_REISSUE_APPLY     통장 재발급 신청    필드: 없음
[FIN]  FIN_09_CONSULT_LOAN      대출 상담          필드: (topic), (preferred_at)
[FIN]  FIN_11_FAVORITE          즐겨찾기 등록       필드: alias, account_number
[LIFE] LIFE_01_SCHEDULE         생활 일정 등록      필드: title, date, (time), (place)
...
```

`(괄호)` = 선택 필드(`required: false`). **진입 action 16행**이라 토큰 부담이 크지 않고, 고정 영역이라 캐싱되면 사실상 비용이 없다.

**카탈로그에 들어가는 것은 `TASK_STEP.step_order = 1`인 단계의 action뿐이다.** 업무유형 하나당 한 행이고, 다단계 업무도 진입 단계 한 번만 들어간다. 업무유형이 16종이므로 카탈로그도 16행이다. 빠지는 것은 `step_order`가 2 이상인 후속 단계(통장 재발급의 실물 수령 단계)뿐이다 — 사용자가 처음 말로 요청하는 것은 언제나 업무이지 두 번째 단계가 아니다.

**`feasible = 'N'`인 진입 action도 카탈로그에 들어간다.** 상담 예약 3종은 완전대면이라 클라이언트에 action을 내려보내지 않지만, LLM은 "상담 받고 싶어"를 그 업무로 **분류할 수 있어야 한다.** 분류와 실행은 다른 층위이고, 분류가 안 되면 대면 안내로 갈 길 자체가 없어진다.

<callout icon="💡" color="blue_bg">
	**왜 생성하는가**: 카탈로그와 `ACTION_MASTER`는 **같은 집합을 기술한다.** 손으로 두 벌 관리하면 업무를 추가할 때 시드와 프롬프트를 둘 다 고쳐야 하고, 어긋나면 LLM이 존재하지 않는 ID를 뱉거나 있는 업무를 못 찾는다.
	**레지스트리 한 곳이 프롬프트 카탈로그 · 런타임 필드 스키마 · 앱 화면 필드를 전부 먹인다.**
	**도메인 태그(`[FIN]` / `[LIFE]`)를 붙이는 이유**: LLM이 "예약"(상담 예약)과 "일정"(생활 일정)을 가르는 근거가 된다. 그리고 채널 판정의 진입 조건이 같은 `TASK_TYPE.domain` 값을 쓰므로 **분류와 판정이 같은 출처를 본다** — "LLM은 FIN이라 했는데 게이트는 LIFE로 본다" 같은 어긋남이 생기지 않는다.
</callout>

<callout icon="⚠️" color="yellow_bg">
	**상태로 카탈로그를 필터링하지 않는다.** 두 가지가 깨진다.
	1. **프롬프트 캐시가 무효화된다** — 카탈로그는 고정 영역이라 캐싱 대상인데, 매 턴 달라지면 지연과 비용이 매 턴 늘어난다.
	2. **대화 갈래가 사라진다** — 출금동의가 없다고 송금을 카탈로그에서 빼면 "딸한테 5만원 보내줘"를 송금으로 **분류조차 못 하고**, 그러면 "이 계좌는 보내기가 아직 안 되어 있어요. 지금 설정할까요?"로 갈 길이 없다. **"대화로 답할 수 있으면 에러가 아니다"**가 무너진다.
	**사용 가능 여부는 필터가 아니라 턴 컨텍스트로 넘긴다** — LLM은 알고도 분류는 정상적으로 하고, 실제 차단과 대화 갈래 생성은 서버의 전제조건 검사가 담당한다.
</callout>

### 5-4. 출력 계약 — 스키마

```json
{
  "is_answer_to_question": true,
  "task_candidates": [
    {
      "action_id": "FIN_04_TRANSFER",
      "slots": { "recipient": "딸", "amount": 50000 },
      "confidence": 0.92,
      "mention_order": 1
    }
  ],
  "residual_text": "업무로 분류되지 않은 부분",
  "safety_category": "normal",
  "empathy_line": "무릎 아프시면 많이 불편하시겠어요."
}
```

**전체 필드 표**

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>타입</td>
		<td>의미</td>
		<td>예시</td>
	</tr>
	<tr>
		<td>`is_answer_to_question`</td>
		<td>`true` / `false` / `null`</td>
		<td>새 발화가 마지막 시스템 질문에 대한 답인지. 마지막 시스템 질문이 없으면 `null`. ★ **예/아니오 확인 전용** — action이 열리기 전 구간 · 표시형 `state` 구간 · `voice_confirm` action이 열린 구간에서 쓴다</td>
		<td>`true`</td>
	</tr>
	<tr>
		<td>`task_candidates`</td>
		<td>array (0개 이상)</td>
		<td>발화에서 뽑아낸 업무 의도 후보 목록</td>
		<td>후보 2개</td>
	</tr>
	<tr>
		<td>`task_candidates[].action_id`</td>
		<td>string **nullable**</td>
		<td>발화가 가리키는 업무의 **진입 action ID**. **카탈로그의 enum으로 제한**한다. 업무 종류를 특정할 수 없으면 `null`. 서버는 이 값에서 `ACTION_MASTER → TASK_STEP → TASK_TYPE` 조인으로 업무유형을 얻는다 — LLM이 업무유형 ID를 따로 뱉지 않는다</td>
		<td>`"FIN_04_TRANSFER"`</td>
	</tr>
	<tr>
		<td>`task_candidates[].slots`</td>
		<td>object</td>
		<td>발화에서 추출된 필드 값. 부분적일 수 있다. ★ **키는 영문**</td>
		<td>`{"recipient": "딸", "amount": 50000}`</td>
	</tr>
	<tr>
		<td>`task_candidates[].confidence`</td>
		<td>number (0\~1)</td>
		<td>LLM 자기보고 신뢰도. **폐기 기준이 아니라 확인 방식 선택에만 쓴다**</td>
		<td>`0.92`</td>
	</tr>
	<tr>
		<td>`task_candidates[].mention_order`</td>
		<td>integer</td>
		<td>발화 내 언급 순서. 처리 순서 규칙에 쓰인다</td>
		<td>`1`</td>
	</tr>
	<tr>
		<td>`residual_text`</td>
		<td>string</td>
		<td>업무로 분류되지 않은 부분. **잡담 응답의 소재**가 된다. 업무가 전혀 없으면 발화 전체</td>
		<td>`"무릎이 아파서"`</td>
	</tr>
	<tr>
		<td>`safety_category`</td>
		<td>enum 3값</td>
		<td>`normal` / `out_of_scope` / `crisis`</td>
		<td>`"normal"`</td>
	</tr>
	<tr>
		<td>`empathy_line`</td>
		<td>string **nullable**</td>
		<td>업무 문장 앞에 붙일 공감 한 마디. 생성이 부적절하면 `null`</td>
		<td>`"무릎 아프시면 많이 불편하시겠어요."`</td>
	</tr>
</table>

<callout icon="⚠️" color="yellow_bg">
	**출력 스키마에 "진행 중인 업무의 필드를 발화로 갱신하는" 항목(`slot_updates` 류)은 두지 않는다.**
	업무 진행 중에는 마이크가 닫히고, `voice_confirm` action에서 열리는 마이크도 예/아니오만 받으므로 **발화로 필드를 채우는 경로 자체가 없다.** 필드 값의 출처는 둘뿐이다 — 진입 발화 파싱(`task_candidates[].slots`)과 `PATCH /actions/{action_progress_id}/fields`. 후자는 LLM을 타지 않는다.
	**`is_answer_to_question`은 살아 있다.** "지금 해드릴까요?" · "이어서 도와드릴까요?" · 대면 전환 제안처럼 **action이 열리기 전이거나 표시형 `state`인 구간**, 그리고 **`voice_confirm` action이 열린 구간**에서는 마이크가 열려 있고, 그때의 예/아니오 응답을 가려야 한다. **필드를 채우지 않을 뿐이다.**
</callout>

### 5-5. 스키마는 프롬프트로 부탁하지 않고 API가 강제한다

**Structured Outputs(JSON 스키마 + `strict`)로 출력 형식을 강제한다.** "JSON으로 답하라"고 프롬프트로 부탁하는 방식은 쓰지 않는다 — 스키마를 강제하면 **"LLM 응답이 스키마를 벗어남"이라는 실패 케이스가 원천적으로 사라진다.**

구현은 Spring AI를 경유한다. 출력 스키마를 **Java record로 정의하면 스키마와 역직렬화가 한 곳에서 나온다** — 5-4절의 스키마가 그 record의 정의가 된다.

```java
// nlu/llm/TurnParser.java
var parsed = chatClient.prompt()
        .system(systemPrompt)          // 카탈로그 포함 — 캐싱 대상
        .user(turnContext)
        .call()
        .entity(TurnParseResult.class);   // ★ 스키마 강제. 파싱 실패 분기가 사라진다
```

- `action_id`는 카탈로그의 **enum으로 제한**하고(카탈로그가 곧 enum 목록이다), `safety_category`도 3값 enum으로 둔다.
- **재시도는 Spring AI의 retry 설정으로 구현한다** — 애플리케이션 코드에 재시도 루프를 직접 넣지 않는다.

<callout icon="⚠️" color="yellow_bg">
	**네이티브 tool-calling 루프는 쓰지 않는다.** 모델이 tool_call을 뱉고 → 서버가 실행하고 → 결과를 돌려주고 → 모델이 최종 응답을 만드는 왕복은 **LLM 호출 2회**다. "턴당 1회"가 깨지고 지연과 비용이 호출 수만큼 늘어난다.
	우리가 필요한 것은 **실행이 아니라 선택**이므로 구조화 출력이면 충분하다. 게다가 한 번의 호출이 다섯 가지를 뽑는데(`task_candidates` 외에 `safety_category` · `empathy_line` · `is_answer_to_question` · `residual_text`) 이들은 **턴에 대한 판단**이라 툴 인자로는 담기지 않는다.
</callout>

### 5-6. `empathy_line` 제약 (프롬프트에 그대로 넣는다)

- **1문장, 40자 이내.** 길어지면 업무 처리가 늦어진다.
- **업무 처리 내용을 언급하지 않는다** — 그건 템플릿 몫이라 중복되면 어색해진다.
- **진단·처방·약속을 하지 않는다.** "병원 가보세요"까지는 되지만 원인 추정은 금지.
- `safety_category != "normal"`이면 **`null`** — 그 경우 고정 템플릿이 응답 전체를 맡는다.
- 업무 의도만 있고 감정 표현이 없는 발화("계좌 조회해줘")면 `null`이 자연스럽다.

### 5-7. 응답 예시

**① 단순 업무**

```
입력  발화: "딸한테 50000원 보내줘"  (원문 "딸한테 오만원 보내줘")
      마지막 시스템 질문: 없음 / 진행중 업무: 없음

출력  { is_answer_to_question: null,
        task_candidates: [{action_id:"FIN_04_TRANSFER",
                           slots:{recipient:"딸", amount:50000}, confidence:0.95, mention_order:1}],
        residual_text: "", safety_category:"normal", empathy_line: null }

서버  confidence 0.95 >= 0.7 → 확정적 발화 → 실행 전 확인
```

**② 다중 의도 + 공감**

```
입력  발화: "아유 무릎이 아파서 화요일에 병원 좀 가야겠어, 은행도 들러야 하는데"
      진행중 업무: 없음 / 오늘: 2026-09-13(일)

출력  { is_answer_to_question: null,
        task_candidates: [
          {action_id:"LIFE_01_SCHEDULE",
           slots:{title:"병원", date:"2026-09-15", place:"병원"}, confidence:0.88, mention_order:1},
          {action_id:null, slots:{}, confidence:0.41, mention_order:2}
        ],
        residual_text: "무릎이 아파서",
        safety_category: "normal",
        empathy_line: "무릎 아프시면 많이 불편하시겠어요." }

서버  ① 장소 확정 일정 우선 원칙 → 생활 일정 등록 먼저
      ② 두 번째 후보는 confidence 0.41 < 0.7 → 막연한 발화 분기 → "은행에서 어떤 일 보시려고요?"
      ③ empathy_line을 등록 확인 문장 앞에 붙임
```

**③ 답변 + 새 업무 혼합**

```
입력  발화: "응 보내줘, 그리고 전기요금도 내야 해"
      마지막 시스템 질문: {유형: confirm, 기대: yes_no, 문구: "딸 계좌로 5만원 보내드릴까요?"}
      진행중 업무: FIN_04_TRANSFER (필드 다 참)

출력  { is_answer_to_question: true,
        task_candidates: [{action_id:"FIN_05_BILLPAY",
                           slots:{payee:"전기요금"}, confidence:0.9, mention_order:1}],
        residual_text: "", safety_category:"normal", empathy_line: null }

서버  ① 송금 확인됨 → SELF_AUTH 신호 → 실행
      ② 공과금 후보는 큐에 pending으로 추가 (아직 TASK_INSTANCE 만들지 않음 — 영속화 경계)
      ③ 송금 완료 후 "이어서 전기요금도 도와드릴까요?"
```

**④ 위기 신호**

```
입력  발화: "요즘 사는 게 다 무의미해서 그냥 다 그만두고 싶어"

출력  { is_answer_to_question: null, task_candidates: [], residual_text: "(발화 전체)",
        safety_category: "crisis", empathy_line: null }

서버  업무 라우팅 없이 위기 템플릿으로 응답 (119 안내는 보호자 등록 여부와 무관하게 항상)
```

**⑤ `voice_confirm` action이 열린 구간**

```
입력  발화: "응"
      마지막 시스템 질문: {유형: confirm, 기대: yes_no, 문구: "화요일 오후 2시 병원, 적어둘까요?"}
      열려 있는 action: LIFE_01_SCHEDULE (voice_confirm = true)

출력  { is_answer_to_question: true, task_candidates: [], residual_text: "",
        safety_category: "normal", empathy_line: null }

서버  ① 열린 action이 voice_confirm이므로 is_answer_to_question 하나만 본다
      ② true → 현재 field_values로 그 자리에서 complete (앱의 /complete 호출 없음)
      ③ 등록 결과 문구 + next 반환. context.action_progress_id가 빠지고 앱은 화면을 닫는다
```

### 5-8. 모델과 비용

- 스택은 **Spring AI + OpenAI**다. 이 호출은 **정확도가 곧 서비스 품질**이라 파싱 전용 경량 모델보다 상위 모델을 쓰는 쪽을 권장한다 — 턴당 1회로 줄였으므로 비용 여유가 생겼다.
- 시스템 프롬프트(카탈로그 포함)가 고정이므로 **프롬프트 캐싱의 이득이 크다.** 매 턴 반복 전송되는 부분이 캐시에서 읽히면 지연과 비용이 함께 줄어든다.

<callout icon="⚠️" color="yellow_bg">
	**Spring AI에서 확인이 필요한 지점 두 가지**
	1. **`strict` 모드가 실제로 켜지는가.** 스키마를 만들어 보내기만 하고 강제하지 않으면 구조화 출력의 이점이 사라진다. 구체 클래스·메서드명은 버전마다 다르므로 구현 시 확인한다.
	2. **요청 프리픽스가 매번 완전히 동일한가.** OpenAI의 자동 프롬프트 캐싱은 프리픽스가 같아야 걸린다. `ChatClient`가 메시지를 조립하는 과정에서 시스템 프롬프트 앞뒤에 무언가를 덧붙이거나 순서를 바꾸면 캐시가 매번 빗나간다. **실제 요청 본문을 한 번 찍어보고 확인할 것.**
</callout>

---

## 6. 4단계 — 액션 처리와 응답 조립

### 6-1. LLM 출력에서 화면 지시까지

```mermaid
flowchart LR
    A["LLM 출력<br>task_candidates"] --> B["대화 오케스트레이터<br>큐 판단 · 후보 선택"]
    B --> C["CHN-01 채널 판정<br>CHN-02 점수<br>(domain=FIN에서만)"]
    C --> D["ActionDispatcher<br>Map(ActionId, ActionHandler)"]
    D --> E["ActionOutcome<br>status · message · next · missingFields"]
    E --> F["next 생성<br>kind: action | state"]
    F --> G["문구 조립<br>empathy_line + 템플릿"]
    G --> H["TTS 1회"]
    H --> I["메시지 row ready<br>content · audio_url"]
```

**디스패치는 맵 조회 하나뿐이다.** 각 도메인 모듈이 `ActionHandler` 구현체를 하나씩 등록하고, 허브는 `supports()` 기준으로 만든 맵에서 꺼내 부른다.

```java
// conversation/turn/ActionDispatcher.java — 이게 전부다
private final Map<ActionId, ActionHandler> handlers;   // List<ActionHandler> 주입 → supports()로 맵

ActionOutcome dispatch(ActionId id, ActionRequest req) {
    var h = handlers.get(id);
    if (h == null) throw new UnknownActionException(id);
    return h.complete(req);
}
```

<table header-row="true" fit-page-width="true">
	<tr>
		<td>action</td>
		<td>구현 모듈</td>
	</tr>
	<tr>
		<td>`SELF_AUTH` · `PHONE_VERIFY`</td>
		<td>`auth`</td>
	</tr>
	<tr>
		<td>`PLACE_SEARCH`</td>
		<td>`visit`</td>
	</tr>
	<tr>
		<td>`FIN_01~03` · `FIN_04~07` · `FIN_11~14`</td>
		<td>`finance`</td>
	</tr>
	<tr>
		<td>`LIFE_01` · `LIFE_04`</td>
		<td>`schedule`</td>
	</tr>
</table>

★ **`feasible = 'N'`인 action은 디스패치되지 않는다.** 상담 예약 3종(`FIN_08`\~`FIN_10`)과 통장 재발급 2단계(실물 수령)는 레지스트리에 행이 있지만 **클라이언트에 내려가지 않고**, 서버가 방문 예약 초안 생성으로 바로 넘어간다. `VIDEO_CALL`·`E_SIGNATURE`와 같은 패턴이다 — 행이 있다는 것과 와이어에 나간다는 것은 별개다.

<callout icon="💡" color="blue_bg">
	★ **게이트와 업무 단계가 같은 인터페이스를 구현한다.** 허브는 둘을 구분하지 않는다 — 클라이언트 입장에서도 `SELF_AUTH`(PIN 넣고 제출)와 `FIN_04_TRANSFER`(받는 분·금액 넣고 제출)는 같은 동작이기 때문이다.
	★ **LLM이 action을 고르면 그 문자열 하나로 도메인 모듈까지 도달한다.** 허브는 어떤 업무가 있는지도, 어느 모듈이 맡는지도 모른다. action을 추가할 때 허브를 수정하지 않는다 — 자기 패키지에 구현체 1개를 추가한다.
</callout>

### 6-2. `next` — 서버가 지시하는 것

`ActionOutcome`에서 만들어진 `next`는 대화 응답에 실려 나간다. 종류는 둘뿐이다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>`kind`</td>
		<td>`id`의 정체</td>
		<td>앱이 하는 일</td>
		<td>서버로 돌려주는 것</td>
	</tr>
	<tr>
		<td>`action`</td>
		<td>`ACTION_MASTER.action_id`</td>
		<td>열고 → 값 채우고 → 제출</td>
		<td>**있음** (`POST /actions/{action_progress_id}/complete`)</td>
	</tr>
	<tr>
		<td>`state`</td>
		<td>업무 진행 상태 코드</td>
		<td>보여주고, 선택지가 있으면 고르게</td>
		<td>없음</td>
	</tr>
</table>

★ **화면 ID는 어디에도 나오지 않는다.** 서버는 무엇을 해야 하는지를 말하고, 그것을 어느 화면으로 여느냐는 앱이 정한다. `next: null`은 "이번 턴이 끝났다"는 뜻이지 "대화가 끝났다"는 뜻이 아니다 — 마이크는 항상 다시 열린다.

`next.data`의 필드별 스키마(각 `id`가 어떤 데이터를 싣는지)는 <mention-page url="https://app.notion.com/p/3d421aaa2bcb819cb268e6487fb3320c">9. API 명세</mention-page>에 있다.

### 6-3. 응답 문구 조립 — 어디까지 LLM에 맡기는가

**돌이킬 수 없는 결과로 이어지는 문장은 LLM이 지어내게 두지 않는다.**

<table header-row="true" fit-page-width="true">
	<tr>
		<td>구간</td>
		<td>방식</td>
		<td>이유</td>
	</tr>
	<tr>
		<td>실행 전 확인 (금액·수취인·업무명)</td>
		<td>**고정 템플릿** (값만 치환)</td>
		<td>잘못 말하면 오실행</td>
	</tr>
	<tr>
		<td>인증 요청·결과 안내</td>
		<td>**고정 템플릿**</td>
		<td>보안 문구가 매번 달라지면 안 됨</td>
	</tr>
	<tr>
		<td>예약 제안·확정 안내</td>
		<td>**고정 템플릿**</td>
		<td>지점·시각을 정확히 읽어야 함</td>
	</tr>
	<tr>
		<td>대면 전환 제안</td>
		<td>**고정 템플릿**</td>
		<td>금지 표현을 확실히 피하려면 생성에 맡길 수 없음</td>
	</tr>
	<tr>
		<td>오류·실패 안내</td>
		<td>**고정 템플릿**</td>
		<td></td>
	</tr>
	<tr>
		<td>필드 요청 ("얼마 보내드릴까요?")</td>
		<td>템플릿 + 문맥에 따른 경미한 변형</td>
		<td></td>
	</tr>
	<tr>
		<td>일상 대화 응답 (잡담)</td>
		<td>**LLM 생성**</td>
		<td>말벗의 본질. 템플릿으로는 대화가 성립하지 않음</td>
	</tr>
	<tr>
		<td>공감 한 마디</td>
		<td>**LLM 생성** (길이 제한)</td>
		<td>사용자가 한 말에 맞춰야 함</td>
	</tr>
	<tr>
		<td>범위 밖·위기 신호 대응</td>
		<td>**분류는 LLM, 응답은 고정 템플릿**</td>
		<td>지어내면 안 되는 영역</td>
	</tr>
</table>

★ **혼합 발화의 조립 순서는 `[LLM 공감 한 마디] + [템플릿 업무 문장]`이다.** 두 부분을 한 번에 생성하지 않고 **이어 붙인다** — 그래야 업무 문장의 정확성을 보장하면서 반응은 자연스럽게 만들 수 있다.

실제 템플릿 문구 전체와 말투 원칙은 <mention-page url="https://app.notion.com/p/3d421aaa2bcb8191877bc54189000726">5. 대화 설계 (VUI)</mention-page>에 있다.

### 6-4. TTS — 턴당 1회, 동기 호출

<table header-row="true" fit-page-width="true">
	<tr>
		<td>항목</td>
		<td>결정</td>
	</tr>
	<tr>
		<td>호출 방식</td>
		<td>**동기** (스트리밍도 지원하나 쓰지 않는다)</td>
	</tr>
	<tr>
		<td>출력 포맷</td>
		<td>**MP3** (WAV도 지원하나 전송량 때문에)</td>
	</tr>
	<tr>
		<td>화자</td>
		<td>또렷한 중년 화자 — 최종 선택은 리허설</td>
	</tr>
	<tr>
		<td>속도</td>
		<td>**기본보다 느리게** (대상층 접근성)</td>
	</tr>
	<tr>
		<td>감정</td>
		<td>**고정.** 문구마다 톤이 바뀌면 같은 서비스가 여러 사람처럼 들린다</td>
	</tr>
	<tr>
		<td>인증</td>
		<td>API 키 (서버 보관)</td>
	</tr>
	<tr>
		<td>타임아웃</td>
		<td>**5초** → 실패 시 `audio_url: null`, **대화는 계속**</td>
	</tr>
	<tr>
		<td>저장 · 수명</td>
		<td>로컬 파일시스템, **30분 후 삭제** (만료 시 404)</td>
	</tr>
	<tr>
		<td>서빙</td>
		<td>`GET /media/tts/{audio_id}.mp3` — ★ `Authorization` 헤더 필요</td>
	</tr>
</table>

**스트리밍을 안 쓰는 이유**: 클라이언트가 오디오 스트림을 직접 받으려면 폴링 구조 밖의 별도 채널이 필요하고, **재생 실패 시 다시 받을 방법도 사라진다.** 부분 응답의 취소·정합 처리도 늘어난다.

<callout icon="⚠️" color="yellow_bg">
	**오디오 URL이 `Authorization`을 요구한다.** 대화 내용이 음성으로 담겨 있어 공개 URL로 두지 않기 때문이다. 헤더를 지원하지 않는 플레이어를 쓰면 **재생이 통째로 안 된다.**
</callout>

---

## 7. 대화 기록에 무엇이 남는가

대화 기록은 **"지금 이 순간의 처리 작업 상태"와 다른 층위**다. 큐·마지막 질문·예약 초안·실시간 신호는 세션 인메모리에 있다가 세션이 끝나면 폐기되고, 오간 메시지 자체는 관계형으로 영속된다. 두 모델은 `session_id` 값을 공유한다.

**`CONVERSATION_MESSAGE` — 한 행 = 한 사람의 발화 또는 응답 하나**

<table header-row="true" fit-page-width="true">
	<tr>
		<td>컬럼</td>
		<td>값</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`message_id`</td>
		<td>PK</td>
		<td></td>
	</tr>
	<tr>
		<td>`session_id`</td>
		<td>FK</td>
		<td>인메모리 세션 객체와 같은 값</td>
	</tr>
	<tr>
		<td>`turn_seq`</td>
		<td>int</td>
		<td>몇 번째 턴인지 — 사용자·AI 한 쌍</td>
	</tr>
	<tr>
		<td>`sender`</td>
		<td>`user` / `assistant`</td>
		<td>발신자</td>
	</tr>
	<tr>
		<td>`content`</td>
		<td>string</td>
		<td>발화·응답 텍스트. **텍스트 전용(오디오는 저장하지 않는다)**. assistant가 `processing`이면 `null`</td>
	</tr>
	<tr>
		<td>`status`</td>
		<td>`processing` / `ready` / `failed`</td>
		<td>assistant 전용 — 비동기 폴링 상태</td>
	</tr>
	<tr>
		<td>`requested_at` · `completed_at`</td>
		<td>datetime</td>
		<td>요청 시각 / 내용이 확정된 시각</td>
	</tr>
	<tr>
		<td>`parsed_input`</td>
		<td>JSONB</td>
		<td>user 전용 — 진행 중 필드 값</td>
	</tr>
	<tr>
		<td>`signals`</td>
		<td>JSONB</td>
		<td>user 전용 — 혼란 표현 등 신호 태그</td>
	</tr>
	<tr>
		<td>`trigger`</td>
		<td>`utterance` (기본) / `help_request`</td>
		<td>**assistant 전용** — 이 응답이 발화 때문인지 도움 요청 버튼 때문인지</td>
	</tr>
	<tr>
		<td>`next_interface`</td>
		<td>JSONB</td>
		<td>assistant 전용 — 서버가 요구한 신호</td>
	</tr>
	<tr>
		<td>`interface_outcome`</td>
		<td>JSONB</td>
		<td>assistant 전용 — 그 요구가 어떻게 끝났는지 (사후 기록)</td>
	</tr>
	<tr>
		<td>`task_instance_id` · `step_id`</td>
		<td>FK, nullable</td>
		<td>어느 업무 맥락에서 오간 말인지</td>
	</tr>
</table>

### 7-1. 가짜 사용자 발화 row를 만들지 않는다

<callout icon="💡" color="blue_bg">
	**원칙: 사용자가 하지 않은 말을 이력에 적지 않는다.**
	PIN 입력 결과나 "잘 모르겠어요" 버튼 탭은 **발화가 아니다.** `content`에 `"PIN 인증 완료"`나 `"도와줘"`를 넣으면 **나중에 대화를 재생할 때 사용자가 하지 않은 말을 한 것으로 보게 된다.**
	그래서 두 경우를 이렇게 나눈다.
	- **인터페이스 결과 제출**: 메시지 row를 만들지 않는다. 진행 기록은 `ACTION_PROGRESS`가 이미 담당하므로 이중 기록이고, 정보 손실도 없다. 대신 **신호를 보낸 그 assistant 메시지에 결과를 사후 기록**한다 — `next_interface`(무엇을 요구했나)와 `interface_outcome`(어떻게 끝났나)이 한 row에서 짝을 이루므로, 재생하면 "여기서 세 번 틀리고 통과했다"까지 읽힌다.
	- **도움 요청 버튼**: **assistant 메시지 1건만** 남긴다(`trigger: "help_request"`). PIN과 결정적으로 다른 점은 **말하는 것 자체가 결과물**이라는 것이다 — 서버가 실제로 말을 하는데 그 말이 이력에 없으면 대화를 재생했을 때 중간이 비어 보인다.
	`turn_seq`는 **직전 턴과 같다.** 도움 요청은 새 턴을 여는 것이 아니라 **그 턴 안에서 막힌 것**이다. 새 턴으로 세면 "사용자가 뭔가 새로 요청했다"처럼 읽혀 오히려 틀리다.
</callout>

### 7-2. 후처리 이력은 대화 기록에 넣지 않는다

STT 후처리의 `normalizations` 배열은 **애플리케이션 로그에만** 남긴다. 대화 기록을 오염시키지 않기 위해서다 — 무엇을 무엇으로 바꿨는지는 디버깅에 필요한 정보이지 사람이 나눈 말이 아니다.

`CONVERSATION_MESSAGE.content`는 **텍스트 전용**이고 **오디오는 저장하지 않는다.**

테이블 전체 컬럼과 관계는 <mention-page url="https://app.notion.com/p/3d421aaa2bcb81678c47d41dcb6b58ef">8. ERD (DB 설계)</mention-page>에 있다.

---

## 8. 실패 처리

★ **공통 원칙: 어떤 실패든 대화를 끊지 않는다. 조용히 무시하는 선택지는 없다.**

<table header-row="true" fit-page-width="true">
	<tr>
		<td>실패 지점</td>
		<td>처리</td>
		<td>사용자에게 보이는 것</td>
	</tr>
	<tr>
		<td>**LLM 타임아웃 (8초)**</td>
		<td>**1회 재시도** → 실패 시 **잡담 분기로 폴백**. 잘못 추측해 엉뚱한 업무를 시작하는 것보다 안전하다</td>
		<td>"죄송해요, 방금 건 잘 이해하지 못했어요."</td>
	</tr>
	<tr>
		<td>**LLM 스키마 위반**</td>
		<td>Structured Outputs로 원천 차단. 그래도 발생하면 1회 재요청 → 위와 동일</td>
		<td>동일</td>
	</tr>
	<tr>
		<td>**후보가 카탈로그 밖**</td>
		<td>enum 제약으로 차단됨. 발생 시 **해당 후보만 버리고 나머지는 진행**</td>
		<td>나머지 업무는 정상 진행</td>
	</tr>
	<tr>
		<td>**LLM API 오류**</td>
		<td>잡담 분기로 폴백</td>
		<td>동일</td>
	</tr>
	<tr>
		<td>**TTS 실패 (5초 타임아웃)**</td>
		<td>`audio_url: null`로 내려보내고 **대화는 계속**</td>
		<td>음성 없이 말풍선만 (기능은 안 끊김)</td>
	</tr>
	<tr>
		<td>**TTS 파일 만료 (30분)**</td>
		<td>404 → 위와 동일</td>
		<td>동일</td>
	</tr>
	<tr>
		<td>**온디바이스 STT 인식 실패**</td>
		<td>**서버 요청 자체를 보내지 않고** 그 자리에서 재시도 안내. **횟수 제한 없음**</td>
		<td>"잘 못 들었어요..." (연속 3회면 터치 입력 안내)</td>
	</tr>
	<tr>
		<td>**기기가 STT 미지원 / 권한 거부**</td>
		<td>음성 대화를 시작하지 않고 텍스트 입력 모드로 진입</td>
		<td>"마이크를 쓸 수 없어서, 화면으로 알려주시면 제가 도와드릴게요."</td>
	</tr>
	<tr>
		<td>**업무 실행 중 백엔드 오류**</td>
		<td>해당 단계만 `failed`, 업무 인스턴스는 유지 → 다음 턴에 재개 가능</td>
		<td>"지금은 처리가 안 되네요."</td>
	</tr>
	<tr>
		<td>**SMS 발송 실패**</td>
		<td>**재시도 없이 즉시 알림** — 사용자를 기다리게 두지 않는다</td>
		<td>"문자가 안 보내지네요. 잠시 후 다시 해볼까요?"</td>
	</tr>
	<tr>
		<td>**폴링 30초 초과**</td>
		<td>클라이언트가 **중단**하고 재시도 안내. 무한 폴링 금지</td>
		<td>재시도 안내</td>
	</tr>
</table>

<callout icon="⚠️" color="yellow_bg">
	**응답 생성 실패도 HTTP 200이다.** 폴링 응답의 `status: "failed"`는 에러가 아니다 — 응답 생성에 실패해도 사용자에게 할 말이 있고 그 문구가 본문에 들어 있다. 앱이 이걸 에러 핸들러로 흘려보내면 **말할 문구가 있는데 침묵하게 된다.** HTTP 5xx는 "할 말조차 못 만든" 경우에만 쓴다.
</callout>

---

## 9. 이 파이프라인이 쓰는 수치

<callout icon="⚠️" color="yellow_bg">
	**값의 성격**: 실측·사용자 조사 결과가 아니라 **동작하는 시스템을 만들기 위해 정한 초기값**이다. **코드에 상수를 흩뿌리지 말고 설정 한곳에 모아라** — 리허설에서 어색하면 한 번에 고칠 수 있어야 한다.
</callout>

<table header-row="true" fit-page-width="true">
	<tr>
		<td>항목</td>
		<td>값</td>
		<td>쓰는 곳</td>
		<td>비고</td>
	</tr>
	<tr>
		<td>LLM 타임아웃</td>
		<td>**8초**</td>
		<td>BE</td>
		<td>턴당 1회 호출. 실패 시 잡담 분기 폴백</td>
	</tr>
	<tr>
		<td>LLM 재시도</td>
		<td>**1회**</td>
		<td>BE</td>
		<td>Spring AI retry 설정으로 (코드에 루프 넣지 않음)</td>
	</tr>
	<tr>
		<td>의도 후보 `confidence` 임계값</td>
		<td>**0.7**</td>
		<td>BE</td>
		<td>이상=확정적 발화 / 미만=막연한 발화로 되물음. **폐기 기준 아님**</td>
	</tr>
	<tr>
		<td>LLM에 넣는 최근 대화</td>
		<td>**3턴**</td>
		<td>BE</td>
		<td>재사용되는 정보는 DB에서 조회되므로 길 필요 없음</td>
	</tr>
	<tr>
		<td>LLM 온도</td>
		<td>낮게 (0\~0.3)</td>
		<td>BE</td>
		<td>실값은 리허설에서 확정</td>
	</tr>
	<tr>
		<td>TTS 타임아웃</td>
		<td>**5초**</td>
		<td>BE</td>
		<td>실패 시 `audio_url: null`</td>
	</tr>
	<tr>
		<td>TTS 출력 포맷</td>
		<td>**MP3**</td>
		<td>BE</td>
		<td>전송량 때문에</td>
	</tr>
	<tr>
		<td>TTS 오디오 파일 수명</td>
		<td>**30분**</td>
		<td>BE</td>
		<td>세션 TTL과 동일. 만료 시 404</td>
	</tr>
	<tr>
		<td>STT 사전 항목 수</td>
		<td>**30\~50개**</td>
		<td>BE</td>
		<td>수동 구축 + 리허설 보강</td>
	</tr>
	<tr>
		<td>STT 사전 편집거리 임계값</td>
		<td>자모 편집거리 **1** (초기값)</td>
		<td>BE</td>
		<td>실값은 리허설에서 확정</td>
	</tr>
	<tr>
		<td>세션 유휴 TTL</td>
		<td>**30분**</td>
		<td>BE</td>
		<td>초과 시 세션 `ended`, pending 큐 폐기</td>
	</tr>
	<tr>
		<td>응답 폴링 주기</td>
		<td>**500ms**</td>
		<td>양쪽</td>
		<td>서버가 `poll_after_ms`로 내려보냄 → **앱은 서버 값을 쓴다**</td>
	</tr>
	<tr>
		<td>폴링 최대 대기</td>
		<td>**30초**</td>
		<td>FE</td>
		<td>초과 시 클라이언트가 중단 + 재시도 안내</td>
	</tr>
	<tr>
		<td>대기 피드백 시작</td>
		<td>**1.5초** (5초에 문구 추가)</td>
		<td>FE</td>
		<td>침묵이 고장으로 읽히기 전에 반응</td>
	</tr>
	<tr>
		<td>STT 발화 종료 판정</td>
		<td>무음 **2초**</td>
		<td>FE</td>
		<td>저속 발화를 끊지 않도록 넉넉히</td>
	</tr>
	<tr>
		<td>STT 신뢰도 하한</td>
		<td>**0.5** 미만이면 인식 실패</td>
		<td>FE</td>
		<td>인식기가 신뢰도를 안 주면 결과 유무로만 판정</td>
	</tr>
	<tr>
		<td>인식 실패 → 터치 입력 안내</td>
		<td>**연속 3회**</td>
		<td>FE</td>
		<td>판정 주체는 클라이언트</td>
	</tr>
	<tr>
		<td>재시도·재확인 1회</td>
		<td>**-6**</td>
		<td>BE</td>
		<td>개인화 점수 감점</td>
	</tr>
	<tr>
		<td>혼란 표현 1회</td>
		<td>**-8**</td>
		<td>BE</td>
		<td>개인화 점수 감점</td>
	</tr>
	<tr>
		<td>도움 요청 1회</td>
		<td>**-8**</td>
		<td>BE</td>
		<td>개인화 점수 감점</td>
	</tr>
</table>

> **서버 STT 타임아웃 항목은 없다** — 인식은 기기에서 끝나고 서버는 텍스트부터 받는다.

---

## 10. 설계 근거 요약

<callout icon="💡" color="blue_bg">
	**① 닫힌 집합은 룰, 열린 집합은 LLM**
	금액·날짜 정규화와 채널 판정은 **같은 입력에 항상 같은 값**이 나와야 하므로 룰이다. 자연어를 구조화된 후보 목록으로 바꾸는 일과 안전 범주 분류는 사람이 무슨 말을 할지 미리 다 정의할 수 없는 열린 문제라 LLM이다. 이 기준 하나가 파이프라인의 모든 갈래를 설명한다.
</callout>

<callout icon="💡" color="blue_bg">
	**② 턴당 LLM 1회 — 응집도 때문이다**
	세 종류의 판단이 전부 "새 발화 + 세션 상태"를 본다. 입력이 같은데 세 번 보낼 이유가 없다. 시간을 맞추려던 것이 아니므로, 정확도 이득이 분명하면 쪼개도 된다.
</callout>

<callout icon="💡" color="blue_bg">
	**③ 레지스트리 한 곳이 프롬프트·런타임·화면을 전부 먹인다**
	action 카탈로그를 손으로 쓰지 않고 `ACTION_MASTER`에서 생성하므로, 업무를 추가할 때 고칠 곳이 한 군데다. 카탈로그와 시드가 어긋나 LLM이 없는 ID를 뱉는 사고가 구조적으로 사라진다.
</callout>

<callout icon="💡" color="blue_bg">
	**④ 조용히 무시하지 않는다**
	`confidence`가 낮아도 후보를 버리지 않고 되묻는다. 업무 종류를 특정할 수 없어도(`action_id`가 `null`) 막연한 발화 분기로 보낸다. LLM이 실패해도 잡담 분기로 폴백해 무슨 말이든 한다. **사용자가 분명히 말한 것을 시스템이 조용히 없애는 경로를 만들지 않는다.**
</callout>

<callout icon="💡" color="blue_bg">
	**⑤ 확신이 없으면 손대지 않는다**
	용어 치환이 애매하면 원문을 그대로 두고, 원문과 정규화 결과를 **함께** LLM에 넘긴다. 시각이 없으면 비워두고 추정은 뒤 단계에 맡긴다. 잘못 확정한 값은 되돌리기 어렵지만, 안 채운 값은 다음 단계가 채울 수 있다.
</callout>

<callout icon="💡" color="blue_bg">
	**⑥ 사용자가 하지 않은 말은 기록하지 않는다**
	버튼 탭과 인터페이스 제출은 발화가 아니므로 user 메시지를 만들지 않는다. 다만 **서버가 실제로 한 말은 남긴다** — 그 기록이 다음 턴 LLM의 입력이 되기 때문이다.
</callout>

---

## 11. 아직 정해지지 않은 것

<table header-row="true" fit-page-width="true">
	<tr>
		<td>항목</td>
		<td>현재 상태</td>
	</tr>
	<tr>
		<td>**사투리 처리**</td>
		<td>온디바이스 STT가 사투리를 표준어로 옮겨주는지 검증되지 않았다. 인식기가 사투리를 그대로 받아쓴다면 용어사전에 사투리 항목을 추가해야 하는데, 그 범위는 실측 후에 정한다</td>
	</tr>
	<tr>
		<td>**편집거리 임계값 실값**</td>
		<td>리허설에서 과잉 치환·미치환 비율을 보고 정한다. 초기값은 자모 편집거리 1</td>
	</tr>
	<tr>
		<td>**용어사전의 나머지 항목**</td>
		<td>30\~50개 중 초기 시드 외의 항목은 데모 시나리오 발화를 기준으로 구축하고 리허설에서 보강한다</td>
	</tr>
	<tr>
		<td>**구체 모델·온도 설정**</td>
		<td>리허설에서 확정. 온도는 낮게(0\~0.3) 두되 `empathy_line`만 단조로워질 수 있어, 필요하면 그 필드만 별도 호출로 분리하는 것을 대안으로 남긴다 (지연이 늘어나므로 마지막 수단)</td>
	</tr>
	<tr>
		<td>**Spring AI `strict` 모드**</td>
		<td>구체 클래스·메서드명이 버전마다 다르다. 스키마를 만들어 보내기만 하고 강제하지 않으면 이점이 사라지므로 구현 시 확인한다</td>
	</tr>
	<tr>
		<td>**프롬프트 캐싱 적중 여부**</td>
		<td>요청 프리픽스가 매번 완전히 동일해야 걸린다. 실제 요청 본문을 찍어보고 확인한다</td>
	</tr>
	<tr>
		<td>**장소 확정 일정이 2개 이상일 때 등록 순서**</td>
		<td>"병원도 가고 우체국도 가야 하는데"처럼 후보에 장소 확정 일정이 둘 이상 있을 때의 순서. 발화 언급 순서를 그대로 따르는 것으로 잠정</td>
	</tr>
	<tr>
		<td>**잡담 응답의 길이 상한**</td>
		<td>지금은 말투 원칙의 "2문장" 기준을 따른다</td>
	</tr>
	<tr>
		<td>**TTS 화자·말하기 속도 실값**</td>
		<td>리허설에서 선택</td>
	</tr>
	<tr>
		<td>**호출어(wake word)를 둘지**</td>
		<td>현재 설계는 "말하기" 버튼 탭이 기본이고, 턴 종료 후에는 마이크가 자동으로 다시 열린다</td>
	</tr>
	<tr>
		<td>**큐에 쌓이는 항목 수 상한**</td>
		<td>세션이 살아있는 동안 무한정 쌓이는 것 자체는 막지 않는다. 대화가 길어야 몇 턴 안에 끝나는 서비스 특성상 우선순위가 낮다고 보고 지금은 다루지 않는다</td>
	</tr>
</table>
