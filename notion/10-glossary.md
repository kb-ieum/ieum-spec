<callout icon="📖" color="blue_bg">
	**이 페이지에서 알 수 있는 것**
	다른 페이지를 읽다가 모르는 용어·ID·상태값을 만났을 때 여기서 찾는다.
	1. **핵심 개념 용어** — 서비스 개념과 기술 용어의 뜻, 그리고 그 용어를 자세히 다루는 페이지
	2. **ID 체계** — 요구사항 ID · 화면 ID · 업무 코드 · 판정 규칙 ID · action ID · DB 키 · 와이어 식별자
	3. **enum/상태값** — 코드·DB·API에 실제로 들어가는 값의 전체 목록
	4. **에러 코드** — HTTP 상태와 코드 이름
	5. **이전 명칭 대조표** — 노션의 옛 문서나 초안에서 본 이름이 지금은 무엇인지
	6. **자주 헷갈리는 것** — 게이트 vs 업무 단계, 초안 vs 예약처럼 한 번씩 꼭 섞이는 짝
</callout>

<table_of_contents/>

## 1. 핵심 개념 용어

용어가 흔들리면 설계가 흔들린다. **여기 적힌 이름만 쓴다.** 새 이름이 필요하면 이 페이지부터 고치고 다른 페이지를 따라 고친다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>용어</td>
		<td>정의</td>
		<td>관련 페이지</td>
	</tr>
	<tr>
		<td>**간편 로그인**</td>
		<td>평소 쓰는 인증 수단 — PIN(4자리) 또는 생체인증. 재시도 횟수 제한이 없고 잠금 정책도 없다</td>
		<td><mention-page url="https://app.notion.com/p/3d421aaa2bcb814eabbdc91b315ccb5d">3. 정책 (인증·확인·대화 안전)</mention-page></td>
	</tr>
	<tr>
		<td>**개인화 오버레이**</td>
		<td>`FR-C-CHN-02`. "이 업무가 원래 비대면으로 되는가"와 별개로 **"지금 이 사람이 이 업무를 혼자 끝낼 수 있는 상태인가"**를 점수로 재는 레이어. 점수가 임계값 미만이면 대면 전환을 제안한다</td>
		<td><mention-page url="https://app.notion.com/p/3d421aaa2bcb81a68399c7e6044a9667">4. 유저 플로우 & 화면</mention-page></td>
	</tr>
	<tr>
		<td>**게이트 (gate)**</td>
		<td>업무 단계 자체를 통과시키는 확인 동작. `SELF_AUTH`·`PHONE_VERIFY` 등이며 이름 있는 값을 만들어내지 않는다. `ACTION_MASTER.family = 'GATE'`</td>
		<td><mention-page url="https://app.notion.com/p/3d421aaa2bcb819cb268e6487fb3320c">9. API 명세</mention-page></td>
	</tr>
	<tr>
		<td>**계좌 등록**</td>
		<td>오픈뱅킹 계좌실명조회로 본인 계좌임을 확인하고 등록하는 절차. **등록만으로 잔액·거래내역 조회가 가능**하고, 돈을 보내려면 출금이체 동의가 따로 필요하다</td>
		<td><mention-page url="https://app.notion.com/p/3d421aaa2bcb814eabbdc91b315ccb5d">3. 정책 (인증·확인·대화 안전)</mention-page></td>
	</tr>
	<tr>
		<td>**구조화 출력**</td>
		<td>LLM 응답을 JSON 스키마로 강제하는 호출 방식. 프롬프트로 "JSON으로 답해라"라고 부탁하지 않는다 — 스키마를 벗어난 응답이라는 실패 케이스가 원천적으로 사라진다</td>
		<td><mention-page url="https://app.notion.com/p/3d421aaa2bcb81d3a113e1359f8ba657">7. 데이터 파이프라인 (STT → 의도 → LLM)</mention-page></td>
	</tr>
	<tr>
		<td>**금융 도메인 STT 후처리**</td>
		<td>서버가 담당하는 용어사전 정규화 + 숫자·날짜 정규화. 기기 인식기를 튜닝할 수 없으므로 **인식 품질을 끌어올릴 수 있는 유일한 지점**이다</td>
		<td><mention-page url="https://app.notion.com/p/3d421aaa2bcb81d3a113e1359f8ba657">7. 데이터 파이프라인 (STT → 의도 → LLM)</mention-page></td>
	</tr>
	<tr>
		<td>**금융접근실패탐지시스템**</td>
		<td>두 차별점 중 하나. "이 업무, 어디까지 비대면으로 끝낼 수 있나?" + "이 사용자가 지금 해낼 수 있나?"를 판정한다(`FR-C-CHN-01~03`). 코드·패키지 이름은 `channel`</td>
		<td><mention-page url="https://app.notion.com/p/3d421aaa2bcb819a86fddc9670570f0d">1. 서비스 한눈에 보기</mention-page></td>
	</tr>
	<tr>
		<td>**기본 로그인**</td>
		<td>간편 로그인을 쓸 수 없을 때(새 기기, PIN 분실)의 대안 — SMS 인증</td>
		<td><mention-page url="https://app.notion.com/p/3d421aaa2bcb814eabbdc91b315ccb5d">3. 정책 (인증·확인·대화 안전)</mention-page></td>
	</tr>
	<tr>
		<td>**대화 응답**</td>
		<td>업무 진행을 낳는 요청의 공통 응답 형태 — `{message, audio_url, next, context}`. 조회·설정 같은 리소스 응답과 계열이 구분되고, **어느 계열인지는 엔드포인트마다 고정**이다. 코드 클래스명은 `ConversationEnvelope`</td>
		<td><mention-page url="https://app.notion.com/p/3d421aaa2bcb819cb268e6487fb3320c">9. API 명세</mention-page></td>
	</tr>
	<tr>
		<td>**로그인 세션**</td>
		<td>앱을 계속 쓸 수 있는지 여부. Access/Refresh Token으로 표현한다(`FR-C-AUTH-05`)</td>
		<td><mention-page url="https://app.notion.com/p/3d421aaa2bcb814eabbdc91b315ccb5d">3. 정책 (인증·확인·대화 안전)</mention-page></td>
	</tr>
	<tr>
		<td>**막연한 발화 / 확정적 발화**</td>
		<td>의도 후보의 `confidence`가 `0.7` 이상이면 확정적 발화로 보고 값이 채워진 확인 화면으로 바로 간다. 미만이면 막연한 발화로 보고 기능 설명 + 되물음을 거친다. **낮은 신뢰도는 "버린다"가 아니라 "한 번 더 확인한다"다**</td>
		<td><mention-page url="https://app.notion.com/p/3d421aaa2bcb8191877bc54189000726">5. 대화 설계 (VUI)</mention-page></td>
	</tr>
	<tr>
		<td>**말벗**</td>
		<td>금융 업무와 별개로 일상 대화에 반응하는 이음의 정체성. 업무 의도가 없는 발화도 무시하지 않는다</td>
		<td><mention-page url="https://app.notion.com/p/3d421aaa2bcb8191877bc54189000726">5. 대화 설계 (VUI)</mention-page></td>
	</tr>
	<tr>
		<td>**멱등성 키**</td>
		<td>같은 이체가 두 번 실행되는 것을 막는 식별자. `TASK_STEP_PROGRESS.progress_id`를 그대로 쓰고 `TRANSACTION.idempotency_key`에 unique를 건다. 클라이언트는 **서버가 준 값을 되돌려주기만** 한다</td>
		<td><mention-page url="https://app.notion.com/p/3d421aaa2bcb819cb268e6487fb3320c">9. API 명세</mention-page></td>
	</tr>
	<tr>
		<td>**민감정보 접근 게이트**</td>
		<td>로그인 세션과 **별개**로, 마지막 인증 후 5분이 지나면 조회 전에 다시 확인받는 장치(`FR-C-AUTH-06`)</td>
		<td><mention-page url="https://app.notion.com/p/3d421aaa2bcb814eabbdc91b315ccb5d">3. 정책 (인증·확인·대화 안전)</mention-page></td>
	</tr>
	<tr>
		<td>**방문 최적화 시스템**</td>
		<td>두 차별점 중 나머지 하나. "언제, 어디서 가는 게 최선인가?" — 대면이 필요해진 뒤의 예약 생애주기를 다룬다(`FR-C-VISIT-02`, `FR-S-VISIT-03~04`). 코드·패키지 이름은 `visit`</td>
		<td><mention-page url="https://app.notion.com/p/3d421aaa2bcb819a86fddc9670570f0d">1. 서비스 한눈에 보기</mention-page></td>
	</tr>
	<tr>
		<td>**방문 패키지**</td>
		<td>대면 단계에 도달했을 때 접수번호 + 남은 절차 + 준비물 + 예상 소요시간을 한 번에 묶어 안내하는 것. 최대 선처리 원칙이 화면으로 드러나는 지점</td>
		<td><mention-page url="https://app.notion.com/p/3d421aaa2bcb81a68399c7e6044a9667">4. 유저 플로우 & 화면</mention-page></td>
	</tr>
	<tr>
		<td>**불확실(`unknown`) 상태**</td>
		<td>이체 요청은 보냈으나 응답을 못 받아 성공/실패를 알 수 없는 상태. **성공으로도 실패로도 단정하지 않고** 거래내역 조회로 확정한다 — 금융 거래에서 가장 위험한 구간</td>
		<td><mention-page url="https://app.notion.com/p/3d421aaa2bcb8116820cf4d3b1345dc2">6. 시스템 아키텍처</mention-page></td>
	</tr>
	<tr>
		<td>**세션**</td>
		<td>한 번의 대화 단위. 업무 대기열·진행중 업무·예약 초안을 들고 있으며 **인메모리**다. 유휴 30분에 종료된다. 오간 메시지 자체는 별도로 영속 기록된다</td>
		<td><mention-page url="https://app.notion.com/p/3d421aaa2bcb81d3a113e1359f8ba657">7. 데이터 파이프라인 (STT → 의도 → LLM)</mention-page></td>
	</tr>
	<tr>
		<td>**셋업-페이백**</td>
		<td>발표의 핵심 구조. 오전에 지나가듯 흘린 병원 이야기(일정 등록)가 오후 은행 업무의 방문 최적화 입력으로 다시 쓰이는 것</td>
		<td><mention-page url="https://app.notion.com/p/3d421aaa2bcb819a86fddc9670570f0d">1. 서비스 한눈에 보기</mention-page></td>
	</tr>
	<tr>
		<td>**슬롯 (대화 슬롯)**</td>
		<td>업무 단계가 채워야 하는 이름 있는 값(받는 분, 금액, 희망일시). ⚠️ **"예약 슬롯"과 전혀 다른 개념이다**</td>
		<td><mention-page url="https://app.notion.com/p/3d421aaa2bcb8191877bc54189000726">5. 대화 설계 (VUI)</mention-page></td>
	</tr>
	<tr>
		<td>**실행 전 확인 원칙**</td>
		<td>사용자가 확정적으로 하겠다고 한 뒤에만 실행한다는 원칙. `POST /actions/{action_progress_id}/complete`가 그 지점이며, 게이트가 없는 업무에도 존재한다</td>
		<td><mention-page url="https://app.notion.com/p/3d421aaa2bcb814eabbdc91b315ccb5d">3. 정책 (인증·확인·대화 안전)</mention-page></td>
	</tr>
	<tr>
		<td>**액션 (action)**</td>
		<td>앱이 **열고 → 값 채우고 → 제출하고 → 성공/실패를 받는** 동작 하나. 업무 단계(`FIN_04_TRANSFER`)와 게이트(`SELF_AUTH`)가 같은 네임스페이스를 쓴다. 정의는 `ACTION_MASTER`, 진행 기록은 `ACTION_PROGRESS`</td>
		<td><mention-page url="https://app.notion.com/p/3d421aaa2bcb819cb268e6487fb3320c">9. API 명세</mention-page></td>
	</tr>
	<tr>
		<td>**업무 단계 (step)**</td>
		<td>하나의 업무유형을 이루는 진행 단위. "신청은 비대면, 수령은 대면"처럼 단계마다 성격이 다르기 때문에 업무를 통짜로 보지 않는다. 단계가 1개인 업무는 이 구조의 특수 사례다</td>
		<td><mention-page url="https://app.notion.com/p/3d421aaa2bcb81a68399c7e6044a9667">4. 유저 플로우 & 화면</mention-page></td>
	</tr>
	<tr>
		<td>**업무 대기열**</td>
		<td>한 세션에서 감지됐지만 아직 시작하지 않은 업무들. **인메모리**이고 세션 종료 시 폐기되며 다음 세션에 상기시키지 않는다</td>
		<td><mention-page url="https://app.notion.com/p/3d421aaa2bcb81d3a113e1359f8ba657">7. 데이터 파이프라인 (STT → 의도 → LLM)</mention-page></td>
	</tr>
	<tr>
		<td>**업무유형 (task type)**</td>
		<td>송금·통장 재발급처럼 사용자가 요청하는 일의 종류. `TASK_TYPE`으로 관리하며 FIN과 LIFE 두 도메인을 모두 덮는다</td>
		<td><mention-page url="https://app.notion.com/p/3d421aaa2bcb8118bc6ad9e0fe992a86">2. 요구사항</mention-page></td>
	</tr>
	<tr>
		<td>**업무 인스턴스**</td>
		<td>사용자가 하겠다고 확인한 업무 하나. **영속**되며 `TASK_INSTANCE.instance_id`로 식별한다</td>
		<td><mention-page url="https://app.notion.com/p/3d421aaa2bcb81678c47d41dcb6b58ef">8. ERD (DB 설계)</mention-page></td>
	</tr>
	<tr>
		<td>**업무 진입 화면**</td>
		<td>발화에서 나온 값이 미리 채워진 채로 업무를 확인·수정·실행하는 무대(`S-TASK-SLOT`). **폼이 아니라 확인 화면이다** — 대부분의 값은 이미 채워져 있다</td>
		<td><mention-page url="https://app.notion.com/p/3d421aaa2bcb81a68399c7e6044a9667">4. 유저 플로우 & 화면</mention-page></td>
	</tr>
	<tr>
		<td>**영속화 경계**</td>
		<td>큐 항목이 `in_progress`로 전환되는 순간(= 사용자가 하겠다고 확인한 순간)부터 DB에 남긴다는 선. 지나가듯 언급만 한 업무는 흔적을 남기지 않는다 — 실행 전 확인 원칙과 같은 선이다</td>
		<td><mention-page url="https://app.notion.com/p/3d421aaa2bcb81678c47d41dcb6b58ef">8. ERD (DB 설계)</mention-page></td>
	</tr>
	<tr>
		<td>**예약 슬롯 (`ORG_SLOT`)**</td>
		<td>특정 지점의 30분 시간대와 그 **가용 인원 수 카운터**. `available_count`가 0이면 예약 불가</td>
		<td><mention-page url="https://app.notion.com/p/3d421aaa2bcb81678c47d41dcb6b58ef">8. ERD (DB 설계)</mention-page></td>
	</tr>
	<tr>
		<td>**예약 초안**</td>
		<td>시스템이 자동으로 정해둔 지점·일시 후보. **아직 예약이 아니며 슬롯을 차감하지 않는다.** 세션 인메모리에만 존재하고 관계형 row가 없다</td>
		<td><mention-page url="https://app.notion.com/p/3d421aaa2bcb81a68399c7e6044a9667">4. 유저 플로우 & 화면</mention-page></td>
	</tr>
	<tr>
		<td>**예약 확정 (신청)**</td>
		<td>`FR-S-VISIT-04`. 사용자가 직접 신청해야 일어나며, **예약 생성과 슬롯 차감이 일어나는 유일한 지점**이다</td>
		<td><mention-page url="https://app.notion.com/p/3d421aaa2bcb81a68399c7e6044a9667">4. 유저 플로우 & 화면</mention-page></td>
	</tr>
	<tr>
		<td>**온디바이스 STT**</td>
		<td>음성→텍스트 변환을 기기의 OS 내장 인식기로 처리하는 것. **서버는 오디오가 아니라 텍스트를 받는다** — 인식 실패·재시도 판정도 클라이언트 몫이다</td>
		<td><mention-page url="https://app.notion.com/p/3d421aaa2bcb8116820cf4d3b1345dc2">6. 시스템 아키텍처</mention-page></td>
	</tr>
	<tr>
		<td>**위치+시간 이중 확인**</td>
		<td>거리·근처 지점·예약 가능 슬롯이 **모두** 맞을 때만 방문 일정을 제안한다는 원칙. 하나라도 안 맞으면 초안을 그대로 둔다</td>
		<td><mention-page url="https://app.notion.com/p/3d421aaa2bcb81a68399c7e6044a9667">4. 유저 플로우 & 화면</mention-page></td>
	</tr>
	<tr>
		<td>**이음**</td>
		<td>서비스명. 금융 소외지역 고령층을 위한 AI 음성 금융 말벗 앱. 시니어 전용이며 보호자·기관 담당자 계정은 없다</td>
		<td><mention-page url="https://app.notion.com/p/3d421aaa2bcb819a86fddc9670570f0d">1. 서비스 한눈에 보기</mention-page></td>
	</tr>
	<tr>
		<td>**잔여 텍스트**</td>
		<td>발화 중 업무 의도로 분류되지 않은 부분. 잡담 분기의 소재가 된다</td>
		<td><mention-page url="https://app.notion.com/p/3d421aaa2bcb81d3a113e1359f8ba657">7. 데이터 파이프라인 (STT → 의도 → LLM)</mention-page></td>
	</tr>
	<tr>
		<td>**전체 난이도**</td>
		<td>업무 하나의 체감 부담 값. `Σ(필수 필드 개수) + Σ(필수 필드 타입 난이도) + Σ(게이트 난이도)`. 개인화 점수에서 `× 1.5`로 감점된다</td>
		<td><mention-page url="https://app.notion.com/p/3d421aaa2bcb81a68399c7e6044a9667">4. 유저 플로우 & 화면</mention-page></td>
	</tr>
	<tr>
		<td>**접수번호 (`receipt_number`)**</td>
		<td>통장 재발급 신청 단계를 완료하면 발급되는 번호. `TASK_STEP_PROGRESS.receipt_number`(nullable)에 저장하고 방문 패키지·예약 상세 화면과 예약 조회 응답에 실어 보낸다</td>
		<td><mention-page url="https://app.notion.com/p/3d421aaa2bcb81678c47d41dcb6b58ef">8. ERD (DB 설계)</mention-page></td>
	</tr>
	<tr>
		<td>**정적 프로필 / 실시간 세션 신호**</td>
		<td>개인화 점수의 두 입력. 전자는 누적 이력(성공률·숙련도), 후자는 이번 대화에서 쌓이는 재시도·혼란 표현·도움 요청 감점</td>
		<td><mention-page url="https://app.notion.com/p/3d421aaa2bcb81a68399c7e6044a9667">4. 유저 플로우 & 화면</mention-page></td>
	</tr>
	<tr>
		<td>**지점 (`ORGANIZATION`)**</td>
		<td>방문 대상 기관. 해커톤은 국민은행 지점만 다룬다. 계정·로그인 없는 마스터 데이터다</td>
		<td><mention-page url="https://app.notion.com/p/3d421aaa2bcb81678c47d41dcb6b58ef">8. ERD (DB 설계)</mention-page></td>
	</tr>
	<tr>
		<td>**채널 판정**</td>
		<td>단계별로 비대면/대면을 룰로 정하는 것. 업무 전체 결과는 **완전비대면 / 혼합형 / 완전대면** 셋 중 하나다. **LLM을 쓰지 않는다**</td>
		<td><mention-page url="https://app.notion.com/p/3d421aaa2bcb81a68399c7e6044a9667">4. 유저 플로우 & 화면</mention-page></td>
	</tr>
	<tr>
		<td>**최대 선처리**</td>
		<td>비대면 단계를 전부 먼저 실행하고 대면은 뒤로 미루는 실행 순서 원칙. **"대면이 필요합니다"를 먼저 말하지 않는다**</td>
		<td><mention-page url="https://app.notion.com/p/3d421aaa2bcb81a68399c7e6044a9667">4. 유저 플로우 & 화면</mention-page></td>
	</tr>
	<tr>
		<td>**출금이체 동의**</td>
		<td>등록된 계좌에서 **출금해 이체할** 권한. 계좌 등록과 별개 절차이며 최장 1년 뒤 재동의가 필요하다</td>
		<td><mention-page url="https://app.notion.com/p/3d421aaa2bcb814eabbdc91b315ccb5d">3. 정책 (인증·확인·대화 안전)</mention-page></td>
	</tr>
	<tr>
		<td>**큐 항목**</td>
		<td>발화에서 감지된 업무 후보. **인메모리**이고 `queue_item_id`로 식별한다. `pending`(사용자 확인 전) / `in_progress` 두 상태만 가지며 끝나면 큐에서 제거된다</td>
		<td><mention-page url="https://app.notion.com/p/3d421aaa2bcb81d3a113e1359f8ba657">7. 데이터 파이프라인 (STT → 의도 → LLM)</mention-page></td>
	</tr>
	<tr>
		<td>**턴 파싱**</td>
		<td>한 턴에 한 번만 부르는 통합 LLM 호출. 응답-여부 판별 + 의도 후보 추출 + 안전 범주 분류 + 공감 한 마디를 한꺼번에 받는다</td>
		<td><mention-page url="https://app.notion.com/p/3d421aaa2bcb81d3a113e1359f8ba657">7. 데이터 파이프라인 (STT → 의도 → LLM)</mention-page></td>
	</tr>
	<tr>
		<td>**폴링**</td>
		<td>대화 요청을 `202`로 접수하고 `request_id`로 결과를 반복 조회하는 비동기 처리 방식. 주기 500ms, 최대 대기 30초</td>
		<td><mention-page url="https://app.notion.com/p/3d421aaa2bcb819cb268e6487fb3320c">9. API 명세</mention-page></td>
	</tr>
	<tr>
		<td>**필드 / 필드 타입**</td>
		<td>action 하나가 채워야 하는 값과 그 값의 성격(`money`, `ref`, `place` 등). **타입은 값의 성격을 말하는 것이지 화면을 지시하는 게 아니다**</td>
		<td><mention-page url="https://app.notion.com/p/3d421aaa2bcb819cb268e6487fb3320c">9. API 명세</mention-page></td>
	</tr>
	<tr>
		<td>**ActionHandler**</td>
		<td>action 하나를 처리하는 서버 인터페이스. 게이트와 업무 단계가 **같은 인터페이스**를 구현하고, 허브는 `Map<ActionId, ActionHandler>` 하나로 디스패치만 한다</td>
		<td><mention-page url="https://app.notion.com/p/3d421aaa2bcb8116820cf4d3b1345dc2">6. 시스템 아키텍처</mention-page></td>
	</tr>
	<tr>
		<td>**baseline**</td>
		<td>방문 일정 최적화가 "더 나은 후보가 있는가"를 비교하는 기준값. **초안이 baseline이다**</td>
		<td><mention-page url="https://app.notion.com/p/3d421aaa2bcb81a68399c7e6044a9667">4. 유저 플로우 & 화면</mention-page></td>
	</tr>
	<tr>
		<td>**`fcm_token`**</td>
		<td>기기별 푸시 토큰. `DEVICE.fcm_token`(nullable)에 저장하고 `POST /devices/fcm-token`이 갱신하며, 일정 알림을 발송할 때 이 값을 읽는다</td>
		<td><mention-page url="https://app.notion.com/p/3d421aaa2bcb81678c47d41dcb6b58ef">8. ERD (DB 설계)</mention-page></td>
	</tr>
	<tr>
		<td>**NextHandler**</td>
		<td>서버가 준 `next`를 화면으로 번역하는 앱 쪽 컴포넌트. **서버는 화면을 모르고**, 어느 화면을 열지는 전적으로 앱이 정한다</td>
		<td><mention-page url="https://app.notion.com/p/3d421aaa2bcb8116820cf4d3b1345dc2">6. 시스템 아키텍처</mention-page></td>
	</tr>
	<tr>
		<td>**Type A / B / C**</td>
		<td>업무의 진행 구조 축. A=조회형, B=실행형, C=대면 연계형. **인증 방식과는 별개의 축**이며 인증은 각 단계가 요구하는 게이트에서 읽힌다</td>
		<td><mention-page url="https://app.notion.com/p/3d421aaa2bcb8118bc6ad9e0fe992a86">2. 요구사항</mention-page></td>
	</tr>
	<tr>
		<td>**`voice_confirm`**</td>
		<td>`ACTION_MASTER`의 boolean 컬럼(기본 `false`). 이 action의 진입 화면에서 **마이크를 열어 예/아니오만 받을지**를 정한다. `true`인 것은 생활 일정 등록·수정뿐이고 FIN 도메인 action은 전부 `false`다. 값은 `next.data.voice_confirm`으로 앱에 내려가며 **앱이 목록을 하드코딩하지 않는다** — 레지스트리가 단일 출처다. ★ **음성으로 값을 바꾸는 경로는 여전히 없다**</td>
		<td><mention-page url="https://app.notion.com/p/3d421aaa2bcb81d3a113e1359f8ba657">7. 데이터 파이프라인 (STT → 의도 → LLM)</mention-page></td>
	</tr>
</table>

## 2. ID 체계

### 2-1. 요구사항 ID

<table header-row="true" fit-page-width="true">
	<tr>
		<td>표기</td>
		<td>뜻</td>
		<td>예</td>
	</tr>
	<tr>
		<td>`FR-<액터>-<도메인>-<번호>`</td>
		<td>기능 요구사항. 액터는 `C`(공통) 또는 `S`(시니어) 둘뿐이다</td>
		<td>`FR-S-FIN-04`</td>
	</tr>
	<tr>
		<td>`NFR-<도메인>-<번호>`</td>
		<td>비기능 요구사항. 도메인은 `ACC`(접근성)와 `PERF`(성능) 둘뿐이다 — **`SEC`(보안) 도메인은 없다**</td>
		<td>`NFR-ACC-01`</td>
	</tr>
	<tr>
		<td>🔲</td>
		<td>아직 정해지지 않은 항목. 문서 전체에서 이 기호로 통일한다. **임의로 채우지 않는다**</td>
		<td>—</td>
	</tr>
</table>

**FR 도메인**: `AUTH`(인증) · `CONV`(대화) · `CHN`(채널 판정) · `FIN`(금융) · `LIFE`(생활 일정) · `GRD`(보호자, 스트레치) · `VISIT`(방문·예약)

### 2-2. 화면 ID (`S-…`) — 22개

<callout icon="⚠️" color="yellow_bg">
	화면 ID는 **앱 내부 표기다. API 계약에는 절대 나오지 않는다.** `next`에 `S-`로 시작하는 값이 오면 그건 버그다.
</callout>

<table header-row="true" fit-page-width="true">
	<tr>
		<td>화면 ID</td>
		<td>한 줄 설명</td>
		<td>라우트</td>
	</tr>
	<tr>
		<td>`S-LOGIN`</td>
		<td>로그인 세션이 없을 때의 진입점. 기기에 credential이 있으면 생체/PIN, 없으면 SMS·회원가입</td>
		<td>`/login`</td>
	</tr>
	<tr>
		<td>`S-SMS-VERIFY`</td>
		<td>전화번호 SMS 인증. 회원가입·새 기기 로그인·계좌 연동에서 공용으로 재사용한다</td>
		<td>`/sms-verify`</td>
	</tr>
	<tr>
		<td>`S-PIN-SETUP`</td>
		<td>이 기기에서 쓸 PIN(4자리) 등록. 지원 기기면 생체인증 등록도 함께 제안</td>
		<td>`/pin-setup`</td>
	</tr>
	<tr>
		<td>`S-HOME-SENIOR`</td>
		<td>홈. 음성 대화 시작점이자 일정·예약 요약 대시보드</td>
		<td>`/`</td>
	</tr>
	<tr>
		<td>`S-ACCOUNT-LINK-INTRO`</td>
		<td>최초 계좌 연동 시작 안내. **건너뛰기 불가**</td>
		<td>`/account/link-intro`</td>
	</tr>
	<tr>
		<td>`S-ACCOUNT-LIST`</td>
		<td>연동 가능 계좌 선택. 계좌 등록과 출금이체 동의 **두 항목을 구분해** 노출한다</td>
		<td>`/account/list`</td>
	</tr>
	<tr>
		<td>`S-REAUTH-NOTICE`</td>
		<td>출금동의 유효기간 만료 시 이체성 업무 진입을 막고 재동의를 안내</td>
		<td>`/account/reauth`</td>
	</tr>
	<tr>
		<td>`S-TASK-SLOT`</td>
		<td>업무 진입 화면. 송금·공과금·자동이체가 공유하며 **"잘 모르겠어요" 버튼**이 여기 있다</td>
		<td>`/task/transfer` 등</td>
	</tr>
	<tr>
		<td>`S-SENSITIVE-REAUTH`</td>
		<td>민감정보 접근 게이트 재인증 다이얼로그(PIN/생체). 화면 전환 없이 현재 화면 위에 뜬다</td>
		<td>(다이얼로그)</td>
	</tr>
	<tr>
		<td>`S-SETTINGS`</td>
		<td>설정. 즐겨찾는 수취인·대표 계좌·로그아웃 진입점</td>
		<td>`/settings`</td>
	</tr>
	<tr>
		<td>`S-LOGOUT-CONFIRM`</td>
		<td>로그아웃 확인 다이얼로그</td>
		<td>(다이얼로그)</td>
	</tr>
	<tr>
		<td>`S-INQUIRY-RESULT`</td>
		<td>조회 결과. 계좌·카드·보험이 화면 틀을 공유하고 표시 필드만 다르다</td>
		<td>`/inquiry`</td>
	</tr>
	<tr>
		<td>`S-FAVORITE-MANAGE`</td>
		<td>즐겨찾는 수취인 관리(별칭 ↔ 계좌번호)</td>
		<td>`/settings/favorites`</td>
	</tr>
	<tr>
		<td>`S-EXEC-CONFIRM`</td>
		<td>실행 전 확인. ★ **전체 화면이 아니라 시트로 올라온다** — 진입 화면의 맥락을 유지하기 위해서다</td>
		<td>(시트)</td>
	</tr>
	<tr>
		<td>`S-VISIT-PACKAGE`</td>
		<td>방문 패키지 안내. 접수번호·남은 절차·준비물·소요시간을 묶어 보여준다</td>
		<td>`/visit-package`</td>
	</tr>
	<tr>
		<td>`S-RESERVATION-DETAIL`</td>
		<td>예약 초안 확인·수정·신청. **여기서만 예약이 생성되고 슬롯이 차감된다**</td>
		<td>`/reservations/draft`</td>
	</tr>
	<tr>
		<td>`S-BRANCH-SELECT`</td>
		<td>지점 선택. 필수 단계가 아니라 "다른 지점으로"를 골랐을 때만 들어오는 우회로다</td>
		<td>`/reservations/draft/branch`</td>
	</tr>
	<tr>
		<td>`S-SLOT-SELECT`</td>
		<td>방문 시각 선택. 지점은 그대로 두고 시각만 바꾸는 경로</td>
		<td>`/reservations/draft/slot`</td>
	</tr>
	<tr>
		<td>`S-RESERVATION-LIST`</td>
		<td>예약 목록. 확정 예약과 "예약 미정"인 대면 단계를 한 화면에 보여준다</td>
		<td>`/reservations`</td>
	</tr>
	<tr>
		<td>`S-SCHEDULE-LIST`</td>
		<td>생활 일정 목록. 금융 일정과 개인 일정을 섞되 출처 배지로 구분한다</td>
		<td>`/schedules`</td>
	</tr>
	<tr>
		<td>`S-SCHEDULE-DETAIL`</td>
		<td>일정 상세·수정·삭제. 새 일정 등록 화면으로도 재사용된다</td>
		<td>`/schedules/:id`</td>
	</tr>
	<tr>
		<td>`S-CHANNEL-SWITCH-SUGGEST`</td>
		<td>대면 전환 제안. **점수·가중치 같은 수치는 어떤 필드에도 담기지 않는다**</td>
		<td>`/talk/switch`</td>
	</tr>
</table>

여기에 라우트만 있는 **대화 화면** `/talk`이 더 있다. 화면 ID가 아니라 앱 셸이다.

### 2-3. 업무유형 ID와 업무 코드(action ID)

**업무유형 ID(`task_type_id`)는 요구사항 ID를 그대로 쓴다** — `FR-S-FIN-04`가 곧 송금 업무유형의 키다. 그와 별개로, 앱이 실제로 여는 동작에는 **action ID**가 붙는다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>action ID</td>
		<td>family</td>
		<td>필드</td>
		<td>`feasible`</td>
		<td>`failure_mode`</td>
		<td>대응 업무</td>
	</tr>
	<tr>
		<td>`FIN_01_INQUIRY_ACCOUNT`</td>
		<td>`TASK_STEP`</td>
		<td>`ref?` (비우면 대표계좌)</td>
		<td>Y</td>
		<td>`envelope`</td>
		<td>계좌 조회. 필수 필드가 0개라 진입 화면 없이 게이트(`SELF_AUTH`) → 실행으로 간다</td>
	</tr>
	<tr>
		<td>`FIN_02_INQUIRY_CARD`</td>
		<td>`TASK_STEP`</td>
		<td>`ref?` (비우면 대표카드)</td>
		<td>Y</td>
		<td>`envelope`</td>
		<td>카드 조회. 위와 같다</td>
	</tr>
	<tr>
		<td>`FIN_03_INQUIRY_INSURANCE`</td>
		<td>`TASK_STEP`</td>
		<td>—</td>
		<td>Y</td>
		<td>`envelope`</td>
		<td>보험 조회. 필드가 아예 없다</td>
	</tr>
	<tr>
		<td>`FIN_04_TRANSFER`</td>
		<td>`TASK_STEP`</td>
		<td>`recipient` `amount`</td>
		<td>Y</td>
		<td>`envelope`</td>
		<td>송금</td>
	</tr>
	<tr>
		<td>`FIN_05_BILLPAY`</td>
		<td>`TASK_STEP`</td>
		<td>`payee` `amount`</td>
		<td>Y</td>
		<td>`envelope`</td>
		<td>공과금 납부</td>
	</tr>
	<tr>
		<td>`FIN_06_AUTOPAY`</td>
		<td>`TASK_STEP`</td>
		<td>`payee` `amount` `cycle`</td>
		<td>Y</td>
		<td>`envelope`</td>
		<td>자동이체 등록/변경/해지</td>
	</tr>
	<tr>
		<td>`FIN_07_REISSUE_APPLY`</td>
		<td>`TASK_STEP`</td>
		<td>—</td>
		<td>Y</td>
		<td>`envelope`</td>
		<td>통장 재발급 **1단계 신청**(비대면). 필드 0개이며 완료 시 접수번호가 발급된다</td>
	</tr>
	<tr>
		<td>`FIN_07_REISSUE_PICKUP`</td>
		<td>`TASK_STEP`</td>
		<td>—</td>
		<td>**N**</td>
		<td>—</td>
		<td>통장 재발급 **2단계 실물 수령**(대면). 클라이언트에 내려가지 않고 서버가 예약 초안 생성으로 넘어간다</td>
	</tr>
	<tr>
		<td>`FIN_08_CONSULT_PRODUCT`</td>
		<td>`TASK_STEP`</td>
		<td>`topic?` `preferred_at?`</td>
		<td>**N**</td>
		<td>—</td>
		<td>예금만기·상속신탁 상담 예약. 완전대면이라 필드는 예약 초안 생성 입력으로만 쓰인다</td>
	</tr>
	<tr>
		<td>`FIN_09_CONSULT_LOAN`</td>
		<td>`TASK_STEP`</td>
		<td>`topic?` `preferred_at?`</td>
		<td>**N**</td>
		<td>—</td>
		<td>대출 상담 예약. 위와 같다</td>
	</tr>
	<tr>
		<td>`FIN_10_CONSULT_GENERAL`</td>
		<td>`TASK_STEP`</td>
		<td>`topic?` `preferred_at?`</td>
		<td>**N**</td>
		<td>—</td>
		<td>신규 보험 가입 상담 예약. 위와 같다</td>
	</tr>
	<tr>
		<td>`FIN_11_FAVORITE`</td>
		<td>`TASK_STEP`</td>
		<td>`alias` `account_number`</td>
		<td>Y</td>
		<td>`envelope`</td>
		<td>즐겨찾는 수취인 등록/관리</td>
	</tr>
	<tr>
		<td>`FIN_12_MAIN_ACCOUNT`</td>
		<td>`TASK_STEP`</td>
		<td>`account`</td>
		<td>Y</td>
		<td>`envelope`</td>
		<td>대표 계좌 등록/변경</td>
	</tr>
	<tr>
		<td>`FIN_13_CANCEL_RESERVATION`</td>
		<td>`TASK_STEP`</td>
		<td>`reservation`</td>
		<td>Y</td>
		<td>`envelope`</td>
		<td>대면 업무 예약 취소</td>
	</tr>
	<tr>
		<td>`FIN_14_GUIDE`</td>
		<td>`TASK_STEP`</td>
		<td>`topic?`</td>
		<td>Y</td>
		<td>`envelope`</td>
		<td>금융 업무 안내. 실행할 것이 없어 정적 콘텐츠를 담은 `state`로 답한다</td>
	</tr>
	<tr>
		<td>`LIFE_01_SCHEDULE`</td>
		<td>`TASK_STEP`</td>
		<td>`title` `date` `time?` `place?`</td>
		<td>Y</td>
		<td>`envelope`</td>
		<td>생활 일정 등록. ★ `voice_confirm = true`</td>
	</tr>
	<tr>
		<td>`LIFE_04_SCHEDULE_EDIT`</td>
		<td>`TASK_STEP`</td>
		<td>`schedule`</td>
		<td>Y</td>
		<td>`envelope`</td>
		<td>생활 일정 수정/삭제. ★ `voice_confirm = true`</td>
	</tr>
	<tr>
		<td>`SELF_AUTH`</td>
		<td>`GATE`</td>
		<td>`method` `secret`</td>
		<td>Y</td>
		<td>**`sync_4xx`**</td>
		<td>계정 소유자 본인 확인 (PIN 또는 생체)</td>
	</tr>
	<tr>
		<td>`PHONE_VERIFY`</td>
		<td>`GATE`</td>
		<td>`phone_number` `otp_code`</td>
		<td>Y</td>
		<td>**`sync_4xx`**</td>
		<td>전화번호 소유 SMS 확인. 제3자 번호에도 쓰인다</td>
	</tr>
	<tr>
		<td>`PLACE_SEARCH`</td>
		<td>`GATE`</td>
		<td>`selected_org_id` (`choice`)</td>
		<td>Y</td>
		<td>`envelope`</td>
		<td>후보 목록에서 지점 고르기</td>
	</tr>
	<tr>
		<td>`CERT_AUTH`</td>
		<td>`GATE`</td>
		<td>—</td>
		<td>**N**</td>
		<td>—</td>
		<td>외부 기관 신원확인. 해커톤은 `PHONE_VERIFY`로 대체</td>
	</tr>
	<tr>
		<td>`VIDEO_CALL` · `E_SIGNATURE`</td>
		<td>`GATE`</td>
		<td>—</td>
		<td>**N**</td>
		<td>—</td>
		<td>미구현 — 신호 자체가 발생하지 않는다</td>
	</tr>
</table>

`?`가 붙은 필드는 선택 필드(`required: false`)다. `` `?` ``가 없으면 필수다. 게이트 6행 + 업무 단계 17행이 레지스트리의 전부이고, **업무 단계 17행은 업무유형 16종의 진입 action 16행 + `FIN_07_REISSUE_PICKUP` 1행**이다.

<callout icon="💡" color="blue_bg">
	**모든 업무 단계가 action 행을 갖는다.** `TASK_STEP.action_id`는 NOT NULL이고 예외가 없다. 필드 수가 0개면 진입 화면 없이 곧바로 게이트·실행으로 가고, `feasible = 'N'`이면 **클라이언트에 내려보내지 않고** 서버가 방문 예약 초안 생성으로 넘어간다. 두 경우 모두 "행은 있으나 와이어에 안 나간다"일 뿐 행이 없는 것이 아니다.
	**LLM 프롬프트의 action 카탈로그는 `TASK_STEP.step_order = 1`인 단계의 action만** 담는다 — 업무당 한 행이므로 **진입 action 16행**이다. `feasible = 'N'`인 진입 action(상담 예약 3종)도 카탈로그에 **들어간다**. LLM이 "상담 받고 싶어"를 그 업무로 분류해야 하기 때문이고, 분류와 실행은 다른 층위다. 카탈로그에서 빠지는 것은 `step_order`가 2 이상인 후속 단계뿐이다.
	**LLM 출력의 후보 식별자도 `action_id`다** — 카탈로그의 키가 그대로 enum이 된다. 서버가 `ACTION_MASTER → TASK_STEP → TASK_TYPE` 조인으로 업무유형을 얻으므로 LLM이 업무유형 ID를 따로 뱉지 않는다.
</callout>

### 2-4. 판정 규칙 ID

<table header-row="true" fit-page-width="true">
	<tr>
		<td>규칙 ID</td>
		<td>하는 일</td>
	</tr>
	<tr>
		<td>`CHN-01`</td>
		<td>단계 분해 + 단계별 채널 판정 → 완전비대면 / 혼합형 / 완전대면</td>
	</tr>
	<tr>
		<td>`CHN-02`</td>
		<td>개인화 점수 계산(매 턴). 임계값 미만이면 대면 전환 제안</td>
	</tr>
	<tr>
		<td>`CHN-03`</td>
		<td>진행 상태 추적 + action 신호 프로토콜</td>
	</tr>
	<tr>
		<td>`VISIT-01`</td>
		<td>지점·예약 슬롯 마스터 데이터</td>
	</tr>
	<tr>
		<td>`VISIT-02`</td>
		<td>예약 초안 자동 생성 (거주지 최근접 지점 + 가장 이른 가용 슬롯). **슬롯 차감 없음**</td>
	</tr>
	<tr>
		<td>`VISIT-03`</td>
		<td>방문 일정 최적화 — 같은 날 다른 일정과 위치·시간이 맞으면 **초안만** 갱신</td>
	</tr>
	<tr>
		<td>`VISIT-04`</td>
		<td>사용자 확인·수정·신청. **예약 생성 + 슬롯 차감이 일어나는 유일한 지점**</td>
	</tr>
</table>

이 규칙들은 각각 `FR-C-CHN-01~03`, `FR-C-VISIT-01~02`, `FR-S-VISIT-03~04`에 대응한다. **전부 룰 기반이며 LLM을 쓰지 않는다.**

### 2-5. DB 키 규칙

- **PK는 전부 문자열**이다. ULID든 UUID든 서버 재량이며 **클라이언트는 형식을 가정하지 않는다.**
- PK 이름은 `<엔티티>_id` 형태다 — `user_id`, `task_type_id`, `action_progress_id`.
- 조인 테이블은 두 FK를 묶어 복합 PK로 쓴다 — `RESERVATION_SLOT(reservation_id, slot_id)`.
- 응답 예시에 보이는 `ap_`·`cs_`·`rq_`·`ti_`·`pg_`·`tx_` 같은 접두어는 **읽기 편하도록 붙인 예시**일 뿐 계약이 아니다.
- 필드 키·슬롯 키는 **영문 스네이크**다. 한국어는 `label`로만 존재하고, 그 `label`은 서버가 응답에 실어 보낸다.
- **상태값도 전부 영문 스네이크**다. 문서에서 한글은 괄호 병기일 뿐 코드·DB·API에는 영문만 들어간다.

### 2-6. 와이어 식별자 — `action_progress_id` 하나뿐

<callout icon="💡" color="blue_bg">
	업무 진행 중 클라이언트가 들고 다니는 식별자는 **`action_progress_id` 하나**다. 대화 응답의 `context`에 실려 오고, 클라이언트는 그것을 그대로 되돌려준다.
	서버가 이 값에서 `TASK_STEP_PROGRESS.progress_id`를 조회해 멱등성 키로 매핑하므로 **클라이언트는 단계 구조를 몰라도 된다.** 값을 만드는 쪽이 언제나 서버라서, 앱을 재시작해도 `GET /actions/{action_progress_id}`로 진입 화면을 그대로 복원할 수 있다.
</callout>

## 3. enum · 상태값

**여기 없는 값은 쓰지 않는다.**

### 3-1. 업무 · 단계

<table header-row="true" fit-page-width="true">
	<tr>
		<td>쓰이는 곳</td>
		<td>허용 값</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`TASK_TYPE.domain`</td>
		<td>`FIN` · `LIFE`</td>
		<td>채널 판정 계층은 `FIN`에서만 돈다</td>
	</tr>
	<tr>
		<td>`TASK_INSTANCE.status`</td>
		<td>`in_progress` · `completed` · `failed` · `abandoned`</td>
		<td>업무 단위 결과. 성공률 계산의 소스</td>
	</tr>
	<tr>
		<td>`TASK_STEP_PROGRESS.status`</td>
		<td>`pending` · `completed` · `failed`</td>
		<td>단계 단위 상태. "신청 완료, 수령 대기" 같은 부분 완료를 표현한다</td>
	</tr>
	<tr>
		<td>큐 항목 상태 (인메모리)</td>
		<td>`pending` · `in_progress`</td>
		<td>끝나면 큐에서 **제거**된다 — 종료 상태를 갖지 않는다</td>
	</tr>
	<tr>
		<td>`TASK_STEP.channel_verdict`</td>
		<td>`비대면` · `대면`</td>
		<td>룰로 자동 도출한 캐시값. 코드에서는 `REMOTE` / `IN_PERSON` 권장</td>
	</tr>
	<tr>
		<td>업무 전체 채널 판정</td>
		<td>`완전비대면` · `혼합형` · `완전대면`</td>
		<td>모든 단계가 비대면이면 완전비대면, 일부만 대면이면 혼합형</td>
	</tr>
	<tr>
		<td>`TASK_STEP.physical_delivery_method`</td>
		<td>`불필요` · `우편가능` · `본인직접수령필수`</td>
		<td>`본인직접수령필수`면 그 단계는 무조건 대면</td>
	</tr>
	<tr>
		<td>`TASK_STEP.document_signature_requirement`</td>
		<td>`불필요` · `비대면대체가능` · `실물서명필수`</td>
		<td>`실물서명필수`면 그 단계는 무조건 대면</td>
	</tr>
	<tr>
		<td>`ACTION_MASTER.family`</td>
		<td>`GATE` · `TASK_STEP`</td>
		<td>**서버 내부 분류다. 와이어에 나가지 않는다**</td>
	</tr>
	<tr>
		<td>`ACTION_MASTER.failure_mode`</td>
		<td>`sync_4xx` · `envelope`</td>
		<td>실패 시 동기 4xx로 즉답할지 대화 응답으로 답할지</td>
	</tr>
	<tr>
		<td>`ACTION_MASTER.feasible`</td>
		<td>`Y` · `N`</td>
		<td>이음이 지금 그 동작을 실제로 처리할 수 있는가. `N`이 하나라도 있으면 그 단계는 대면이고, 그 action은 **클라이언트에 내려가지 않는다**</td>
	</tr>
	<tr>
		<td>`ACTION_MASTER.voice_confirm`</td>
		<td>`true` · `false` (기본 `false`)</td>
		<td>진입 화면에서 마이크를 열어 **예/아니오만** 받을지. 생활 일정 등록·수정만 `true`이고 FIN 도메인 action은 전부 `false`다</td>
	</tr>
	<tr>
		<td>`ACTION_PROGRESS.status`</td>
		<td>`pending` · `completed` · `failed`</td>
		<td>action 하나의 진행 상태</td>
	</tr>
	<tr>
		<td>`ACTION_PROGRESS.result`</td>
		<td>`success` · `fail` · `null`</td>
		<td>완료 전에는 `null`</td>
	</tr>
</table>

<callout icon="⚠️" color="yellow_bg">
	**성공률 계산 규칙**: 분모에 `completed`와 `failed`만 넣고 **`abandoned`는 제외**한다. 시스템이 막은 것과 사용자가 그만둔 것을 같이 세면 안 되기 때문이다.
</callout>

### 3-2. 필드 타입

<table header-row="true" fit-page-width="true">
	<tr>
		<td>타입</td>
		<td>값</td>
		<td>위젯</td>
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
		<td>숫자 패드 (★ 음성 부적합 — 낭독시키면 인식 신뢰도 하한에 걸린다)</td>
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
		<td>2</td>
	</tr>
	<tr>
		<td>`choice`</td>
		<td>엔티티 ID</td>
		<td>후보 목록에서 선택 — 시니어에게 가장 부담되는 조작 유형</td>
		<td>3</td>
	</tr>
	<tr>
		<td>`secret`</td>
		<td>—</td>
		<td>PIN 패드 / OS 생체 프롬프트. ★ **응답에 담지도 저장하지도 않는다**</td>
		<td>—</td>
	</tr>
</table>

`filled_via`는 `voice` · `touch` · `text` · `null` 넷이며 **서버가 판정한다**.

### 3-3. 대화 응답 · 신호

<table header-row="true" fit-page-width="true">
	<tr>
		<td>쓰이는 곳</td>
		<td>허용 값</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`next.kind`</td>
		<td>`action` · `state`</td>
		<td>둘뿐이다. 판별 기준은 **서버에 돌려줄 것이 있느냐 없느냐** 하나</td>
	</tr>
	<tr>
		<td>`next.data.voice_confirm`</td>
		<td>`true` · `false`</td>
		<td>`kind: "action"`일 때만 의미가 있다. `ACTION_MASTER.voice_confirm`을 그대로 실어 보내며, `true`면 앱이 진입 화면에서 마이크를 연다(예/아니오만 받는다)</td>
	</tr>
	<tr>
		<td>`next.kind = "state"`의 `id`</td>
		<td>`INQUIRY_COMPLETED` · `REAUTH_REQUIRED` · `CHANNEL_SWITCH_SUGGESTED` · `VISIT_REQUIRED` · `RESERVATION_DRAFT_READY`</td>
		<td>돌려줄 것이 없는 통지·표시. 각각 조회 완료 / 게이트 만료 / 대면 전환 제안 / 대면 단계 도달 / 초안 준비 완료</td>
	</tr>
	<tr>
		<td>폴링 응답 `status`</td>
		<td>`processing` · `ready` · `failed`</td>
		<td>**셋 다 HTTP `200`이다.** `failed`여도 사용자에게 할 말이 본문에 들어 있다</td>
	</tr>
	<tr>
		<td>LLM `safety_category`</td>
		<td>`normal` · `out_of_scope` · `crisis`</td>
		<td>`normal`이 아니면 업무 라우팅 없이 고정 템플릿으로 응답하고 턴을 끝낸다</td>
	</tr>
	<tr>
		<td>`stt_meta.input_method`</td>
		<td>`voice` · `text`</td>
		<td>이번 발화가 음성이었는지 텍스트 입력이었는지</td>
	</tr>
	<tr>
		<td>`distance_origin`</td>
		<td>`device` · `home`</td>
		<td>지점 거리를 무엇을 기준으로 쟀는지. 위치 권한을 거부하면 `home`(거주지)으로 계산한다</td>
	</tr>
	<tr>
		<td>FCM `type`</td>
		<td>`schedule_reminder` · `transfer_resolved`</td>
		<td>일정 알림 / 불확실이던 거래가 확정됨. 후자는 **폴링으로 끝나지 않는 유일한 흐름**이다</td>
	</tr>
</table>

### 3-4. 대화 이력 · 인증

<table header-row="true" fit-page-width="true">
	<tr>
		<td>쓰이는 곳</td>
		<td>허용 값</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`CONVERSATION_SESSION.status`</td>
		<td>`active` · `ended`</td>
		<td>유휴 30분이면 `ended`</td>
	</tr>
	<tr>
		<td>`CONVERSATION_MESSAGE.sender`</td>
		<td>`user` · `assistant`</td>
		<td>`system`은 없다</td>
	</tr>
	<tr>
		<td>`CONVERSATION_MESSAGE.status`</td>
		<td>`processing` · `ready` · `failed`</td>
		<td>assistant 메시지에만 의미가 있다</td>
	</tr>
	<tr>
		<td>`CONVERSATION_MESSAGE.trigger`</td>
		<td>`utterance` · `help_request`</td>
		<td>assistant 전용, 기본값 `utterance`. 도움 요청은 **assistant row만** 남긴다 — 버튼 탭은 발화가 아니다</td>
	</tr>
	<tr>
		<td>`AUTH_CREDENTIAL.credential_type`</td>
		<td>`PIN` · `BIOMETRIC`</td>
		<td>기기 단위로 저장된다</td>
	</tr>
	<tr>
		<td>SMS `purpose`</td>
		<td>`signup` · `login` · `account_link`</td>
		<td>같은 SMS 인증 화면을 세 맥락에서 재사용한다</td>
	</tr>
	<tr>
		<td>`ACCOUNT_CONSENT.consent_type`</td>
		<td>`inquiry` · `transfer`</td>
		<td>계좌 등록(조회 권한) / 출금이체 동의. 둘 다 오픈뱅킹 절차다</td>
	</tr>
	<tr>
		<td>`ACCOUNT_CONSENT.status`</td>
		<td>`active` · `expired` · `revoked`</td>
		<td>`transfer` row가 없거나 만료면 이체성 업무가 막힌다</td>
	</tr>
</table>

### 3-5. 금융 · 예약 · 일정

<table header-row="true" fit-page-width="true">
	<tr>
		<td>쓰이는 곳</td>
		<td>허용 값</td>
		<td>의미</td>
	</tr>
	<tr>
		<td>`TRANSACTION.status`</td>
		<td>`pending` · `completed` · `failed` · `unknown`</td>
		<td>거래 row를 **실행 전에 먼저** `pending`으로 만든다. `unknown`은 결과 미확정</td>
	</tr>
	<tr>
		<td>`TRANSACTION.transaction_type`</td>
		<td>`입금` · `출금` · `이체`</td>
		<td>목데이터 거래 포함</td>
	</tr>
	<tr>
		<td>`AUTOTRANSFER_RULE.status`</td>
		<td>`active` · `cancelled`</td>
		<td>자동이체는 1회성 거래가 아니라 지속되는 규칙이다</td>
	</tr>
	<tr>
		<td>`RESERVATION.status`</td>
		<td>`reserved` · `cancelled` · `completed`</td>
		<td>★ **초안 상태는 없다.** 초안은 세션 인메모리에만 존재한다</td>
	</tr>
	<tr>
		<td>예약 초안 `source`</td>
		<td>`auto_nearest` · `visit03_optimized` · `user_selected`</td>
		<td>제안 이유를 보여줄지, 추정 시각 경고를 띄울지, **사용자가 고른 값을 덮어쓰지 않을지**를 이 값으로 판단한다</td>
	</tr>
	<tr>
		<td>`LIFE_SCHEDULE.source`</td>
		<td>`auto` · `manual`</td>
		<td>자동 감지 / 직접 등록. 수정하면 `manual`이 된다</td>
	</tr>
	<tr>
		<td>`INSURANCE_POLICY.payment_status`</td>
		<td>`정상납입` · `연체` · `납입완료`</td>
		<td>목데이터 전용</td>
	</tr>
</table>

## 4. 에러 코드

에러 형식은 `{"error": {"code", "message", "detail"}}`이며 **`error.message`는 개발자용**이다 — 사용자에게 그대로 보여주지 않는다.

<callout icon="💡" color="blue_bg">
	**대화로 답할 수 있으면 에러가 아니다.** 잔액 부족·한도 초과·출금동의 없음·수취인 못 찾음은 HTTP 에러가 아니라 **대화 응답**으로 답한다. HTTP 에러는 인증 실패·권한 없음·요청 형식 오류·서버 오류에만 쓴다.
</callout>

<table header-row="true" fit-page-width="true">
	<tr>
		<td>HTTP</td>
		<td>code</td>
		<td>언제</td>
		<td>클라이언트 처리</td>
	</tr>
	<tr>
		<td>400</td>
		<td>`VALIDATION_ERROR`</td>
		<td>필수 필드 누락·형식 오류</td>
		<td>버그다. 일반 오류 문구</td>
	</tr>
	<tr>
		<td>400</td>
		<td>`FIELDS_INCOMPLETE`</td>
		<td>action 제출 시 필수 필드가 덜 참. `detail`에 빈 키 목록</td>
		<td>빈 필드로 포커스 이동</td>
	</tr>
	<tr>
		<td>401</td>
		<td>`TOKEN_EXPIRED`</td>
		<td>Access Token 만료</td>
		<td>갱신 후 원 요청 자동 재시도</td>
	</tr>
	<tr>
		<td>401</td>
		<td>`SESSION_EXPIRED`</td>
		<td>Refresh Token까지 만료</td>
		<td>`S-LOGIN`</td>
	</tr>
	<tr>
		<td>401</td>
		<td>`REAUTH_REQUIRED`</td>
		<td>민감정보 게이트 5분 초과</td>
		<td>`S-SENSITIVE-REAUTH` → 성공 후 원 요청 재시도</td>
	</tr>
	<tr>
		<td>401</td>
		<td>`DEVICE_NOT_REGISTERED`</td>
		<td>`X-Device-Id` 누락 또는 불일치</td>
		<td>`S-LOGIN`</td>
	</tr>
	<tr>
		<td>401</td>
		<td>`AUTH_FAILED`</td>
		<td>PIN·생체·인증번호 검증 실패</td>
		<td>**재입력. 횟수 제한 없음** — 계정을 잠그지 않고 클라이언트도 세지 않는다</td>
	</tr>
	<tr>
		<td>403</td>
		<td>`CONSENT_REQUIRED`</td>
		<td>**계좌 등록 자체가 없음**</td>
		<td>`S-ACCOUNT-LINK-INTRO`</td>
	</tr>
	<tr>
		<td>404</td>
		<td>`NOT_FOUND`</td>
		<td>리소스 없음 (초안 없음 포함)</td>
		<td>일반 오류 문구</td>
	</tr>
	<tr>
		<td>409</td>
		<td>`SLOT_UNAVAILABLE`</td>
		<td>예약 확정 순간 슬롯 만석</td>
		<td>초안 갱신 후 `S-RESERVATION-DETAIL` 재표시</td>
	</tr>
	<tr>
		<td>409</td>
		<td>`ACTION_ALREADY_COMPLETED`</td>
		<td>완료된 action을 수정·재제출</td>
		<td>무시하고 현재 상태 재조회</td>
	</tr>
	<tr>
		<td>409</td>
		<td>`RESERVATION_ALREADY_CANCELLED`</td>
		<td>이미 취소·완료 상태인 예약을 다시 취소</td>
		<td>목록 재조회</td>
	</tr>
	<tr>
		<td>409</td>
		<td>`FAVORITE_ALIAS_DUPLICATE`</td>
		<td>즐겨찾는 수취인 별칭이 이미 있음</td>
		<td>별칭 입력 필드로 포커스, 다른 이름 요청</td>
	</tr>
	<tr>
		<td>502</td>
		<td>`UPSTREAM_ERROR`</td>
		<td>외부 연동(LLM·TTS·SMS·오픈뱅킹) 호출 실패</td>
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

`REAUTH_REQUIRED`가 에러 코드이면서 동시에 `state` 코드인 것은 **의도적이다** — 같은 조건이므로 같은 이름을 쓴다. 리소스 경로에서는 에러로, 대화 경로에서는 선제 신호로 나갈 뿐이다.

## 5. 이전 명칭 대조표

노션의 이전 문서(API 명세서·ERD·기능 명세서)나 초안에서 본 이름이라면, 지금은 오른쪽 이름이다. **다른 페이지에서는 왼쪽 이름을 쓰지 않는다.**

<table header-row="true" fit-page-width="true">
	<tr>
		<td>이전 이름</td>
		<td>현재 이름</td>
		<td>비고</td>
	</tr>
	<tr>
		<td>길잡이 (우산 이름)</td>
		<td>**현재 없음**</td>
		<td>두 시스템을 묶는 상위 개념을 두지 않는다</td>
	</tr>
	<tr>
		<td>길잡이 시스템1 · `giljabi-channel`</td>
		<td>금융접근실패탐지시스템 · `channel`</td>
		<td>코드·패키지 이름은 `channel`</td>
	</tr>
	<tr>
		<td>길잡이 시스템2 · `giljabi-visit`</td>
		<td>방문 최적화 시스템 · `visit`</td>
		<td>코드·패키지 이름은 `visit`</td>
	</tr>
	<tr>
		<td>`INTERFACE_MASTER`</td>
		<td>`ACTION_MASTER`</td>
		<td>게이트와 업무 단계의 단일 레지스트리</td>
	</tr>
	<tr>
		<td>`INTERFACE_CALL_LOG`</td>
		<td>`ACTION_PROGRESS`</td>
		<td>진행 중 값과 결과를 함께 담는다</td>
	</tr>
	<tr>
		<td>`TASK_STEP_INTERFACE`</td>
		<td>`TASK_STEP_GATE`</td>
		<td>단계가 요구하는 게이트 목록</td>
	</tr>
	<tr>
		<td>인터페이스 레지스트리 · 인터페이스 8종</td>
		<td>action 레지스트리 (게이트 + 업무 단계)</td>
		<td>값 채움 3종은 action이 아니라 필드 타입이다</td>
	</tr>
	<tr>
		<td>`INFO_INPUT` · `VOICE_SLOT`</td>
		<td>필드 타입 `text`(및 `money`·`ref`·`date` 등)</td>
		<td>동작이 아니라 필드였다. `next` 신호로 나가지 않는다</td>
	</tr>
	<tr>
		<td>`ADDRESS` (동작으로서)</td>
		<td>필드 타입 `place`</td>
		<td>엔티티 `ADDRESS`는 그대로 있다</td>
	</tr>
	<tr>
		<td>`BRANCH_SELECT`</td>
		<td>`PLACE_SEARCH`</td>
		<td>게이트 action으로 유지</td>
	</tr>
	<tr>
		<td>`SMS_OTP`</td>
		<td>`PHONE_VERIFY`</td>
		<td></td>
	</tr>
	<tr>
		<td>`JOINT_CERT`</td>
		<td>`CERT_AUTH`</td>
		<td>해커톤에서는 `PHONE_VERIFY`로 대체</td>
	</tr>
	<tr>
		<td>`BIOMETRIC` (동작으로서)</td>
		<td>`SELF_AUTH`의 구현 수단 중 하나</td>
		<td>credential 종류로만 남는다</td>
	</tr>
	<tr>
		<td>`TaskHandler` · `InterfaceVerifier`</td>
		<td>`ActionHandler`</td>
		<td>핸들러가 하나라 허브에 분기가 없다</td>
	</tr>
	<tr>
		<td>`next.kind` = `task` / `interface`</td>
		<td>`next.kind` = `action`</td>
		<td>`state`는 그대로다</td>
	</tr>
	<tr>
		<td>`next.data`의 `screen_id`</td>
		<td>의미 코드 (`action`·`options[].id`·`actions[].id`)</td>
		<td>API 계약에 화면 ID를 두지 않는다</td>
	</tr>
	<tr>
		<td>`POST /interfaces/{…}/result` 3종</td>
		<td>`POST /actions/{action_progress_id}/complete`</td>
		<td>엔드포인트 하나로 통합</td>
	</tr>
	<tr>
		<td>봉투 · 응답 봉투 · Envelope</td>
		<td>대화 응답</td>
		<td>코드 클래스명 `ConversationEnvelope`는 유지</td>
	</tr>
	<tr>
		<td>`task_instance_id` + `step_id` + `progress_id` (와이어)</td>
		<td>`action_progress_id`</td>
		<td>클라이언트가 들고 다니는 식별자는 하나뿐이다</td>
	</tr>
	<tr>
		<td>`TASK_STEP.required_slot_count` · `slot_schema_key`</td>
		<td>`TASK_STEP.action_id`</td>
		<td>레지스트리 한 곳을 가리킨다</td>
	</tr>
	<tr>
		<td>`TASK_STEP_PROGRESS.slot_values`</td>
		<td>`ACTION_PROGRESS.field_values`</td>
		<td>값의 주인이 action 단위다</td>
	</tr>
	<tr>
		<td>`STEP_ALREADY_COMPLETED`</td>
		<td>`ACTION_ALREADY_COMPLETED`</td>
		<td>완료된 것을 다시 제출한 `409`는 이 코드 하나다</td>
	</tr>
	<tr>
		<td>`SLOTS_INCOMPLETE`</td>
		<td>`FIELDS_INCOMPLETE`</td>
		<td>`400`. `detail`에 덜 찬 필드 키 목록이 들어간다</td>
	</tr>
	<tr>
		<td>`task_type_id` (LLM 출력)</td>
		<td>`action_id`</td>
		<td>후보 식별자는 카탈로그의 action ID다. 업무유형은 서버가 조인으로 얻는다</td>
	</tr>
	<tr>
		<td>`ACTION_MASTER.default_duration_min`</td>
		<td>`ACTION_MASTER.default_duration_sec`</td>
		<td>값이 초 단위이므로 이름을 값에 맞췄다</td>
	</tr>
	<tr>
		<td>`LIFE_SCHEDULE.event_datetime`</td>
		<td>`event_date` + `event_time`</td>
		<td>`event_time`이 `NULL`일 수 있는 것이 "시각 없음" 분기의 전제다. API 요청·응답도 두 필드로 나간다</td>
	</tr>
	<tr>
		<td>큐 항목의 `instance_id`</td>
		<td>`queue_item_id`</td>
		<td>`TASK_INSTANCE.instance_id`와 구분된다</td>
	</tr>
	<tr>
		<td>`chn03_progress_ref`</td>
		<td>`task_instance_id`</td>
		<td>가리키는 대상을 이름에 그대로 드러냈다</td>
	</tr>
	<tr>
		<td>`TASK_INSTANCE.reservation_id`</td>
		<td>`RESERVATION.step_progress_id`</td>
		<td>예약은 업무 전체가 아니라 대면 **단계**에 붙는다</td>
	</tr>
	<tr>
		<td>`RESERVATION.slot_id`</td>
		<td>`RESERVATION_SLOT` 조인 테이블</td>
		<td>예약 하나가 슬롯 여러 칸을 점유할 수 있다</td>
	</tr>
	<tr>
		<td>`RESERVATION.optimized_from_reservation_id`</td>
		<td>`optimized_yn` + `optimization_reason`</td>
		<td>예약이 한 번만 생성되므로 이전 예약이 없다</td>
	</tr>
	<tr>
		<td>`BRANCH` (엔티티)</td>
		<td>`ORGANIZATION` (+ 위치는 `PLACE`)</td>
		<td></td>
	</tr>
	<tr>
		<td>`BRANCH_SLOT`</td>
		<td>`ORG_SLOT` (+ `ORG_WEEKLY_SCHEDULE`)</td>
		<td>설정값과 실시간 카운터를 분리했다</td>
	</tr>
	<tr>
		<td>`LINKED_ACCOUNT`</td>
		<td>`ACCOUNT`</td>
		<td></td>
	</tr>
	<tr>
		<td>`MYDATA_LINK` · 마이데이터 통합인증 · 조회 동의</td>
		<td>`ACCOUNT_CONSENT` · 오픈뱅킹 계좌 등록</td>
		<td>금융 연동은 오픈뱅킹 하나로 통일한다</td>
	</tr>
	<tr>
		<td>`CONVERSATION_TURN`</td>
		<td>`CONVERSATION_MESSAGE`</td>
		<td>발신자(`sender`)를 명시하는 메시지 단위</td>
	</tr>
	<tr>
		<td>상태값 한글 표기 (`대기`/`완료`/`예약`)</td>
		<td>영문 스네이크 (`pending`/`completed`/`reserved`)</td>
		<td>코드·DB·API 전부 영문</td>
	</tr>
	<tr>
		<td>"경량 인증 / 강인증"</td>
		<td>"간단 확인 / 본인 인증"</td>
		<td>한자어 축약 표현을 쓰지 않는다</td>
	</tr>
	<tr>
		<td>`S-VISIT-SUGGEST-CONFIRM`</td>
		<td>`S-RESERVATION-DETAIL`</td>
		<td>제안·수정·확정이 한 화면이다</td>
	</tr>
	<tr>
		<td>`S-HOME-GUARDIAN` · `S-SIGNUP-ROLE` · `S-INST-*`</td>
		<td>**현재 없음**</td>
		<td>보호자 앱·기관 콘솔이 범위 밖이다</td>
	</tr>
	<tr>
		<td>관리자 콘솔 · 기관 담당자 웹</td>
		<td>**현재 없음**</td>
		<td>지점은 계정 없는 마스터 데이터일 뿐이다</td>
	</tr>
	<tr>
		<td>`FR-I-*` (기관 담당자 기능)</td>
		<td>`FR-C-VISIT-01` 마스터 데이터</td>
		<td></td>
	</tr>
	<tr>
		<td>`FR-G-*` (보호자 액터 기능)</td>
		<td>`FR-S-GRD-01~03`</td>
		<td>시니어 계정에 등록되는 연락처로 축소. 스트레치 티어</td>
	</tr>
	<tr>
		<td>`FR-S-CONV-02` (발화 기반 업무 의도 감지)</td>
		<td>**요구사항 아님**</td>
		<td>사용자 기능이 아니라 공통 파이프라인이다</td>
	</tr>
	<tr>
		<td>`FR-S-LIFE-03` (복지지원금 일정 안내)</td>
		<td>**현재 없음**</td>
		<td>범위 밖</td>
	</tr>
	<tr>
		<td>`NFR-PERF-01` (응답 2초)</td>
		<td>**현재 없음**</td>
		<td>대기 피드백(`NFR-PERF-02`)만 남아 있다</td>
	</tr>
	<tr>
		<td>`TASK_TYPES` 같은 손으로 쓴 프롬프트 카탈로그</td>
		<td>**현재 없음**</td>
		<td>카탈로그는 `ACTION_MASTER`에서 생성한다</td>
	</tr>
	<tr>
		<td>보호자 공유 on/off 토글</td>
		<td>**현재 없음**</td>
		<td>보호자 등록 행위 자체가 동의다</td>
	</tr>
</table>

## 6. 자주 헷갈리는 것

<table header-row="true" fit-page-width="true">
	<tr>
		<td>질문</td>
		<td>답</td>
	</tr>
	<tr>
		<td>**게이트와 업무 단계는 뭐가 다른가?**</td>
		<td>서버 안에서만 다르다(`family`). 클라이언트 입장에서는 **완전히 같은 동작**이다 — 열고, 값 채우고, 제출하고, 성공/실패를 받는다. 그래서 `next`의 형태도 엔드포인트도 하나다. 나누면 앱에 거의 같은 코드가 두 벌 생긴다</td>
	</tr>
	<tr>
		<td>**업무유형(task type)과 액션(action)은?**</td>
		<td>업무유형은 "송금"이라는 **일의 종류**(`FR-S-FIN-04`), 액션은 앱이 여는 **동작 하나**(`FIN_04_TRANSFER`)다. 업무유형 하나가 단계 여러 개로 쪼개지고, 각 단계가 액션과 게이트를 갖는다</td>
	</tr>
	<tr>
		<td>**대화 슬롯과 예약 슬롯은?**</td>
		<td>전혀 다른 개념이다. 대화 슬롯은 업무가 채워야 하는 값(받는 분·금액), 예약 슬롯은 지점의 30분 시간대와 가용 인원 카운터다. 헷갈릴 소지가 있으면 후자를 **"예약 슬롯"**이라고 붙여 쓴다</td>
	</tr>
	<tr>
		<td>**예약 초안과 예약은?**</td>
		<td>초안은 세션 인메모리에만 있고 `RESERVATION` row가 없으며 **슬롯을 차감하지 않는다.** 예약은 사용자가 "이대로 예약 신청"을 눌렀을 때만 생성되고, 그 순간이 **슬롯 차감이 일어나는 유일한 지점**이다</td>
	</tr>
	<tr>
		<td>**큐 항목과 업무 인스턴스는?**</td>
		<td>큐 항목은 인메모리(`queue_item_id`)이고 발화에서 감지된 순간 생긴다. 업무 인스턴스는 관계형(`instance_id`)이고 **사용자가 하겠다고 확인한 순간** 생긴다. 이 선이 영속화 경계다</td>
	</tr>
	<tr>
		<td>**세션과 대화 기록은?**</td>
		<td>세션은 "지금 이 순간의 처리 상태"(업무 대기열·초안)라 인메모리이고 30분 유휴에 폐기된다. 대화 기록(`CONVERSATION_SESSION`/`CONVERSATION_MESSAGE`)은 영속이라 세션이 끝나도 남는다. **`session_id` 값을 공유한다**</td>
	</tr>
	<tr>
		<td>**"인증"이 왜 세 개인가?**</td>
		<td>로그인 세션(앱을 쓸 수 있는가) / 민감정보 게이트(5분, 조회 전 재확인) / 업무 단계 인증(`SELF_AUTH`, 실행형 업무마다 매 건). **셋은 서로를 대체하지 않는다** — 게이트를 막 통과했어도 송금은 `SELF_AUTH`를 다시 요구한다</td>
	</tr>
	<tr>
		<td>**계좌 등록과 출금이체 동의는?**</td>
		<td>둘 다 오픈뱅킹 절차지만 별개다. 등록만 하면 잔액·거래내역 **조회**는 되지만 돈은 나가지 않는다. 화면에서도 두 항목을 뭉치지 않고 구분해 보여준다</td>
	</tr>
	<tr>
		<td>**`failed`와 `abandoned`는?**</td>
		<td>`failed`는 시스템이 막은 것, `abandoned`는 사용자가 그만둔 것이다. 성공률 분모에 `failed`는 넣고 `abandoned`는 뺀다</td>
	</tr>
	<tr>
		<td>**`REAUTH_REQUIRED`가 에러인가 상태인가?**</td>
		<td>둘 다다. 같은 조건이라 같은 이름을 쓴다 — 리소스 경로에서는 `401` 에러로, 대화 경로에서는 선제 `state` 신호로 나간다. **대화 경로는 원래 발화를 재전송하지 않는다**(서버가 진행중 업무를 들고 있다)</td>
	</tr>
	<tr>
		<td>**서버가 화면을 지시하는가?**</td>
		<td>아니다. 서버는 **무엇을 해야 하는지**(`action_id` 또는 상태 코드)만 말하고, 그것을 어느 화면으로 여느냐는 앱이 정한다. 그래서 화면을 추가·분할·개명해도 서버 코드가 바뀌지 않는다</td>
	</tr>
	<tr>
		<td>**업무 중에 음성으로 값을 바꿀 수 있나?**</td>
		<td>없다. `kind: "action"`이 진행되는 동안 **마이크를 닫는다** — 혼잣말이 금액을 바꾸는 사고를 막기 위해서다. 유일한 예외인 `voice_confirm = true` action(생활 일정 등록·수정)에서도 열린 마이크는 **예/아니오만** 받는다. 값 수정은 어느 경우에나 화면(`PATCH /actions/{action_progress_id}/fields`)뿐이다. 대신 막혔을 때 빠져나갈 **"잘 모르겠어요" 버튼**이 진입 화면에 있고, 이 버튼은 진행 상태를 바꾸지 않는다</td>
	</tr>
	<tr>
		<td>**LLM이 채널 판정도 하나?**</td>
		<td>안 한다. LLM은 **발화를 구조화된 후보 목록으로 바꾸는 데만** 쓴다. 채널 판정·개인화 점수·방문 최적화는 전부 룰 기반이다</td>
	</tr>
</table>

## 7. 아직 정해지지 않은 것

<callout icon="⚠️" color="yellow_bg">
	아래는 **아직 정해지지 않았다.** 구현 중 마주치면 임의로 값을 정하지 말고 팀에 물어본다.
</callout>

- 🔲 **`NFR-SEC`(보안) 도메인이 없다.** 그 결과 Rate limit과 감사 로그·데이터 보관 기간의 근거가 없어 해커톤 범위에서는 두지 않는다.
- 🔲 `CERT_AUTH`를 대체 실행하는 것이 채널 판정에 미치는 영향. 규칙을 문자 그대로 적용하면 `CERT_AUTH`를 호출하는 단계가 대면으로 오판정되지만, 해커톤 범위에는 그 단계가 없어 지금 막히지 않는다.
- 🔲 발표에서 "금융접근실패탐지시스템"이라는 이름을 그대로 노출할지. **내부 설계 명칭으로는 확정이다.**
- 🔲 `display` 배열의 최대 항목 수와 조회 결과 `sub_items`의 깊이. 지금은 각각 서버가 적당히 자르고, 2단까지만 쓴다.
- 🔲 마지막 민감정보 인증 시각을 서버에도 저장할지. 정책은 기기 저장이라고만 말한다.
- 🔲 TTS 화자·말하기 속도 실값, 잡담 응답 길이 상한, LLM 모델·온도 — 리허설에서 확정한다.
- 🔲 온디바이스 STT가 저속 발화·사투리를 얼마나 견디는지 미검증. 시연 기기로 실측이 필요하다.
