# CLAUDE.md — ieum-spec (명세 정본)

이 저장소는 **이음 명세의 정본**이다. 코드는 없다.

- `shared/01`~`09` — 두 구현 저장소(`ieum-app`·`ieum-api-server`)의 공통 계약. **값의 정본.**
- `notion/00`~`10` — 노션 페이지 원고. **근거·서술의 정본.** 노션 쪽이 배포본, 이 폴더가 소스

## ★ 어느 쪽이 이기나

**같은 값이 두 곳에 나오면 `shared/`가 이긴다.** `notion/`을 고쳐 맞춘다.
반대로 "왜 그렇게 정했나"는 `notion/`이 정본이고, `shared/`에는 근거를 싣지 않는다.

두 저장소가 **동시에** 봐야 하는 것만 `shared/`에 둔다. 한 저장소의 코드와 함께 변하는 것
(ERD·화면 명세·디자인 시스템)은 그 저장소의 `docs/backend/`·`docs/frontend/`에 둔다 —
여기로 끌어올리지 않는다.

## 반드시 지킬 것

- **명세에 없는 것을 지어내지 않는다.** `🔲`는 아직 안 정해진 것 — 값을 정해 채우지 말고
  물어보거나 TODO로 남긴다.
- **명세를 혼자 임의로 바꾸지 않는다.** 사용자와 논의하고 확인/승인을 받은 뒤 넘어간다.
- **`shared/`와 `notion/`을 같은 PR에서 함께 고친다.** 압축본만 고치면 다시 갈라진다.
  `shared/`를 고쳤으면 `notion/`의 대응 절을 찾아 같이 고쳤는지 확인한다.
- **구현 저장소에 값을 복사하지 않는다.** `ieum-app`·`ieum-api-server`의 문서는 이 저장소를
  링크로 가리킬 뿐이다 — 숫자·와이어 포맷·enum·경로를 그쪽에 다시 적으면 드리프트가 돌아온다.
- `main` 직접 push 금지. 브랜치 → PR.

## 대응 관계

| `shared/` | 대응하는 `notion/` |
|---|---|
| `02-glossary-and-ids.md` | `10-glossary.md` |
| `03-api-contract.md` · `04-endpoints.md` | `09-api-spec.md` |
| `05-next-data-schemas.md` | `09-api-spec.md` · `05-conversation-design.md` |
| `06-actions-and-fields.md` | `02-requirements.md` · `05-conversation-design.md` |
| `07-constants.md` | 여러 페이지에 흩어져 있다 — 수치의 정본은 `shared/07`이다 |
| `08-scope-and-mocks.md` | `09-api-spec.md`의 "범위 밖 · 축소 구현" 콜아웃 |
| `09-policies.md` | `03-policy.md` |
