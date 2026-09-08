# 06. action 프로토콜과 필드 (FE·BE 공통)

업무 한 건이 **어떻게 열리고, 무엇으로 채워지고, 어떻게 끝나는지**. 두 저장소가 동시에
보는 부분만 담는다 — 화면은 여기 `fields`를 그리고, 서버는 여기 `field_values`를 채운다.

> **채널 판정·개인화 점수·방문 최적화는 여기 없다.** BE 전용이라
> [`ieum-api-server/docs/backend/10-channel-visit-rules.md`](ieum-api-server/docs/backend/10-channel-visit-rules.md)로 갈라 두었다.
>
> **절 번호는 분리 전(`06-domain-rules.md`) 그대로다.** 기존 참조가 그대로 살아 있도록
> 다시 매기지 않았다 — 그래서 번호에 빈칸이 있다.

| 절 | 여기 | 저기(BE 전용) |
|---|---|---|
| `0` 전체 흐름 | ✓ | |
| `1-0`~`1-7` 채널 판정·난이도·트레이스 | | ✓ |
| `1-8` 값을 채우는 것은 필드다 · `1-9` 표준 흐름 | ✓ | |
| `2` 업무유형 마스터 · `2-1` 필드 키 카탈로그 | ✓ | |
| `3` 개인화 오버레이 | | ✓ |
| `4` 진행 상태·action 프로토콜·전이표 | ✓ | |
| `5`~`7` 예약 초안·방문 최적화·확정 · `8` 🔲 | | ✓ |

## 0. 전체 흐름

```
대화 중 금융 요청 감지 (업무유형 1개 + 슬롯)          ← LLM 파싱 결과
        │
        ▼
┌────────────────────────────┐
│ FR-C-CHN-01                 │  "이 업무, 어디까지 비대면으로 끝낼 수 있나?"
│ 단계 분해 + 단계별 채널 판정  │  → 완전비대면 / 혼합형 / 완전대면
└────────────────────────────┘
        │
   ┌────┴────────────────┐
   ▼                     ▼
비대면 판정 단계          대면 판정 단계
   │                     │
   ▼                     │
┌────────────────────┐   │
│ FR-C-CHN-02          │   │  "지금 이 사람이 실제로 해낼 수 있나?"
│ 개인화 점수 (매 턴)   │   │  score < 55 → 대면 전환 제안
└────────────────────┘   │
   │          │           │
 점수↑       점수↓         │
   │          └───────────┼──→ S-CHANNEL-SWITCH-SUGGEST (실행 전 확인)
   ▼                      ▼
FR-C-CHN-03 단계 실행 ─────→ 방문 필요 단계 목록
(진행 추적 + 신호 프로토콜)         │
                                   ▼
                        FR-C-VISIT-02  예약 초안 생성 (슬롯 차감 ✗)
                                   ▼
                        FR-S-VISIT-03  ①~④ 최적화 → 초안만 갱신 (슬롯 차감 ✗)
                                   ▼
                        FR-S-VISIT-04  사용자 확인·수정·신청
                                       → ★ 여기서만 예약 생성 + 슬롯 −1
```

---

### 1-8. ★ 값을 채우는 것은 action이 아니라 필드다

값 하나를 채우는 부담은 **필드 타입**이 갖고(`text`/`place`/`choice` …), 동작 자체의 부담은
**게이트 action**이 갖는다. 난이도 실값은 `shared/07-constants.md` 1절.
[`ieum-api-server/docs/backend/10-channel-visit-rules.md`](ieum-api-server/docs/backend/10-channel-visit-rules.md)의 1-3절 채널 판정 의사코드와 1-4절 난이도 계산식이 이 두 값을 읽는다.

⚠️ **"값을 입력하라"는 지시를 따로 내려보내지 않는다.** 값은 진입 화면의 `fields`에 담겨
한 번에 나가고, 사용자가 화면에서 채운다. 요구사항이 값 입력을 *"**입력 수단을 규정하지
않음**"*으로 정의했으므로 "지금 음성으로 물어봐라"는 지시를 만들면 규정하지 말라고 한 것을
규정하게 된다.

| 무엇 | `ACTION_MASTER` 행 | `next{kind:"action"}`으로 나가나 | 이유 |
|---|---|---|---|
| 필드 타입 `text`·`money`·`date`·`ref` … (난이도 1) | **없음** (필드 타입일 뿐) | — | 진입 화면의 `fields`로 나간다 |
| 필드 타입 `place` (난이도 2) | **없음** | — | 위와 같음 |
| `PLACE_SEARCH` (게이트, 필드는 `choice` 난이도 3) | O | **O** | 서버가 후보 목록을 만들어야 함 |
| `SELF_AUTH` / `PHONE_VERIFY` | O | O | 서버 **검증**이 필요한 게이트 |
| `CERT_AUTH` / `VIDEO_CALL` / `E_SIGNATURE` | O | **X** (`feasible='N'`) | 이음이 처리 못 함 → 대면 판정 |
| 업무 단계 action (`FIN_*`·`LIFE_*`) | O | O (`feasible='Y'`인 것만) | 진입 화면을 여는 신호 |

**판별 기준 한 줄**: 서버가 만들어줘야 할 데이터나 검증할 결과가 있으면 action,
사용자가 값만 넣으면 되면 필드.

### 1-9. ★ 업무 진행의 표준 흐름

```
① 앱   업무 진행 발화 감지 → POST /conversations/messages
② 서버 CHN-01: 업무유형 판정 → 필요 단계 분해 → 각 단계의 action·field_schema 확인
③ 서버 발화에서 파싱된 값을 해당 action의 필드에 미리 채움 (프리필)
       TASK_INSTANCE + TASK_STEP_PROGRESS + ACTION_PROGRESS insert,
       ACTION_PROGRESS.field_values에 전 필드 골격 + 프리필 반영
④ 서버 응답: next{kind:"action", id:<action_id>, data:{label, fields, voice_confirm, ...}}
⑤ 앱   그 action에 대응하는 **전용 진입 화면** 표시 (프리필된 값이 채워진 상태)
⑥ 앱   빈 필드를 사용자가 채움 → PATCH /actions/{id}/fields 로 서버에 반영
⑦ 앱   제출 → POST /actions/{id}/complete
⑧ 서버 필수 필드가 다 찼는지 확인(아니면 400 FIELDS_INCOMPLETE) →
       그 단계가 요구하는 게이트 action 신호 → 검증 → 단계 완료
⑨ 앱   화면 닫고 음성 입력 대기로 복귀
```

★ **필수 필드가 0개면 ⑤~⑦이 통째로 생략된다** — 서버가 곧바로 ⑧로 간다.

★ **서버는 화면 ID를 한 번도 말하지 않는다.** ④가 주는 것은 **`action_id`**이고,
그것을 어느 화면으로 여느냐는 앱이 정한다. 이 문서가 화면 이름을 알 필요가 없는 이유다.

★ **⑥이 값을 바꾸는 유일한 경로다.** action이 열려 있는 동안 마이크는 닫히고, 발화로
필드를 갱신하지 않는다. 유일한 예외가 `voice_confirm=true`인 action인데, 거기서도 받는
것은 **예/아니오뿐**이다 (`shared/02-glossary-and-ids.md` 2-4절).

## 2. ★ 업무유형 마스터 (시드에 그대로 들어감)

> 근거: 노션 [「이음 서비스 명세」](https://app.notion.com/p/3d421aaa2bcb81eebbbfd6e4f98aa30a) 요구사항·시드 데이터

| `task_type_id` | 이름 | domain | Type | 단계 | 단계 action | 필드 (선택은 `?`) | 게이트 | 채널 판정 | 난이도 |
|---|---|---|---|---:|---|---|---|---|---:|
| `FR-S-FIN-01` | 계좌 조회 | FIN | A | 1 | `FIN_01_INQUIRY_ACCOUNT` | `account?` (대표계좌면 생략) | `SELF_AUTH` | 완전비대면 | **0 또는 2** |
| `FR-S-FIN-02` | 카드 이용내역 조회 | FIN | A | 1 | `FIN_02_INQUIRY_CARD` | `card?` | `SELF_AUTH` | 완전비대면 | **0 또는 2** |
| `FR-S-FIN-03` | 보험 가입현황 조회 | FIN | A | 1 | `FIN_03_INQUIRY_INSURANCE` | (없음) | `SELF_AUTH` | 완전비대면 | **0** |
| `FR-S-FIN-04` | 송금 | FIN | B | 1 | `FIN_04_TRANSFER` | `recipient` `amount` | `SELF_AUTH` | 완전비대면 | **6** |
| `FR-S-FIN-05` | 공과금 납부 | FIN | B | 1 | `FIN_05_BILLPAY` | `payee` `amount` | `SELF_AUTH` | 완전비대면 | **6** |
| `FR-S-FIN-06` | 자동이체 등록/변경/해지 | FIN | B | 1 | `FIN_06_AUTOPAY` | `payee` `amount` `cycle` | `SELF_AUTH` | 완전비대면 | **8** |
| **`FR-S-FIN-07`** | **통장 재발급** | FIN | C | **2** | 단계1 `FIN_07_REISSUE_APPLY` / 단계2 `FIN_07_REISSUE_PICKUP` | 둘 다 없음 | 단계1 `SELF_AUTH` | **혼합형** | 단계1 = **2** |
| `FR-S-FIN-08` | 예금만기·상속신탁 상담 예약 | FIN | C | 1 | `FIN_08_CONSULT_PRODUCT` | `topic?` `preferred_at?` | 없음 | **완전대면(고정)** | — |
| `FR-S-FIN-09` | 대출 상담 예약 | FIN | C | 1 | `FIN_09_CONSULT_LOAN` | `topic?` `preferred_at?` | 없음 | **완전대면(고정)** | — |
| `FR-S-FIN-10` | 신규 보험 가입 상담 예약 | FIN | C | 1 | `FIN_10_CONSULT_GENERAL` | `topic?` `preferred_at?` | 없음 | **완전대면(고정)** | — |
| `FR-S-FIN-11` | 즐겨찾는 수취인 등록/관리 | FIN | B | 1 | `FIN_11_FAVORITE` | `alias` `account_number` | 없음 | 완전비대면 | **4** |
| `FR-S-FIN-12` | 대표 계좌 등록/변경 | FIN | B | 1 | `FIN_12_MAIN_ACCOUNT` | `account` | 없음 | 완전비대면 | **2** |
| `FR-S-FIN-13` | 대면 업무 예약 취소 | FIN | B | 1 | `FIN_13_CANCEL_RESERVATION` | `reservation` | 없음 | 완전비대면 | **2** |
| `FR-S-FIN-14` | 금융 업무 안내 | FIN | — | 1 | `FIN_14_GUIDE` | `topic?` | 없음 | **— (BE `10-channel-visit-rules.md` 1-0절)** | — |
| `FR-S-LIFE-01` | 생활 일정 등록 | **LIFE** | — | 1 | `LIFE_01_SCHEDULE` | `title` `date` `time?` `place?` | 없음 | **해당 없음 (1-0)** | **해당 없음** |
| `FR-S-LIFE-04` | 생활 일정 수정/삭제 | **LIFE** | — | 1 | `LIFE_04_SCHEDULE_EDIT` | `schedule` | 없음 | **해당 없음 (1-0)** | **해당 없음** |

★ **업무유형 16종 = 진입 action 16개**, 여기에 `FIN_07_REISSUE_PICKUP`(2단계)이 더해져
`ACTION_MASTER`의 `family='TASK_STEP'` 행은 **17개**다.

⚠️ **조회 3종(`FIN-01~03`)에도 `SELF_AUTH` 게이트가 붙는다** — 민감정보 게이트
(`FR-C-AUTH-06`, 5분)와는 별개 계층이 아니라, 조회 진입 전에 게이트를 확인하는 자리가
action 모델에서 이렇게 표현된다는 뜻이다. 게이트가 5분 이내로 유효하면 그 자리에서
통과 처리하고 사용자에게 다시 묻지 않는다 (`ieum-api-server/docs/backend/05-auth.md` 5절).

### 2-1. ★ 필드 키 카탈로그 (단일 출처)

**필드 키는 영문이다.** LLM 출력·세션·DB·API 경계 전부 같은 키를 쓴다 — 변환 계층을 두지
않는다. 한국어는 `label`로만 존재하고, 그 `label`은 **서버가** 응답에 실어 보낸다.
실제 저장 위치는 `ACTION_MASTER.field_schema`(JSONB)다.

| `task_type_id` | 필드 키 (순서 = 화면 순서) | 라벨 | 타입 |
|---|---|---|---|
| `FR-S-FIN-01` | `account` | 계좌 | ref |
| `FR-S-FIN-02` | `card` | 카드 | ref |
| `FR-S-FIN-03` | `insurance_product` | 보험상품 | ref |
| `FR-S-FIN-04` | `recipient` · `amount` | 받는 분 · 보낼 금액 | ref · money |
| `FR-S-FIN-05` | `payee` · `amount` | 납부기관 · 금액 | ref · money |
| `FR-S-FIN-06` | `payee` · `amount` · `cycle` | 대상기관 · 금액 · 주기 | ref · money · enum |
| `FR-S-FIN-07` | (없음) — 단계1·단계2 모두 0필드 | | |
| `FR-S-FIN-08` | `topic`? · `preferred_at`? | 상담 내용 · 희망일시 | text · datetime |
| `FR-S-FIN-09` | `topic`? · `preferred_at`? | 상담 내용 · 희망일시 | text · datetime |
| `FR-S-FIN-10` | `topic`? · `preferred_at`? | 상담 내용 · 희망일시 | text · datetime |
| `FR-S-FIN-11` | `alias` · `account_number` | 별칭 · 계좌번호 | text · account_no |
| `FR-S-FIN-12` | `account` | 계좌 | ref |
| `FR-S-FIN-13` | `reservation` | 취소할 예약 | ref |
| `FR-S-FIN-14` | `topic`? | 궁금한 업무 | text |
| `FR-S-LIFE-01` | `title` · `date` · `time`? · `place`? | 제목 · 날짜 · 시각 · 장소 | text · date · time · place |
| `FR-S-LIFE-04` | `schedule` | 대상 일정 | ref |

`?` = 선택 필드 (비어 있어도 단계를 제출할 수 있고, 난이도 계산에도 세지 않는다).

★ **`FIN-08~10`의 필드는 전부 선택이다.** 이 세 업무는 `feasible='N'`이라 진입 화면이
열리지 않고, 필드는 **예약 초안 생성의 입력으로만** 쓰인다.

**`type`이 하는 일**: 앱의 전용 진입 화면이 입력 위젯을 고르는 근거다 (`money` → 숫자 패드,
`ref` → 즐겨찾기/목록 선택, `date` → 달력). ★ **화면을 지시하는 게 아니라 값의 성격을
말하는 것**이므로 서버가 화면을 아는 것과 무관하다.

⚠️ **`account_number`가 `text`가 아닌 이유**: `FR-S-FIN-11`의 계좌번호는 11~14자리 숫자다.
음성으로 낭독시키면 온디바이스 STT의 신뢰도 하한(0.5)에 걸려 시니어가 반복 낭독하게 된다.
**이 필드는 화면 입력이 기본**이다 — 값 채움 수단을 필드 타입이 결정한다.

**대면 단계의 예상 소요시간 / 필요 예약 슬롯 칸**:

| 대면 단계 | 소요 | 슬롯 칸 |
|---|---:|---:|
| FIN-07 단계2 (통장 실물 수령) | 10분 | 1 |
| FIN-08 (예금만기/상속·신탁 상담) | 30분 | 1 |
| FIN-09 (대출 상담) | 45분 | **2** |
| FIN-10 (신규 보험 가입 상담) | 30분 | 1 |

> ⚠️ 필요 슬롯 칸이 2 이상인 예약(FIN-09)을 어떻게 저장·확보·복원하는지는 스키마
> 문제라 `ieum-api-server/docs/backend/03-database.md` 4절(`RESERVATION_SLOT`)과
> `ieum-api-server/docs/backend/07-channel-visit-schedule.md` 5-4·6-3절 참고.

> ⚠️ **`FR-S-LIFE-02`(생활 일정 알림)는 이 표에 없다.** 사용자가 요청하는 "업무"가 아니라
> 스케줄러가 시각에 맞춰 발송하는 동작이라 `TASK_TYPE`을 만들지 않는다
> (`ieum-api-server/docs/backend/07-channel-visit-schedule.md` 8절). LLM 카탈로그에도 넣지 않는다.
>
> ⚠️ `TASK_TYPE`은 **FIN과 LIFE 전 도메인을 덮는다.** LIFE 업무도 `TASK_INSTANCE`를 만든다 —
> 안 그러면 개인화 점수가 FIN 이력만 반영한다. `bank_name`은 LIFE에서 nullable.

---

## 4. `FR-C-CHN-03` — 진행 상태 추적 및 action 프로토콜

### 4-1. 상태가 두 층위다

| 층위 | 테이블 | 값 | 왜 필요한가 |
|---|---|---|---|
| **업무 단위** | `TASK_INSTANCE.status` | `in_progress` / `completed` / `failed` / `abandoned` | 단계 상태만으로는 "이 업무가 끝났는지"를 알 수 없다. 성공률 계산의 소스 |
| **단계 단위** | `TASK_STEP_PROGRESS.status` | `pending` / `completed` / `failed` | "신청 완료, 수령 대기" 같은 부분 완료 상태 표현 |
| **action 단위** | `ACTION_PROGRESS.status` | `pending` / `completed` / `failed` | 와이어에 나가는 유일한 진행 식별자. 필드 값의 저장소 |

⚠️ **`TASK_STEP_PROGRESS` row는 인스턴스 생성 시 전 단계를 미리 `pending`으로 만든다.**
도달할 때 만들면 `S-RESERVATION-LIST`의 "예약 미정"을 조회할 수 없다(row 자체가 없으므로).
단계가 최대 2개라 비용도 없다.

### 4-2. 정상 경로 — 두 층이다

**(가) 필드 채우기 — 앱 주도, 서버 검증**

```
1. 서버: next{kind:"action", id:"FIN_04_TRANSFER", data:{fields, voice_confirm, ...}}
         (프리필 포함, 빈 필드도 value:null로 전부 들어 있다)
2. 앱  : 그 업무의 전용 진입 화면 표시. 빈 필드를 사용자가 채움
3. 앱  : PATCH /actions/{action_progress_id}/fields
4. 서버: 값 검증 → ACTION_PROGRESS.field_values 갱신 → 갱신된 전체 배열 + all_required_filled 반환
```

★ **필수 필드가 0개인 action은 1~4가 생략되고 곧바로 (나)로 간다.**

**(나) 게이트 action — 서버 주도**

```
5. 필드가 다 차면(또는 애초에 0개면) 그 단계가 요구하는 게이트 action을 확인
6. 서버 → 앱: next{kind:"action", id:"SELF_AUTH", data:{...}}   ← 형태가 1번과 같다
7. 앱  : 그 ID에 대응하는 화면/동작 수행
8. 앱  → 서버: POST /actions/{action_progress_id}/complete
9. 서버: 검증 → ACTION_PROGRESS completed → 단계 row completed → 다음 단계로
```

★ **(가)와 (나)는 클라이언트 입장에서 같은 동작이다** — 열고, 값 채우고, 제출하고,
성공/실패를 받는다. 그래서 `ActionHandler` 하나로 처리하고 허브에 분기를 두지 않는다.

### 4-3. ★ 실패·취소·타임아웃 전이표 (전부 여기서 확정됨)

| 상황 | 처리 | 단계 상태 | 업무 상태 |
|---|---|---|---|
| `PHONE_VERIFY` 인증번호 오류 | 재시도 **무제한** | `pending` 유지 | `in_progress` |
| `SELF_AUTH` PIN 오류 | 재시도 **무제한** — 잠금 정책 없음 | `pending` 유지 | `in_progress` |
| 진입 발화의 값을 못 알아들음 | 무제한, 3회 연속 실패 시 터치 입력 안내 (클라이언트 판정) | `pending` 유지 | `in_progress` |
| `voice_confirm` action에서 "아니요" | action `abandoned` → 잡담 분기 복귀 | `pending` 유지 | `abandoned` |
| 서버·외부 API 오류로 단계 진행 불가 | 단계만 실패, 업무는 유지 → 다음 턴에 재개 가능 | `failed` | `in_progress` |
| 사용자가 "그만할래" 명시적 중단 | **이미 완료된 것(접수번호 등)은 되돌리지 않고 안내만** | 남은 단계 `pending` 그대로 | **`abandoned`** |
| 응답 없이 세션 유휴 타임아웃 | 세션만 종료, 업무는 남아 다음에 이어감 | `pending` 유지 | `in_progress` |
| 모든 단계 완료 | | `completed` | **`completed`** |

**`failed`와 `abandoned`를 나눈 이유**: 성공률 분모에 `completed`와 `failed`만 넣고
**`abandoned`는 제외**한다. 시스템이 막은 것과 사용자가 그만둔 것을 같이 세면 안 된다.

**★ 대면 단계의 완료 정의**: 실물 수령·상담은 이음이 완료를 알 수 없다(기관 담당자 계정이
없어 완료를 찍을 주체가 없음). **예약이 확정되는 시점에 그 단계를 `completed`로 처리하고
실제 방문 여부는 추적하지 않는다.** 안 그러면 모든 대면 업무가 영원히 `in_progress`로 쌓여
성공률이 오염된다.

### 4-4. 트레이스 — FIN-04 송금의 데이터 흐름

```
"딸한테 5만원 보내줘"
 인메모리  queue_item{queue_item_id, status=pending, task_instance_id=null}
 인메모리  → in_progress 전환 (★ 사용자 확인 지점 = 영속화 경계)
 관계형      TASK_INSTANCE insert         status=in_progress
 관계형      TASK_STEP_PROGRESS insert    전 단계를 미리 pending으로
 관계형      ACTION_PROGRESS insert       field_values에 전 필드 골격 + 프리필
 관계형      CONVERSATION_MESSAGE(assistant) + next_interface{FIN_04_TRANSFER, ...}

PIN 입력 → 결과 반환                       (대화 기록에 새 row를 만들지 않는다)
 관계형   ACTION_PROGRESS.status=completed, result=success
 관계형   TASK_STEP_PROGRESS.status = completed
 관계형   TRANSACTION insert              (결과물)
 관계형   TASK_INSTANCE.status = completed, completed_at
 관계형   CONVERSATION_MESSAGE.interface_outcome 사후 기록
 인메모리 큐에서 항목 제거
```

**★ 부분적으로 채워진 필드는 영속된다** — `ACTION_PROGRESS.field_values`.

사용자가 진입 화면에서 **분 단위로 머무는** 구조에서는 통화 한 통, 앱 전환 한 번에 프리필이
통째로 날아가면 "미리 채워준다"는 기능 자체가 성립하지 않는다. 그래서 필드 값의 영속화가
선택이 아니라 전제다. (반대로 **큐 항목은 인메모리**다 — 사용자가 하겠다고 한 적 없는 것은
아무것도 남기지 않는다.)

---

