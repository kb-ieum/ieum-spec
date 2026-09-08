# 노션 페이지 (git 밖의 서술층)

설계 근거·배경·발표용 서술은 **노션 페이지**에 있다. 원고 폴더(`notion/`)는
2026-09-08에 제거했다 — 노션에 이미 올라가 있고, 앞으로 동기화는 노션에서 직접 한다.

> 제거한 원고 27,123줄은 커밋 `ff15f7d`에 그대로 남아 있다. 필요하면
> `git show ff15f7d:notion/08-erd.md` 처럼 꺼내 볼 수 있다.

## 페이지 목록

부모: **[이음 서비스 명세](https://app.notion.com/p/3d421aaa2bcb81eebbbfd6e4f98aa30a)** (팀 노션 › 문서 DB)

| # | 페이지 | URL |
|---|---|---|
| 1 | 서비스 한눈에 보기 | https://app.notion.com/p/3d421aaa2bcb819a86fddc9670570f0d |
| 2 | 요구사항 | https://app.notion.com/p/3d421aaa2bcb8118bc6ad9e0fe992a86 |
| 3 | 정책 (인증·확인·대화 안전) | https://app.notion.com/p/3d421aaa2bcb814eabbdc91b315ccb5d |
| 4 | 유저 플로우 & 화면 | https://app.notion.com/p/3d421aaa2bcb81a68399c7e6044a9667 |
| 5 | 대화 설계 (VUI) | https://app.notion.com/p/3d421aaa2bcb8191877bc54189000726 |
| 6 | 시스템 아키텍처 | https://app.notion.com/p/3d421aaa2bcb8116820cf4d3b1345dc2 |
| 7 | 데이터 파이프라인 (STT → 의도 → LLM) | https://app.notion.com/p/3d421aaa2bcb81d3a113e1359f8ba657 |
| 8 | ERD (DB 설계) | https://app.notion.com/p/3d421aaa2bcb81678c47d41dcb6b58ef |
| 9 | API 명세 | https://app.notion.com/p/3d421aaa2bcb819cb268e6487fb3320c |
| 10 | 용어집 | https://app.notion.com/p/3d421aaa2bcb81469c63db5cb594cae8 |

## ⚠️ 값이 어긋나면 `shared/`가 이긴다

노션 페이지에도 엔드포인트·상수·enum이 적혀 있지만 **정본은 `shared/`다.**
노션에서 값을 고쳤으면 `shared/`에도 반영해야 하고, 반대 방향도 마찬가지다.
git 밖이라 자동으로 대조할 방법이 없으니 **값을 바꿀 때는 양쪽을 같이 본다.**

## 아직 확인 안 된 설계 충돌 6건

원고 작성 중 발견해 노션에 "미확정"으로 표시해 둔 것들이다. 아직 아무것도 결정되지 않았다.

1. **업무 중 마이크 닫힘 ↔ "응 한 마디로 제출"** — `kind:"action"` 구간에서 마이크를 닫는
   규칙과, 진입 화면에서 "응"으로 제출·"3만원으로 바꿔줘"로 갱신하는 서술이 충돌한다.
   현재 명세는 닫힘(화면 조작)을 본문으로 쓰고, 예/아니오 음성 확인은 action이 열리기 전
   `state` 구간에서만 가능하다고 정리했다.
2. **`ACTION_MASTER` 시드 행 수** — "게이트 6 + 업무 단계 17"인데 카탈로그에 이름이 있는
   업무 단계 action은 8종뿐. 조회 3종·통장 재발급 단계1·상담 예약 3종·안내의 `action_id`가
   없고 `TASK_STEP.action_id`는 NOT NULL이라 시드를 채울 수 없다.
3. **LLM 출력 `task_type_id` ↔ action 카탈로그 `action_id`** — 카탈로그는 `FIN_04_TRANSFER`로
   렌더링되는데 출력 스키마는 `task_type_id: "FR-S-FIN-04"`. 두 계열이 1:1도 아니다.
4. **CHN-02 페르소나 검산표** — 누적 숙련도 산식대로면 A=30/B≈17/C≈2인데 검산표는 28/12/5
   (A 결과 88 vs 86). 현재 명세는 "86/61/58 단위 테스트 고정" 쪽을 실었다.
5. **로그인 계열(`/auth/login/pin`, `/auth/login/biometric*`, `/auth/biometric/challenges`)의
   `Authorization` 필수 여부** — 규약상 필수 그룹인데 토큰 없이 호출되는 경로다.
   Day 0에 한 줄로 정해야 한다.
6. **ERD 잔여** — `ACTION_MASTER.default_duration_*` 단위(분 vs 초),
   `LIFE_SCHEDULE.event_datetime` 시각 null 가능성, FCM 토큰 컬럼 부재, 접수번호 저장 자리
   부재, `TASK_STEP_GATE`·`TASK_TYPE_SUCCESS_RATE` PK 미명시.
