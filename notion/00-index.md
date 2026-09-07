<callout icon="🧭" color="blue_bg">
	**이음(팀 도크크) 서비스 명세 — 2026-09-07 기준 확정안.**
	기획서에서 출발해 요구사항 → 정책 → 화면·플로우 → 대화 설계 → 아키텍처 → 파이프라인 → ERD → API → 용어집 순으로 설계를 끝까지 내린 결과를, 팀원이 처음 읽어도 따라갈 수 있게 다시 정리한 문서 묶음이다.
	**본선 구현의 기준 문서**다. 코드와 이 문서가 어긋나면 이 문서를 먼저 고치고 코드를 맞춘다.
</callout>

## 어떻게 읽나

**전원**: <mention-page url="https://app.notion.com/p/3d421aaa2bcb819a86fddc9670570f0d">1. 서비스 한눈에 보기</mention-page>를 먼저 읽는다. 무엇을 만들고, 어디까지가 범위이며, 팀 전체가 공유해야 하는 핵심 설계 결정과 그 이유가 여기 있다. 그다음은 역할별로 갈린다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>역할</td>
		<td>읽는 순서</td>
		<td>곁에 두고 구현하는 페이지</td>
	</tr>
	<tr>
		<td>**백엔드 (BE)**</td>
		<td>1 → 2 요구사항 → 3 정책 → 6 아키텍처 → 담당 영역(대화·인지면 7 파이프라인 / 판정·방문이면 4 유저 플로우의 판정 절 / 인증·금융이면 3 정책 정독)</td>
		<td>9 API 명세 · 8 ERD · 6 아키텍처의 튜닝 파라미터·시드 데이터 절</td>
	</tr>
	<tr>
		<td>**프론트엔드 (FE)**</td>
		<td>1 → 6 아키텍처의 "서버가 화면 전환을 지시한다" → 9 API 명세의 대화 응답 봉투·`next` 스키마 → 4 유저 플로우 & 화면 → 5 대화 설계</td>
		<td>9 API 명세 · 4 화면 목록 · 5 클라이언트가 소유하는 문구</td>
	</tr>
	<tr>
		<td>**AI (프롬프트·파이프라인)**</td>
		<td>1 → 7 데이터 파이프라인 → 5 대화 설계 → 3 정책의 대화 안전 원칙</td>
		<td>7 LLM 출력 계약 · 9 API 명세의 대화 응답</td>
	</tr>
	<tr>
		<td>**디자인**</td>
		<td>1 → 4 유저 플로우 & 화면 → 5 대화 설계 → 3 정책의 실행 전 확인 원칙</td>
		<td>4 화면 상세 · 6 아키텍처의 디자인 시스템(접근성 수치)</td>
	</tr>
</table>

모르는 용어·ID·상태값은 <mention-page url="https://app.notion.com/p/3d421aaa2bcb81469c63db5cb594cae8">10. 용어집</mention-page>에서 찾는다. 노션의 이전 문서(API 명세서·ERD·기능 명세서)에서 본 이름이 지금 문서에 없으면, 용어집의 "이전 명칭 대조표"에 현재 이름이 있다.

## 페이지 구성

<table header-row="true" fit-page-width="true">
	<tr>
		<td>페이지</td>
		<td>무엇을 답하나</td>
		<td>주 독자</td>
	</tr>
	<tr>
		<td>1. 서비스 한눈에 보기</td>
		<td>무엇을 만드나 · 액터와 범위 · 데모 시나리오 5개와 페르소나 · 핵심 설계 결정과 이유 · 기술 스택 · 진짜 만드는 것 vs 목 · Day 0 확인 사항</td>
		<td>전원</td>
	</tr>
	<tr>
		<td>2. 요구사항</td>
		<td>기능 요구사항(`FR-*`) 전체 · 비기능 요구사항(`NFR-*`) · 우선순위(MVP/스트레치) · 성공 기준</td>
		<td>전원 · 특히 BE</td>
	</tr>
	<tr>
		<td>3. 정책 (인증·확인·대화 안전)</td>
		<td>인증 3계층과 수단별 규칙 · 세션·토큰 · 동의 · 실행 전 확인 원칙 · 대화 안전 원칙 · 해커톤 제약</td>
		<td>BE(인증·금융) · AI · 디자인</td>
	</tr>
	<tr>
		<td>4. 유저 플로우 & 화면</td>
		<td>서버가 화면을 지시하는 구조 · 화면 24개 상세 · 데모 플로우 · 채널 판정(`CHN-01/02/03`) · 방문 최적화(`VISIT-02/03/04`) · 예약 생애주기</td>
		<td>FE · 디자인 · BE(판정·방문)</td>
	</tr>
	<tr>
		<td>5. 대화 설계 (VUI)</td>
		<td>이음이의 말투 · 턴 구조와 마이크 수명 · 문구 소유권 · 상황별 응답 템플릿 · 데모 대화 스크립트 · 예외 발화 · TTS</td>
		<td>AI · FE · 디자인</td>
	</tr>
	<tr>
		<td>6. 시스템 아키텍처</td>
		<td>구성도 · 기술 스택과 환경변수 · 백엔드 모듈·의존 규칙·`ActionHandler` · 거래 실행과 멱등성 · 앱 구조와 `NextHandler` · 튜닝 파라미터 전체 · 시드 데이터 · 빌드 순서와 완료 기준</td>
		<td>BE · FE</td>
	</tr>
	<tr>
		<td>7. 데이터 파이프라인 (STT → 의도 → LLM)</td>
		<td>발화 텍스트가 응답이 되기까지 · STT 후처리 사전·정규화 · 라우팅 · LLM 프롬프트 구조와 출력 스키마 · 액션 처리·응답 조립 · 대화 기록 · 실패 처리</td>
		<td>AI · BE(대화)</td>
	</tr>
	<tr>
		<td>8. ERD (DB 설계)</td>
		<td>설계 원칙 · 전체 ERD · 테이블 35개의 컬럼 단위 정의 · JSONB 스키마 · 시나리오별 데이터 흐름 · 시드 테이블 (현재 상태: 초안, 미확정 항목 있음)</td>
		<td>BE</td>
	</tr>
	<tr>
		<td>9. API 명세</td>
		<td>공통 규약(헤더·인증·폴링·에러·멱등성) · 엔드포인트 48개 요청/응답 필드 · `next` 스키마 · 흐름별 호출 순서 · 클라이언트 구현 지침</td>
		<td>BE · FE</td>
	</tr>
	<tr>
		<td>10. 용어집</td>
		<td>핵심 개념 · ID 체계 · enum/상태값 · 에러 코드 · 이전 명칭 대조표 · 자주 헷갈리는 것</td>
		<td>전원</td>
	</tr>
</table>

<callout icon="⚠️" color="yellow_bg">
	**각 페이지 끝의 "아직 정해지지 않은 것"은 지어내지 않는다.** 그 항목이 필요해지면 팀이 정하고 해당 페이지를 고친다. 특히 Day 0 전에 확인이 필요한 것 — Spring AI ↔ Spring Boot 4 호환, SOLAPI 발신번호 등록, 온디바이스 STT 실측, `ACTION_MASTER`에 `action_id`가 비어 있는 업무들 — 은 1·6·8 페이지에 표시되어 있다.
</callout>

<callout icon="💡" color="gray_bg">
	이 문서 묶음은 `문서` DB의 이전 개발 문서(API 명세서 · ERD · 기능 명세서)를 **대체**한다. 이전 문서에는 상단에 안내를 남겨두었다.
</callout>

## 페이지

<page url="https://app.notion.com/p/3d421aaa2bcb819a86fddc9670570f0d">1. 서비스 한눈에 보기</page>
<page url="https://app.notion.com/p/3d421aaa2bcb8118bc6ad9e0fe992a86">2. 요구사항</page>
<page url="https://app.notion.com/p/3d421aaa2bcb814eabbdc91b315ccb5d">3. 정책 (인증·확인·대화 안전)</page>
<page url="https://app.notion.com/p/3d421aaa2bcb81a68399c7e6044a9667">4. 유저 플로우 & 화면</page>
<page url="https://app.notion.com/p/3d421aaa2bcb8191877bc54189000726">5. 대화 설계 (VUI)</page>
<page url="https://app.notion.com/p/3d421aaa2bcb8116820cf4d3b1345dc2">6. 시스템 아키텍처</page>
<page url="https://app.notion.com/p/3d421aaa2bcb81d3a113e1359f8ba657">7. 데이터 파이프라인 (STT → 의도 → LLM)</page>
<page url="https://app.notion.com/p/3d421aaa2bcb81678c47d41dcb6b58ef">8. ERD (DB 설계)</page>
<page url="https://app.notion.com/p/3d421aaa2bcb819cb268e6487fb3320c">9. API 명세</page>
<page url="https://app.notion.com/p/3d421aaa2bcb81469c63db5cb594cae8">10. 용어집</page>
