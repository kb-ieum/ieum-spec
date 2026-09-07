<callout icon="🧭" color="blue_bg">
	**이 페이지에서 알 수 있는 것**
	- 이음이 무엇이고, 두 서브시스템이 각각 어떤 질문에 답하는지
	- 누구를 위해 만드는지, 어디까지가 이번 범위이고 무엇이 목(mock)인지
	- 데모 시나리오 5개와 시연 페르소나 — 이것이 곧 성공 기준이자 구현 우선순위다
	- 한 턴이 어떻게 처리되는지의 큰 그림과, 팀 전체가 공유해야 할 핵심 설계 결정
	- 기술 스택, Day 0에 먼저 확인할 것, 아직 정해지지 않은 것
</callout>

## 역할별로 다음에 읽을 페이지

이 페이지는 전원 공통이다. 그다음부터는 역할별로 갈린다.

**백엔드 공통 (BE-A / BE-B / BE-C)**
1. <mention-page url="https://app.notion.com/p/3d421aaa2bcb8118bc6ad9e0fe992a86">2. 요구사항</mention-page> — 무엇을 만들어야 하는지의 목록
2. <mention-page url="https://app.notion.com/p/3d421aaa2bcb814eabbdc91b315ccb5d">3. 정책 (인증·확인·대화 안전)</mention-page> — 모든 도메인에 걸리는 제약
3. <mention-page url="https://app.notion.com/p/3d421aaa2bcb8116820cf4d3b1345dc2">6. 시스템 아키텍처</mention-page> — 모듈 경계와 의존 규칙
4. <mention-page url="https://app.notion.com/p/3d421aaa2bcb819cb268e6487fb3320c">9. API 명세</mention-page> · <mention-page url="https://app.notion.com/p/3d421aaa2bcb81678c47d41dcb6b58ef">8. ERD (DB 설계)</mention-page> — 곁에 두고 구현

**BE-A (대화·인지)** 위 공통 다음에 <mention-page url="https://app.notion.com/p/3d421aaa2bcb81d3a113e1359f8ba657">7. 데이터 파이프라인 (STT → 의도 → LLM)</mention-page> → <mention-page url="https://app.notion.com/p/3d421aaa2bcb8191877bc54189000726">5. 대화 설계 (VUI)</mention-page>

**BE-B (판정·방문·일정)** 위 공통 다음에 <mention-page url="https://app.notion.com/p/3d421aaa2bcb81a68399c7e6044a9667">4. 유저 플로우 & 화면</mention-page>의 판정 로직 절

**BE-C (인증·금융)** 위 공통 중 <mention-page url="https://app.notion.com/p/3d421aaa2bcb814eabbdc91b315ccb5d">3. 정책 (인증·확인·대화 안전)</mention-page>을 가장 먼저 정독

**프론트엔드 (FE-F1 / FE-F2)**
1. <mention-page url="https://app.notion.com/p/3d421aaa2bcb8116820cf4d3b1345dc2">6. 시스템 아키텍처</mention-page> — 특히 "서버가 화면 전환을 지시한다"는 부분
2. <mention-page url="https://app.notion.com/p/3d421aaa2bcb819cb268e6487fb3320c">9. API 명세</mention-page> — 대화 응답 봉투와 `next` 스키마
3. <mention-page url="https://app.notion.com/p/3d421aaa2bcb81a68399c7e6044a9667">4. 유저 플로우 & 화면</mention-page> — 화면 24개
4. <mention-page url="https://app.notion.com/p/3d421aaa2bcb8191877bc54189000726">5. 대화 설계 (VUI)</mention-page> — 앱이 소유하는 문구

**AI (프롬프트·파이프라인)**
1. <mention-page url="https://app.notion.com/p/3d421aaa2bcb81d3a113e1359f8ba657">7. 데이터 파이프라인 (STT → 의도 → LLM)</mention-page>
2. <mention-page url="https://app.notion.com/p/3d421aaa2bcb8191877bc54189000726">5. 대화 설계 (VUI)</mention-page>
3. <mention-page url="https://app.notion.com/p/3d421aaa2bcb814eabbdc91b315ccb5d">3. 정책 (인증·확인·대화 안전)</mention-page> — 대화 안전 원칙이 프롬프트의 분류 기준이 된다
4. <mention-page url="https://app.notion.com/p/3d421aaa2bcb819cb268e6487fb3320c">9. API 명세</mention-page> — 대화 응답이 최종 출력 형식

**디자인**
1. <mention-page url="https://app.notion.com/p/3d421aaa2bcb81a68399c7e6044a9667">4. 유저 플로우 & 화면</mention-page> — 화면 24개와 전환 규칙
2. <mention-page url="https://app.notion.com/p/3d421aaa2bcb8191877bc54189000726">5. 대화 설계 (VUI)</mention-page> — 말과 화면이 같이 움직인다
3. <mention-page url="https://app.notion.com/p/3d421aaa2bcb814eabbdc91b315ccb5d">3. 정책 (인증·확인·대화 안전)</mention-page> — 확인 화면이 생략될 수 없는 이유

용어가 낯설면 <mention-page url="https://app.notion.com/p/3d421aaa2bcb81469c63db5cb594cae8">10. 용어집</mention-page>을 곁에 둔다.

<table_of_contents/>

---

## 1. 이음은 무엇인가

**이음은 금융 소외지역 고령층을 위한 AI 음성 금융 말벗 앱이다.** 시니어 전용 Flutter 앱 하나이고, 사용자는 앱과 **말로** 대화한다. 일상 대화를 나누다가 그 안에서 금융 이벤트를 감지하면, 비대면으로 되는 일(조회·송금·공과금·일정)은 이음이 **직접 끝까지 처리**하고, 대면이 꼭 필요한 일(통장 실물 수령, 상담)은 포기시키는 대신 **할 수 있는 데까지 먼저 처리**한 뒤 남은 방문만 남긴다. 그 남은 방문조차 이미 잡혀 있는 다른 일정과 **위치·시간을 맞춰** 예약 초안으로 제안한다. 한 줄로 줄이면 — "안 되는 건 안 된다"가 아니라 **헛걸음 없이 끝까지 도와준다**는 것이 이 서비스의 주장이다.

### 1-1. 무엇을 문제로 보는가

금융 소외지역 고령층은 **어려움을 두 겹으로** 겪는다.

1. **디지털 금융 서비스에 접근하기 어렵다.** 앱은 자녀가 깔아줬지만 화면이 작고 단계가 많으며, 한 번 막히면 물어볼 사람이 없다.
2. **그래서 대면으로 가야 하는데, 가는 것 자체가 부담이다.** 읍·면 지역에서 지점까지의 이동은 하루의 큰 일이고, 갔는데 서류가 하나 빠져 헛걸음하는 일이 실제로 벌어진다.

기존 해법은 대개 둘 중 하나만 본다 — 글씨를 키워 앞의 문제만 다루거나, 지점 위치를 알려주며 뒤의 문제만 다룬다. **이음은 음성 말벗이라는 하나의 접점에서 두 문제를 함께 다룬다.** 앞은 "AI가 대신 끝까지 해준다"로, 뒤는 "가야 한다면 최소한만, 그것도 이미 가는 길에"로 푼다.

이 문제 정의가 곧 심사 대응 논리이기도 하다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>평가축</td>
		<td>이 프로젝트가 대는 근거</td>
	</tr>
	<tr>
		<td>문제정의부합성</td>
		<td>고령층의 이중 어려움(접근 + 이동)을 문제로 명시하고, 음성 AI 말벗이라는 하나의 접점으로 둘을 함께 다룬다</td>
	</tr>
	<tr>
		<td>기술완성도</td>
		<td>데모 시나리오 5개가 발화 → 의도 분류 → 채널 판정 → 실제 인증·거래 처리 → 음성 응답까지 **엔드투엔드로** 도는지가 판단 근거</td>
	</tr>
	<tr>
		<td>실현가능성</td>
		<td>실제 존재하는 인프라(오픈뱅킹 계좌실명조회·출금이체, 지오코딩)를 전제로 설계했고, **어댑터만 채우면 실 서비스로 간다**는 구조를 보여준다. 오픈뱅킹으로 커버되지 않는 부분도 함께 밝힌다</td>
	</tr>
	<tr>
		<td>창의성·차별성</td>
		<td>"안 되는 건 안 된다"가 아니라 **단계 단위로 쪼개 할 수 있는 데까지 먼저 처리**하고, 남은 방문마저 다른 일정과 위치·시간을 이중으로 맞춘다는 구조 자체</td>
	</tr>
	<tr>
		<td>발표전달력</td>
		<td>시나리오 5개가 그대로 발표 흐름이 된다 — 오전에 흘린 병원 이야기가 오후 은행 업무 안내에서 다시 쓰이는 **완결된 하루**</td>
	</tr>
</table>

### 1-2. 두 서브시스템

차별점 두 가지가 그대로 두 서브시스템이고, 코드 패키지도 둘로 갈린다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>시스템</td>
		<td>답하는 질문</td>
		<td>구성 규칙</td>
		<td>패키지</td>
	</tr>
	<tr>
		<td>**금융접근실패탐지시스템** (FAFDS)</td>
		<td>"이 업무, 어디까지 비대면으로 끝낼 수 있나?" + "이 사람이 지금 혼자 해낼 수 있나?"</td>
		<td>`CHN-01` 단계 분해·채널 판정 / `CHN-02` 개인화 점수 / `CHN-03` 진행 추적</td>
		<td>`channel`</td>
	</tr>
	<tr>
		<td>**방문 최적화 시스템**</td>
		<td>"언제, 어디서 가는 게 최선인가?"</td>
		<td>`VISIT-02` 초안 생성 / `VISIT-03` 최적화 / `VISIT-04` 확정</td>
		<td>`visit`</td>
	</tr>
</table>

두 시스템은 하는 일의 **종류**가 다르다. 앞은 "이 사용자가 이 업무를 비대면으로 끝낼 수 있는가"를 예측하는 **판정기**이고, 뒤는 "언제 어디로 가는 게 최선인가"를 푸는 **일정 최적화기**다. 그래서 상위 우산 개념을 두지 않고 각자 이름을 준다. 둘은 순서로 이어질 뿐(`CHN-01` 판정 → `VISIT-02` 초안 생성) 공유하는 로직이 없다.

<callout icon="💡" color="blue_bg">
	**두 시스템 모두 룰 기반이다 — LLM을 쓰지 않는다.** 채널 판정도 점수 계산도 방문 최적화도 전부 순수 계산 로직이고 외부 의존이 없다. LLM은 발화 파싱에만 쓴다. 덕분에 이 두 모듈은 단위 테스트가 쉽고, 데모에서 같은 입력에 같은 답이 나온다.
</callout>

### 1-3. 핵심 차별점 한 장

```mermaid
flowchart TD
    A["일상 대화 (말벗)"] --> B{"금융 이벤트 감지"}
    B -->|"업무 아님"| A
    B -->|"금융 업무"| C["CHN-01 단계 분해 + 단계별 채널 판정"]
    C --> D{"이 단계, 비대면으로 되나?"}
    D -->|"된다"| E{"CHN-02 지금 혼자 해낼 수 있나?"}
    E -->|"점수 충분"| F["이음이 직접 끝까지 처리<br>조회 · 송금 · 공과금 · 일정"]
    E -->|"점수 미달"| G["대면 전환 제안<br>조용히 전환하지 않고 물어본다"]
    D -->|"안 된다"| H["최대 선처리<br>비대면 단계를 먼저 전부 끝낸다"]
    G --> H
    H --> I["남은 방문을 패키지로<br>접수번호 · 준비물 · 예상 소요시간"]
    I --> J["VISIT-02 예약 초안 자동 생성"]
    J --> K["VISIT-03 이미 잡힌 일정과 위치·시간 맞춤"]
    K --> L["VISIT-04 사용자가 확인하고 신청<br>여기서만 예약 생성 + 슬롯 차감"]
```

읽는 법 세 가지.

- **왼쪽 위에서 시작한다.** 사용자는 "송금해줘"라고 앱을 여는 것이 아니라 그냥 말을 걸고, 업무는 그 대화 안에서 발견된다.
- **가운데 두 번의 판정이 FAFDS다.** 첫 판정은 업무의 성질(`CHN-01`), 두 번째는 사용자의 지금 상태(`CHN-02`)를 본다. 업무는 되는데 사람이 헤매는 경우가 두 번째 갈래다.
- **오른쪽 아래 네 단계가 방문 최적화다.** 초안은 몇 번이든 갱신되지만 **실제 예약이 생기고 슬롯이 차감되는 것은 사용자가 신청하는 마지막 한 지점뿐이다.**

---

## 2. 액터와 범위

<callout icon="💡" color="blue_bg">
	**규모 감각** — 앱 화면 **24개**, API 엔드포인트 **48개**, 시연 페르소나 **3명**, 다단계로 구현되는 금융 업무 **1종**(통장 재발급). 지점·슬롯·계좌·거래·카드·보험은 전부 시드 또는 목데이터다. 무박 3일에 다섯 명이 만드는 양이라는 전제로 범위가 잘려 있다.
</callout>

### 2-1. 액터는 시니어 하나뿐

**이 시스템에 등장하는 사용자는 시니어 한 종류다.** 보호자 앱도, 기관 담당자 콘솔도 없다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>후보였던 액터</td>
		<td>현재 상태</td>
		<td>근거</td>
	</tr>
	<tr>
		<td>보호자</td>
		<td>**별도 계정·앱·역할 없음.** 시니어 계정에 등록하는 연락처 + SMS 알림으로만 축소되고, 그마저 스트레치</td>
		<td>발표 시나리오 전체에서 보호자가 한 번도 등장하지 않는다. 액터를 세우면 계정·인증·권한 분기가 통째로 따라오는데 데모에서 보여줄 장면이 없다</td>
	</tr>
	<tr>
		<td>기관(은행) 담당자</td>
		<td>**액터로 두지 않는다.** 지점과 시간대별 슬롯을 마스터 데이터로 관리하고, 예약 확정·취소 시 가용 인원을 증감시키는 카운터 방식이다 (`FR-C-VISIT-01`)</td>
		<td>담당자 계정·로그인·승인 콘솔을 만들어도 데모에서는 시드 데이터와 구분되지 않는다. 액터 없이도 예약 생애주기가 그대로 성립한다</td>
	</tr>
</table>

<callout icon="💡" color="blue_bg">
	**이게 구현에서 뜻하는 것**: 권한 분기가 존재하지 않는다. 인가 규칙을 만들지 않고, 역할 기반 접근 제어도 두지 않는다. 서버 보안 설정은 **JWT 검증 필터 하나**로 끝난다.
</callout>

### 2-2. Phase 1 · 2 · 3

<table header-row="true" fit-page-width="true">
	<tr>
		<td>Phase</td>
		<td>내용</td>
		<td>이번 범위</td>
	</tr>
	<tr>
		<td>1</td>
		<td>발화 기반 금융 업무 분석 — 말에서 업무 종류와 필요 정보를 뽑아 분류</td>
		<td>MVP</td>
	</tr>
	<tr>
		<td>2</td>
		<td>비대면 금융 업무 처리 — 음성 송금 등을 끝까지 실행</td>
		<td>MVP</td>
	</tr>
	<tr>
		<td>3</td>
		<td>대면 금융 업무 방문 지원 및 보호자 연결</td>
		<td>방문 지원은 MVP / **보호자 연결은 스트레치**</td>
	</tr>
</table>

### 2-3. MVP에 들어가는 것

아래는 전부 만들어야 한다. 상세 정의는 <mention-page url="https://app.notion.com/p/3d421aaa2bcb8118bc6ad9e0fe992a86">2. 요구사항</mention-page>에 있다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>그룹</td>
		<td>요구사항</td>
		<td>범위 메모</td>
	</tr>
	<tr>
		<td>공통 인증</td>
		<td>`FR-C-AUTH-01 ~ 07` — PIN·생체·SMS·출금동의 인증, 로그인 세션, 민감정보 게이트, 로그아웃</td>
		<td>생체는 서버 검증까지 구현, 앱 쪽 서명만 미구현 (7-2절)</td>
	</tr>
	<tr>
		<td>**채널 판정 (FAFDS)**</td>
		<td>`FR-C-CHN-01` 단계별 채널 판정 · `FR-C-CHN-02` 개인화 오버레이 · `FR-C-CHN-03` 진행 추적</td>
		<td>국민은행 단일 은행. 다단계 업무는 `FR-S-FIN-07` 하나만 실제 구현</td>
	</tr>
	<tr>
		<td>대화</td>
		<td>`FR-S-CONV-01` 음성 대화 시작·종료</td>
		<td>세션을 명시적으로 열지 않는다 — 첫 발화가 곧 시작</td>
	</tr>
	<tr>
		<td>계정·계좌</td>
		<td>`FR-S-AUTH-01 ~ 03` 회원가입 · 최초 계좌 연동 · 출금동의 재동의</td>
		<td>연동은 SMS 인증으로 대체 실행</td>
	</tr>
	<tr>
		<td>금융 업무</td>
		<td>`FR-S-FIN-01 ~ 14` 전부</td>
		<td>조회·실행·대면연계·안내 전 범위</td>
	</tr>
	<tr>
		<td>생활 일정</td>
		<td>`FR-S-LIFE-01` 등록(장소·좌표 포함) · `FR-S-LIFE-02` 알림 · `FR-S-LIFE-04` 수정·삭제</td>
		<td>등록된 일정이 방문 최적화의 입력이 된다</td>
	</tr>
	<tr>
		<td>**방문 최적화**</td>
		<td>`FR-S-VISIT-03` 일정 최적화 제안 (위치 + 시간 이중 확인)</td>
		<td>지오코딩 없이 좌표 하드코딩</td>
	</tr>
	<tr>
		<td>지점·예약</td>
		<td>`FR-C-VISIT-01` 지점·슬롯 마스터 · `FR-C-VISIT-02` 초안 자동 생성 · `FR-S-VISIT-04` 확인·수정·신청</td>
		<td>지점은 소수를 좌표 포함해 시드</td>
	</tr>
	<tr>
		<td>비기능</td>
		<td>`NFR-ACC-01 ~ 03` · `NFR-PERF-02`</td>
		<td>품질 기준으로 전 기능에 적용</td>
	</tr>
</table>

### 2-4. 스트레치 — 시간이 남을 때만

<callout icon="🧪" color="gray_bg">
	**보호자 등록·알림** (`FR-S-GRD-01 ~ 03`) — 보호자 등록(이름·관계·전화번호 + SMS 인증), 목록 조회·삭제, 대면 업무 SMS 알림.
	**데모 시나리오에 없고 화면도 정의되어 있지 않다.** 설정 화면에 항목 자리만 있다.
	그 결과 `CHN-02` 점수의 "최근 보호자 개입 이력" 요인은 데이터가 쌓일 경로가 없어 **항상 만점 10으로 고정**된다. 발표에서 이 요인을 언급하면 "그 데이터는 어디서 오냐"는 질문을 받는다 — 언급하지 않거나 실 서비스 확장 요인으로만 소개한다.
</callout>

"확장" 티어는 **비어 있다.** 유일한 후보였던 기관 담당자 콘솔이 액터와 함께 사라지면서 티어 자체가 비었다.

---

## 3. 데모 시나리오 5개 (+3-B)

<callout icon="⚠️" color="yellow_bg">
	**이 5개(+3-B)가 오류 없이 처음부터 끝까지 돌면 성공이다.** 성공 기준이자 **구현 우선순위**이기도 하다 — 무엇부터 짤지 헷갈리면 이 순서를 따른다. 시나리오에 등장하지 않는 기능은 나중이다.
</callout>

<table header-row="true" fit-page-width="true">
	<tr>
		<td>#</td>
		<td>시나리오</td>
		<td>핵심 확인 포인트</td>
		<td>관련 요구사항</td>
	</tr>
	<tr>
		<td>**1**</td>
		<td>**말벗 — 일상 대화 중 일정 등록.** "화요일에 병원 좀 가야겠어" → 공감 한마디 + "적어둘까요?" → 등록</td>
		<td>무심코 흘린 말을 **조용히 저장하지 않는다** (확인 필수). 장소·좌표까지 저장한다. ★ 이 일정이 5번의 입력이 된다</td>
		<td>`FR-S-LIFE-01`</td>
	</tr>
	<tr>
		<td>**2**</td>
		<td>**음성 조회** — 계좌·카드</td>
		<td>민감정보 게이트(5분)를 통과한 뒤 결과를 음성 + 화면으로</td>
		<td>`FR-S-FIN-01`/`02`, `FR-C-AUTH-06`</td>
	</tr>
	<tr>
		<td>**3**</td>
		<td>**음성 송금** — "딸한테 5만원"</td>
		<td>확인 화면 → PIN → 실행. **페르소나 A로 진행**</td>
		<td>`FR-S-FIN-04`, `FR-C-AUTH-01`</td>
	</tr>
	<tr>
		<td>**3-B**</td>
		<td>**개인화 대면 전환 제안** — 같은 송금을 **페르소나 B로** 다시</td>
		<td>재시도·혼란 표현이 쌓여 `CHN-02` 점수가 55 미만으로 → **조용히 전환하지 않고** `S-CHANNEL-SWITCH-SUGGEST`로 물어본다. "계속 해보기"를 고르면 **같은 업무 인스턴스 안에서 다시 제안하지 않는 것**까지 확인</td>
		<td>`FR-C-CHN-02`</td>
	</tr>
	<tr>
		<td>**4**</td>
		<td>**대면 업무 판정 + 최대 선처리** — "통장 재발급하고 싶어"</td>
		<td>**"대면이 필요합니다"를 먼저 말하지 않는다.** 신청 단계를 비대면으로 즉시 처리해 접수번호를 발급하고, 남은 것(실물 수령)만 안내</td>
		<td>`FR-S-FIN-07`, `FR-C-CHN-01`</td>
	</tr>
	<tr>
		<td>**5**</td>
		<td>**방문 일정 최적화 + 사용자 확정**</td>
		<td>초안 자동 생성 → 1번의 병원 일정을 찾아 초안 갱신 → 사용자가 신청 → **이때 비로소** 예약 생성 + 슬롯 차감. 위치·시간이 안 맞으면 **초안이 그대로 유지**되는 것도 확인 대상</td>
		<td>`FR-C-VISIT-02`, `FR-S-VISIT-03`/`04`</td>
	</tr>
</table>

<callout icon="💡" color="blue_bg">
	**시나리오 1 → 5의 셋업-페이백이 발표의 핵심이다.**
	오전에 지나가듯 흘린 병원 이야기가 오후 은행 업무 안내에서 다시 쓰인다. 1번에서 등록된 일정이 5번에서 예약 초안을 갱신하는 근거가 되므로, **1번이 실패하면 5번의 하이라이트가 사라진다.** 데모 편의로 병원 일정 시드를 플래그로 켤 수 있게 준비해 두는 것은 이 때문이다(9절).
	나머지 시나리오도 서로 물려 있다 — 4번의 대면 판정이 5번의 방문을 만들고, 3번과 3-B는 같은 업무를 페르소나만 바꿔 두 번 보여준다.
</callout>

### 3-1. 시연 페르소나 3명

셋 다 독거·70대 이상·자녀가 설치해준 앱만 간신히 쓰는 사람이고, **다른 것은 앱 숙련도뿐이다.** `CHN-02`가 재는 축이 "그 사람이 어떤 사람인가"가 아니라 "이 업무를 지금 혼자 끝낼 수 있는 상태인가"이기 때문이다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>항목</td>
		<td>**A — 박정순**</td>
		<td>**B — 김순자**</td>
		<td>**C — 이말녀**</td>
	</tr>
	<tr>
		<td>나이 / 거주</td>
		<td>72세, 읍 지역</td>
		<td>78세, 면 지역</td>
		<td>81세, 면 지역</td>
	</tr>
	<tr>
		<td>앱 사용</td>
		<td>6개월째, 송금까지 혼자 함</td>
		<td>2개월째, 조회는 익숙하나 송금은 아직</td>
		<td>가입 직후</td>
	</tr>
	<tr>
		<td>전화번호 (시드)</td>
		<td>`01011110001`</td>
		<td>`01011110002`</td>
		<td>`01011110003`</td>
	</tr>
	<tr>
		<td>`signup_date`</td>
		<td>180일 전</td>
		<td>60일 전</td>
		<td>3일 전</td>
	</tr>
	<tr>
		<td>`total_completed_tasks`</td>
		<td>42</td>
		<td>9</td>
		<td>0</td>
	</tr>
	<tr>
		<td>`recent_30d_frequency`</td>
		<td>14</td>
		<td>4</td>
		<td>1</td>
	</tr>
	<tr>
		<td>송금 `success_rate`</td>
		<td>0.90</td>
		<td>0.60</td>
		<td>이력 없음 (22점으로 처리)</td>
	</tr>
	<tr>
		<td>**송금 시작 점수**</td>
		<td>**86**</td>
		<td>**61**</td>
		<td>**58**</td>
	</tr>
	<tr>
		<td>쓰이는 데모</td>
		<td>시나리오 2 · 3 · 4 · 5</td>
		<td>**3-B (대면 전환)**</td>
		<td>예비</td>
	</tr>
</table>

<callout icon="⚠️" color="yellow_bg">
	**페르소나 B의 시작 점수 61이 시나리오 3-B의 전제다.**
	재시도 1회(−6) + 혼란 표현 1회(−8) = 47점 → 임계값 55 미만 → 전환 제안이 **2\~3턴 안에** 뜬다.
	시드 값이 어긋나면 점수가 달라져 제안이 안 뜨거나 너무 일찍 떠서 **데모가 성립하지 않는다.** 구현 후 A=86 / B=61 / C=58이 실제로 나오는지 반드시 검산할 것.
</callout>

---

## 4. 서비스가 돌아가는 방식 — 한 턴의 큰 그림

사용자가 한 번 말하고 응답을 듣기까지가 **한 턴**이다. 이 앱의 거의 모든 동작이 이 루프 위에 얹혀 있다.

```mermaid
sequenceDiagram
    participant U as 시니어
    participant App as Flutter 앱
    participant BE as Spring Boot 서버
    participant LLM as OpenAI
    participant TTS as Typecast
    U->>App: 발화
    App->>App: 온디바이스 STT — 인식 성공·실패 판정, 실패면 여기서 재시도 안내
    App->>BE: POST /conversations/messages (텍스트 + stt_meta)
    BE-->>App: request_id 즉시 반환 (status=processing)
    App->>App: 1.5초 지나면 대기 피드백 시작
    BE->>BE: 금융 도메인 후처리 — 용어사전 · 숫자/날짜 정규화
    BE->>LLM: 턴 파싱 1회 — 응답여부 + 의도 후보 + 안전범주 + 공감 한마디
    LLM-->>BE: 구조화 출력
    BE->>BE: 대화 오케스트레이터 큐 판단 → CHN-01 → CHN-02 → CHN-03
    BE->>TTS: 음성 합성 1회 (동기)
    TTS-->>BE: MP3 저장
    BE->>BE: 메시지 status=ready
    loop 준비될 때까지
        App->>BE: GET /conversations/messages/request_id
    end
    BE-->>App: message + audio_url + next
    App->>App: NextHandler가 next를 화면으로 번역
    App->>U: 음성 재생 + 화면 전환
```

핵심만 짚으면 이렇다.

- **음성 인식은 기기에서 끝난다.** 서버가 받는 것은 오디오가 아니라 **텍스트 한 줄**이다. 서버 입장에서 한 턴의 입력은 프롬프트 문자열 하나다.
- **동기 응답을 기다리지 않는다.** 요청을 접수하고 `request_id`를 즉시 돌려준 뒤 앱이 폴링한다. 그래야 응답이 늦어도 앱이 침묵하지 않고 대기 피드백을 띄울 수 있다.
- **외부 호출은 턴당 2회가 기본이다** — LLM 1회 + TTS 1회. LLM은 세 종류의 판단(응답 여부·의도 파싱·안전 분류)과 공감 문구 생성을 **한 호출에 합쳐서** 한다.
- **응답의 마지막 필드가 `next`다.** 다음에 무엇을 할지는 서버가 정하고 앱은 그것을 화면으로 번역한다.

<callout icon="💡" color="blue_bg">
	**대화 응답의 모양** — 모든 대화 턴이 같은 봉투를 돌려준다.
	`message`(항상 존재, TTS와 말풍선 공용) · `audio_url`(null 가능) · `next`(`kind`·`id`·`data`) · `context.action_progress_id`(업무 진행 중일 때).
	`next.kind`는 `action`과 `state` 둘뿐이고, 더 진행할 것이 없으면 `next`는 null이다. 필드별 스키마와 상태 코드는 <mention-page url="https://app.notion.com/p/3d421aaa2bcb819cb268e6487fb3320c">9. API 명세</mention-page>에 있다.
</callout>

### 4-1. 서버는 일곱 덩어리다

같은 애플리케이션 안이지만 패키지로 갈라 둔다. 마이크로서비스로 쪼개지 않는 이유는 단순하다 — 기간 안에 쪼갤 이유가 없고, 다섯 명이 한 저장소에서 병렬로 작업하기에는 패키지 경계만 명확하면 충분하다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>모듈</td>
		<td>하는 일</td>
	</tr>
	<tr>
		<td>대화 오케스트레이터 (`conversation`)</td>
		<td>세션 상태·업무 대기열·턴 진행. 세션 저장소는 인메모리 + TTL</td>
	</tr>
	<tr>
		<td>발화 처리 (`nlu`)</td>
		<td>금융 도메인 후처리 → LLM 파싱 → 의도 후보 + 잔여 텍스트. 인식은 이미 끝났고 **여기는 텍스트부터** 시작한다</td>
	</tr>
	<tr>
		<td>금융접근실패탐지시스템 (`channel`)</td>
		<td>`CHN-01` 단계 분해·채널 판정 / `CHN-02` 개인화 점수 / `CHN-03` 진행 추적·신호</td>
	</tr>
	<tr>
		<td>방문 최적화 시스템 (`visit`)</td>
		<td>`VISIT-02` 초안 생성 / `VISIT-03` 최적화 / `VISIT-04` 확정</td>
	</tr>
	<tr>
		<td>금융 업무 (`finance`)</td>
		<td>조회 · 실행 · 대면 연계. 어댑터 뒤는 전부 목데이터</td>
	</tr>
	<tr>
		<td>인증 (`auth`)</td>
		<td>PIN·생체·SMS 검증, 세션 토큰, 민감정보 게이트</td>
	</tr>
	<tr>
		<td>일정·알림 (`schedule`)</td>
		<td>일정 등록·수정·삭제, 스케줄러가 푸시 발송</td>
	</tr>
</table>

**`channel`과 `visit`은 외부 의존이 없는 순수 계산 로직으로 유지한다** — 룰 기반을 택한 이득이 여기서 실제로 나온다.

### 4-2. 어떤 실패든 대화를 끊지 않는다

"조용히 무시하는 선택지는 없다"가 대화 안전 원칙의 핵심이다. 실패해도 사용자에게는 반드시 무언가가 들린다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>실패 지점</td>
		<td>처리</td>
		<td>사용자에게 보이는 것</td>
	</tr>
	<tr>
		<td>온디바이스 인식 실패</td>
		<td>**서버에 요청 자체를 보내지 않고** 그 자리에서 재시도 안내. 횟수 제한 없음</td>
		<td>"잘 못 들었어요, 한 번만 더 말씀해 주시겠어요?" (연속 3회면 터치 입력 안내)</td>
	</tr>
	<tr>
		<td>기기가 인식을 지원하지 않음 / 마이크 권한 거부</td>
		<td>음성 대화를 시작하지 않고 텍스트 입력 모드로 진입</td>
		<td>"마이크를 쓸 수 없어서, 화면으로 알려주시면 제가 도와드릴게요."</td>
	</tr>
	<tr>
		<td>LLM 파싱 실패·타임아웃</td>
		<td>업무로 라우팅하지 않고 **잡담 분기로 폴백** — 잘못 추측해 엉뚱한 업무를 시작하는 것보다 안전하다</td>
		<td>"죄송해요, 방금 건 잘 이해하지 못했어요."</td>
	</tr>
	<tr>
		<td>LLM 응답이 스키마를 벗어남</td>
		<td>1회 재요청 → 그래도 실패하면 위와 동일</td>
		<td>동일</td>
	</tr>
	<tr>
		<td>TTS 실패</td>
		<td>텍스트만 화면에 표시하고 대화는 계속</td>
		<td>음성 없이 말풍선만 뜬다 (기능은 안 끊긴다)</td>
	</tr>
	<tr>
		<td>SMS 발송 실패</td>
		<td>재시도 없이 즉시 알린다 — 기다리게 두지 않는다</td>
		<td>"문자가 안 보내지네요. 잠시 후 다시 해볼까요?"</td>
	</tr>
	<tr>
		<td>업무 실행 중 서버 오류</td>
		<td>해당 단계만 실패로 두고 **업무 인스턴스는 유지** — 다음 턴에 이어갈 수 있다</td>
		<td>"지금은 처리가 안 되네요. 잠시 후 다시 해볼까요?"</td>
	</tr>
</table>

파이프라인 내부(후처리 규칙·프롬프트 설계·라우팅)는 <mention-page url="https://app.notion.com/p/3d421aaa2bcb81d3a113e1359f8ba657">7. 데이터 파이프라인 (STT → 의도 → LLM)</mention-page>, 모듈 경계와 실패 폴백의 상세는 <mention-page url="https://app.notion.com/p/3d421aaa2bcb8116820cf4d3b1345dc2">6. 시스템 아키텍처</mention-page>를 본다.

---

## 5. 핵심 설계 결정과 그 이유

이 표가 이 페이지에서 가장 중요하다. **여기 있는 것을 모르고 코드를 짜면 되돌려야 한다.**

<table header-row="true" fit-page-width="true">
	<tr>
		<td>결정</td>
		<td>이유</td>
		<td>이게 팀원에게 뜻하는 것</td>
	</tr>
	<tr>
		<td>**서버가 화면 전환을 지시한다** — 대화 응답의 `next`가 다음을 정한다</td>
		<td>사용자가 무슨 말을 하느냐에 따라 다음이 달라지므로 클라이언트가 다음 화면을 미리 알 수 없다. 최상위 응답 필드를 화면 수만큼 늘리지 않기 위해 하나의 봉투로 통합했다</td>
		<td>**FE**: 앱의 중심은 화면이 아니라 `NextHandler` 하나다. 이걸 먼저 만들고 화면을 붙인다. 예외는 둘 — 예약 상세에서 지점·슬롯 선택으로 가는 내부 이동, 그리고 설정·목록류 화면. / **BE**: 화면 ID를 응답에 담지 않는다. 서버는 "무엇을 해야 하는지"만 말한다</td>
	</tr>
	<tr>
		<td>**STT는 온디바이스, 서버는 텍스트만 받는다**</td>
		<td>외부 STT 왕복이 통째로 사라지고, 원시 음성이 네트워크를 나가지 않으며, 오디오 업로드가 없어 읍·면 지역 회선에 유리하고, STT 호출 비용이 0이 된다</td>
		<td>**FE**: "제대로 알아들었는가"의 판정이 앱 책임이다 — 인식 성공·실패, 재시도 안내, 연속 3회 실패 시 터치 입력 전환. / **BE·AI**: 인식기를 튜닝할 수 없으므로 **금융 도메인 후처리(용어사전·숫자/날짜 정규화)가 품질을 올릴 유일한 수단**이다. 중요도가 오히려 올라간다</td>
	</tr>
	<tr>
		<td>**업무 진행 중(`next.kind`가 `action`)에는 마이크를 닫는다.** 대신 "잘 모르겠어요" 버튼을 둔다. 단 일정 등록·수정 화면(`voice_confirm` action)은 예/아니오만 받도록 마이크를 연다</td>
		<td>화면을 보며 한 혼잣말이 금액을 바꾸는 오인식 사고를 막고, "필드 갱신인가 새 업무인가 잡담인가"의 판정 분기를 없애고, 시연 중 STT 오작동이 업무 한복판을 망치는 것을 막는다. 일정 등록·수정만 예외인 이유는 값이 돈이 아니고, 받는 말이 "응"·"아니"뿐이라 오인식이 값을 바꿀 수 없기 때문이다</td>
		<td>**FE**: 업무 화면에서는 값을 화면으로만 채운다. 마이크를 열지 말지는 응답의 `next.data.voice_confirm` 값으로만 판단한다 — 화면 ID로 하드코딩하지 않는다. `S-TASK-SLOT` 하단의 **"잘 모르겠어요" 버튼은 이 결정의 전제 조건이지 부가 기능이 아니다** — 막힌 사용자를 가두지 않겠다는 약속이다. / **BE**: 그 버튼은 `POST /actions/{action_progress_id}/help`를 호출한다. LLM을 태우지 않지만 **기록은 남겨** 다음 턴 프롬프트의 입력이 된다. `voice_confirm` action이 열려 있는 동안의 발화는 예/아니오 확인으로만 해석하고, **음성으로 값을 바꾸는 경로는 없다**</td>
	</tr>
	<tr>
		<td>**게이트와 업무 단계를 `ACTION_MASTER` 하나로 통합.** `next.kind`는 `action` / `state` 2종</td>
		<td>클라이언트 입장에서 PIN 넣고 제출하는 것과 송금 값 채워 제출하는 것이 같은 동작이다. 판별 기준은 **돌려줄 것이 있느냐 없느냐** 하나면 충분하다</td>
		<td>레지스트리 1벌, 페이로드 저장소 1벌(`ACTION_PROGRESS`), 결과 반환 엔드포인트 1개(`POST /actions/{action_progress_id}/complete`). 와이어에 나가는 진행 식별자도 `action_progress_id` 하나뿐이다. 서버 내부의 `family` 구분은 와이어에 나가지 않는다</td>
	</tr>
	<tr>
		<td>**금융 연동은 오픈뱅킹 단일 체계.** 마이데이터는 쓰지 않는다</td>
		<td>제도가 둘이면 인증 흐름·동의 관리·토큰 체계가 각각 생겨 설명할 것만 늘어난다. 오픈뱅킹 하나로 **조회와 이체가 모두 커버**된다</td>
		<td>계좌 연동은 두 단계다 — ① 계좌 등록(조회 권한) ② 출금이체 동의(이체 권한). **화면에서 두 항목으로 구분해 보여준다**("조회만 되는 줄 알았는데 돈이 나갔다"를 막는다). 재동의가 필요한 것은 ②뿐이라 만료돼도 조회는 계속 된다. 해커톤에서는 둘 다 SMS 인증으로 대체 실행되지만 **화면 구성은 그대로 시연한다**</td>
	</tr>
	<tr>
		<td>**인증 재시도 무제한, PIN 잠금 없음** (`NFR-ACC-01`)</td>
		<td>계좌·거래가 전부 목데이터라 실제 자산 위험이 없고, 잠금·해제·복구 흐름을 만들면 화면과 상태가 늘며, **시연 도중 잠기면 데모가 중단된다**</td>
		<td>PIN·SMS·값 입력 **모든 재시도에 횟수 제한을 넣지 않는다.** 타임아웃으로 대화를 끊지도 않는다. 연속 3회 인식 실패 시에만 터치 입력 UI를 노출한다. 접근성 원칙에 예외 조항이 없다는 뜻이기도 하다</td>
	</tr>
	<tr>
		<td>**응답 속도 목표는 없다. 대기 피드백만 있다** (`NFR-PERF-02`)</td>
		<td>실측 없이 정한 수치가 "이 구조를 깨면 목표가 불가능하다"는 금지 조항으로 굳어 설계를 잠그는 것을 피한다. 지금 필요한 것은 침묵이 고장으로 읽히지 않는 것이다</td>
		<td>**구현 전에 성능에 맞춰 설계를 비틀지 않는다.** 대신 **1.5초** 후 대기 소리·애니메이션을 반드시 띄운다 — 이 값은 속도 목표가 아니라 **피드백 시작 임계값**이다. 속도가 문제로 보이면 리허설에서 재보고 그때 최적화한다</td>
	</tr>
	<tr>
		<td>**대면이 필요한 업무도 "대면이 필요합니다"를 먼저 말하지 않는다** — 최대 선처리</td>
		<td>포기시키는 것과 남은 부담을 최소로 만드는 것은 사용자 체감이 전혀 다르다. 이 순서 자체가 서비스의 차별점이다</td>
		<td>선행조건을 만족하는 한 **비대면 단계를 전부 먼저 실행**하고 대면 단계는 항상 뒤로 미룬다. 대면 단계에 도달하면 접수번호 + 준비물 + 예상 소요시간 + 방문 제안을 **하나의 패키지**로 묶어 안내한다. 문구도 "신청은 다 끝났고, 마지막으로 수령만 하시면 돼요" 쪽으로 쓴다</td>
	</tr>
	<tr>
		<td>**무심코 흘린 말을 조용히 저장하지 않는다** — 실행 전 확인 원칙</td>
		<td>실제 효과가 있는 행동(트랜잭션, 알림 발송, 일정 등록, 예약)은 사용자의 명시적 의사 확인 전에 시작하지 않는다. **예외가 없는 원칙이다**</td>
		<td>"화요일에 병원 가야겠어"를 듣고 바로 저장하지 않고 "적어둘까요?"를 묻는다. 확정적 발화면 파싱된 값이 채워진 확인 화면을 바로 띄우고, 막연한 발화면 설명을 먼저 한다 — **생략되는 것은 앞의 설명 단계뿐이고, "값을 보여주고 최종 확인을 받는" 단계는 절대 생략되지 않는다.** 이 확인 화면이 오인식으로 인한 오실행을 막는 안전장치다</td>
	</tr>
	<tr>
		<td>**대면 전환도 조용히 하지 않는다**</td>
		<td>사용자 모르게 채널이 바뀌면 "왜 갑자기 은행에 가라는 거지"가 된다. 위와 같은 원칙의 연장이다</td>
		<td>`CHN-02` 점수가 임계값 55 미만이면 반드시 `S-CHANNEL-SWITCH-SUGGEST`로 먼저 묻는다. 전환 이유는 **사용자 능력이 아니라 업무 난이도를 주어로** 서술한다. "계속 해보기"를 고르면 같은 업무 인스턴스 안에서 다시 제안하지 않는다</td>
	</tr>
	<tr>
		<td>**턴당 LLM 1회 + TTS 1회는 기본값이지 금지가 아니다**</td>
		<td>세 종류의 판단을 한 호출에 합친 이유는 **입력이 같아서(응집도)**이지 시간 때문이 아니다</td>
		<td>정확도 이득이 분명하면 호출을 쪼개도 된다. "합쳐야만 한다"는 제약으로 읽지 말 것. 다만 기본 설계는 1 + 1이다</td>
	</tr>
	<tr>
		<td>**판정은 전부 룰, LLM은 발화 파싱에만**</td>
		<td>채널 판정·점수·방문 최적화는 닫힌 집합 문제라 규칙으로 정확히 풀린다. 반면 "사람이 무슨 말을 할지"는 열린 집합이라 LLM이 맞다</td>
		<td>`channel`·`visit` 모듈은 **외부 의존이 없는 순수 계산 로직**으로 유지한다 — 단위 테스트가 쉽고 데모에서 같은 입력에 같은 답이 나온다. 대화 안전 범주 분류만 LLM이 하고, **응답 문구는 고정 템플릿**이다(지어내면 안 되는 영역)</td>
	</tr>
</table>

---

## 6. 기술 스택

**선택 기준은 "해커톤 기간에 배우면서 쓰지 않아도 되는 것"이다.** 팀이 이미 익숙한 대안이 있으면 그쪽이 낫다 — 아래는 정해진 것이 없을 때의 기본값이다.

### 6-1. 백엔드

<table header-row="true" fit-page-width="true">
	<tr>
		<td>계층</td>
		<td>선택</td>
		<td>버전</td>
		<td>왜 이걸 골랐나</td>
	</tr>
	<tr>
		<td>런타임</td>
		<td>Java (LTS)</td>
		<td>**21**</td>
		<td>record·pattern matching을 LLM 출력 스키마에 그대로 쓴다</td>
	</tr>
	<tr>
		<td>프레임워크</td>
		<td>Spring Boot</td>
		<td>**4.1.1** (Spring Framework 7)</td>
		<td>단일 애플리케이션 안에서 패키지로 모듈을 가른다 — 5명이 한 저장소에서 병렬 작업하기에 경계만 명확하면 충분하다</td>
	</tr>
	<tr>
		<td>DB</td>
		<td>PostgreSQL</td>
		<td>**18**</td>
		<td>단일 인스턴스. pgvector는 **쓰지 않는다** (9절)</td>
	</tr>
	<tr>
		<td>웹</td>
		<td>`spring-boot-starter-webmvc`</td>
		<td>—</td>
		<td>순수 REST. Boot 4에서 웹 스타터 이름이 `-webmvc`다</td>
	</tr>
	<tr>
		<td>보안</td>
		<td>`spring-boot-starter-security`</td>
		<td>—</td>
		<td>**JWT 검증 필터 하나만** 끼운다. 역할이 하나뿐이라 인가 규칙을 만들지 않는다</td>
	</tr>
	<tr>
		<td>운영</td>
		<td>`spring-boot-starter-actuator`</td>
		<td>—</td>
		<td>`health`·`info`만 노출. 데모 환경이 공개 IP에 뜰 수 있어 `env`·`configprops`는 열지 않는다</td>
	</tr>
	<tr>
		<td>영속</td>
		<td>`spring-boot-starter-data-jpa` + PostgreSQL 드라이버</td>
		<td>—</td>
		<td></td>
	</tr>
	<tr>
		<td>마이그레이션</td>
		<td>**Flyway** — `spring-boot-starter-flyway`</td>
		<td>—</td>
		<td>시드를 마이그레이션에 포함해 **"DB 지우고 다시 띄우면 데모가 복구되는"** 상태를 만든다. 레인별로 파일 번호 대역을 나눠 충돌을 막는다</td>
	</tr>
	<tr>
		<td>검증</td>
		<td>`spring-boot-starter-validation`</td>
		<td>—</td>
		<td>요청 DTO 검증</td>
	</tr>
	<tr>
		<td>LLM</td>
		<td>**Spring AI — OpenAI starter**</td>
		<td>**2.0.1** (GA)</td>
		<td>구조화 출력으로 **스키마를 강제**할 수 있다. 파싱 실패를 줄이는 것이 이 파이프라인에서 가장 큰 이득. Spring Boot 4.1.1과의 호환은 확인됨 — BOM 2.0.1을 그대로 쓴다</td>
	</tr>
	<tr>
		<td>TTS</td>
		<td>**Typecast REST** — `spring-boot-starter-restclient`의 `RestClient` (전용 SDK 없음)</td>
		<td>—</td>
		<td>**동기 합성**을 지원해 현재의 "접수 → 폴링 → `audio_url`" 구조에 그대로 맞는다. 500여 보이스에서 **또렷한 중년 화자를 고르고 속도를 늦출 수 있어** 접근성 요구에 유리하다. 출력은 MP3(전송량), 감정은 고정(문구마다 톤이 바뀌면 여러 사람처럼 들린다)</td>
	</tr>
	<tr>
		<td>SMS</td>
		<td>**SOLAPI Java SDK**</td>
		<td>—</td>
		<td>동기 발송. ★ **SOLAPI는 문자를 보내기만 한다 — OTP 생성·보관·검증은 우리 서버 몫이다**</td>
	</tr>
	<tr>
		<td>푸시</td>
		<td>**Firebase Admin SDK** (FCM)</td>
		<td>—</td>
		<td>일정 알림을 서버 스케줄러가 발송</td>
	</tr>
	<tr>
		<td>토큰</td>
		<td>**JJWT**</td>
		<td>—</td>
		<td>Access(30분)·Refresh(14일) 발급·검증, refresh rotation</td>
	</tr>
	<tr>
		<td>해시</td>
		<td>`BCryptPasswordEncoder`</td>
		<td>—</td>
		<td>PIN 해시. 직접 구현하지 않는다</td>
	</tr>
	<tr>
		<td>보일러플레이트</td>
		<td>**Lombok**</td>
		<td>—</td>
		<td>엔티티·서비스의 반복 코드만 줄인다 (사용 범위는 아래 규칙)</td>
	</tr>
	<tr>
		<td>테스트</td>
		<td>JUnit 5 + `spring-boot-starter-test`</td>
		<td>—</td>
		<td></td>
	</tr>
</table>

<callout icon="💡" color="blue_bg">
	**루트 패키지는 `com.kbieum.backend`다.** 4-1절의 일곱 모듈은 이 아래의 하위 패키지(`com.kbieum.backend.conversation`, `com.kbieum.backend.channel` …)로 나뉜다.
	**Lombok은 쓰되 자리를 정해 둔다** — DTO·LLM 출력 스키마·값 객체는 Java `record`로 쓰고, Lombok은 **엔티티와 서비스의 보일러플레이트(`@Getter`·`@RequiredArgsConstructor`·`@Slf4j`)에만** 쓴다. `@Data`·`@Setter`로 엔티티를 통째로 열지 않는다 — 아무 데서나 값이 바뀌면 상태 전이를 추적할 수 없다.
</callout>

### 6-2. 앱 (Flutter)

<table header-row="true" fit-page-width="true">
	<tr>
		<td>계층</td>
		<td>선택</td>
		<td>버전</td>
		<td>왜 이걸 골랐나</td>
	</tr>
	<tr>
		<td>SDK</td>
		<td>Flutter / Dart</td>
		<td>**3.x**</td>
		<td>시연 기기에 로컬 빌드로 직접 설치 (스토어 배포 없음)</td>
	</tr>
	<tr>
		<td>상태관리</td>
		<td>**Riverpod**</td>
		<td>—</td>
		<td>보일러플레이트가 적고 **폴링·비동기 상태를 `AsyncValue`로 그대로 표현**할 수 있다 — 이 앱의 주 루프가 폴링이다</td>
	</tr>
	<tr>
		<td>라우팅</td>
		<td>**go_router**</td>
		<td>—</td>
		<td>FCM 알림 탭 → 특정 화면 딥링크가 필요하다</td>
	</tr>
	<tr>
		<td>HTTP</td>
		<td>**dio**</td>
		<td>—</td>
		<td>인터셉터로 토큰 갱신·`X-Device-Id` 자동 첨부·재인증 후 원 요청 재시도를 한곳에 모을 수 있다</td>
	</tr>
	<tr>
		<td>**STT**</td>
		<td>**speech_to_text**</td>
		<td>—</td>
		<td>온디바이스 인식. iOS Speech / Android SpeechRecognizer를 래핑한다</td>
	</tr>
	<tr>
		<td>오디오 재생</td>
		<td>**just_audio**</td>
		<td>—</td>
		<td>★ `audio_url`이 `Authorization` 헤더를 요구하므로 **헤더 지원이 필수**다</td>
	</tr>
	<tr>
		<td>보안 저장소</td>
		<td>**flutter_secure_storage**</td>
		<td>—</td>
		<td>토큰·`device_id`</td>
	</tr>
	<tr>
		<td>생체 인증</td>
		<td>**local_auth**</td>
		<td>—</td>
		<td>OS 생체 프롬프트. 서버 검증은 실제 구현이고, 앱 쪽 네이티브 서명(Android Keystore)만 아직 안 붙었다 (7-2절)</td>
	</tr>
	<tr>
		<td>푸시 / 권한 / 위치</td>
		<td>**firebase_messaging** · **permission_handler** · **geolocator**</td>
		<td>—</td>
		<td>알림 수신, 마이크·위치·알림 권한, 지점 거리 기준점(기기 현재 위치, 거주지 폴백)</td>
	</tr>
	<tr>
		<td>테스트</td>
		<td>**flutter_test** + **mocktail**</td>
		<td>—</td>
		<td>위젯 테스트</td>
	</tr>
</table>

<callout icon="💡" color="blue_bg">
	**큰 글씨·고대비(`NFR-ACC-02`)에 별도 패키지를 쓰지 않는다.** `ThemeData`와 `MediaQuery`의 `textScaler`로 처리한다. 그리고 **설정 없이 기본값으로** 적용한다 — 본문 18sp / 버튼 20sp / 수치 24sp, 터치 타깃 56dp, 대비 4.5:1. 시니어에게 "설정에서 켜세요"는 없는 기능과 같다.
</callout>

### 6-3. 환경변수 — 하나라도 비면 그 기능이 통째로 죽는다

<table header-row="true" fit-page-width="true">
	<tr>
		<td>변수</td>
		<td>용도</td>
		<td>없으면</td>
	</tr>
	<tr>
		<td>`OPENAI_API_KEY`</td>
		<td>LLM</td>
		<td>**모든 대화가 불가**</td>
	</tr>
	<tr>
		<td>`TYPECAST_API_KEY`</td>
		<td>TTS</td>
		<td>음성 없이 텍스트만 (`audio_url`이 null)</td>
	</tr>
	<tr>
		<td>`SOLAPI_API_KEY` / `SOLAPI_API_SECRET` / `SOLAPI_SENDER_NUMBER`</td>
		<td>SMS 발송</td>
		<td>**회원가입·로그인 불가**</td>
	</tr>
	<tr>
		<td>`DB_URL` / `DB_USERNAME` / `DB_PASSWORD`</td>
		<td>PostgreSQL</td>
		<td>앱 기동 실패</td>
	</tr>
	<tr>
		<td>`FCM_CREDENTIALS_PATH`</td>
		<td>Firebase Admin 서비스 계정</td>
		<td>일정 알림 발송 불가</td>
	</tr>
</table>

**키는 저장소에 커밋하지 않는다.** 저장소에는 예시 파일만 두고 실제 값은 로컬 설정으로 주입한다. 앱 실행 시 API 주소는 `localhost`가 아니라 **개발 머신의 IP**를 써야 한다 — 실기기에서 접속하기 때문이다.

---

## 7. 해커톤 범위 — 진짜 만드는 것 vs 목

<callout icon="🧪" color="gray_bg">
	**"이거 진짜 붙이는 건가?"가 헷갈리면 이 절을 본다.**
	실제로 외부를 때리는 것은 **네 개뿐이다: OpenAI · Typecast · SOLAPI · FCM.** 나머지 금융 연동은 전부 목이다.
</callout>

### 7-1. 외부 연동

<table header-row="true" fit-page-width="true">
	<tr>
		<td>영역</td>
		<td>실 서비스</td>
		<td>**지금 만드는 것**</td>
	</tr>
	<tr>
		<td>STT (음성 → 텍스트)</td>
		<td>온디바이스 (OS 내장 인식기)</td>
		<td>**동일** — 애초에 외부 API가 아니다</td>
	</tr>
	<tr>
		<td>LLM</td>
		<td>OpenAI (Spring AI 경유)</td>
		<td>**동일 — 실제 호출**</td>
	</tr>
	<tr>
		<td>TTS</td>
		<td>Typecast (동기 합성, MP3)</td>
		<td>**동일 — 실제 호출**</td>
	</tr>
	<tr>
		<td>SMS 발송</td>
		<td>SOLAPI (Java SDK, 동기)</td>
		<td>**동일 — 실제 호출** (단 데모 프로파일에 우회 코드)</td>
	</tr>
	<tr>
		<td>푸시</td>
		<td>FCM</td>
		<td>**동일 — 실제 연동**</td>
	</tr>
	<tr>
		<td>계좌 잔액·거래내역 조회</td>
		<td>오픈뱅킹 잔액조회 / 거래내역조회</td>
		<td>목데이터 어댑터</td>
	</tr>
	<tr>
		<td>계좌 등록·본인확인</td>
		<td>오픈뱅킹 계좌실명조회 + 출금동의 (`CERT_AUTH`)</td>
		<td>**SMS 인증(`PHONE_VERIFY`)으로 대체 실행**</td>
	</tr>
	<tr>
		<td>송금·납부 실행</td>
		<td>오픈뱅킹 출금이체</td>
		<td>목데이터 잔액 증감</td>
	</tr>
	<tr>
		<td>카드 이용내역 / 보험 가입현황</td>
		<td>⚠️ **오픈뱅킹 범위 밖** — 카드사·보험사 별도 연동 필요</td>
		<td>목데이터 어댑터</td>
	</tr>
	<tr>
		<td>주소 → 좌표</td>
		<td>지오코딩 API</td>
		<td>좌표 하드코딩</td>
	</tr>
	<tr>
		<td>지점·슬롯</td>
		<td>은행 내부 예약 시스템</td>
		<td>마스터 데이터 시드</td>
	</tr>
</table>

<callout icon="💡" color="blue_bg">
	**오픈뱅킹은 은행 계좌 체계다.** 카드 이용내역과 보험 가입현황은 오픈뱅킹으로 커버되지 않고 실 서비스에서도 카드사·보험사와의 **별도 제휴가 전제**다. 데모에는 지장이 없지만 실현가능성을 설명할 때는 이 점을 정직하게 말하는 편이 낫다.
</callout>

### 7-2. 축소·미구현 목록 — 이걸 모르고 짜면 시간을 버린다

<table header-row="true" fit-page-width="true">
	<tr>
		<td>항목</td>
		<td>이번 범위에서의 처리</td>
		<td>메모</td>
	</tr>
	<tr>
		<td>**생체인증**</td>
		<td>**서버는 목표대로 간다** — challenge 발급·등록된 공개키로 서명 검증까지 실제로 한다. `local_auth`로 여는 **앱 쪽 네이티브 서명(Android Keystore)만 아직 안 붙었다** — FE 이슈 [ieum-mobile-app#16](https://github.com/kb-algorithm-study/ieum-mobile-app/issues/16)</td>
		<td>제대로 하려면 플랫폼 채널로 Android Keystore를 직접 다뤄야 한다. **PIN은 축소 없이 그대로 간다** — 이슈가 끝나기 전까지 데모의 주 인증 경로는 PIN이다</td>
	</tr>
	<tr>
		<td>**오픈뱅킹 어댑터**</td>
		<td>**인터페이스와 호출 형태만 정의하고 비워둔다**</td>
		<td>이용기관 등록이 전제라 기간 내에 붙일 수 없다. "실 서비스로 가려면 이 어댑터만 채우면 된다"를 보여주는 편이 실현가능성 설명에 더 유효하다 — **제약이지 결함이 아니므로 발표에서 숨기지 않는다**</td>
	</tr>
	<tr>
		<td>**자동이체** (`FR-S-FIN-06`)</td>
		<td>**규칙 등록까지만.** 결과물은 돈의 이동이 아니라 규칙 row 하나</td>
		<td>스케줄러가 매달 이체를 실행하는 부분은 만들지 않는다. 물으면 "규칙 등록까지가 데모 범위"라고 답한다. 등록 시점에 잔액·한도는 보지 않되 `SELF_AUTH`는 요구한다(지속되는 출금 권한을 만드는 행위라서)</td>
	</tr>
	<tr>
		<td>`CERT_AUTH`</td>
		<td>신호가 나면 `PHONE_VERIFY`로 대체 실행</td>
		<td>단, 현재 금융 업무 단계 중 이것을 호출하는 단계가 없어 **실제로 발생하지 않는다**</td>
	</tr>
	<tr>
		<td>`VIDEO_CALL` / `E_SIGNATURE`</td>
		<td>**신호 자체가 발생하지 않는다**</td>
		<td>이 인터페이스를 요구하는 단계는 `CHN-01`에서 대면으로 판정되기 때문. 레지스트리에 row만 두고 데이터 스키마는 비워둔다</td>
	</tr>
	<tr>
		<td>pgvector / RAG</td>
		<td>**쓰지 않는다.** `FR-S-FIN-14`(금융 업무 안내)는 **정적 콘텐츠**를 시드 테이블에 넣는다</td>
		<td>"스택에 있으니 무언가 넣어야 한다"는 이유로 쓰임 없는 테이블을 만들지 않는다</td>
	</tr>
	<tr>
		<td>다단계 업무</td>
		<td>**`FR-S-FIN-07`(통장 재발급) 하나뿐.** 나머지 금융 업무는 전부 1단계</td>
		<td>⚠️ `CHN-01`의 다단계 분기는 이 업무로만 시연된다 — **시드가 틀리면 시나리오 4·5가 통째로 막힌다**</td>
	</tr>
	<tr>
		<td>개인화 정적 프로필</td>
		<td>페르소나 3개 하드코딩</td>
		<td>실시간 세션 신호(재시도·혼란 표현)는 **실제로 동작한다.** 정적 프로필만 시드다</td>
	</tr>
	<tr>
		<td>보호자 (GRD)</td>
		<td>스트레치, 화면 미정의</td>
		<td>설정 화면에 항목 자리만 둔다. 그 결과 `CHN-02`의 보호자 개입 요인은 항상 만점 고정</td>
	</tr>
	<tr>
		<td>감사 로그 · Rate limit</td>
		<td>**범위 밖 — 만들지 않는다**</td>
		<td>근거로 삼을 보안(`NFR-SEC`) 도메인 자체가 없다. **없는 것을 지어내지 않는다**</td>
	</tr>
</table>

### 7-3. 목이 반드시 흉내내야 하는 것 ★

<callout icon="⚠️" color="yellow_bg">
	**성공 응답만 돌려주는 목은 쓸모가 절반이다.** 성공 경로만 구현하면 데모 중 예외가 났을 때 아무도 대응 방법을 모른다.
</callout>

**백엔드 — 송금 목 어댑터에 주입할 수 있어야 하는 것**

- **잔액 부족**
- **한도 초과**
- **타임아웃** — 성공도 실패도 아닌 `unknown` 흐름을 시연할 수 있어야 한다
- 수취 계좌 오류

**앱 — 목 API 클라이언트가 옵션으로 켤 수 있어야 하는 것**

<table header-row="true" fit-page-width="true">
	<tr>
		<td>흉내낼 것</td>
		<td>왜 필요한가</td>
	</tr>
	<tr>
		<td>**폴링 지연** — `processing`을 2\~3회 준 뒤 `ready`</td>
		<td>1.5초 후 등장하는 대기 표시를 실제로 볼 수 있어야 한다</td>
	</tr>
	<tr>
		<td>`status`가 `failed`</td>
		<td>**실패해도 HTTP 200**이라는 규약을 화면이 제대로 다루는지</td>
	</tr>
	<tr>
		<td>`401 REAUTH_REQUIRED`</td>
		<td>인터셉터가 재인증 화면을 띄우고 **원 요청을 재시도**하는지</td>
	</tr>
	<tr>
		<td>`409 SLOT_UNAVAILABLE`</td>
		<td>예약 확정 실패 후 초안 재조회 흐름</td>
	</tr>
	<tr>
		<td>`audio_url`이 null</td>
		<td>TTS 실패 시 말풍선만 뜨고 대화가 끊기지 않는지</td>
	</tr>
</table>

**`next`의 분기 전부**를 재현해야 한다 — 게이트, 방문 패키지, 대면 전환 제안까지. 실제 백엔드로 이걸 다 유발하려면 `CHN-02` 점수를 일부러 떨어뜨리는 조작이 필요하지만, 목이면 픽스처만 바꾸면 된다.

<callout icon="⚠️" color="yellow_bg">
	**픽스처는 <mention-page url="https://app.notion.com/p/3d421aaa2bcb819cb268e6487fb3320c">9. API 명세</mention-page>의 예시를 그대로 복사해서 만든다.** 지어내면 목과 실제가 갈라져 통합할 때 "목에서는 됐는데"가 된다.
</callout>

### 7-4. 데모 편의 우회로 (운영 프로파일에서는 꺼진다)

<table header-row="true" fit-page-width="true">
	<tr>
		<td>우회로</td>
		<td>설정 키</td>
		<td>이유</td>
	</tr>
	<tr>
		<td>**SMS 인증 고정 코드 `000000`**</td>
		<td>`app.sms.bypass-code`</td>
		<td>실제로 발송하면 시연 기기로 문자를 받아야 하고, 데모가 통신 상태에 걸린다</td>
	</tr>
	<tr>
		<td>병원 일정 시드 (플래그로 on/off)</td>
		<td>—</td>
		<td>시나리오 1(음성 등록)이 실패했을 때 시나리오 5를 살리기 위한 대비</td>
	</tr>
</table>

### 7-5. 인프라 제약

```plain text
개발 노트북 / 단일 클라우드 VM
└── docker compose
    ├── app   (Spring Boot, 8080)
    ├── db    (PostgreSQL, 5432)
    └── (선택) nginx  — HTTPS 종단, 실기기 접속용
Flutter 앱: 로컬 빌드 후 시연 기기에 직접 설치 (스토어 배포 없음)
```

<callout icon="⚠️" color="yellow_bg">
	**앱 인스턴스는 1개로 고정한다.**
	세션 상태가 **인메모리**라 스케일아웃하면 깨지고, TTS 오디오도 **로컬 파일시스템**에 저장하므로 마찬가지다.
	**시연 중 앱을 재시작하면 진행 중이던 대화 세션과 예약 초안이 사라진다.** 리허설은 재시작하지 않는 것을 전제로 한다.
</callout>

### 7-6. 실 서비스로 갈 때 되돌려야 할 것

발표에서 "이건 어떻게 하실 건가요"를 받으면 이 목록으로 답한다.

- 생체인증을 **FIDO2 서명 검증**으로 (기기에서 키페어 생성 → 개인키는 Secure Enclave·TEE → 서버 challenge에 전자서명 → 서버가 공개키로 검증)
- **PIN 잠금 정책** 신설 + 보안(`NFR-SEC`) 요구사항 도메인 신설
- 오픈뱅킹 어댑터 구현 — 계좌실명조회 · 잔액 · 거래내역 · 출금이체
- **카드사·보험사 별도 연동** (오픈뱅킹 범위 밖)
- 지오코딩 API 도입 (좌표 하드코딩 대체)
- 세션 저장소 외부화(Redis 등) → 스케일아웃 가능
- TTS 오디오를 오브젝트 스토리지로
- 감사 로그 · Rate limit
- `FR-S-FIN-14` 안내를 정적 콘텐츠에서 **RAG(pgvector)** 로
- 자동이체 실행 스케줄러
- 거리 계산을 직선거리에서 **이동시간 기반**으로

---

## 8. Day 0에 반드시 확인할 것

<callout icon="⚠️" color="yellow_bg">
	**아래는 코드를 짜기 전에 확인한다.** 어느 하나가 막히면 데모 전체가 막히는 항목들이다.
</callout>

**① Spring AI ↔ Spring Boot 4 — 확인됨**

**Spring Boot 4.1.1 + Spring AI 2.0.1(GA) 조합이 호환된다.** Initializr가 Spring AI BOM 2.0.1을 그대로 제공하므로 의존성을 맞추는 작업이 따로 없고, **대체안(Boot 3.x로 내리거나 OpenAI를 직접 호출하기)은 필요 없다.** 대화 레인은 이 조합으로 바로 시작한다.

**② SOLAPI 발신번호 사전 등록**

SOLAPI는 등록된 발신번호로만 발송한다. **등록이 안 돼 있으면 회원가입부터 막혀 데모 전체가 불가능하다.** 데모 전에 끝내야 하는 준비 작업이고, 리허설 체크리스트에 넣는다.

**③ 온디바이스 STT가 저속 발화·사투리를 견디는가**

아직 실측된 적이 없다. **시연 기기로 실제 페르소나 발화를 넣어보는 테스트가 필요하다.** 결과가 나쁘면 서버 STT 폴백을 붙이는 선택지를 남겨둔다.

<callout icon="💡" color="blue_bg">
	**Day 0에 함께 못 박을 것**: FE와 BE가 만나는 접점 — 대화 응답 봉투, `next`의 스키마, 화면 ID와 라우트를 잇는 맵, 공유 인터페이스·DTO — 은 첫날 합의하고 동결한다. 이후 변경은 구현 중 실제로 막히는 것만 반영한다.
</callout>

---

## 9. 팀과 레인

<table header-row="true" fit-page-width="true">
	<tr>
		<td>레인</td>
		<td>담당 영역</td>
		<td>패키지 / 폴더</td>
	</tr>
	<tr>
		<td>BE-A</td>
		<td>대화·인지 — 턴 처리 파이프라인, LLM 계약, 응답 문구</td>
		<td>`conversation`, `nlu`</td>
	</tr>
	<tr>
		<td>BE-B</td>
		<td>판정·방문·일정 — 룰 엔진, 예약 생애주기, 알림</td>
		<td>`channel`, `visit`, `schedule`</td>
	</tr>
	<tr>
		<td>BE-C</td>
		<td>인증·금융 — 인증 3계층, 조회·송금, 어댑터, 멱등성</td>
		<td>`auth`, `finance`</td>
	</tr>
	<tr>
		<td>FE-F1</td>
		<td>음성·대화 — 온디바이스 STT, 폴링 루프, TTS 재생, `NextHandler`</td>
		<td>`voice/`, `features/conversation/`</td>
	</tr>
	<tr>
		<td>FE-F2</td>
		<td>화면·흐름 — 나머지 기능 화면, 공용 위젯, 테마, 라우터</td>
		<td>`features/`, `widgets/`, `theme`, `router`</td>
	</tr>
</table>

팀 구성: 도윤혁(PM·FE), 최다래(디자인·FE), 서윤혜(BE), 엄혜원(BE), 한재윤(AI).

<callout icon="⚠️" color="yellow_bg">
	🔲 **레인별 실제 배정은 아직 확정되지 않았다.** 위 표는 작업 덩어리의 경계이지 사람 배정이 아니다. BE-B가 `channel`과 `visit`을 함께 갖는 이유는 판정이 끝나는 지점에서 최적화가 바로 시작되므로 그 이음매를 레인 경계로 만들지 않기 위해서다.
</callout>

---

## 10. 아직 정해지지 않은 것

여기 있는 것은 **지어내지 않는다.** 필요해지면 그 자리에서 팀이 정하고 이 목록에서 지운다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>항목</td>
		<td>상태</td>
		<td>누가 언제 정하나</td>
	</tr>
	<tr>
		<td>🔲 온디바이스 STT의 저속 발화·사투리 인식률</td>
		<td>미검증</td>
		<td>Day 0에 시연 기기로 실측. 나쁘면 서버 STT 폴백 검토</td>
	</tr>
	<tr>
		<td>🔲 SOLAPI 발신번호 사전 등록</td>
		<td>미완료 가정</td>
		<td>데모 전 준비 작업</td>
	</tr>
	<tr>
		<td>🔲 실제 SMS 발송을 데모에서 한 번은 보여줄지</td>
		<td>팀 판단</td>
		<td>실현가능성 근거로 쓸지 vs 안정성을 택할지</td>
	</tr>
	<tr>
		<td>🔲 레인별 실제 배정</td>
		<td>미확정</td>
		<td>본선 시작 시</td>
	</tr>
	<tr>
		<td>🔲 Riverpod을 코드 생성 방식으로 쓸지 수동 Provider로 쓸지</td>
		<td>미정</td>
		<td>FE 두 명이 익숙한 쪽으로. 코드 생성은 빌드 단계가 하나 는다</td>
	</tr>
	<tr>
		<td>🔲 TTS 화자 최종 선택, 잡담 응답 길이 상한</td>
		<td>미정</td>
		<td>리허설에서 들어보고 확정</td>
	</tr>
	<tr>
		<td>🔲 한도 초과 안내 문구 (두 가지 후보가 병기되어 있음)</td>
		<td>택일 필요</td>
		<td>리허설에서 택일. 어느 쪽이든 원칙 위배는 아니다</td>
	</tr>
	<tr>
		<td>🔲 ERD의 남은 논의 항목</td>
		<td>대부분 확정, 일부만 논의 대기</td>
		<td>"논의 필요"로 남은 항목과 카드·보험 엔티티만 남아 있다 — <mention-page url="https://app.notion.com/p/3d421aaa2bcb81678c47d41dcb6b58ef">8. ERD (DB 설계)</mention-page> 참조</td>
	</tr>
	<tr>
		<td>🔲 발표에서 "금융접근실패탐지시스템"이라는 명칭을 노출할지</td>
		<td>미정</td>
		<td>이름이 길고 "실패"가 들어가 있어 **시니어가 주어로 읽히지 않게** 문맥을 잡아야 한다. 화면 문구는 이미 "사용자 능력이 아니라 업무 난이도를 주어로"라는 기준을 갖고 있다</td>
	</tr>
	<tr>
		<td>🔲 발표 부록의 "MCP 기반 금융 서비스 연계"</td>
		<td>명세에 대응하는 설계가 없음</td>
		<td>발표에서 뺄지, 아키텍처에 넣을지 결정 필요</td>
	</tr>
	<tr>
		<td>🔲 `CERT_AUTH` 대체 실행이 채널 판정에 미치는 영향</td>
		<td>지금은 막히지 않음</td>
		<td>규칙을 문자 그대로 적용하면 `CERT_AUTH`를 부르는 단계가 대면으로 오판정된다. **현재 범위에 그런 단계가 없어서** 문제가 되지 않는다. 실 서비스 확장 시 재검토</td>
	</tr>
	<tr>
		<td>🔲 한 업무에 대면 단계가 2개 이상일 때 같은 방문에 묶을지</td>
		<td>후순위</td>
		<td>현재 요구사항 범위에 그런 업무가 없다</td>
	</tr>
	<tr>
		<td>🔲 방문 일정의 위치 정보 보관 범위</td>
		<td>미정</td>
		<td>데이터 보관 관련 비기능 요구사항 자체가 없다</td>
	</tr>
	<tr>
		<td>🔲 업무 진행 화면에서의 점진적 악화 감지 신호</td>
		<td>**범위 밖 (실 서비스 확장 항목)**</td>
		<td>`CHN-02` 실시간 신호가 진입 발화 기준이라 업무 도중의 해상도가 낮다. 값 반복 수정·체류 시간 같은 화면 쪽 신호는 이번에 정의하지 않는다 — 다만 **재시도 신호는 서버가 같은 필드의 반복 갱신을 직접 세므로** 시나리오 3-B는 성립한다</td>
	</tr>
</table>
