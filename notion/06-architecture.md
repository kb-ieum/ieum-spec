<callout icon="📌" color="blue_bg">
	**이 페이지에서 알 수 있는 것**
	앱·서버·외부 서비스가 어떻게 물려 있고, 서버 안이 어떤 모듈로 갈라지며 그 경계를 어떻게 지키는지.
	발화 한 번이 응답 한 번이 되기까지 어떤 컴포넌트를 거치는지, 돈이 실제로 움직이는 구간을 어떤 순서로 검증하고 어떻게 이중 실행을 막는지.
	앱의 중심인 `NextHandler`와 음성 계층이 무엇을 책임지는지, 그리고 **이 프로젝트에서 쓰는 모든 수치의 실값**과 **시드 데이터**가 무엇인지.
	마지막으로 BE 3인 · FE 2인이 서로를 기다리지 않고 병렬로 짜기 위한 Day 0 항목과 빌드 순서.
</callout>
<table_of_contents/>

---

## 1. 전체 구성

### 1-1. 한 장으로 보는 구성

```mermaid
flowchart TB
    subgraph APP["Flutter 앱 · 시니어 전용 · 시연 기기에 직접 설치"]
        MIC["마이크 캡처"]
        STT["온디바이스 STT<br>iOS Speech / Android SpeechRecognizer<br>인식 성공·실패 판정까지 여기서"]
        POLL["폴링 루프<br>request_id로 결과를 받아옴"]
        NH["NextHandler<br>next 를 화면으로 번역"]
        PLAY["TTS 재생<br>audio_url + Authorization 헤더"]
    end

    subgraph BE["Spring Boot 단일 애플리케이션 · 모듈 = 패키지"]
        CONTRACT["contract<br>인터페이스 · DTO · 값객체만"]
        CONV["conversation<br>세션 · 업무 대기열 · 턴 진행 · 디스패치 · TTS 호출"]
        NLU["nlu<br>금융 도메인 후처리 · LLM 파싱 · action 카탈로그"]
        CHN["channel<br>CHN-01 채널 판정 · CHN-02 점수 · CHN-03 진행 추적"]
        VISIT["visit<br>VISIT-02 초안 · VISIT-03 최적화 · VISIT-04 확정"]
        FIN["finance<br>조회 · 송금 검증 · 실행 · 어댑터"]
        AUTH["auth<br>PIN · 생체 · SMS · 토큰 · 민감정보 게이트"]
        SCH["schedule<br>생활 일정 · 알림 스케줄러"]
    end

    subgraph MOCK["목 어댑터 · 해커톤에서 실제로 도는 금융 백엔드"]
        MT["MockTransferAdapter<br>잔액 증감 · 실패 주입"]
        MD["계좌 · 거래 · 카드 · 보험 목데이터"]
    end

    DB[("PostgreSQL 18")]
    OAI["OpenAI<br>Spring AI 경유 · 턴당 1회"]
    TC["Typecast<br>TTS 동기 합성 · MP3"]
    SOL["SOLAPI<br>SMS 발송"]
    FCM["FCM<br>푸시 발송"]
    OB["오픈뱅킹<br>어댑터 인터페이스만 · 미구현"]

    MIC --> STT
    STT -->|"텍스트 + stt_meta"| CONV
    CONV -->|"202 request_id"| POLL
    POLL -->|"대화 응답"| NH
    NH --> PLAY

    CONV --> NLU
    CONV --> CONTRACT
    NLU --> CONTRACT
    CHN --> CONTRACT
    VISIT --> CONTRACT
    FIN --> CONTRACT
    AUTH --> CONTRACT
    SCH --> CONTRACT

    NLU --> OAI
    CONV --> TC
    AUTH --> SOL
    SCH --> FCM
    FIN --> MT
    FIN --> MD
    MT -.->|"실 서비스 전환 시 이 자리"| OB

    CONV --> DB
    CHN --> DB
    VISIT --> DB
    FIN --> DB
    AUTH --> DB
    SCH --> DB
```

**서버로 올라오는 것은 오디오가 아니라 텍스트다.** 음성 인식이 기기에서 끝나므로 서버 입장에서 한 턴의 입력은 **프롬프트 문자열 하나**다. 그래서 외부 왕복이 턴당 **LLM 1회 + TTS 1회**로 줄어든다.

**모듈을 나눴지만 단일 애플리케이션이다.** 해커톤 기간에 마이크로서비스로 쪼갤 이유가 없고, 5명이 한 저장소에서 병렬로 작업하기에는 패키지 경계만 명확하면 충분하다. 다만 `channel`·`visit`은 **외부 의존이 없는 순수 계산 로직**으로 유지해 단위 테스트가 쉽도록 한다.

**실제로 외부를 때리는 것은 네 개다 — OpenAI · Typecast · SOLAPI · FCM.** 계좌·거래·카드·보험은 전부 목데이터이고, 오픈뱅킹은 어댑터 인터페이스만 정의하고 구현하지 않는다.

### 1-2. 앱이 하는 일과 서버가 하는 일

<table header-row="true" fit-page-width="true">
	<tr>
		<td>동작</td>
		<td>클라이언트</td>
		<td>백엔드</td>
		<td>외부</td>
	</tr>
	<tr>
		<td>음성 캡처 · 재생</td>
		<td>✅</td>
		<td></td>
		<td></td>
	</tr>
	<tr>
		<td>**STT (음성 → 텍스트)**</td>
		<td>✅ **온디바이스**</td>
		<td></td>
		<td>OS 내장 인식기</td>
	</tr>
	<tr>
		<td>인식 실패 판정 · 재시도 · 터치 전환</td>
		<td>✅</td>
		<td></td>
		<td></td>
	</tr>
	<tr>
		<td>TTS (텍스트 → 음성)</td>
		<td>재생만</td>
		<td>호출 주체</td>
		<td>Typecast</td>
	</tr>
	<tr>
		<td>금융 도메인 후처리 (용어사전 · 정규화)</td>
		<td></td>
		<td>✅</td>
		<td></td>
	</tr>
	<tr>
		<td>의도 파싱 · 잡담 분류</td>
		<td></td>
		<td>호출 주체</td>
		<td>OpenAI</td>
	</tr>
	<tr>
		<td>CHN-01 채널 판정 · CHN-02 점수</td>
		<td></td>
		<td>✅ 룰, 외부 의존 없음</td>
		<td></td>
	</tr>
	<tr>
		<td>CHN-03 진행 추적 · 신호</td>
		<td>수신 · 결과 반환</td>
		<td>발신 · 검증</td>
		<td></td>
	</tr>
	<tr>
		<td>PIN 입력 UI · 생체 프롬프트</td>
		<td>✅</td>
		<td>검증만</td>
		<td>OS 생체 API</td>
	</tr>
	<tr>
		<td>생체 개인키 보관</td>
		<td>✅ Secure Enclave / TEE</td>
		<td>공개키만</td>
		<td></td>
	</tr>
	<tr>
		<td>SMS 발송</td>
		<td></td>
		<td>호출 주체</td>
		<td>SOLAPI</td>
	</tr>
	<tr>
		<td>**인증번호 생성 · 저장 · 검증**</td>
		<td></td>
		<td>✅ **서버**</td>
		<td>—</td>
	</tr>
	<tr>
		<td>계좌 · 거래 조회</td>
		<td></td>
		<td>✅ 해커톤: 목</td>
		<td>실 서비스: 오픈뱅킹</td>
	</tr>
	<tr>
		<td>송금 · 납부 실행</td>
		<td></td>
		<td>✅ 해커톤: 목</td>
		<td>실 서비스: 오픈뱅킹</td>
	</tr>
	<tr>
		<td>예약 초안 생성 · 최적화</td>
		<td></td>
		<td>✅</td>
		<td>실 서비스: 지오코딩</td>
	</tr>
	<tr>
		<td>예약 확정 · 슬롯 차감</td>
		<td>신청 액션</td>
		<td>✅ 트랜잭션</td>
		<td></td>
	</tr>
	<tr>
		<td>일정 알림 발송</td>
		<td>수신 · 표시</td>
		<td>스케줄러</td>
		<td>FCM</td>
	</tr>
	<tr>
		<td>화면 전환 · 1차 유효성 검사</td>
		<td>✅</td>
		<td>**최종 검증은 서버**</td>
		<td></td>
	</tr>
</table>

★ **원칙: 클라이언트는 업무에 관한 어떤 판정도 하지 않는다.** 화면 전환조차 서버가 보낸 신호에 따라 일어나며, 클라이언트의 1차 입력 검사는 편의일 뿐 서버가 항상 다시 검증한다. **유일한 예외가 음성 인식 계층**이다 — 서버는 오디오를 보지 못하므로 "제대로 알아들었는가"를 대신 판정할 수 없다. 자세한 내용은 6-5절.

### 1-3. 배포 구조

```
개발 노트북 / 단일 클라우드 VM
└── docker compose
    ├── app        (Spring Boot, 8080)
    ├── db         (PostgreSQL 18, 5432)
    └── (선택) nginx   HTTPS 종단 — 데모 시 실기기 접속용

Flutter 앱 : 로컬 빌드 후 시연 기기에 직접 설치 (스토어 배포 없음)
외부 API   : 전부 SaaS 직접 호출 (별도 인프라 없음)
```

<callout icon="⚠️" color="yellow_bg">
	**앱 인스턴스는 1개로 고정한다.**
	· 대화 **세션 상태가 인메모리**(`ConcurrentHashMap` + TTL)라 스케일아웃하면 세션이 갈라진다.
	· **TTS 오디오를 로컬 파일시스템**에 저장하므로 다른 인스턴스가 그 파일을 서빙할 수 없다.
	· 시연 중 서버를 재시작하면 **진행 중이던 대화 세션과 예약 초안이 사라진다.** 리허설은 재시작하지 않는 것을 전제로 한다.
	실 서비스 전환 시 세션은 Redis로, 오디오는 오브젝트 스토리지로 뺀다.
</callout>

---

## 2. 기술 스택

**선택 기준은 "해커톤 기간에 배우면서 쓰지 않아도 되는 것"이다.** 팀이 이미 익숙한 대안이 있으면 그쪽이 낫다 — 아래는 정해진 것이 없을 때의 기본값이다.

### 2-1. 백엔드

<table header-row="true" fit-page-width="true">
	<tr>
		<td>계층</td>
		<td>기술</td>
		<td>버전</td>
		<td>역할</td>
		<td>선택 이유</td>
	</tr>
	<tr>
		<td>런타임</td>
		<td>Java</td>
		<td>**21** (LTS)</td>
		<td>애플리케이션 전체</td>
		<td>record · pattern matching을 LLM 출력 스키마에 그대로 쓴다</td>
	</tr>
	<tr>
		<td>프레임워크</td>
		<td>Spring Boot</td>
		<td>**4.1.1** (Spring Framework 7)</td>
		<td>웹 · DI · 설정</td>
		<td>팀 공통 기반. Spring AI 2.0.1과의 호환은 확인됨</td>
	</tr>
	<tr>
		<td>DB</td>
		<td>PostgreSQL</td>
		<td>**18**</td>
		<td>관계형 저장소 전부</td>
		<td>JSONB로 필드 값 스냅샷을 그대로 담을 수 있다</td>
	</tr>
	<tr>
		<td>웹</td>
		<td>`spring-boot-starter-webmvc`</td>
		<td>Boot 관리</td>
		<td>REST 엔드포인트</td>
		<td>순수 REST + 폴링이라 추가 스택이 필요 없다. ★ Boot 4에서 웹 스타터 이름이 `-webmvc`다 — `-web`으로 적으면 의존성을 못 찾는다</td>
	</tr>
	<tr>
		<td>보안</td>
		<td>`spring-boot-starter-security`</td>
		<td>Boot 관리</td>
		<td>JWT 검증 필터 하나</td>
		<td>액터가 하나뿐이라 인가 규칙은 만들지 않는다</td>
	</tr>
	<tr>
		<td>운영</td>
		<td>`spring-boot-starter-actuator`</td>
		<td>Boot 관리</td>
		<td>`health` · `info`만 노출</td>
		<td>컨테이너 기동 확인용</td>
	</tr>
	<tr>
		<td>영속</td>
		<td>`spring-boot-starter-data-jpa` + PostgreSQL 드라이버</td>
		<td>Boot 관리</td>
		<td>엔티티 매핑</td>
		<td></td>
	</tr>
	<tr>
		<td>마이그레이션</td>
		<td>**Flyway** — `spring-boot-starter-flyway`</td>
		<td>Boot 관리</td>
		<td>스키마 + **시드**</td>
		<td>레인별 버전 대역을 나눠 충돌을 원천 차단</td>
	</tr>
	<tr>
		<td>검증</td>
		<td>`spring-boot-starter-validation`</td>
		<td>Boot 관리</td>
		<td>요청 DTO 검증</td>
		<td></td>
	</tr>
	<tr>
		<td>LLM</td>
		<td>**Spring AI — OpenAI starter**</td>
		<td>**2.0.1** (GA)</td>
		<td>턴 파싱 1회 호출 · 구조화 출력</td>
		<td>출력 스키마를 Java record로 정의하면 스키마 생성과 역직렬화가 한곳에서 나온다. Spring Boot 4.1.1과 호환되는 것이 확인됐고, Initializr가 BOM 2.0.1을 그대로 준다</td>
	</tr>
	<tr>
		<td>SMS</td>
		<td>**SOLAPI Java SDK**</td>
		<td>—</td>
		<td>인증번호 문자 발송</td>
		<td>동기 발송이라 흐름이 단순하다</td>
	</tr>
	<tr>
		<td>TTS</td>
		<td>**Typecast REST** — `spring-boot-starter-restclient`의 `RestClient`</td>
		<td>Boot 관리</td>
		<td>응답 문구 → MP3</td>
		<td>전용 SDK를 쓰지 않는다. 호출이 하나라 REST로 충분</td>
	</tr>
	<tr>
		<td>푸시</td>
		<td>**Firebase Admin SDK**</td>
		<td>—</td>
		<td>일정 알림 · 거래 결과 확정 통보</td>
		<td></td>
	</tr>
	<tr>
		<td>토큰</td>
		<td>**JJWT** (`io.jsonwebtoken`)</td>
		<td>—</td>
		<td>Access / Refresh 발급 · 검증</td>
		<td></td>
	</tr>
	<tr>
		<td>해시</td>
		<td>`BCryptPasswordEncoder`</td>
		<td>Security 동봉</td>
		<td>PIN 해시</td>
		<td>직접 구현하지 않는다</td>
	</tr>
	<tr>
		<td>보일러플레이트</td>
		<td>**Lombok**</td>
		<td>—</td>
		<td>엔티티 · 서비스의 반복 코드</td>
		<td>쓰는 자리를 정해 둔다 (아래 규칙)</td>
	</tr>
	<tr>
		<td>테스트</td>
		<td>JUnit 5 + `spring-boot-starter-test`</td>
		<td>Boot 관리</td>
		<td>룰 단위 테스트 중심</td>
		<td></td>
	</tr>
</table>

**Spring Security는 필터 하나만 끼운다.**

```
· 세션 STATELESS, CSRF 비활성 (순수 REST + 토큰)
· permitAll : /auth/sms/**, /auth/signup, /auth/login/**,
              /auth/token/refresh, /actuator/health
· 나머지 전부 authenticated
· JwtAuthenticationFilter
    Authorization 파싱 → JJWT 검증 → SecurityContext에 사용자 주입
    + X-Device-Id 검증 (없거나 불일치면 401 DEVICE_NOT_REGISTERED)
```

**인가 규칙은 만들지 않는다** — 이 앱에는 역할이 하나뿐이라 권한 분기가 존재하지 않는다. 대신 `AuthenticationEntryPoint`를 등록해 Security 기본 401을 공통 에러 형식으로 바꾼다. 안 하면 인증 실패만 응답 모양이 달라져 클라이언트가 두 형식을 다뤄야 한다.

<callout icon="⚠️" color="yellow_bg">
	**Actuator는 `health`와 `info`만 연다.** 데모 환경이 공개 IP에 뜰 수 있는데 `env`·`configprops`가 열려 있으면 **API 키가 그대로 보인다.** `metrics`·`loggers`는 필요할 때 로컬 프로파일에서만 켠다.
</callout>

<callout icon="💡" color="blue_bg">
	**Lombok과 `record`의 자리를 나눠 둔다.** 둘 다 쓰되 섞지 않는다.
	· **DTO · LLM 출력 스키마 · 값 객체(`contract/value`)는 Java `record`** — 불변이고, 구조화 출력의 스키마 생성과 역직렬화가 record 하나에서 나온다.
	· **Lombok은 엔티티와 서비스의 보일러플레이트에만** — `@Getter` · `@RequiredArgsConstructor` · `@Slf4j`.
	· ★ **`@Data`·`@Setter`로 엔티티를 통째로 열지 않는다.** 아무 데서나 값이 바뀌면 단계·거래의 상태 전이를 추적할 수 없게 되고, 이 프로젝트는 그 전이가 곧 데이터 모델이다.
</callout>

### 2-2. 프론트엔드

<table header-row="true" fit-page-width="true">
	<tr>
		<td>계층</td>
		<td>기술</td>
		<td>버전</td>
		<td>역할</td>
		<td>선택 이유</td>
	</tr>
	<tr>
		<td>SDK</td>
		<td>**Flutter / Dart**</td>
		<td>3.x</td>
		<td>앱 전체</td>
		<td></td>
	</tr>
	<tr>
		<td>상태 관리</td>
		<td>**Riverpod**</td>
		<td>—</td>
		<td>화면 상태 · 폴링 상태</td>
		<td>보일러플레이트가 적고 폴링·비동기 상태를 `AsyncValue`로 그대로 표현할 수 있다</td>
	</tr>
	<tr>
		<td>라우팅</td>
		<td>**go_router**</td>
		<td>—</td>
		<td>22개 화면 라우트 · 딥링크</td>
		<td>알림 탭에서 특정 화면으로 바로 들어가는 딥링크가 필요하다</td>
	</tr>
	<tr>
		<td>HTTP</td>
		<td>**dio**</td>
		<td>—</td>
		<td>API 호출 · 인터셉터</td>
		<td>토큰 갱신·`X-Device-Id` 자동 첨부가 헤더 규약에 그대로 맞는다</td>
	</tr>
	<tr>
		<td>**STT**</td>
		<td>**speech_to_text**</td>
		<td>—</td>
		<td>온디바이스 인식</td>
		<td>iOS Speech / Android SpeechRecognizer를 한 API로 감싼다</td>
	</tr>
	<tr>
		<td>오디오 재생</td>
		<td>**just_audio**</td>
		<td>—</td>
		<td>`audio_url` 재생</td>
		<td>★ `audio_url`이 `Authorization` 헤더를 요구하므로 **헤더 지원이 필수**다</td>
	</tr>
	<tr>
		<td>보안 저장소</td>
		<td>**flutter_secure_storage**</td>
		<td>—</td>
		<td>토큰 · `device_id` · 진행 식별자</td>
		<td></td>
	</tr>
	<tr>
		<td>생체 인증</td>
		<td>**local_auth**</td>
		<td>—</td>
		<td>OS 생체 프롬프트</td>
		<td>⚠️ 해커톤은 축소 구현 (아래)</td>
	</tr>
	<tr>
		<td>푸시</td>
		<td>**firebase_messaging**</td>
		<td>—</td>
		<td>알림 수신 · 딥링크</td>
		<td></td>
	</tr>
	<tr>
		<td>권한</td>
		<td>**permission_handler**</td>
		<td>—</td>
		<td>마이크 · 위치 · 알림</td>
		<td></td>
	</tr>
	<tr>
		<td>위치</td>
		<td>**geolocator**</td>
		<td>—</td>
		<td>지점 목록의 거리 기준</td>
		<td></td>
	</tr>
	<tr>
		<td>테스트</td>
		<td>**flutter_test** + **mocktail**</td>
		<td>—</td>
		<td>위젯 테스트</td>
		<td></td>
	</tr>
</table>

큰 글씨·고대비는 **별도 패키지가 필요 없다** — `ThemeData`와 `MediaQuery.textScaler`로 처리한다 (6-7절).

<callout icon="🧪" color="gray_bg">
	**생체 인증은 서버 쪽은 목표대로, 앱 쪽만 아직 축소돼 있다.** 서버는 challenge를 발급(60초·1회용)하고 등록된 공개키로 서명을 실제로 검증한다 — 등록 여부만 확인하던 이전 축소안은 폐기했다. 남은 문제는 앱이다: Flutter에서 서명을 만들려면 플랫폼 채널로 Android Keystore를 직접 다뤄야 하는데, `local_auth`는 **"OS 생체 인증에 성공했다"는 불리언만** 돌려주지 키페어를 만들거나 서명해주지 않는다.
	→ **앱 쪽 네이티브 서명(키 생성·`BiometricPrompt.CryptoObject`·DER 서명)이 아직 안 붙었다** — FE 이슈 [ieum-mobile-app#16](https://github.com/kb-algorithm-study/ieum-mobile-app/issues/16)에서 이어간다. 그때까지 생체 로그인은 끝까지 시연할 수 없다.
	· **PIN은 축소 없이 그대로 간다** — 이슈가 끝나기 전까지 데모의 주 인증 경로는 PIN이다.
	· **시연도 PIN 권장.** 생체는 기기·조명 조건에 따라 실패할 수 있고, 실패하면 화면에서 무슨 일이 일어나는지 청중이 알기 어렵다.
</callout>

### 2-3. 환경변수

**하나라도 비면 해당 기능이 통째로 죽는다.** 값은 저장소에 커밋하지 않는다 — `.env`(gitignore) + `application-local.yml`로 주입하고 저장소에는 `.env.example`만 둔다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>키</td>
		<td>용도</td>
		<td>없으면</td>
	</tr>
	<tr>
		<td>`OPENAI_API_KEY`</td>
		<td>Spring AI → OpenAI 호출</td>
		<td>**모든 대화가 불가**</td>
	</tr>
	<tr>
		<td>`TYPECAST_API_KEY`</td>
		<td>TTS 합성</td>
		<td>음성 없이 텍스트만 (`audio_url: null`)</td>
	</tr>
	<tr>
		<td>`SOLAPI_API_KEY` · `SOLAPI_API_SECRET`</td>
		<td>SMS 발송 인증</td>
		<td>**회원가입 · 로그인 불가**</td>
	</tr>
	<tr>
		<td>`SOLAPI_SENDER_NUMBER`</td>
		<td>사전 등록된 발신번호</td>
		<td>위와 동일</td>
	</tr>
	<tr>
		<td>`DB_URL` · `DB_USERNAME` · `DB_PASSWORD`</td>
		<td>PostgreSQL 접속</td>
		<td>앱 기동 실패</td>
	</tr>
	<tr>
		<td>`FCM_CREDENTIALS_PATH`</td>
		<td>Firebase Admin 서비스 계정 JSON 경로</td>
		<td>일정 알림 발송 불가</td>
	</tr>
	<tr>
		<td>`API_BASE_URL` (앱 빌드 인자)</td>
		<td>앱이 붙을 서버 주소</td>
		<td>앱이 아무 API도 못 부름</td>
	</tr>
	<tr>
		<td>`USE_MOCK` (앱 빌드 인자)</td>
		<td>`MockApiClient` 사용 여부</td>
		<td>기본값 = 실 서버 호출</td>
	</tr>
</table>

### 2-4. 로컬 실행

```bash
# 1) DB
docker compose up -d db          # PostgreSQL 18

# 2) 백엔드
export $(cat .env | xargs)
./gradlew bootRun                # :8080, Flyway가 스키마 + 시드 자동 적용

# 3) 앱
flutter pub get
flutter run --dart-define=API_BASE_URL=http://<개발머신 IP>:8080/api/v1

# 백엔드 없이 앱만 (fixture 기반)
flutter run --dart-define=USE_MOCK=true
```

- **`localhost`가 아니라 개발머신 IP를 써야 한다** — 실기기에서 접속하기 때문이다. Android 에뮬레이터라면 `10.0.2.2`.
- 시드는 Flyway 마이그레이션에 포함한다. 별도 스크립트를 손으로 돌리지 않아야 **"DB 지우고 다시 띄우면 데모가 복구되는"** 상태가 된다.

---

## 3. 백엔드 구조

### 3-1. 패키지 트리

루트 패키지는 **`com.kbieum.backend`** 다. 아래 트리의 모듈은 전부 이 아래의 하위 패키지다.

```
src/main/java/com/kbieum/backend/
├── contract/                    ★ Day 0에 셋이 함께 확정하고 동결
│   ├── envelope/                  Envelope, NextDirective, FieldView,
│   │                              DisplayItem, TurnContext
│   ├── action/                    ActionHandler, ActionId,
│   │                              ActionRequest, ActionOutcome
│   ├── port/                      TaskProgressPort, TurnResumePort,
│   │                              AuthGatePort, SchedulePort, ReservationDraftPort
│   ├── value/                     Money, ProgressId, ActionProgressId,
│   │                              GateActionId, StateId
│   └── error/                     ErrorCode, ApiException
│
├── conversation/                레인 A
│   ├── api/                       대화 턴 POST, 폴링 GET, 세션 종료
│   ├── session/                   인메모리 세션 · 업무 대기열 (ConcurrentHashMap + TTL)
│   ├── turn/                      턴 진행, ActionHandler 디스패치, TurnResumePort 구현
│   ├── message/                   CONVERSATION_SESSION / CONVERSATION_MESSAGE
│   └── tts/                       Typecast 호출, audio_url 저장·서빙
│
├── nlu/                         레인 A
│   ├── postprocess/               용어사전 · 숫자/날짜 정규화
│   ├── llm/                       프롬프트 조립 · 호출 · 구조화 출력 역직렬화
│   └── catalog/                   action 카탈로그 생성 (ACTION_MASTER에서)
│
├── channel/                     레인 B — 금융접근실패탐지시스템
│   ├── rule/                      CHN-01 채널 판정, CHN-02 개인화 점수 (순수 룰)
│   ├── progress/                  CHN-03 진행 추적, TaskProgressPort 구현,
│   │                              TASK_INSTANCE / TASK_STEP_PROGRESS / ACTION_PROGRESS
│   └── master/                    TASK_TYPE / TASK_STEP / ACTION_MASTER 마스터·시드
│
├── visit/                       레인 B — 방문 최적화 시스템
│   ├── reservation/               VISIT-02/03/04, RESERVATION, 예약 API
│   ├── organization/              PLACE / ORGANIZATION / ORG_WEEKLY_SCHEDULE / ORG_SLOT
│   └── api/                       지점 후보 목록 반환
│
├── schedule/                    레인 B
│   ├── life/                      LIFE-01/04, LIFE_SCHEDULE, 일정 API
│   └── notify/                    LIFE-02 스케줄러, FCM 발송(DEVICE.fcm_token), 토큰 등록
│
├── auth/                        레인 C
│   ├── api/                       로그인 · 가입 · 토큰 갱신 · 게이트 결과 반환
│   ├── credential/                PIN 해시 · 생체 공개키 (AUTH_CREDENTIAL)
│   ├── session/                   AUTH_SESSION, 토큰 발급 · rotation
│   ├── gate/                      민감정보 게이트, AuthGatePort 구현
│   └── sms/                       SOLAPI 발송 + 인증번호 생성·보관·검증
│
├── finance/                     레인 C
│   ├── account/                   ACCOUNT / ACCOUNT_CONSENT / CARD / INSURANCE_POLICY
│   ├── inquiry/                   FIN-01~03 조회 핸들러
│   ├── transfer/                  FIN-04~06 실행, 검증 5단계, 멱등성
│   ├── adapter/                   TransferPort + MockTransferAdapter
│   └── preference/                FIN-11 즐겨찾기, FIN-12 대표계좌
│
└── common/                      공용 인프라 (예외 핸들러, 로깅, 설정) — 소유자 1명 지정
```

★ **`api/` 패키지를 모듈 안에 두는 것이 중요하다.** 컨트롤러를 최상위 `controller/`에 모으면 그 폴더가 세 명의 공용 충돌 지점이 된다.

### 3-2. 문제는 모듈 나누기가 아니라 "서로 부르지 못하게" 하기다

7개 모듈을 3명에게 나누는 것 자체는 쉽다. 문제는 **대화 오케스트레이터**다 — 모든 업무가 여기를 거치므로, 소박하게 짜면 누가 어떤 기능을 붙이든 이 파일을 열어야 한다. 세 명이 같은 파일을 동시에 고치는 상황이 반복되면 분배 자체가 무의미해진다.

```
❌ 소박한 구조 — 허브가 모든 도메인을 직접 안다
   conversation ──> finance
                ──> visit      (업무 추가 = 허브 수정 = 매번 충돌)
                ──> schedule

✅ 레지스트리 구조 — 허브는 인터페이스만 알고, 구현체가 자기를 등록한다
   conversation ──> ActionHandler (interface, contract에 있음)
                          ▲   ▲   ▲
              finance ────┘   │   └──── schedule
                            visit        (업무 추가 = 자기 패키지에 구현체 1개 추가)
```

같은 원리를 반대 방향에도 적용한다 — 업무 핸들러가 단계 완료를 알릴 때 `channel`을 직접 부르지 않고 `TaskProgressPort`를 부른다.

**결과적으로 모든 모듈이 `contract` 하나에만 의존하고, 서로를 직접 의존하지 않는다.**

### 3-3. 의존 규칙

```mermaid
flowchart TB
    CT["contract<br>인터페이스 · record · enum만. 로직 없음"]
    CONV["conversation"]
    NLU["nlu"]
    CHN["channel"]
    VIS["visit"]
    SCH["schedule"]
    AU["auth"]
    FI["finance"]

    CONV --> CT
    NLU --> CT
    CHN --> CT
    VIS --> CT
    SCH --> CT
    AU --> CT
    FI --> CT
    CONV -->|"R3 — 유일한 수평 의존"| NLU
```

<table header-row="true" fit-page-width="true">
	<tr>
		<td>규칙</td>
		<td>내용</td>
		<td>어기면</td>
	</tr>
	<tr>
		<td>**R1**</td>
		<td>모든 모듈은 `contract`에만 의존한다. **모듈 간 수평 의존 금지**</td>
		<td>두 사람이 남은 기간 내내 같은 파일에서 만난다</td>
	</tr>
	<tr>
		<td>**R2**</td>
		<td>`contract`는 어떤 모듈에도 의존하지 않고 로직을 갖지 않는다 (인터페이스 · record · enum만)</td>
		<td>공유 계약이 특정 도메인에 묶여 재사용이 깨진다</td>
	</tr>
	<tr>
		<td>**R3**</td>
		<td>예외는 **`conversation → nlu` 하나뿐**이다. 파싱 결과가 오케스트레이션의 직접 입력이라 포트로 감싸도 얻는 게 없다</td>
		<td>—</td>
	</tr>
	<tr>
		<td>**R4**</td>
		<td>**다른 모듈의 엔티티를 JPA 연관관계로 걸지 않는다** — `@ManyToOne User user`가 아니라 `String userId`</td>
		<td>`finance`가 `auth`의 엔티티를 컴파일 타임에 의존하게 된다</td>
	</tr>
	<tr>
		<td>**R5**</td>
		<td>다른 모듈의 테이블을 직접 조회하지 않는다. 필요하면 `contract`에 조회 포트를 추가한다</td>
		<td>스키마 변경이 남의 코드를 깬다</td>
	</tr>
</table>

```java
// ❌ finance가 auth의 엔티티를 컴파일 타임에 의존하게 된다
@ManyToOne private User user;

// ✅ 값으로만 참조 — 모듈 간 코드 의존 없음
@Column(name = "user_id") private String userId;
```

**DB에는 FK 제약을 그대로 걸어도 된다**(정합성은 지킨다). **끊는 것은 자바 코드의 의존이지 데이터 모델의 관계가 아니다.** 조인이 필요하면 그 모듈 안에서 native query나 조회 포트를 쓴다 — 해커톤 규모에서 성능 문제는 생기지 않는다.

<callout icon="⚠️" color="yellow_bg">
	R1을 어기고 싶어지는 순간이 반드시 온다 — *"이 값 하나만 바로 읽으면 되는데."*
	**포트를 하나 추가하는 비용은 30분이고, 어기는 비용은 남은 기간 내내 두 사람이 같은 파일에서 만나는 것이다.**
</callout>

### 3-4. `contract`는 Day 0에 동결한다

`contract`만은 공유 자산이라 나중에 고치면 세 명이 동시에 깨진다. **개발 첫날 30\~60분을 들여 셋이 같이 정하고, 그 뒤에는 바꾸지 않는다.** 변경이 필요하면 **세 명이 같이 있는 자리에서만** 바꾼다. 혼자 바꾸고 push하면 나머지 둘의 빌드가 깨진다.

**동결 대상**

<table header-row="true" fit-page-width="true">
	<tr>
		<td>패키지</td>
		<td>항목</td>
		<td>무엇인가</td>
	</tr>
	<tr>
		<td>`contract/envelope`</td>
		<td>`Envelope`</td>
		<td>대화 응답 한 벌. `message`(항상 non-null) · `audioUrl`(nullable) · `next`(nullable) · `context`(nullable)</td>
	</tr>
	<tr>
		<td>`contract/envelope`</td>
		<td>`NextDirective`</td>
		<td>`kind`(`ACTION` \| `STATE`) · `id` · `data`. JSON에서는 소문자 `action` / `state`</td>
	</tr>
	<tr>
		<td>`contract/envelope`</td>
		<td>`FieldView`</td>
		<td>`key`(영문) · `label`(한국어, 서버가 준다) · `type` · `value`(원값) · `display`(서버 포맷) · `options` · `required` · `filledVia`</td>
	</tr>
	<tr>
		<td>`contract/envelope`</td>
		<td>`DisplayItem`</td>
		<td>`\{label, value\}` 한 쌍. ★ 객체가 아니라 **리스트**로 담는다 — 순서가 계약이다</td>
	</tr>
	<tr>
		<td>`contract/envelope`</td>
		<td>`TurnContext`</td>
		<td>`actionProgressId` 하나. ★ 클라이언트가 되돌려줄 유일한 진행 식별자</td>
	</tr>
	<tr>
		<td>`contract/action`</td>
		<td>`ActionHandler`</td>
		<td>`supports()` + `complete(ActionRequest)`. ★ 이 프로젝트의 핸들러 인터페이스는 **이것 하나뿐**</td>
	</tr>
	<tr>
		<td>`contract/action`</td>
		<td>`ActionId`</td>
		<td>`ACTION_MASTER.action_id`. 업무 단계와 게이트가 같은 네임스페이스를 쓴다</td>
	</tr>
	<tr>
		<td>`contract/action`</td>
		<td>`ActionRequest`</td>
		<td>`userId` · `sessionId` · `actionProgressId`(nullable) · `fields` · `transientFields`(PIN·인증번호 — 저장하지 않는다)</td>
	</tr>
	<tr>
		<td>`contract/action`</td>
		<td>`ActionOutcome`</td>
		<td>`status`(`AWAITING_INPUT` \| `AWAITING_GATE` \| `COMPLETED` \| `FAILED`) · `message` · `next` · `missingFields`</td>
	</tr>
	<tr>
		<td>`contract/port`</td>
		<td>`TaskProgressPort`</td>
		<td>`channel`이 구현. 인스턴스 생성 · 현재 단계 조회 · 단계 완료/실패 · 업무 포기 · action 진행 기록</td>
	</tr>
	<tr>
		<td>`contract/port`</td>
		<td>`TurnResumePort`</td>
		<td>`conversation`이 구현. 다른 레인의 엔드포인트가 검증을 마친 뒤 "대화 응답을 만들어 달라"고 넘기는 지점</td>
	</tr>
	<tr>
		<td>`contract/port`</td>
		<td>`AuthGatePort`</td>
		<td>`auth`가 구현. `isFresh(userId, deviceId)` / `touch(...)` — 민감정보 게이트 5분</td>
	</tr>
	<tr>
		<td>`contract/port`</td>
		<td>`SchedulePort`</td>
		<td>`schedule`이 구현. 방문 최적화가 같은 날 장소 있는 일정을 읽을 때</td>
	</tr>
	<tr>
		<td>`contract/port`</td>
		<td>`ReservationDraftPort`</td>
		<td>`visit`이 구현. 세션 인메모리 예약 초안 접근</td>
	</tr>
	<tr>
		<td>`contract/value`</td>
		<td>`Money`</td>
		<td>★ 항상 정수(원). 문자열·소수 금지. 표시 문자열은 서버가 만든다</td>
	</tr>
	<tr>
		<td>`contract/value`</td>
		<td>`ProgressId` · `ActionProgressId`</td>
		<td>`ProgressId`가 그대로 멱등성 키가 된다. 와이어에 나가는 것은 `ActionProgressId`</td>
	</tr>
	<tr>
		<td>`contract/value`</td>
		<td>`StateId`</td>
		<td>`INQUIRY_COMPLETED` · `REAUTH_REQUIRED` · `CHANNEL_SWITCH_SUGGESTED` · `VISIT_REQUIRED` · `RESERVATION_DRAFT_READY`</td>
	</tr>
	<tr>
		<td>`contract/error`</td>
		<td>`ErrorCode` enum</td>
		<td>API 명세의 에러 표와 1:1. 임의로 추가하지 않는다</td>
	</tr>
</table>

<callout icon="💡" color="blue_bg">
	**`StateId`가 화면 ID를 대체한 이유.** 이전 구조에서는 서버가 FE 화면 ID를 알아야 했다. 그러면 `contract`가 앱의 화면 목록을 들고 있게 되어 R2가 위태로워지고, 화면을 나누거나 이름을 바꿀 때마다 서버 코드가 바뀐다.
	**서버는 "무엇이 일어났는지"를 말하고, 어느 화면을 열지는 앱이 정한다.** `FieldView`처럼 **도메인 데이터**를 담는 record는 화면을 지시하는 것이 아니므로 R2 위반이 아니다.
</callout>

<callout icon="⚠️" color="yellow_bg">
	`next.data`를 `Map<String, Object>`로 두는 이유는 스키마가 `id`마다 다른 판별합집합이라 타입 하나로 묶을 수 없기 때문이다. 각 모듈이 자기 스키마의 빌더를 갖고 `Map`으로 내보낸다. 타입 안전을 원하면 `sealed interface` + 구현체들로 갈 수 있다.
</callout>

### 3-5. `ActionHandler` 디스패치 — 허브는 업무를 모른다

**핸들러 인터페이스는 하나뿐이다.** 게이트(`SELF_AUTH`)와 업무 단계(`FIN_04_TRANSFER`)가 같은 인터페이스를 구현하고, 허브는 둘을 구분하지 않는다.

```java
// conversation/turn/ActionDispatcher.java — 이게 전부다
private final Map<ActionId, ActionHandler> handlers;   // List<ActionHandler> 주입 → supports()로 맵

ActionOutcome dispatch(ActionId id, ActionRequest req) {
    var h = handlers.get(id);
    if (h == null) throw new UnknownActionException(id);
    return h.complete(req);
}
```

```mermaid
flowchart LR
    LLM["LLM 턴 파싱<br>action_id 하나를 고른다"] --> HUB["ActionDispatcher<br>Map&lt;ActionId, ActionHandler&gt;"]
    HUB --> A["auth<br>SELF_AUTH · PHONE_VERIFY"]
    HUB --> B["visit<br>PLACE_SEARCH"]
    HUB --> C["finance<br>FIN_01~07 · FIN_11~14"]
    HUB --> D["schedule<br>LIFE_01 · LIFE_04"]
    A --> P["TaskProgressPort<br>단계 완료 보고"]
    B --> P
    C --> P
    D --> P
```

**모든 업무 단계는 자기 action row를 갖는다** — `TASK_STEP.action_id`는 NOT NULL이고 구멍이 없다. 업무 단계 **17행**(업무유형 16종의 진입 action 16 + 통장 재발급의 2단계 `FIN_07_REISSUE_PICKUP`)과 게이트 **6종**이 같은 네임스페이스에 있다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>`action_id`</td>
		<td>family</td>
		<td>필드</td>
		<td>`feasible`</td>
		<td>실패 방식</td>
		<td>구현 모듈</td>
	</tr>
	<tr>
		<td>`FIN_01_INQUIRY_ACCOUNT`</td>
		<td>TASK_STEP</td>
		<td>`ref?` (대표계좌면 생략)</td>
		<td>Y</td>
		<td>`envelope`</td>
		<td>`finance` (레인 C)</td>
	</tr>
	<tr>
		<td>`FIN_02_INQUIRY_CARD`</td>
		<td>TASK_STEP</td>
		<td>`ref?` (카드)</td>
		<td>Y</td>
		<td>`envelope`</td>
		<td>`finance` (레인 C)</td>
	</tr>
	<tr>
		<td>`FIN_03_INQUIRY_INSURANCE`</td>
		<td>TASK_STEP</td>
		<td>없음</td>
		<td>Y</td>
		<td>`envelope`</td>
		<td>`finance` (레인 C)</td>
	</tr>
	<tr>
		<td>`FIN_04_TRANSFER`</td>
		<td>TASK_STEP</td>
		<td>`recipient` `amount`</td>
		<td>Y</td>
		<td>`envelope`</td>
		<td>`finance` (레인 C)</td>
	</tr>
	<tr>
		<td>`FIN_05_BILLPAY`</td>
		<td>TASK_STEP</td>
		<td>`payee` `amount`</td>
		<td>Y</td>
		<td>`envelope`</td>
		<td>`finance` (레인 C)</td>
	</tr>
	<tr>
		<td>`FIN_06_AUTOPAY`</td>
		<td>TASK_STEP</td>
		<td>`payee` `amount` `cycle`</td>
		<td>Y</td>
		<td>`envelope`</td>
		<td>`finance` (레인 C)</td>
	</tr>
	<tr>
		<td>`FIN_07_REISSUE_APPLY`</td>
		<td>TASK_STEP</td>
		<td>없음 — 완료 시 **접수번호 발급**</td>
		<td>Y</td>
		<td>`envelope`</td>
		<td>`finance` (레인 C)</td>
	</tr>
	<tr>
		<td>`FIN_07_REISSUE_PICKUP`</td>
		<td>TASK_STEP</td>
		<td>없음 — 통장 실물 수령(단계2)</td>
		<td>**N**</td>
		<td>—</td>
		<td>— (와이어에 나가지 않는다)</td>
	</tr>
	<tr>
		<td>`FIN_08_CONSULT_DEPOSIT`</td>
		<td>TASK_STEP</td>
		<td>`consult_type?` `preferred_datetime?` — 초안 생성 입력으로만</td>
		<td>**N**</td>
		<td>—</td>
		<td>— (와이어에 나가지 않는다)</td>
	</tr>
	<tr>
		<td>`FIN_09_CONSULT_LOAN`</td>
		<td>TASK_STEP</td>
		<td>`loan_type?` `preferred_datetime?`</td>
		<td>**N**</td>
		<td>—</td>
		<td>— (와이어에 나가지 않는다)</td>
	</tr>
	<tr>
		<td>`FIN_10_CONSULT_INSURANCE`</td>
		<td>TASK_STEP</td>
		<td>`insurance_product?` `preferred_datetime?`</td>
		<td>**N**</td>
		<td>—</td>
		<td>— (와이어에 나가지 않는다)</td>
	</tr>
	<tr>
		<td>`FIN_11_FAVORITE`</td>
		<td>TASK_STEP</td>
		<td>`alias` `account_number`</td>
		<td>Y</td>
		<td>`envelope`</td>
		<td>`finance` (레인 C)</td>
	</tr>
	<tr>
		<td>`FIN_12_MAIN_ACCOUNT`</td>
		<td>TASK_STEP</td>
		<td>`account`</td>
		<td>Y</td>
		<td>`envelope`</td>
		<td>`finance` (레인 C)</td>
	</tr>
	<tr>
		<td>`FIN_13_CANCEL_RESERVATION`</td>
		<td>TASK_STEP</td>
		<td>`reservation`</td>
		<td>Y</td>
		<td>`envelope`</td>
		<td>`finance` (레인 C)</td>
	</tr>
	<tr>
		<td>`FIN_14_GUIDE`</td>
		<td>TASK_STEP</td>
		<td>`topic?` — 정적 콘텐츠 응답(`state`)</td>
		<td>Y</td>
		<td>`envelope`</td>
		<td>`finance` (레인 C)</td>
	</tr>
	<tr>
		<td>`LIFE_01_SCHEDULE`</td>
		<td>TASK_STEP</td>
		<td>`title` `date` `time?` `place?` — **`voice_confirm = true`**</td>
		<td>Y</td>
		<td>`envelope`</td>
		<td>`schedule` (레인 B)</td>
	</tr>
	<tr>
		<td>`LIFE_04_SCHEDULE_EDIT`</td>
		<td>TASK_STEP</td>
		<td>`schedule` — **`voice_confirm = true`**</td>
		<td>Y</td>
		<td>`envelope`</td>
		<td>`schedule` (레인 B)</td>
	</tr>
	<tr>
		<td>`SELF_AUTH`</td>
		<td>GATE</td>
		<td>`method` `secret`</td>
		<td>Y</td>
		<td>**`sync_4xx`**</td>
		<td>`auth` (레인 C)</td>
	</tr>
	<tr>
		<td>`PHONE_VERIFY`</td>
		<td>GATE</td>
		<td>`phone_number` `otp_code`</td>
		<td>Y</td>
		<td>**`sync_4xx`**</td>
		<td>`auth` (레인 C)</td>
	</tr>
	<tr>
		<td>`PLACE_SEARCH`</td>
		<td>GATE</td>
		<td>`selected_org_id` (choice)</td>
		<td>Y</td>
		<td>`envelope`</td>
		<td>`visit` (레인 B)</td>
	</tr>
	<tr>
		<td>`CERT_AUTH`</td>
		<td>GATE</td>
		<td>해커톤에서는 `PHONE_VERIFY`로 대체</td>
		<td>해커톤 N</td>
		<td>—</td>
		<td>`auth` (레인 C)</td>
	</tr>
	<tr>
		<td>`VIDEO_CALL` · `E_SIGNATURE`</td>
		<td>GATE</td>
		<td>미구현 — 신호 자체가 발생하지 않는다</td>
		<td>**N**</td>
		<td>—</td>
		<td>—</td>
	</tr>
</table>

★ **LLM이 `action_id`를 고르면 그 문자열 하나로 도메인 모듈까지 도달한다.** 허브는 어떤 업무가 있는지도, 어느 모듈이 맡는지도 모른다. **action을 추가할 때 허브를 수정하지 않는다 — 자기 패키지에 구현체 1개를 추가하면 끝이다.** 허브는 Day 0에 한 번 쓰고 거의 손대지 않는다.

**모든 단계에 row가 있어도 모든 row가 화면으로 나가지는 않는다.** 두 규칙이 그것을 가른다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>규칙</td>
		<td>대상</td>
		<td>서버가 하는 일</td>
	</tr>
	<tr>
		<td>**필수 필드가 0개면 진입 화면이 없다**</td>
		<td>`FIN_01~03` · `FIN_07_REISSUE_APPLY` · `FIN_14_GUIDE`</td>
		<td>채울 값이 없으므로 진입 화면을 열지 않고 **곧바로 게이트 또는 실행**으로 간다 — 조회는 사전 게이트 → 실행 → `state`, 재발급 신청은 `SELF_AUTH` → 접수번호, 안내는 정적 콘텐츠 `state`</td>
	</tr>
	<tr>
		<td>**`feasible = 'N'`이면 클라이언트에 내려보내지 않는다**</td>
		<td>`FIN_07_REISSUE_PICKUP` · `FIN_08~10` · `VIDEO_CALL` · `E_SIGNATURE`</td>
		<td>action을 열지 않고 **서버가 곧바로 `VISIT-02` 초안 생성**으로 간다. `VIDEO_CALL`·`E_SIGNATURE`와 같은 "row는 있으나 와이어에 안 나가는" 패턴이다</td>
	</tr>
</table>

<callout icon="💡" color="blue_bg">
	**`TASK_STEP.action_id`를 NOT NULL로 유지하는 이유.** 단계 중 일부만 action을 갖게 하면 `CHN-03`이 "이 단계는 action이 있나 없나"를 먼저 물어야 하고, 그 분기가 진행 추적·카탈로그 생성·앱 라우팅 세 곳에서 각각 되살아난다. **모든 단계가 row를 갖고, 예외는 위 두 규칙으로만 처리한다** — 둘 다 이미 있던 규칙이라 새 개념이 늘지 않는다.
</callout>

<callout icon="💡" color="blue_bg">
	**왜 핸들러를 한 벌로 두는가.** 데이터 모델(`ACTION_MASTER` / `ACTION_PROGRESS`)이 업무 단계와 게이트를 한 벌로 합쳤는데 핸들러만 두 벌로 남기면, 허브에 *"이건 업무니까 A로, 이건 게이트니까 B로"* 분기가 되살아난다. **계약에서 없앤 구분이 백엔드 안쪽에서 부활하는 셈이다.** `ACTION_MASTER.family`는 서버 내부 분류일 뿐 와이어에 나가지 않는다.
</callout>

**실패 방식이 두 가지인 이유**: `failure_mode`가 `sync_4xx`인 action(PIN·인증번호)은 핸들러가 예외를 던져 **동기 4xx로 즉답**한다 — 사용자가 다시 입력해야 하는 값이라 대화 왕복을 태울 이유가 없다. `envelope`인 action(잔액 부족·한도 초과)은 `ActionOutcome`에 담겨 **대화 응답**이 된다 — 사용자에게 할 말이 있고 다음 행동이 있는 상황이라 에러가 아니다.

### 3-6. 대화 응답을 반환하는 엔드포인트는 어디에 두나

**규칙: 엔드포인트는 검증 주체가 소유하고, 대화 응답 생성만 `TurnResumePort`로 레인 A에 위임한다.**

```
POST /actions/{action_progress_id}/complete   → 레인 A 소유
   └ action_id로 검증 위임 :  SELF_AUTH · PHONE_VERIFY → auth   (레인 C)
                             PLACE_SEARCH             → visit  (레인 B)
                             업무 단계 계열             → 각 도메인 핸들러
POST /conversations/messages                  → 레인 A 소유
                                                      ↓
                                              TurnResumePort (레인 A 구현)
                                                      ↓
                                              202 { request_id } → 폴링
```

검증 로직과 그 엔드포인트가 같은 모듈에 있으면 스키마를 바꿀 때 **한 사람만 움직인다.** 정확한 경로·요청·응답은 <mention-page url="https://app.notion.com/p/3d421aaa2bcb819cb268e6487fb3320c">9. API 명세</mention-page>에 있다.

### 3-7. 대화 한 턴이 지나가는 컴포넌트

```mermaid
flowchart TB
    IN["앱: 텍스트 + stt_meta"] --> ACC["conversation/api<br>접수 → assistant 메시지 row 생성(processing)<br>→ 202 request_id 즉시 반환"]
    ACC --> PP["nlu/postprocess<br>용어사전 정규화 → 숫자·날짜 정규화"]
    PP --> LLMC["nlu/llm<br>★ 외부 호출 1회<br>응답여부 + 의도 후보 + 안전범주 + 공감 한마디"]
    LLMC --> ORC["conversation/turn<br>업무 대기열 판단<br>진행중 업무의 답인가 · 새 업무인가 · 잡담인가"]
    ORC -->|"금융 업무"| RULE["channel/rule<br>CHN-01 채널 판정 → CHN-02 점수"]
    RULE --> PROG["channel/progress<br>CHN-03 진행 기록 · 다음 action 결정"]
    PROG --> DISP["ActionDispatcher<br>도메인 핸들러 호출"]
    ORC -->|"잡담 · 안전범주"| MSG
    DISP --> MSG["응답 문구 조립<br>LLM 공감 한마디 + 고정 템플릿 업무 문장"]
    MSG --> TTS["conversation/tts<br>★ 외부 호출 2회째<br>Typecast 동기 합성 → 로컬 파일 저장"]
    TTS --> RDY["메시지 row status=ready<br>content · audio_url 채움"]
    RDY --> OUT["앱: 폴링으로 수신 → 재생 + NextHandler"]
```

**외부 호출이 턴당 정확히 두 번이다** — LLM 1회 + TTS 1회. 세 종류의 LLM 판단(응답 여부 · 의도 파싱 · 안전 분류)과 공감 문구 생성을 **한 호출로 합친** 결과다. 합친 이유는 **세 호출의 입력이 거의 같기 때문**(전부 "새 발화 + 세션 상태")이지 시간을 맞추려던 것이 아니다. 구현 중 정확도 문제로 쪼갤 필요가 생기면 쪼개도 된다.

파싱 규칙·프롬프트 구조·응답 문구 템플릿의 상세는 <mention-page url="https://app.notion.com/p/3d421aaa2bcb81d3a113e1359f8ba657">7. 데이터 파이프라인 (STT → 의도 → LLM)</mention-page>와 <mention-page url="https://app.notion.com/p/3d421aaa2bcb8191877bc54189000726">5. 대화 설계 (VUI)</mention-page>에 있다.

### 3-8. 상태를 어디에 두는가

<table header-row="true" fit-page-width="true">
	<tr>
		<td>상태</td>
		<td>저장 위치</td>
		<td>수명</td>
		<td>제약</td>
	</tr>
	<tr>
		<td>대화 세션 · 업무 대기열</td>
		<td>**인메모리** (`ConcurrentHashMap` + TTL)</td>
		<td>유휴 30분</td>
		<td>★ 앱 인스턴스 1개 고정. 서버 재시작 시 소실</td>
	</tr>
	<tr>
		<td>예약 초안</td>
		<td>**세션 인메모리 객체의 필드**</td>
		<td>세션 범위</td>
		<td>관계형 row 없음 · 예약 슬롯 차감 없음</td>
	</tr>
	<tr>
		<td>TTS 오디오 파일</td>
		<td>**로컬 파일시스템**</td>
		<td>30분 (세션 TTL과 동일)</td>
		<td>만료 후 404. `Authorization` 헤더 필요</td>
	</tr>
	<tr>
		<td>대기중(`pending`) 업무 후보</td>
		<td>인메모리 큐</td>
		<td>세션 범위</td>
		<td>★ **DB에 아무것도 남기지 않는다**</td>
	</tr>
	<tr>
		<td>확정된 업무 진행 · 필드 값</td>
		<td>**PostgreSQL**</td>
		<td>영구</td>
		<td>사용자가 확인한 시점(`in_progress` 전환)부터 기록</td>
	</tr>
</table>

<callout icon="💡" color="blue_bg">
	**영속화 경계는 실행 전 확인 원칙과 같은 선이다.** *"오늘 병원 갔다가 은행도 들러야 하는데"* 하고 대화가 끝나면 은행 업무는 DB에 흔적이 남지 않는다. 지나가듯 언급만 한 업무가 기록으로 남으면 사용자가 요청하지 않은 것을 시스템이 붙잡고 있는 셈이 된다.
	반대로 **부분 필드 값은 영속된다.** 사용자가 업무 화면에서 **분 단위로 머무는** 구조라, 통화 한 통·앱 전환 한 번에 프리필이 날아가면 "미리 채워준다"는 기능 자체가 성립하지 않기 때문이다.
</callout>

### 3-9. 충돌이 실제로 나는 자리

패키지를 나눠도 아래는 공유 자산이라 그냥 두면 충돌한다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>자리</td>
		<td>규칙</td>
	</tr>
	<tr>
		<td>**DB 마이그레이션**</td>
		<td>Flyway 버전을 레인별 대역으로 — **A: `V1xx` · B: `V2xx` · C: `V3xx`**. 같은 번호를 두 사람이 쓰는 사고가 원천 차단된다</td>
	</tr>
	<tr>
		<td>**`application.yml`**</td>
		<td>공통은 최소로 두고 `application-lane-a.yml` 등으로 분리해 `spring.config.import`로 합친다</td>
	</tr>
	<tr>
		<td>**`contract`**</td>
		<td>Day 0 동결. 변경은 **셋이 같이 있는 자리에서만**</td>
	</tr>
	<tr>
		<td>**시드 데이터**</td>
		<td>마스터(업무유형 · 단계 · 지점 · 슬롯)와 페르소나는 **레인 B 소유**, 금융 목데이터(계좌 · 거래 · 카드 · 보험)는 **레인 C 소유**. 파일도 레인별로 나눈다</td>
	</tr>
	<tr>
		<td>**`ACTION_MASTER` 시드**</td>
		<td>**레인 A 소유** — LLM 카탈로그와 같은 출처다. 레인 B는 `action_id`로 **읽기만** 하고 고치지 않는다</td>
	</tr>
	<tr>
		<td>**`common/`**</td>
		<td>**소유자를 한 명으로 지정한다.** "공용이니 아무나"가 가장 잘 깨진다</td>
	</tr>
</table>

**목데이터의 형태도 Day 0에 합의한다** — 레인 C가 만드는 계좌·거래 목데이터를 레인 A는 문구 생성에, 레인 B는 일정 자동 감지에 쓴다. 나중에 바꾸면 셋 다 영향받는다.

---

## 4. 거래 실행 — 실제로 돈이 움직이는 구간

대상은 `FR-S-FIN-04`(송금) · `FR-S-FIN-05`(공과금 납부) · `FR-S-FIN-06`(자동이체)이다. 조회형(`FIN-01~03`)은 상태를 바꾸지 않으므로 이 절의 범위가 아니다.

### 4-1. 원칙 — 되돌릴 수 없는 것을 마지막에 둔다

```
❌ 확인 화면 → PIN → 실행 시도 → 잔액 부족 → "안 되네요"
✅ 검증(동의·수취인·잔액·한도) → 확인 화면 → PIN → 실행
```

**검증을 전부 통과한 뒤에 PIN을 요구한다.** 순서를 뒤집으면 시니어에게 PIN을 받아놓고 "잔액이 부족해요"라고 말하게 되는데, **사용자는 자기가 뭘 잘못했는지 모른 채 실패를 겪는다.** 이렇게 두면 **PIN 이후에 남는 실패는 외부 호출 실패 하나뿐**이다.

### 4-2. 실행 전 검증 5단계

```mermaid
flowchart TB
    S["송금 요청 · 필드가 다 찬 상태"] --> C1["① 출금이체 동의 확인<br>ACCOUNT_CONSENT: consent_type=transfer, status=active"]
    C1 -->|"없음 · 만료"| X1["대화 응답으로 안내<br>PIN 요구 없음"]
    C1 -->|"통과"| C2["② 수취인 확정<br>즐겨찾기 별칭 · 계좌번호 실명조회"]
    C2 -->|"매칭 실패"| X2["되묻기 — 어느 분께 보낼까요?"]
    C2 -->|"통과"| C3["③ 잔액 확인<br>출금 가능 잔액 조회"]
    C3 -->|"부족"| X3["구체적 숫자와 함께 안내"]
    C3 -->|"통과"| C4["④ 한도 확인<br>1회 100만원 · 1일 300만원"]
    C4 -->|"초과"| X4["나눠 보내기 또는 대면 전환 제안"]
    C4 -->|"통과"| C5["⑤ 확인 화면 + SELF_AUTH<br>수취인·금액·보낸 뒤 잔액 표시"]
    C5 --> EXEC["실행"]
```

**① 출금이체 동의 확인** — `ACCOUNT_CONSENT`에 `consent_type=transfer`, `status=active`인 row가 있는지 본다.
- 없음 → 대화 응답 *"이 계좌는 보내기가 아직 안 되어 있어요. 지금 설정할까요?"* → 출금동의 단계로 유도
- 만료(`expired`) → 재동의 안내 화면으로
- ★ **조회는 막지 않는다** — 계좌 등록이 살아 있으면 잔액·거래내역은 계속 볼 수 있다.

**② 수취인 확정**

<table header-row="true" fit-page-width="true">
	<tr>
		<td>발화 형태</td>
		<td>처리</td>
	</tr>
	<tr>
		<td>**즐겨찾기 별칭 ("딸")**</td>
		<td>`FAVORITE_RECIPIENT` 조회 → 계좌번호·예금주명 확보. **추가 확인 불필요**</td>
	</tr>
	<tr>
		<td>**계좌번호 직접 발화**</td>
		<td>★ **계좌실명조회로 예금주명을 확인**한 뒤 확인 화면에 함께 표시</td>
	</tr>
	<tr>
		<td>둘 다 매칭 실패</td>
		<td>되묻기 — *"어느 분께 보낼까요?"*</td>
	</tr>
</table>

★ **계좌번호를 말로 받는 경우 예금주 확인이 특히 중요하다.** 이 서비스는 인식 오류가 전제된 환경이라 **숫자 한 자리가 틀리면 엉뚱한 사람에게 돈이 간다.** 확인 화면에 예금주명을 반드시 노출하고 음성으로도 되읽어 준다. 반대로 즐겨찾기 별칭은 사용자가 이미 등록해둔 것이라 재확인하지 않는다 — 매번 물으면 "딸에게 보내기"의 편의가 사라진다. 그래서 **즐겨찾기 등록 시점에** 실명조회를 해둔다.

**③ 잔액 확인**
- 부족 → ★ **구체적인 숫자와 함께** 안내한다. *"지금 32만원 있어서 50만원은 어려워요. 얼마 보내드릴까요?"* — *"잔액이 부족해요"*만으로는 얼마나 모자란지 알 수 없다.
- 충분 → 확인 화면에 **송금 후 잔액**도 함께 표시한다. *"보내고 나면 27만원 남아요."*

**④ 한도 확인** — 오픈뱅킹 자체 한도와 **별개로 서비스 자체 한도**를 둔다. 음성으로 금액을 받는 서비스라 오인식·오조작의 상한이 필요하다. 초과 시 대면 전환 제안으로 이어질 수 있다.

**⑤ 확인 화면 → PIN** — 수취인(예금주명 포함)·금액·송금 후 잔액을 채워 표시하고 `SELF_AUTH` 신호로 PIN 또는 생체를 요구한다.

### 4-3. 어댑터 — 실 서비스와 해커톤을 같은 계약으로

실행 계층은 **하나의 포트 인터페이스**를 보고, 구현체만 갈아끼운다.

```java
public interface TransferPort {
    ConsentStatus  checkTransferConsent(String accountId);
    String         resolveRecipient(String bankCode, String accountNo);  // 계좌실명조회
    long           getBalance(String accountId);
    TransferResult transfer(TransferCommand cmd);
}

public record TransferCommand(
        ProgressId idempotencyKey,       // ★ TASK_STEP_PROGRESS.progress_id
        String fromAccountId, String toBank, String toAccountNo,
        long amount, String recipientName, String memo) { }

public record TransferResult(
        Status status,                   // SUCCESS | FAILED | UNKNOWN
        String failureReason,            // nullable
        String providerTxId,             // nullable
        Long   balanceAfter) { }         // nullable — SUCCESS일 때만
```

<table header-row="true" fit-page-width="true">
	<tr>
		<td>구현체</td>
		<td>상태</td>
		<td>하는 일</td>
	</tr>
	<tr>
		<td>`MockTransferAdapter`</td>
		<td>**해커톤에서 실제로 도는 것**</td>
		<td>`ACCOUNT.balance` 증감 + 실패 주입</td>
	</tr>
	<tr>
		<td>`OpenBankingTransferAdapter`</td>
		<td>**인터페이스와 호출 형태만 정의하고 구현하지 않는다**</td>
		<td>실 서비스: 오픈뱅킹 출금이체 API</td>
	</tr>
</table>

<callout icon="🧪" color="gray_bg">
	**오픈뱅킹은 이용기관 등록이 전제라 해커톤 기간에 실제 API를 붙일 수 없다.** 어댑터를 비워두는 것은 결함이 아니라 제약이므로 발표에서 숨기지 않는 편이 낫다 — **"실 서비스로 가려면 이 어댑터만 채우면 된다"**를 보여주는 것이 실현가능성 설명에 더 유효하다.
	같은 이유로 **카드 이용내역과 보험 가입현황은 오픈뱅킹 범위 밖**이다(은행 계좌 체계이므로). 실 서비스에서도 카드사·보험사와 별도 연동이 필요하다는 점을 정직하게 말한다.
</callout>

<callout icon="⚠️" color="yellow_bg">
	**목 어댑터는 실패도 흉내낼 수 있어야 한다.** 아래 네 가지를 주입할 수 있게 만들어야 실패 흐름을 리허설에서 실제로 시연·검증할 수 있다.
	· **잔액 부족**
	· **한도 초과**
	· **타임아웃** — `unknown` 흐름을 보여줄 수 있는 유일한 방법이다
	· 수취 계좌 오류
	**성공 경로만 구현하면 데모 중 예외가 나왔을 때 대응할 방법이 없다.**
</callout>

### 4-4. 멱등성 — 이중 송금을 막는다

PIN 인증 직후 네트워크가 끊겨 사용자가 다시 시도하면 **같은 돈이 두 번 나갈 수 있다.** 목데이터라도 데모 중 발생하면 곤란하다.

**멱등성 키는 하나의 식별자로 이어진다.**

```
클라이언트가 되돌려주는 것        서버가 매핑하는 것              DB 제약
─────────────────────────      ─────────────────────       ──────────────
context.action_progress_id  →  TASK_STEP_PROGRESS.progress_id
                            →  TRANSACTION.idempotency_key   UNIQUE
```

- 단계 하나가 이체 하나에 대응하므로 자연스럽게 1:1이고, **새 식별자를 만들 필요가 없다.**
- ★ **클라이언트는 서버가 준 `action_progress_id`를 그대로 되돌려준다. 스스로 만들지 않는다.** 그래야 앱 재시작을 견딘다.
- 클라이언트는 단계 구조를 몰라도 된다 — 와이어에 나가는 진행 식별자는 하나뿐이다.

```
1. 실행 직전 TRANSACTION insert (status=pending, idempotency_key=progress_id)
     └─ idempotency_key에 UNIQUE 제약 → 중복 시도는 insert 단계에서 막힌다
2. TransferPort.transfer(idempotencyKey=progress_id, …)
3. 결과에 따라 TRANSACTION.status 갱신
```

★ **거래 row를 시도 _전에_ 먼저 만든다는 것이 핵심이다.** 성공 후에 만들면 **"시도했는데 결과를 모르는" 상태를 기록할 곳이 없다.**

**같은 키로 재요청이 오면**

<table header-row="true" fit-page-width="true">
	<tr>
		<td>기존 `TRANSACTION.status`</td>
		<td>처리</td>
	</tr>
	<tr>
		<td>`completed`</td>
		<td>실행하지 않고 **그 결과를 그대로 반환** (대화 응답만 다시 만든다)</td>
	</tr>
	<tr>
		<td>`pending` · `unknown`</td>
		<td>실행하지 않고 **조회로 확인** → 대기 문구</td>
	</tr>
	<tr>
		<td>`failed`</td>
		<td>**새 단계로 재시작한다.** 같은 키로 다시 시도하지 않는다</td>
	</tr>
</table>

### 4-5. 실행 상태 머신

```mermaid
stateDiagram-v2
    [*] --> pending : 실행 직전 insert
    pending --> completed : SUCCESS
    pending --> failed : FAILED — 잔액·한도·계좌오류
    pending --> unknown : 타임아웃 10초 초과 · 연결 끊김
    unknown --> completed : 거래내역조회로 성공 확정
    unknown --> failed : 거래내역조회로 실패 확정
    completed --> [*]
    failed --> [*] : 새 단계로 재시작
    note right of unknown
        ★ 자동 재시도 금지
        사용자에게 다시 하겠냐고 묻지 않는다
        5초 후 1회 재조회 → 확정되면 FCM 통보
    end note
```

**단계·업무 상태와의 대응**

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
		<td>명시적 실패 (잔액 · 한도 · 계좌오류)</td>
		<td>`failed`</td>
		<td>`failed`</td>
		<td>`in_progress` 유지 — 재시도 가능</td>
	</tr>
	<tr>
		<td>**불확실** (타임아웃 · 연결 끊김)</td>
		<td>`unknown`</td>
		<td>`pending` 유지</td>
		<td>`in_progress`</td>
	</tr>
</table>

<callout icon="⚠️" color="yellow_bg">
	**폴링 응답의 `status`와 혼동하지 말 것.** 대화 메시지의 처리 상태는 `processing` · `ready` · `failed` 세 값이고, 위 표의 `TRANSACTION.status`와는 다른 축이다. 폴링에서 `failed`가 와도 **HTTP 200**이며 본문의 `message`가 사용자에게 할 말이다.
</callout>

### 4-6. "모름"을 성공도 실패도 아닌 상태로 둔다

**금융 거래에서 가장 위험한 구간이다.** 요청은 보냈는데 응답을 못 받았다면 **돈이 나갔는지 안 나갔는지 알 수 없다.**

**하지 말아야 할 것**
- ❌ 실패로 간주하고 자동 재시도 → **이중 송금**
- ❌ 성공으로 간주 → 실제로는 안 갔는데 *"보냈어요"*라고 말함
- ❌ 사용자에게 **"다시 해보시겠어요?"라고 묻는다** → 사용자가 재시도를 누르면 위와 같아짐

**해야 할 것**: 상태를 `unknown`으로 두고 **조회로 확정한다.** 거래내역조회에서 해당 멱등성 키의 거래를 찾아 성공 여부를 판정한 뒤 상태를 갱신한다(즉시 1회 재조회: 5초 후). 그동안 사용자에게는 이렇게만 말한다.

> **"보내는 중인데 확인이 조금 걸리네요. 확인되면 바로 알려드릴게요."**<br>— ★ **"실패했어요"라고 말하지 않는다.** 확정 전까지 어느 쪽으로도 단정하지 않는다.

확정되면 **FCM 알림**(`transfer_resolved`)으로 결과를 전한다. **이것이 폴링으로 끝나지 않는 유일한 흐름이다.**

<callout icon="🧪" color="gray_bg">
	**해커톤 범위**: 목데이터라 `unknown`이 실제로 발생하지 않는다. 설계는 그대로 두고, **목 어댑터의 타임아웃 주입 옵션으로 흐름만 시연**할 수 있게 한다.
</callout>

### 4-7. 명시적 실패 시 문구

전부 **대화 응답이지 HTTP 에러가 아니다.** 클라이언트가 분기해서 문구를 만들지 않는다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>사유</td>
		<td>문구</td>
	</tr>
	<tr>
		<td>잔액 부족</td>
		<td>"지금 \{잔액\}원 있어서 \{요청액\}원은 어려워요. 얼마 보내드릴까요?"</td>
	</tr>
	<tr>
		<td>한도 초과</td>
		<td>"한 번에 보낼 수 있는 금액을 넘었어요. 나눠서 보내드릴까요?" / "나눠서 보내시거나 지점에서 도와드릴 수 있어요." — **두 문구 모두 원칙에 어긋나지 않는다. 리허설에서 택일한다**</td>
	</tr>
	<tr>
		<td>수취 계좌 오류</td>
		<td>"그 계좌를 찾을 수 없어요. 번호를 다시 확인해 주시겠어요?"</td>
	</tr>
	<tr>
		<td>출금동의 없음 · 만료</td>
		<td>"이 계좌는 보내기가 아직 안 되어 있어요. 지금 설정할까요?"</td>
	</tr>
</table>

전부 **다음에 할 수 있는 행동을 함께 준다.**

### 4-8. 한도 · 수수료

<table header-row="true" fit-page-width="true">
	<tr>
		<td>항목</td>
		<td>값</td>
		<td>근거</td>
	</tr>
	<tr>
		<td>1회 이체 한도</td>
		<td>**1,000,000원**</td>
		<td>시니어의 일상 송금(용돈·공과금) 범위를 넉넉히 덮으면서, 음성 오인식으로 큰 금액이 나가는 것을 막는 선</td>
	</tr>
	<tr>
		<td>1일 이체 한도</td>
		<td>**3,000,000원**</td>
		<td>1회 한도의 3배 — 하루에 여러 건이 필요한 경우를 허용하되 상한은 유지</td>
	</tr>
	<tr>
		<td>이체 수수료</td>
		<td>**0원**</td>
		<td>해커톤 목데이터에서는 잔액 계산에 반영하지 않는다</td>
	</tr>
	<tr>
		<td>자동이체 등록 시 한도 검사</td>
		<td>**하지 않는다**</td>
		<td>미래에 실행될 규칙이라 지금 잔액·한도는 의미가 없다</td>
	</tr>
</table>

> **한도는 데모 안전장치이기도 하다** — 리허설 중 금액을 잘못 말해도 100만원을 넘지 않는다.

### 4-9. 업무별 차이

<table header-row="true" fit-page-width="true">
	<tr>
		<td>업무</td>
		<td>기준 흐름과 다른 점</td>
	</tr>
	<tr>
		<td>`FR-S-FIN-04` 송금</td>
		<td>위 흐름 그대로. **이 절의 기준 사례**</td>
	</tr>
	<tr>
		<td>`FR-S-FIN-05` 공과금 납부</td>
		<td>같은 출금이체지만 수취인이 개인이 아니라 **납부기관**이다. 수취인 확정에서 계좌실명조회 대신 **납부기관 마스터 조회**로 대체. 해커톤은 **납부기관명만 받아 목데이터로 처리** — 지로·전자납부번호, 청구서 조회 연동은 범위 밖</td>
	</tr>
	<tr>
		<td>`FR-S-FIN-06` 자동이체</td>
		<td>★ **즉시 이체가 아니다.** 결과물은 돈의 이동이 아니라 `AUTOTRANSFER_RULE` row 등록이다. 검증 중 **①만 적용**하고 ③잔액·④한도는 확인하지 않는다. **`SELF_AUTH`는 그대로 요구한다** — 지속되는 출금 권한을 만드는 행위라 리스크가 크다. 등록·변경 전용 API는 없고 action 완료 안에서 만들어진다. **해지만** `DELETE /autotransfers/{id}`</td>
	</tr>
	<tr>
		<td>`FR-S-FIN-11` 즐겨찾기 · `FR-S-FIN-12` 대표계좌</td>
		<td>금전 영향이 없어 **게이트 없이 필드만 채우고 끝난다.** 단 즐겨찾기 등록은 **계좌실명조회로 예금주명을 확인한 뒤** 저장한다</td>
	</tr>
</table>

<callout icon="🧪" color="gray_bg">
	**자동이체의 주기적 실행은 해커톤 범위 밖이다.** 규칙 등록까지만 시연하고, 스케줄러가 매달 이체를 실행하는 부분은 구현하지 않는다. 발표에서 물으면 **"규칙 등록까지가 데모 범위"**라고 답한다.
</callout>

### 4-10. 구현 체크리스트

- `TransferPort` 인터페이스 + `MockTransferAdapter`
- **목 어댑터에 실패 주입 옵션** (잔액부족 · 한도초과 · 타임아웃 · 계좌오류)
- `OpenBankingTransferAdapter` — **인터페이스만, 구현 비움**
- 검증 5단계를 **PIN 요구 전에** 전부 통과시키는 순서
- `TRANSACTION.idempotency_key`에 **UNIQUE 제약**
- 실행 전 `pending` insert → 결과에 따라 갱신
- 같은 키 재요청 3갈래 분기
- `unknown` 처리 — **자동 재시도 금지**, 5초 후 1회 재조회, FCM 확정 통보
- 잔액 부족 시 **구체적 숫자**가 문구에 들어가는지
- 계좌번호 직접 발화 시 **예금주명이 확인 화면에 나오는지**
- 자동이체는 잔액·한도를 확인하지 **않는지**
- 조회 API에 민감정보 게이트가 걸리는지

---

## 5. 프론트엔드 구조

### 5-1. 이 앱의 특이한 점 — 화면 전환을 서버가 지시한다

일반 앱은 사용자가 버튼을 누르면 클라이언트가 다음 화면을 안다. **이 앱은 다르다.** 사용자가 무슨 말을 하느냐에 따라 다음이 달라지므로, **다음 화면은 서버 응답의 `next`가 정한다.**

```
발화 → POST /conversations/messages → 폴링 → 대화 응답
                                                 └ next: { kind, id, data }
                                                      ↓
                                            NextHandler가 화면으로 번역
```

★ **그래서 앱의 중심은 화면이 아니라 `NextHandler` 하나다. 이걸 먼저 만들고 화면을 붙이는 순서로 간다** — 화면부터 만들면 각 화면이 다음 화면을 알아야 한다고 착각하게 된다.

**예외 두 가지**(서버 왕복 없이 앱이 스스로 이동): 예약 상세에서 지점·시각 선택으로 들어가는 내부 이동, 그리고 설정·목록류 화면 전체(대화 맥락이 없는 리소스 화면).

⚠️ **`next`에 `S-`로 시작하는 값이 오면 그건 버그다.** 화면 ID는 FE 내부 표기이고 API 계약에 존재하지 않는다.

### 5-2. 폴더 구조

```
lib/
├── main.dart
├── app/
│   ├── router.dart               go_router 라우트 정의 (화면 ID ↔ 경로)
│   ├── theme.dart                큰 글씨·고대비를 한곳에서
│   └── next_handler.dart         ★ next → 화면 전환
│
├── core/
│   ├── api/
│   │   ├── api_client.dart       ★ 추상 인터페이스
│   │   ├── dio_api_client.dart   실 구현 — 인터셉터
│   │   ├── mock_api_client.dart  ★ 목 구현
│   │   ├── envelope.dart         대화 응답 모델
│   │   └── api_error.dart        에러 코드 → 앱 동작
│   ├── storage/secure_store.dart 토큰 · device_id · 진행 식별자
│   ├── constants.dart            수치 실값 (서버가 주는 값은 서버 것을 우선)
│   └── permission/               마이크 · 위치 · 알림
│
├── voice/                        ★ 음성 계층 (레인 F1)
│   ├── stt_service.dart          온디바이스 인식 + 재시도 · 3회 판정
│   ├── tts_player.dart           audio_url 재생 (헤더 포함)
│   └── voice_session.dart        발화 → 전송 → 폴링 → 재생 루프
│
├── features/
│   ├── auth/                     로그인 · SMS 인증 · PIN 등록 · 민감정보 재인증
│   ├── account/                  계좌 연동 안내 · 계좌 목록 · 재동의 안내
│   ├── home/                     홈 · 설정 · 로그아웃 확인
│   ├── conversation/             대화 화면 · 업무 진입 화면 · 실행 전 확인 · 대면 전환 제안
│   ├── inquiry/                  조회 결과
│   ├── schedule/                 일정 목록 · 일정 상세(신규 등록 모드 포함)
│   ├── reservation/              방문 패키지 · 예약 상세 · 지점 선택 · 시각 선택 · 예약 목록
│   └── favorite/                 즐겨찾는 수취인 관리
│
└── widgets/                      공용 위젯 (LargeButton, DisplayList, WaitingIndicator …)

test/
├── fixtures/                     ★ API 명세의 응답 예시를 JSON으로 복사
└── features/                     화면별 위젯 테스트
```

★ **`features/` 안은 `screen.dart` + `controller.dart`(Riverpod) 두 파일이 기본이다.** 파일을 더 쪼개지 않는다 — 화면이 21개라 파일당 계층을 늘리면 탐색 비용이 구현 이득을 넘는다.

### 5-3. 라이브러리가 각각 맡는 것

<table header-row="true" fit-page-width="true">
	<tr>
		<td>라이브러리</td>
		<td>이 앱에서 하는 일</td>
		<td>주의</td>
	</tr>
	<tr>
		<td>**Riverpod**</td>
		<td>화면 상태 · 폴링 상태 · `ApiClient` 주입 스위치</td>
		<td>`AsyncValue`로 `processing` / `ready` / `failed` 전이를 그대로 표현한다</td>
	</tr>
	<tr>
		<td>**go_router**</td>
		<td>22개 화면 라우트 + 알림 딥링크 2개</td>
		<td>`NextHandler`가 `kActionRoutes`로 라우트를 찾아 `push`한다</td>
	</tr>
	<tr>
		<td>**dio**</td>
		<td>모든 API 호출 + 인터셉터 4종</td>
		<td>토큰 갱신·재인증·강제 로그아웃이 전부 인터셉터 한곳에 모인다</td>
	</tr>
	<tr>
		<td>**speech_to_text**</td>
		<td>온디바이스 인식과 종료 판정</td>
		<td>인식기가 신뢰도를 안 주면 결과 유무로만 판정한다</td>
	</tr>
	<tr>
		<td>**just_audio**</td>
		<td>`audio_url` 재생</td>
		<td>★ 헤더를 지원하지 않는 플레이어를 쓰면 **재생이 통째로 안 된다**</td>
	</tr>
	<tr>
		<td>**flutter_secure_storage**</td>
		<td>토큰 · `device_id` · `action_progress_id`</td>
		<td>`device_id`는 최초 실행 시 생성해 계속 유지. 재설치하면 새 기기로 취급된다</td>
	</tr>
</table>

### 5-4. `kActionRoutes` — Day 0에 합의하는 유일한 접점

`NextHandler`의 실체는 **매핑표 두 개**다. `kind`가 `action`이면 아래 맵을 보고, `state`면 상태 맵을 본다.

<callout icon="⚠️" color="yellow_bg">
	**`kActionRoutes` 맵은 Day 0에 커밋한다.** F1이 만드는 `NextHandler`와 F2가 만드는 라우트가 만나는 **유일한 지점**이라, 여기가 어긋나면 통합 지점 ②가 통째로 막힌다.
</callout>

**`kind: "action"` — 업무 단계와 게이트가 같은 맵을 쓴다**

<table header-row="true" fit-page-width="true">
	<tr>
		<td>`action_id`</td>
		<td>화면</td>
		<td>라우트</td>
	</tr>
	<tr>
		<td>`FIN_04_TRANSFER`</td>
		<td>`S-TASK-SLOT`</td>
		<td>`/task/transfer`</td>
	</tr>
	<tr>
		<td>`FIN_05_BILLPAY`</td>
		<td>`S-TASK-SLOT`</td>
		<td>`/task/bill`</td>
	</tr>
	<tr>
		<td>`FIN_06_AUTOPAY`</td>
		<td>`S-TASK-SLOT`</td>
		<td>`/task/autopay`</td>
	</tr>
	<tr>
		<td>`FIN_11_FAVORITE`</td>
		<td>`S-FAVORITE-MANAGE`</td>
		<td>`/settings/favorites`</td>
	</tr>
	<tr>
		<td>`FIN_12_MAIN_ACCOUNT`</td>
		<td>`S-ACCOUNT-LIST`</td>
		<td>`/account/list`</td>
	</tr>
	<tr>
		<td>`FIN_13_CANCEL_RESERVATION`</td>
		<td>`S-RESERVATION-LIST`</td>
		<td>`/reservations`</td>
	</tr>
	<tr>
		<td>`LIFE_01_SCHEDULE`</td>
		<td>`S-SCHEDULE-DETAIL` (신규 모드)</td>
		<td>`/schedules/new`</td>
	</tr>
	<tr>
		<td>`LIFE_04_SCHEDULE_EDIT`</td>
		<td>`S-SCHEDULE-DETAIL`</td>
		<td>`/schedules/:id`</td>
	</tr>
	<tr>
		<td>`SELF_AUTH`</td>
		<td>`S-EXEC-CONFIRM` **(시트)**</td>
		<td>— (라우트 아님)</td>
	</tr>
	<tr>
		<td>`PHONE_VERIFY`</td>
		<td>`S-SMS-VERIFY`</td>
		<td>`/sms-verify`</td>
	</tr>
	<tr>
		<td>`PLACE_SEARCH`</td>
		<td>`S-BRANCH-SELECT`</td>
		<td>`/reservations/draft/branch`</td>
	</tr>
	<tr>
		<td>`CERT_AUTH`</td>
		<td>해커톤에서는 `S-SMS-VERIFY`로 대체</td>
		<td>`/sms-verify`</td>
	</tr>
</table>

**맵에 없는 action이 있는 것이 정상이다.** 필수 필드가 0개인 진입 action(`FIN_01~03` · `FIN_07_REISSUE_APPLY` · `FIN_14_GUIDE`)은 진입 화면 없이 게이트나 실행으로 가고, `feasible = 'N'`인 action(`FIN_07_REISSUE_PICKUP` · `FIN_08~10`)은 애초에 클라이언트로 내려오지 않는다. 이 action들은 결과를 `state`로 받는다.

<callout icon="⚠️" color="yellow_bg">
	**마이크를 열지 말지는 이 맵이 정하지 않는다.** 진입 화면에서 마이크를 열지는 응답의 **`next.data.voice_confirm`**(boolean) 하나로 결정한다 — 레지스트리(`ACTION_MASTER.voice_confirm`)가 단일 출처이고, 서버가 그 값을 그대로 실어 보낸다.
	★ **`kActionRoutes`나 화면 코드에 "일정 화면이면 마이크를 연다" 같은 조건을 하드코딩하지 않는다.** 하드코딩하면 레지스트리를 고쳐도 앱이 따라오지 않아 두 벌이 갈라진다. 현재 `true`인 것은 `LIFE_01_SCHEDULE`·`LIFE_04_SCHEDULE_EDIT` 둘뿐이고 **금융 업무 action은 전부 `false`**이지만, 앱은 그 목록을 알 필요가 없다.
</callout>

**`kind: "state"` — 상태 변화**

<table header-row="true" fit-page-width="true">
	<tr>
		<td>`id`</td>
		<td>화면</td>
		<td>라우트</td>
	</tr>
	<tr>
		<td>`INQUIRY_COMPLETED`</td>
		<td>`S-INQUIRY-RESULT`</td>
		<td>`/inquiry`</td>
	</tr>
	<tr>
		<td>`REAUTH_REQUIRED`</td>
		<td>`S-SENSITIVE-REAUTH`</td>
		<td>(다이얼로그)</td>
	</tr>
	<tr>
		<td>`CHANNEL_SWITCH_SUGGESTED`</td>
		<td>`S-CHANNEL-SWITCH-SUGGEST`</td>
		<td>`/talk/switch`</td>
	</tr>
	<tr>
		<td>`VISIT_REQUIRED`</td>
		<td>`S-VISIT-PACKAGE`</td>
		<td>`/visit-package`</td>
	</tr>
	<tr>
		<td>`RESERVATION_DRAFT_READY`</td>
		<td>`S-RESERVATION-DETAIL`</td>
		<td>`/reservations/draft`</td>
	</tr>
</table>

`next: null`이면 업무가 끝났거나 잡담이다. 화면 유지·복귀는 클라이언트가 정하고, **마이크는 어느 쪽이든 항상 다시 연다.**

```dart
// app/next_handler.dart
void _handleAction(String actionId, Map<String, dynamic> data, TurnContext? ctx) {
  if (actionId == 'SELF_AUTH') {          // 유일한 특례: 전체 화면이 아니라 시트
    _showExecConfirmSheet(data, ctx);
    return;
  }
  // ★ 마이크 개폐는 오직 이 값 — action_id로 판단하지 않는다
  ref.read(voiceSessionProvider).setMicOpen(data['voice_confirm'] == true);

  final route = kActionRoutes[actionId];
  if (route == null) {
    // ★ 모르는 action = 아직 화면이 없는 것. 앱을 멈추지 않는다
    log.w('unmapped action: $actionId');
    ref.read(voiceSessionProvider).listenAgain();
    return;
  }
  router.push(route, extra: ActionArgs(actionId, data, ctx));
}
```

⚠️ **모르는 `id`가 와도 앱을 멈추지 않는다.** 서버가 먼저 배포되는 상황이 리허설 중에 생긴다. 로그만 남기고 대화를 계속한다.

★ **`S-EXEC-CONFIRM`은 시트다.** 사용자는 방금 진입 화면에서 값을 보고 제출을 눌렀다. 화면이 통째로 바뀌면 *"뭔가 잘못됐나"* 신호로 읽힌다. 시트로 올리면 맥락이 유지된 채 서버가 확정한 값(특히 **보낸 뒤 잔액**)과 인증만 얹힌다.

화면별 구성과 액션은 <mention-page url="https://app.notion.com/p/3d421aaa2bcb81a68399c7e6044a9667">4. 유저 플로우 & 화면</mention-page>에 있다.

### 5-5. 음성 계층

**서버는 오디오를 받지 않으므로 "발화를 제대로 알아들었는가"의 판정만 클라이언트로 넘어왔다.**

<table header-row="true" fit-page-width="true">
	<tr>
		<td>클라이언트가 갖는 판정</td>
		<td>내용</td>
	</tr>
	<tr>
		<td>인식 성공 · 실패</td>
		<td>결과가 없거나 **신뢰도 0.5 미만**이면 실패</td>
	</tr>
	<tr>
		<td>재시도 안내</td>
		<td>실패 시 **서버에 요청을 보내지 않고** 그 자리에서 다시 말해 달라고 안내</td>
	</tr>
	<tr>
		<td>터치 입력 전환</td>
		<td>**연속 3회** 실패하면 텍스트 입력 UI 노출</td>
	</tr>
	<tr>
		<td>재시도 횟수 집계</td>
		<td>몇 번 실패했는지 세어 `stt_meta.retry_count`로 보고</td>
	</tr>
</table>

★ **이 값이 개인화 점수의 실시간 신호가 된다.** 서버는 그 값을 그대로 믿는다 — 조작해도 얻을 이득이 없는(오히려 대면으로 전환될 뿐인) 값이라 신뢰해도 무방하다. 반면 **"혼란 표현"은 텍스트를 보고 서버가 판정하므로 클라이언트가 관여하지 않는다.** 즉 **인식 계층은 클라이언트, 이해 계층부터는 서버**다.

**온디바이스 인식 설정**

<table header-row="true" fit-page-width="true">
	<tr>
		<td>파라미터</td>
		<td>값</td>
		<td>이유</td>
	</tr>
	<tr>
		<td>발화 종료 판정</td>
		<td>무음 **2초**</td>
		<td>★ 저속 발화를 끊지 않도록 넉넉히</td>
	</tr>
	<tr>
		<td>신뢰도 하한</td>
		<td>**0.5** 미만이면 인식 실패</td>
		<td>인식기가 신뢰도를 안 주면 결과 유무로만 판정</td>
	</tr>
	<tr>
		<td>인식 실패 → 터치 안내</td>
		<td>**연속 3회**</td>
		<td>`NFR-ACC-01`</td>
	</tr>
	<tr>
		<td>타임아웃으로 세션 종료</td>
		<td>**하지 않는다**</td>
		<td>사용자가 말을 멈춰도 먼저 끊지 않는다</td>
	</tr>
</table>

**재시도 문구 — 클라이언트가 소유하는 몇 안 되는 문구다**

<table header-row="true" fit-page-width="true">
	<tr>
		<td>상황</td>
		<td>문구</td>
	</tr>
	<tr>
		<td>1회 실패</td>
		<td>"잘 못 들었어요. 한 번만 더 말씀해 주시겠어요?"</td>
	</tr>
	<tr>
		<td>2회 연속</td>
		<td>"죄송해요, 조금 천천히 말씀해 주시면 좋겠어요." — ★ **사용자를 탓하지 않고 이쪽이 사과한다**</td>
	</tr>
	<tr>
		<td>3회 연속</td>
		<td>"제가 계속 못 알아듣네요. 화면을 눌러서 알려주셔도 돼요." + **텍스트 입력 UI 노출**</td>
	</tr>
	<tr>
		<td>마이크 권한 거부 · 미지원</td>
		<td>"마이크를 쓸 수 없어서, 화면으로 알려주시면 제가 도와드릴게요." → **텍스트 입력 모드로 진입**</td>
	</tr>
</table>

**폴링 루프 (`voice_session.dart`)**

```
① 마이크 캡처 시작 ("말하기" 탭 또는 이전 턴 종료 후 자동 재개)
② 온디바이스 STT → 무음 2초 → 텍스트 확정
   ├─ 실패 → retryCount++ → 재시도 문구 → ①로  (★ 서버 호출 없음)
   └─ 성공 → ③
③ POST /conversations/messages
     { text: <정규화 전 원문>,
       stt_meta: { confidence, retry_count, input_method } }
   → 202 { session_id, request_id, poll_after_ms }
   ★ 전송 성공 시 retryCount를 0으로 리셋
④ 1.5초 후부터 WaitingIndicator 표시
⑤ GET /conversations/messages/{request_id} 를 poll_after_ms 간격으로 폴링
   ├─ status: processing → 계속 (최대 30초)
   ├─ status: ready      → ⑥
   ├─ status: failed     → message를 그대로 말하고(★HTTP 200이다) ①로 복귀
   └─ 30초 초과          → 폴링 중단 + 재시도 안내
⑥ TTS 재생 (audio_url) + 말풍선 표시
   └─ audio_url == null → ★ 말풍선만. 대화는 계속된다
⑦ NextHandler.handle(envelope) → 화면 전환 또는 ①로 복귀
```

<callout icon="⚠️" color="yellow_bg">
	**놓치기 쉬운 것**
	· `text`는 **정규화 전 원문**이다. 금융 도메인 후처리는 서버 몫이니 **앱에서 숫자를 바꾸지 마라.**
	· `poll_after_ms`는 **서버가 준 값을 쓴다.** 하드코딩하면 리허설에서 못 고친다.
	· `status: "failed"`는 **HTTP 200**이다. 에러 핸들러로 빠지면 안 된다 — 본문의 `message`가 사용자에게 할 말이다.
	· `retry_count` 리셋 시점은 **전송에 성공한 순간**이다. 세션 단위로 계속 누적하면 안 된다.
	· 30초를 넘기면 클라이언트가 **중단**하고 재시도를 안내한다. 무한 폴링 금지.
</callout>

**TTS 재생**

```dart
await player.setAudioSource(
  AudioSource.uri(Uri.parse(baseUrl + audioUrl),
                  headers: { 'Authorization': 'Bearer $accessToken' }),
);
```

⚠️ ★ **`audio_url`이 `Authorization` 헤더를 요구한다.** 대화 내용이 음성으로 담겨 있어 공개 URL로 두지 않기 때문이다. `audio_url: null`(TTS 실패)이든 404(30분 만료)든 재생 실패든, **말풍선만 표시하고 대화를 계속한다. 재생 실패로 대화를 끊지 않는다.**

**`WaitingIndicator` — 침묵이 고장으로 오인되지 않게 하는 장치**

<table header-row="true" fit-page-width="true">
	<tr>
		<td>시점</td>
		<td>동작</td>
	</tr>
	<tr>
		<td>**1.5초 초과**</td>
		<td>문구 없이 **대기 소리 + 애니메이션**</td>
	</tr>
	<tr>
		<td>**5초 초과**</td>
		<td>"조금만 기다려 주세요, 확인하고 있어요."</td>
	</tr>
</table>

★ 1.5초는 **응답 속도 목표가 아니라 피드백 시작 임계값**이다.

**마이크 수명 — 업무 진행 중에는 닫는다**

<table header-row="true" fit-page-width="true">
	<tr>
		<td>상황</td>
		<td>마이크</td>
		<td>이유</td>
	</tr>
	<tr>
		<td>홈 · 턴 종료 후 (`next: null`)</td>
		<td>**열림**</td>
		<td>다음 발화를 받아야 한다. "말하기" 버튼은 끊긴 것을 되살리는 용도다</td>
	</tr>
	<tr>
		<td>잡담 · 조회 결과 표시 중 · 대면 전환 제안</td>
		<td>**열림**</td>
		<td>보면서 이어지는 발화가 흔하다</td>
	</tr>
	<tr>
		<td>**`kind:"action"` 진행 중** (`voice_confirm`이 `false`인 모든 action)</td>
		<td>**닫힘**</td>
		<td>아래 세 가지 이유</td>
	</tr>
	<tr>
		<td>**`voice_confirm` action의 진입 화면** — 일정 등록·수정</td>
		<td>**열림 (예/아니오만)**</td>
		<td>★ 값을 바꾸는 경로가 아니라 **확인 답변만** 받는다. 돈이 걸리지 않고 받는 말이 "응"·"아니"뿐이라 오인식이 값을 바꿀 수 없다</td>
	</tr>
	<tr>
		<td>게이트 시트 · PIN 입력</td>
		<td>**닫힘**</td>
		<td>숫자 낭독은 어깨너머 노출 위험</td>
	</tr>
	<tr>
		<td>"잘 모르겠어요" 버튼 탭 직후</td>
		<td>**열림**</td>
		<td>★ 이 발화는 **필드를 갱신하지 않는다** — 도움 요청으로만 분기</td>
	</tr>
</table>

★ **판단 기준은 화면이 아니라 `next.data.voice_confirm`이다.** 앱은 이 값이 `true`인 action에서만 마이크를 열고, 화면 ID나 `action_id` 목록으로 분기하지 않는다.

업무 중에 닫는 이유 셋: **(1) 오인식 사고 방지** — 화면을 보며 한 혼잣말이 금액을 바꾸는 사고는 돈이 걸린 필드에서 실제 위험이다. **(2) 판정 분기가 사라진다** — 업무 중 발화가 오면 서버가 "필드 갱신인가 / 새 업무인가 / 잡담인가"를 가려야 했는데, 마이크가 닫히면 그 갈래 자체가 없다. **(3) 시연 안정성** — 인식 오작동이 업무 한복판을 망칠 확률이 사라진다.

<callout icon="💡" color="blue_bg">
	**`voice_confirm` 구간에서도 판정 분기는 되살아나지 않는다.** 서버가 이 action을 열 때 붙이는 문구는 **반드시 예/아니오 질문으로 끝나고**(LLM이 아니라 서버 템플릿이 붙인다), 그 구간의 발화는 **확인 답변으로만** 해석된다.
	· **예** → 서버가 현재 `ACTION_PROGRESS.field_values` 그대로 그 자리에서 완료 처리한다. 앱이 `/complete`를 부르지 않고, 응답에서 `context.action_progress_id`가 빠지면 화면을 닫는다.
	· **아니요** → action을 `abandoned` 처리하고 잡담 분기로 돌아간다.
	· **답이 아닌 말** → 필드를 바꾸지도, 새 업무를 열지도 않고 같은 action을 다시 내려보낸다. 이때 감지된 업무 후보는 큐에 넣지 않는다.
	★ **음성으로 값을 바꾸는 경로는 없다.** 값 수정은 화면의 필드 갱신 요청뿐이다.
</callout>

<callout icon="⚠️" color="yellow_bg">
	**값을 채우는 수단이 화면으로 좁아지는 것은 비용이다.** 이 프로젝트의 난이도 스케일에서 말하기(1)는 고르기(3)보다 쉽다. 그 비용을 감수하는 대신 **도움 요청 경로는 반드시 남긴다** — 업무 화면의 **"잘 모르겠어요" 버튼**이 그 역할이다(`POST /actions/{action_progress_id}/help`). **막혔을 때 빠져나갈 길이 없는 것이 훨씬 나쁘다.**
</callout>

**텍스트 입력 모드** — 3회 연속 인식 실패 또는 마이크 사용 불가 시 진입한다. 입력값을 같은 대화 전송 경로로 보내고 `stt_meta.input_method = "text"`, `confidence = null`로 표시한다. ★ **음성으로 돌아가는 경로를 항상 열어둔다 — 텍스트는 대안이지 대체가 아니다.**

### 5-6. API 클라이언트

```dart
abstract class ApiClient {
  Future<AcceptedResponse> sendMessage(String text, SttMeta meta);
  Future<PollResult>       pollMessage(String requestId);
  Future<List<Schedule>>   getSchedules();
  // ... 엔드포인트 48개 전부
}

class DioApiClient  implements ApiClient { /* 실제 호출 */ }
class MockApiClient implements ApiClient { /* test/fixtures의 JSON 반환 */ }

final apiClientProvider = Provider<ApiClient>((ref) =>
    const bool.fromEnvironment('USE_MOCK') ? MockApiClient() : DioApiClient(ref));
```

**dio 인터셉터가 처리할 것** — 앱 전역에서 반복되면 안 되는 것들을 한곳에 모은다.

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
		<td>토큰 갱신 후 **원 요청 자동 재시도 (1회)**</td>
	</tr>
	<tr>
		<td>`401 SESSION_EXPIRED`</td>
		<td>로그인 화면으로 **강제 이동**</td>
	</tr>
	<tr>
		<td>`401 REAUTH_REQUIRED`</td>
		<td>`S-SENSITIVE-REAUTH` 표시 → 성공 후 **원 요청 자동 재시도**</td>
	</tr>
	<tr>
		<td>`401 DEVICE_NOT_REGISTERED`</td>
		<td>로그인 화면으로</td>
	</tr>
</table>

★ **`REAUTH_REQUIRED`를 인터셉터에서 처리하면 조회 화면마다 게이트 분기를 쓰지 않아도 된다.**

<callout icon="⚠️" color="yellow_bg">
	**재인증의 두 경로를 헷갈리지 마라.**
	· **리소스 경로**(직접 조회 호출) → 인터셉터가 처리 → **원 요청 재시도**
	· **대화 경로** → 서버가 `next{kind:"state", id:"REAUTH_REQUIRED"}` 선제 신호 → 인증 성공 후 **원래 발화를 재전송하지 않는다** (서버가 진행중 업무를 들고 있다)
	`NextHandler`가 띄운 재인증인지 인터셉터가 띄운 것인지 구분하는 플래그가 필요하다. **둘을 헷갈리면 같은 요청이 두 번 나간다.**
	그리고 토큰 갱신 후 재시도는 **1회만**. 그래도 실패하면 로그인 화면으로 보낸다.
</callout>

<callout icon="⚠️" color="yellow_bg">
	**에러가 아닌 것을 에러로 다루지 마라.** 잔액 부족 · 한도 초과 · 출금동의 없음 · 수취인 못 찾음은 **HTTP 에러가 아니라 대화 응답으로 온다.** `message`에 이미 사용자용 문구가 들어 있으니 **클라이언트가 분기해서 문구를 만들지 않는다.**
	그리고 **`error.message`는 개발자용이다.** 사용자에게는 클라이언트의 일반 오류 문구를 쓴다 — *"지금은 잘 안 되네요. 잠시 후에 다시 해볼까요?"*
</callout>

**`MockApiClient`가 필요한 이유는 "백엔드를 기다리기 싫어서"보다 두 겹 더 있다.**
1. ★ **대화 경로는 외부 호출에 걸려 있다.** 실 백엔드가 떠 있어도 한 왕복에 몇 초가 걸리고 API 키·요금이 든다. **화면을 스무 번 고쳐보는 작업을 그 위에서 하면 개발 속도가 외부 API 응답 속도에 묶인다.**
2. ★ **`next` 분기를 전부 재현해야 한다.** 대면 전환 제안을 실 백엔드로 띄우려면 **개인화 점수를 일부러 떨어뜨리는** 조작이 필요하다. 목으로는 fixture만 바꾸면 된다.

**목이 흉내내야 하는 것** — 성공 응답만 돌려주는 목은 쓸모가 절반이다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>흉내</td>
		<td>왜</td>
	</tr>
	<tr>
		<td>**폴링 지연** (`processing` 2\~3회 후 `ready`)</td>
		<td>`WaitingIndicator`가 1.5초 후 뜨는 것을 **실제로 볼 수 있어야 한다**</td>
	</tr>
	<tr>
		<td>`status: "failed"`</td>
		<td>**실패해도 HTTP 200**이라는 규약을 화면이 제대로 다루는지</td>
	</tr>
	<tr>
		<td>`401 REAUTH_REQUIRED`</td>
		<td>인터셉터가 재인증을 띄우고 **원 요청을 재시도하는지**</td>
	</tr>
	<tr>
		<td>`401 AUTH_FAILED`</td>
		<td>PIN 재입력이 **횟수 제한 없이** 도는지</td>
	</tr>
	<tr>
		<td>`409 SLOT_UNAVAILABLE`</td>
		<td>예약 확정 실패 후 **초안 재조회 흐름**</td>
	</tr>
	<tr>
		<td>`audio_url: null`</td>
		<td>TTS 실패 시 **말풍선만 뜨고 대화가 이어지는지**</td>
	</tr>
	<tr>
		<td>`next: null`</td>
		<td>화면 유지 · 복귀 규칙</td>
	</tr>
</table>

⚠️ **fixture는 API 명세의 응답 예시를 그대로 복사해서 만든다. 새로 지어내지 않는다** — 지어내면 목과 실제가 갈라져서 통합할 때 **"목에서는 됐는데"**가 된다. **백엔드의 목 어댑터와 정확히 같은 원칙**이다.

### 5-7. 디자인 시스템

**공용 위젯이 먼저다.** 화면 24개 중 상당수가 같은 모양이라, 위젯을 먼저 만들지 않으면 **같은 UI를 스무 번 짜게 된다.**

<table header-row="true" fit-page-width="true">
	<tr>
		<td>위젯</td>
		<td>쓰는 곳</td>
		<td>설명</td>
	</tr>
	<tr>
		<td>**`DisplayList`**</td>
		<td>실행 전 확인 · 예약 상세 · 조회 결과</td>
		<td>★ `[{label, value}]` 배열을 **그대로** 그린다. 정렬·필터·포맷 로직을 절대 넣지 않는다</td>
	</tr>
	<tr>
		<td>`LargeButton`</td>
		<td>거의 전 화면</td>
		<td>큰 글씨 · 높은 터치 타깃</td>
	</tr>
	<tr>
		<td>`ConfirmDialog`</td>
		<td>로그아웃 확인 · 삭제 확인</td>
		<td></td>
	</tr>
	<tr>
		<td>`PinPad`</td>
		<td>PIN 등록 · 민감정보 재인증 · 실행 전 확인</td>
		<td>★ **3곳에서 재사용**</td>
	</tr>
	<tr>
		<td>`WaitingIndicator`</td>
		<td>대화 화면</td>
		<td>1.5초 후 대기 소리 · 애니메이션, 5초 후 문구</td>
	</tr>
	<tr>
		<td>`EmptyState`</td>
		<td>목록 화면 전부</td>
		<td>빈 상태 + **다음 행동 버튼**. 막다른 화면을 만들지 않는다</td>
	</tr>
</table>

⚠️ **금액에 콤마를 찍거나 날짜를 다듬는 코드가 앱에 생기면 음성과 화면이 갈라진다.** TTS가 *"5만원"*이라고 말하는데 화면에 `50000`이 뜨면 안 된다. **서버가 `[{label, value}]`로 순서까지 정해 보내므로 앱은 포맷하지 않고 그리기만 한다 — 순서가 계약이다.**

**접근성은 테마에서 한 번에 정한다.** "별도 설정 없이 기본값으로" 큰 글씨·고대비를 제공해야 하므로 화면마다 폰트 크기를 지정하지 않는다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>항목</td>
		<td>값</td>
	</tr>
	<tr>
		<td>본문 최소</td>
		<td>**18sp**</td>
	</tr>
	<tr>
		<td>버튼 라벨</td>
		<td>**20sp**</td>
	</tr>
	<tr>
		<td>주요 수치 (금액 · 날짜)</td>
		<td>**24sp 이상**</td>
	</tr>
	<tr>
		<td>터치 타깃 최소</td>
		<td>**56dp** (Material 기본 48dp보다 크게)</td>
	</tr>
	<tr>
		<td>명도 대비</td>
		<td>**4.5:1 이상**</td>
	</tr>
	<tr>
		<td>`MediaQuery.textScaler`</td>
		<td>**막지 않는다** — 대신 모든 텍스트에 `maxLines`·`overflow`를 두고 `Column`은 스크롤 가능하게 감싼다</td>
	</tr>
</table>

<callout icon="⚠️" color="yellow_bg">
	**시니어 대상 앱에서 가장 흔한 실패가 "글씨를 키웠더니 버튼 글자가 잘리는 것"이다.** 기기 글꼴 크기를 최대로 놓고 22개 화면을 한 번 훑는 것을 리허설 체크리스트에 넣는다.
</callout>

**화면 유형은 네 가지 패턴으로 수렴한다** — 확인형(제목 → `DisplayList` → 버튼), 목록형(카드 목록 → `EmptyState`), 결과형(요약 한 줄 → 항목별 `DisplayList`), 입력형(안내 → 입력 위젯 → 버튼). ★ **목록에 검색·필터·정렬 UI를 넣지 않는다** — 시니어 대상 UI에서 조작이 많으면 그 자체로 나쁜 화면이고, **정렬은 서버가 이미 해서 준다.**

---

## 6. 튜닝 파라미터 — 모든 수치의 단일 출처

<callout icon="⚠️" color="yellow_bg">
	**이 절이 이 프로젝트 모든 수치의 단일 출처다.** 다른 곳에서는 항목 이름으로만 참조하고 값을 다시 적지 않는다. 값이 여러 곳에 흩어지면 반드시 어긋난다.
	**값의 성격**: 실측이나 사용자 조사 결과가 아니라 **동작하는 시스템을 만들기 위해 정한 초기값**이다. 각 값에 근거를 적어뒀지만 검증된 값은 아니다.
	**코드에 상수를 흩뿌리지 말고 설정 한곳에 모아라** — 리허설에서 어색하면 이 표와 함께 한 번에 고칠 수 있어야 한다. BE는 `application.yml`의 `app.*` 네임스페이스 + `@ConfigurationProperties`, FE는 `lib/core/constants.dart`(단, 서버가 내려주는 값은 서버 것을 우선).
</callout>

### 6-1. 난이도 — 필드 타입과 게이트 두 층

난이도는 **"시니어가 이 동작을 얼마나 부담스러워하는가"**를 재는 `0~10` 스케일이다. 기준이 **기술적 복잡도가 아니라 고령 사용자의 체감 부담**이라 개발 난이도와 순서가 다르다.

난이도가 두 층으로 나뉜다 — **값 하나를 채우는 부담(필드 타입)**과 **동작 자체의 부담(게이트)**.

**필드 타입 난이도** (`ACTION_MASTER.field_schema[].type`)

<table header-row="true" fit-page-width="true">
	<tr>
		<td>분류</td>
		<td>키</td>
		<td>값</td>
		<td>의미 · 근거</td>
		<td>쓰는 곳</td>
	</tr>
	<tr>
		<td>필드 난이도</td>
		<td>`text` `ref` `money` `date` `time` `datetime` `enum` `account_no`</td>
		<td>**1**</td>
		<td>값 하나를 넣는 최소 단위. 난이도 1의 기준점</td>
		<td>BE `channel/rule`</td>
	</tr>
	<tr>
		<td>필드 난이도</td>
		<td>`place`</td>
		<td>**2**</td>
		<td>말한 장소를 확정해야 한다</td>
		<td>BE `channel/rule`</td>
	</tr>
	<tr>
		<td>필드 난이도</td>
		<td>`choice`</td>
		<td>**3**</td>
		<td>목록을 훑고 비교해 고르기 — 시니어에게 가장 부담되는 조작 유형</td>
		<td>BE `channel/rule`</td>
	</tr>
	<tr>
		<td>필드 난이도</td>
		<td>`secret`</td>
		<td>— (게이트에 포함)</td>
		<td>값을 저장하지 않는 인증 입력이라 별도로 세지 않는다</td>
		<td>—</td>
	</tr>
</table>

**게이트 난이도** (`ACTION_MASTER.difficulty_weight`) — 옆에 적힌 기본소요는 같은 테이블의 **`default_duration_sec`**(초)다

<table header-row="true" fit-page-width="true">
	<tr>
		<td>분류</td>
		<td>키</td>
		<td>값 (난이도 / `default_duration_sec`)</td>
		<td>의미 · 근거</td>
		<td>쓰는 곳</td>
	</tr>
	<tr>
		<td>게이트</td>
		<td>`SELF_AUTH`</td>
		<td>**2** / 15초</td>
		<td>PIN·생체는 앱 안에서 끝나고 이미 익숙한 동작</td>
		<td>BE `channel/rule`, `ACTION_MASTER` 시드</td>
	</tr>
	<tr>
		<td>게이트</td>
		<td>`PHONE_VERIFY`</td>
		<td>**5** / 60초</td>
		<td>**앱을 벗어났다 돌아와야 한다**(앱 전환 + 숫자 전사). 체감 난이도 최상위</td>
		<td>BE `channel/rule`, `ACTION_MASTER` 시드</td>
	</tr>
	<tr>
		<td>게이트</td>
		<td>`E_SIGNATURE`</td>
		<td>**7** / 40초</td>
		<td>터치 전자서명. 이음 미구현이라 참고값</td>
		<td>`ACTION_MASTER` 시드</td>
	</tr>
	<tr>
		<td>게이트</td>
		<td>`CERT_AUTH`</td>
		<td>**8** / 120초</td>
		<td>외부 인증 앱 연동. 미구현 — 해커톤은 `PHONE_VERIFY`로 대체</td>
		<td>`ACTION_MASTER` 시드</td>
	</tr>
	<tr>
		<td>게이트</td>
		<td>`VIDEO_CALL`</td>
		<td>**9** / 180초</td>
		<td>화상 응대. 이음 미구현</td>
		<td>`ACTION_MASTER` 시드</td>
	</tr>
	<tr>
		<td>게이트</td>
		<td>`PLACE_SEARCH`</td>
		<td>**0** / 45초</td>
		<td>⚠️ 게이트이면서 필드가 `choice` 하나다 — **난이도는 필드 쪽 3만 센다.** 이중 계산 방지</td>
		<td>BE `channel/rule`</td>
	</tr>
	<tr>
		<td>게이트</td>
		<td>`family: TASK_STEP`인 action 전부</td>
		<td>**0**</td>
		<td>부담은 필드에서 나온다</td>
		<td>BE `channel/rule`</td>
	</tr>
</table>

**업무별 전체 난이도** — 공식: `Σ(필수 필드 개수) + Σ(필수 필드 타입 난이도) + Σ(게이트 난이도)`

★ **`domain = 'FIN'`인 업무만 계산 대상이다.** 생활 일정(LIFE) 업무는 채널 판정도 점수 계산도 하지 않으므로 이 표에 없다.
★ **선택 필드는 세지 않는다** — 안 채워도 진행되는 값이 부담으로 잡히면 안 된다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>업무</td>
		<td>필수 필드</td>
		<td>게이트</td>
		<td>전체 난이도</td>
	</tr>
	<tr>
		<td>`FIN-01~03` 조회</td>
		<td>`ref` 0\~1개 (대표계좌 지정 시 생략)</td>
		<td>사전 게이트만</td>
		<td>**0 또는 2**</td>
	</tr>
	<tr>
		<td>`FIN-04` 송금</td>
		<td>`ref` + `money`</td>
		<td>`SELF_AUTH`</td>
		<td>2 + (1+1) + 2 = **6**</td>
	</tr>
	<tr>
		<td>`FIN-05` 공과금 납부</td>
		<td>`ref` + `money`</td>
		<td>`SELF_AUTH`</td>
		<td>**6**</td>
	</tr>
	<tr>
		<td>`FIN-06` 자동이체</td>
		<td>`ref` + `money` + `enum`</td>
		<td>`SELF_AUTH`</td>
		<td>3 + (1+1+1) + 2 = **8**</td>
	</tr>
	<tr>
		<td>`FIN-07` 통장 재발급 (1단계)</td>
		<td>없음</td>
		<td>`SELF_AUTH`</td>
		<td>0 + 0 + 2 = **2**</td>
	</tr>
	<tr>
		<td>`FIN-11` 즐겨찾기</td>
		<td>`text` + `account_no`</td>
		<td>없음</td>
		<td>2 + (1+1) = **4**</td>
	</tr>
	<tr>
		<td>`FIN-12` 대표계좌</td>
		<td>`ref`</td>
		<td>없음</td>
		<td>**2**</td>
	</tr>
	<tr>
		<td>`FIN-13` 예약 취소</td>
		<td>`ref`</td>
		<td>없음</td>
		<td>**2**</td>
	</tr>
</table>

### 6-2. 방문 소요시간 · 예약 슬롯 구성

6-1절의 `default_duration_sec`이 **앱 안 조작 시간(초)**인 반면, 이건 **지점에서 실제로 걸리는 시간(분)**이다 — 예약 슬롯 몇 칸을 잡을지 계산에 쓴다. 단위가 다르므로 두 값을 같은 컬럼에 담지 않는다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>분류</td>
		<td>키</td>
		<td>값</td>
		<td>의미</td>
		<td>쓰는 곳</td>
	</tr>
	<tr>
		<td>대면 소요</td>
		<td>`FIN-07` 단계2 — 통장 실물 수령</td>
		<td>10분 / **1칸**</td>
		<td>예약 슬롯 점유량</td>
		<td>BE `visit`</td>
	</tr>
	<tr>
		<td>대면 소요</td>
		<td>`FIN-08` — 예금만기 · 상속신탁 상담</td>
		<td>30분 / **1칸**</td>
		<td>같음</td>
		<td>BE `visit`</td>
	</tr>
	<tr>
		<td>대면 소요</td>
		<td>`FIN-09` — 대출 상담</td>
		<td>45분 / **2칸**</td>
		<td>★ 유일하게 2칸을 연속으로 잡아야 하는 업무</td>
		<td>BE `visit`</td>
	</tr>
	<tr>
		<td>대면 소요</td>
		<td>`FIN-10` — 신규 보험 가입 상담</td>
		<td>30분 / **1칸**</td>
		<td>같음</td>
		<td>BE `visit`</td>
	</tr>
	<tr>
		<td>슬롯 구성</td>
		<td>`slot_unit_minutes`</td>
		<td>**30**</td>
		<td>슬롯 한 칸의 길이</td>
		<td>BE `visit` 시드 · 생성 배치</td>
	</tr>
	<tr>
		<td>슬롯 구성</td>
		<td>`capacity_per_slot`</td>
		<td>**2**</td>
		<td>같은 시간대에 받을 수 있는 인원</td>
		<td>BE `visit`</td>
	</tr>
	<tr>
		<td>슬롯 구성</td>
		<td>영업 요일 · 시간</td>
		<td>**월\~금 09:00\~16:00** (점심 12:00\~13:00 제외)</td>
		<td>하루 **12칸**</td>
		<td>BE `visit` 시드</td>
	</tr>
	<tr>
		<td>슬롯 구성</td>
		<td>슬롯 사전 생성 범위</td>
		<td>배치가 매일 새벽 **향후 4주치**</td>
		<td>수기로 넣지 않는다</td>
		<td>BE `visit` 배치</td>
	</tr>
</table>

### 6-3. 개인화 점수 (CHN-02)

```
score = 30(기본) + 정적프로필(0~70) + 실시간신호(감점) − 업무난이도 × 1.5
        → 0~100 으로 clamp
임계값 55 :  score ≥ 55 → 비대면 계속 / score < 55 → 대면 전환 제안
```

<table header-row="true" fit-page-width="true">
	<tr>
		<td>분류</td>
		<td>키</td>
		<td>값</td>
		<td>의미 · 근거</td>
		<td>쓰는 곳</td>
	</tr>
	<tr>
		<td>기준</td>
		<td>기본점수</td>
		<td>**+30**</td>
		<td>신규 사용자가 0점에서 시작해 첫 업무부터 대면으로 밀려나는 것을 막는 하한</td>
		<td>BE `channel/rule`</td>
	</tr>
	<tr>
		<td>기준</td>
		<td>임계값</td>
		<td>**55**</td>
		<td>미만이면 대면 전환 제안. ★ 조용히 전환하지 않는다</td>
		<td>BE `channel/rule`</td>
	</tr>
	<tr>
		<td>정적 프로필</td>
		<td>과거 업무유형별 성공률</td>
		<td>`0~30` = `success_rate × 30`, **이력 없으면 22**</td>
		<td>"처음이라 데이터가 없다"가 "못한다"로 해석되지 않게</td>
		<td>BE `channel/rule`</td>
	</tr>
	<tr>
		<td>정적 프로필</td>
		<td>누적 이용 숙련도</td>
		<td>`0~30` = 가입 경과일(30일 이상=8) + 총 완료 업무(20건 이상=12) + 최근 30일 빈도(10회 이상=10), 각각 비례 배분</td>
		<td>실제로 앱을 쓰고 있는가</td>
		<td>BE `channel/rule`</td>
	</tr>
	<tr>
		<td>정적 프로필</td>
		<td>최근 보호자 개입 이력</td>
		<td>`0~10` = 최근 30일 0회=10 / 1회=5 / 2회 이상=0</td>
		<td>⚠️ **해커톤에서는 항상 만점 10 고정**</td>
		<td>BE `channel/rule`</td>
	</tr>
	<tr>
		<td>실시간 신호</td>
		<td>재시도 · 재확인 1회</td>
		<td>**−6**</td>
		<td>판정 주체는 **클라이언트** (`stt_meta.retry_count`)</td>
		<td>BE `channel/rule`</td>
	</tr>
	<tr>
		<td>실시간 신호</td>
		<td>혼란 표현 1회</td>
		<td>**−8**</td>
		<td>*"모르겠어"*, *"이게 뭐야"* 등. 판정 주체는 **서버**(텍스트 판정)</td>
		<td>BE `channel/rule`</td>
	</tr>
	<tr>
		<td>실시간 신호</td>
		<td>도움 요청 1회</td>
		<td>**−8**</td>
		<td>발화든 "잘 모르겠어요" 버튼이든 동일하게 감점</td>
		<td>BE `channel/rule`</td>
	</tr>
	<tr>
		<td>계수</td>
		<td>업무 난이도 계수</td>
		<td>**× 1.5**</td>
		<td>송금(난이도 6)이면 −9</td>
		<td>BE `channel/rule`</td>
	</tr>
</table>

<callout icon="⚠️" color="yellow_bg">
	**보호자 개입 요인은 해커톤에서 항상 만점(10)이다.** 보호자 기능이 스트레치 티어라 그 로그에 데이터가 쌓일 경로 자체가 없다. 요인을 빼면 만점이 90이 되어 다른 배점을 전부 다시 잡아야 하므로 **"개입 없음 = 10점"으로 고정**해 구조만 유지한다.
	발표에서 점수 요인을 나열할 때 이 항목을 언급하면 *"그 데이터는 어디서 오냐"*는 질문을 받는다 — 언급하지 않거나 **"실 서비스 확장 요인"**으로만 소개한다.
</callout>

**검산 — 구현 후 반드시 이 값이 나와야 한다**

<table header-row="true" fit-page-width="true">
	<tr>
		<td>페르소나</td>
		<td>기본</td>
		<td>정적</td>
		<td>난이도(송금)</td>
		<td>시작 점수</td>
		<td>+재시도 1</td>
		<td>+혼란 1</td>
	</tr>
	<tr>
		<td>A 익숙</td>
		<td>30</td>
		<td>27+28+10 = 65</td>
		<td>−9</td>
		<td>**86**</td>
		<td>80</td>
		<td>72 (계속)</td>
	</tr>
	<tr>
		<td>B 보통</td>
		<td>30</td>
		<td>18+12+10 = 40</td>
		<td>−9</td>
		<td>**61**</td>
		<td>55</td>
		<td>**47 → 전환 제안**</td>
	</tr>
	<tr>
		<td>C 처음</td>
		<td>30</td>
		<td>22+5+10 = 37</td>
		<td>−9</td>
		<td>**58**</td>
		<td>**52 → 전환 제안**</td>
		<td>44</td>
	</tr>
</table>

판정 규칙의 전체 구조는 <mention-page url="https://app.notion.com/p/3d421aaa2bcb814eabbdc91b315ccb5d">3. 정책 (인증·확인·대화 안전)</mention-page>와 <mention-page url="https://app.notion.com/p/3d421aaa2bcb81a68399c7e6044a9667">4. 유저 플로우 & 화면</mention-page>에 있다.

### 6-4. 방문 최적화 임계값 (VISIT-03)

<table header-row="true" fit-page-width="true">
	<tr>
		<td>분류</td>
		<td>키</td>
		<td>값</td>
		<td>의미 · 근거</td>
		<td>쓰는 곳</td>
	</tr>
	<tr>
		<td>시간</td>
		<td>"같은 날"의 기준</td>
		<td>당일 00:00\~23:59 **+ 두 방문 시각 간격 4시간 이내**</td>
		<td>자정 기준만 쓰면 "오전 9시 병원, 오후 5시 은행"도 묶여 "가는 길에"라는 명분이 사라진다</td>
		<td>BE `visit`</td>
	</tr>
	<tr>
		<td>거리</td>
		<td>"가까운 지점" 거리 임계값</td>
		<td>다른 일정 장소로부터 **반경 1.5km**</td>
		<td>도보·짧은 이동으로 이어붙일 수 있는 범위</td>
		<td>BE `visit`</td>
	</tr>
	<tr>
		<td>제안</td>
		<td>제안 조건</td>
		<td>후보 지점이 **현재 초안 지점보다 가까울 때만**</td>
		<td>더 나아지지 않는 변경은 제안하지 않는다</td>
		<td>BE `visit`</td>
	</tr>
	<tr>
		<td>시각 추정</td>
		<td>"해당일 마지막 가용 슬롯"</td>
		<td>영업 종료 **30분 전까지**의 슬롯 중 가장 늦은 것 (16:00 마감이면 15:30 시작 슬롯)</td>
		<td>마감 직전 슬롯은 실제 처리가 어려울 수 있다</td>
		<td>BE `visit`</td>
	</tr>
	<tr>
		<td>정렬</td>
		<td>후보가 여러 개일 때 "최선"</td>
		<td>① 거리 가까운 순 → ② 시각 간격 짧은 순 → ③ 지점 ID 오름차순</td>
		<td>거리가 "가는 길에"의 본질이므로 1순위</td>
		<td>BE `visit`</td>
	</tr>
	<tr>
		<td>계산</td>
		<td>거리 계산 방식</td>
		<td>**Haversine 직선거리**</td>
		<td>해커톤 범위. 실 서비스는 이동시간 기반으로 교체</td>
		<td>BE `visit`</td>
	</tr>
</table>

### 6-5. 세션 · 성능 · 타임아웃 (FE·BE 둘 다 본다)

<table header-row="true" fit-page-width="true">
	<tr>
		<td>분류</td>
		<td>키</td>
		<td>값</td>
		<td>의미 · 근거</td>
		<td>쓰는 곳</td>
	</tr>
	<tr>
		<td>세션</td>
		<td>세션 유휴 TTL</td>
		<td>**30분**</td>
		<td>초과 시 세션 종료, 대기 큐 폐기. 이내면 앱을 껐다 켜도 큐가 이어진다</td>
		<td>BE</td>
	</tr>
	<tr>
		<td>폴링</td>
		<td>응답 폴링 주기</td>
		<td>**500ms**</td>
		<td>서버가 `poll_after_ms`로 내려보낸다 → **FE는 서버 값을 쓴다**</td>
		<td>양쪽</td>
	</tr>
	<tr>
		<td>폴링</td>
		<td>폴링 최대 대기</td>
		<td>**30초**</td>
		<td>초과 시 클라이언트가 중단하고 재시도 안내. 무한 폴링 금지</td>
		<td>FE</td>
	</tr>
	<tr>
		<td>피드백</td>
		<td>대기 피드백 시작</td>
		<td>**1.5초**</td>
		<td>침묵이 고장으로 읽히기 전에 반응. ★ **응답 속도 목표가 아니라 피드백 시작 임계값**</td>
		<td>FE</td>
	</tr>
	<tr>
		<td>피드백</td>
		<td>대기 문구 노출</td>
		<td>**5초**</td>
		<td>"조금만 기다려 주세요, 확인하고 있어요."</td>
		<td>FE</td>
	</tr>
	<tr>
		<td>STT</td>
		<td>발화 종료 판정</td>
		<td>무음 **2초**</td>
		<td>저속 발화를 끊지 않도록 넉넉히</td>
		<td>FE</td>
	</tr>
	<tr>
		<td>STT</td>
		<td>신뢰도 하한</td>
		<td>**0.5** 미만이면 인식 실패</td>
		<td>인식기가 신뢰도를 안 주면 결과 유무로만 판정</td>
		<td>FE</td>
	</tr>
	<tr>
		<td>STT</td>
		<td>인식 실패 → 터치 입력 안내</td>
		<td>**연속 3회**</td>
		<td>`NFR-ACC-01`. 판정 주체는 클라이언트</td>
		<td>FE</td>
	</tr>
	<tr>
		<td>LLM</td>
		<td>LLM 타임아웃</td>
		<td>**8초**</td>
		<td>턴당 1회 호출. 실패 시 잡담 분기로 폴백</td>
		<td>BE</td>
	</tr>
	<tr>
		<td>LLM</td>
		<td>LLM 재시도</td>
		<td>**1회**</td>
		<td>라이브러리 retry 설정으로. 코드에 루프를 넣지 않는다</td>
		<td>BE</td>
	</tr>
	<tr>
		<td>LLM</td>
		<td>의도 후보 `confidence` 임계값</td>
		<td>**0.7**</td>
		<td>이상이면 확정적 발화, 미만이면 막연한 발화로 되물음. ★ **폐기 기준이 아니다**</td>
		<td>BE</td>
	</tr>
	<tr>
		<td>LLM</td>
		<td>LLM에 넣는 최근 대화</td>
		<td>**3턴**</td>
		<td>나중에 다시 쓰이는 정보는 DB에서 조회되므로 길 필요가 없다</td>
		<td>BE</td>
	</tr>
	<tr>
		<td>TTS</td>
		<td>TTS 타임아웃</td>
		<td>**5초**</td>
		<td>실패 시 `audio_url: null`, 대화는 계속</td>
		<td>BE</td>
	</tr>
	<tr>
		<td>TTS</td>
		<td>출력 포맷</td>
		<td>**MP3**</td>
		<td>WAV도 지원하나 전송량 때문에 MP3</td>
		<td>BE</td>
	</tr>
	<tr>
		<td>TTS</td>
		<td>말하기 속도</td>
		<td>**기본보다 느리게** (실값 🔲 리허설)</td>
		<td>`NFR-ACC-01`이 겨냥한 사용자층</td>
		<td>BE</td>
	</tr>
	<tr>
		<td>TTS</td>
		<td>오디오 파일 수명</td>
		<td>**30분**</td>
		<td>세션 TTL과 동일. 만료 시 404 → 말풍선만</td>
		<td>BE</td>
	</tr>
	<tr>
		<td>SMS</td>
		<td>발송 타임아웃</td>
		<td>**5초**</td>
		<td>동기 호출. 실패 시 재시도 없이 즉시 안내</td>
		<td>BE</td>
	</tr>
</table>

> **서버 STT 타임아웃 항목은 없다** — 인식은 기기에서 끝나고 서버는 텍스트부터 받는다. 그만큼 지연 예산이 LLM + TTS 두 호출에만 쓰인다.

### 6-6. 인증 · 세션

<table header-row="true" fit-page-width="true">
	<tr>
		<td>분류</td>
		<td>키</td>
		<td>값</td>
		<td>의미</td>
		<td>쓰는 곳</td>
	</tr>
	<tr>
		<td>토큰</td>
		<td>Access Token 유효기간</td>
		<td>**30분**</td>
		<td>만료 시 인터셉터가 갱신 후 원 요청 재시도</td>
		<td>양쪽</td>
	</tr>
	<tr>
		<td>토큰</td>
		<td>Refresh Token 유효기간</td>
		<td>**14일**</td>
		<td>앱 로그인 세션. 출금동의 유효기간과는 별개</td>
		<td>양쪽</td>
	</tr>
	<tr>
		<td>게이트</td>
		<td>민감정보 접근 게이트</td>
		<td>**5분**</td>
		<td>마지막 인증 후 5분 경과 시 조회 전 재인증</td>
		<td>BE</td>
	</tr>
	<tr>
		<td>SMS</td>
		<td>인증번호 유효시간</td>
		<td>**3분** (180초)</td>
		<td>서버가 코드를 만들고 보관하고 비교한다</td>
		<td>BE</td>
	</tr>
	<tr>
		<td>SMS</td>
		<td>재발송 대기</td>
		<td>**30초** (`resend_after_sec`)</td>
		<td></td>
		<td>양쪽</td>
	</tr>
	<tr>
		<td>생체</td>
		<td>challenge 유효시간</td>
		<td>**60초**</td>
		<td></td>
		<td>양쪽</td>
	</tr>
	<tr>
		<td>인증</td>
		<td>`ticket` 유효시간</td>
		<td>**300초**</td>
		<td></td>
		<td>BE</td>
	</tr>
	<tr>
		<td>재시도</td>
		<td>SMS 인증번호 재입력</td>
		<td>**제한 없음**</td>
		<td>`NFR-ACC-01`</td>
		<td>양쪽</td>
	</tr>
	<tr>
		<td>재시도</td>
		<td>**PIN 오입력 재시도**</td>
		<td>**제한 없음 — 잠금 정책을 두지 않는다**</td>
		<td>아래 근거</td>
		<td>양쪽</td>
	</tr>
</table>

<callout icon="💡" color="blue_bg">
	**PIN 잠금을 두지 않는다.** 실 서비스라면 성립하지 않는 선택이지만 해커톤 프로토타입에서는 (a) 계좌·거래가 전부 목데이터라 실제 자산 위험이 없고, (b) 잠금·해제·복구 흐름을 만들면 화면과 상태가 늘어 데모 대비 비용이 크며, (c) **시연 도중 잠기면 데모가 중단된다.**
	결과적으로 **모든 인증 재시도가 `NFR-ACC-01`(제한 없음)로 일관되게 정리되고, 접근성 원칙에 예외를 둘 필요가 없어졌다.** 실 서비스 전환 시 반드시 다시 넣어야 할 항목이다.
</callout>

### 6-7. 알림

<table header-row="true" fit-page-width="true">
	<tr>
		<td>분류</td>
		<td>키</td>
		<td>값</td>
		<td>의미</td>
		<td>쓰는 곳</td>
	</tr>
	<tr>
		<td>알림</td>
		<td>발송 수단</td>
		<td>**FCM 푸시**</td>
		<td>보호자 문자 알림과는 별개 채널. 발송 대상 토큰은 **`DEVICE.fcm_token`**에서 읽고, `POST /devices/fcm-token`이 그 값을 갱신한다</td>
		<td>BE `schedule/notify`</td>
	</tr>
	<tr>
		<td>알림</td>
		<td>금융 일정 (연금·카드값·공과금·만기·상환·보험료)</td>
		<td>**1일 전 09:00** + **당일 09:00**</td>
		<td>돈이 나가거나 들어오는 날은 하루 전에 미리</td>
		<td>BE `schedule/notify`</td>
	</tr>
	<tr>
		<td>알림</td>
		<td>개인 일정 (병원·생일·경조사)</td>
		<td>**당일 09:00**, 시각이 등록돼 있으면 **1시간 전** 추가</td>
		<td>시각이 없으면 아침 한 번만</td>
		<td>BE `schedule/notify`</td>
	</tr>
	<tr>
		<td>알림</td>
		<td>알림 탭 시 이동</td>
		<td>일정 상세 (`/schedules/:id`)</td>
		<td>딥링크 `schedule_reminder`</td>
		<td>FE</td>
	</tr>
	<tr>
		<td>알림</td>
		<td>거래 결과 확정 통보</td>
		<td>홈 (`/`)</td>
		<td>딥링크 `transfer_resolved`. `unknown`이 확정됐을 때만</td>
		<td>FE</td>
	</tr>
	<tr>
		<td>알림</td>
		<td>중복 발송 방지</td>
		<td>`SCHEDULE_NOTIFICATION` 발송 이력 row로 확인</td>
		<td></td>
		<td>BE</td>
	</tr>
</table>

### 6-8. 거래 한도 · 실행 타임아웃

<table header-row="true" fit-page-width="true">
	<tr>
		<td>분류</td>
		<td>키</td>
		<td>값</td>
		<td>의미 · 근거</td>
		<td>쓰는 곳</td>
	</tr>
	<tr>
		<td>한도</td>
		<td>1회 이체 한도</td>
		<td>**1,000,000원**</td>
		<td>시니어 일상 송금 범위를 넉넉히 덮으면서 오인식으로 큰 금액이 나가는 것을 막는 선</td>
		<td>BE `finance/transfer`</td>
	</tr>
	<tr>
		<td>한도</td>
		<td>1일 이체 한도</td>
		<td>**3,000,000원**</td>
		<td>1회 한도의 3배</td>
		<td>BE `finance/transfer`</td>
	</tr>
	<tr>
		<td>한도</td>
		<td>이체 수수료</td>
		<td>**0원**</td>
		<td>해커톤 목데이터에서는 잔액 계산에 반영하지 않는다</td>
		<td>BE `finance/transfer`</td>
	</tr>
	<tr>
		<td>타임아웃</td>
		<td>출금이체 호출 타임아웃</td>
		<td>**10초**</td>
		<td>초과 시 `unknown` — ★ **실패로 간주하지 않는다**</td>
		<td>BE `finance/adapter`</td>
	</tr>
	<tr>
		<td>타임아웃</td>
		<td>`unknown` 즉시 재조회</td>
		<td>**1회 (5초 후)**</td>
		<td>거래내역조회로 성공 여부 확정 시도</td>
		<td>BE `finance/transfer`</td>
	</tr>
	<tr>
		<td>타임아웃</td>
		<td>계좌실명조회 타임아웃</td>
		<td>**5초**</td>
		<td>실패 시 수취인 확정 단계에서 되묻기</td>
		<td>BE `finance/transfer`</td>
	</tr>
</table>

### 6-9. 접근성 · 레이아웃 (FE 전용)

<table header-row="true" fit-page-width="true">
	<tr>
		<td>분류</td>
		<td>키</td>
		<td>값</td>
		<td>의미</td>
		<td>쓰는 곳</td>
	</tr>
	<tr>
		<td>타이포</td>
		<td>본문 최소</td>
		<td>**18sp**</td>
		<td>`ThemeData`에서 한 번에 정한다</td>
		<td>FE `app/theme.dart`</td>
	</tr>
	<tr>
		<td>타이포</td>
		<td>버튼 라벨</td>
		<td>**20sp**</td>
		<td>같음</td>
		<td>FE `app/theme.dart`</td>
	</tr>
	<tr>
		<td>타이포</td>
		<td>주요 수치 (금액 · 날짜)</td>
		<td>**24sp 이상**</td>
		<td>같음</td>
		<td>FE `app/theme.dart`</td>
	</tr>
	<tr>
		<td>터치</td>
		<td>터치 타깃 최소</td>
		<td>**56dp**</td>
		<td>Material 기본 48dp보다 크게</td>
		<td>FE `app/theme.dart`</td>
	</tr>
	<tr>
		<td>대비</td>
		<td>명도 대비</td>
		<td>**4.5:1 이상**</td>
		<td></td>
		<td>FE `app/theme.dart`</td>
	</tr>
	<tr>
		<td>확대</td>
		<td>`MediaQuery.textScaler`</td>
		<td>**막지 않는다**</td>
		<td>대신 모든 텍스트에 `maxLines`·`overflow`, `Column`은 스크롤 가능하게</td>
		<td>FE 전 화면</td>
	</tr>
</table>

### 6-10. 값을 고칠 때 함께 확인할 곳

<table header-row="true" fit-page-width="true">
	<tr>
		<td>고친 값</td>
		<td>영향받는 것</td>
	</tr>
	<tr>
		<td>필드·게이트 난이도</td>
		<td>업무별 전체 난이도 → **개인화 점수 시작값 → 페르소나 검산표**</td>
	</tr>
	<tr>
		<td>개인화 점수 가중치 · 임계값</td>
		<td>**시나리오 3-B가 성립하는지** (페르소나 B가 2\~3턴 안에 47점)</td>
	</tr>
	<tr>
		<td>페르소나 시드 값</td>
		<td>같음</td>
	</tr>
	<tr>
		<td>방문 최적화 임계값</td>
		<td>**시나리오 5가 성립하는지** (병원 좌표가 B지점 반경 1.5km 내)</td>
	</tr>
	<tr>
		<td>세션 TTL · 폴링</td>
		<td>FE 폴링 루프, 방문 패키지 화면의 초안 대기</td>
	</tr>
	<tr>
		<td>인증 값</td>
		<td>로그인 흐름 전체</td>
	</tr>
	<tr>
		<td>슬롯 구성</td>
		<td>예약 가능 여부 판정, 슬롯 생성 배치</td>
	</tr>
</table>

---

## 7. 시드 데이터

<callout icon="⚠️" color="yellow_bg">
	**시드는 Flyway 마이그레이션에 포함한다.** `docker compose down -v` 후 다시 띄우면 **데모가 그대로 복구돼야 한다.** 별도 스크립트를 손으로 돌리는 방식은 **리허설 중에 반드시 사고가 난다.**
	**분량 원칙**: 데모 시나리오 5개를 돌리는 데 필요한 **최소한만** 넣는다. 목데이터가 많으면 화면이 지저분해지고, **시니어 대상 UI에서 목록이 길면 그 자체로 나쁜 데모가 된다.**
</callout>

**소유권**: 마스터(업무유형·단계·지점·슬롯)와 페르소나는 **레인 B**, 금융 목데이터(계좌·거래·카드·보험)는 **레인 C**, `ACTION_MASTER`는 **레인 A**. 파일도 레인별로 나눈다.

### 7-1. `ACTION_MASTER` — LLM 카탈로그가 여기서 생성된다

**게이트 6행 + 업무 단계 17행**으로 구성한다. 업무 단계 17행은 **업무유형 16종의 진입 action 16행 + `FIN_07_REISSUE_PICKUP`**(통장 재발급 2단계)이다. 각 행이 갖는 값은 6-1절 표가 단일 출처다 — 난이도 가중치(`difficulty_weight`), 기본 소요시간(`default_duration_sec`), 충족 가능 여부(`feasible`), `field_schema`, `failure_mode`, 그리고 마이크 규칙인 `voice_confirm`.

**업무 단계 17행**

<table header-row="true" fit-page-width="true">
	<tr>
		<td>`action_id`</td>
		<td>업무 / 단계</td>
		<td>필수 필드</td>
		<td>게이트</td>
		<td>`feasible`</td>
		<td>카탈로그</td>
	</tr>
	<tr>
		<td>`FIN_01_INQUIRY_ACCOUNT`</td>
		<td>계좌 조회</td>
		<td>0개 (`ref`는 선택)</td>
		<td>민감정보 게이트 (`SELF_AUTH`)</td>
		<td>Y</td>
		<td>포함</td>
	</tr>
	<tr>
		<td>`FIN_02_INQUIRY_CARD`</td>
		<td>카드 이용내역 조회</td>
		<td>0개</td>
		<td>민감정보 게이트 (`SELF_AUTH`)</td>
		<td>Y</td>
		<td>포함</td>
	</tr>
	<tr>
		<td>`FIN_03_INQUIRY_INSURANCE`</td>
		<td>보험 가입현황 조회</td>
		<td>0개</td>
		<td>민감정보 게이트 (`SELF_AUTH`)</td>
		<td>Y</td>
		<td>포함</td>
	</tr>
	<tr>
		<td>`FIN_04_TRANSFER`</td>
		<td>송금</td>
		<td>`recipient` `amount`</td>
		<td>`SELF_AUTH`</td>
		<td>Y</td>
		<td>포함</td>
	</tr>
	<tr>
		<td>`FIN_05_BILLPAY`</td>
		<td>공과금 납부</td>
		<td>`payee` `amount`</td>
		<td>`SELF_AUTH`</td>
		<td>Y</td>
		<td>포함</td>
	</tr>
	<tr>
		<td>`FIN_06_AUTOPAY`</td>
		<td>자동이체 등록 · 변경 · 해지</td>
		<td>`payee` `amount` `cycle`</td>
		<td>`SELF_AUTH`</td>
		<td>Y</td>
		<td>포함</td>
	</tr>
	<tr>
		<td>`FIN_07_REISSUE_APPLY`</td>
		<td>**통장 재발급 단계1** — 신청</td>
		<td>0개</td>
		<td>`SELF_AUTH`</td>
		<td>Y</td>
		<td>포함</td>
	</tr>
	<tr>
		<td>`FIN_07_REISSUE_PICKUP`</td>
		<td>**통장 재발급 단계2** — 실물 수령</td>
		<td>0개</td>
		<td>없음</td>
		<td>**N**</td>
		<td>**제외** (`step_order = 2`)</td>
	</tr>
	<tr>
		<td>`FIN_08_CONSULT_DEPOSIT`</td>
		<td>예금 만기 · 상속/신탁 상담 예약</td>
		<td>0개 (선택 필드만)</td>
		<td>없음</td>
		<td>**N**</td>
		<td>포함</td>
	</tr>
	<tr>
		<td>`FIN_09_CONSULT_LOAN`</td>
		<td>대출 상담 예약</td>
		<td>0개 (선택 필드만)</td>
		<td>없음</td>
		<td>**N**</td>
		<td>포함</td>
	</tr>
	<tr>
		<td>`FIN_10_CONSULT_INSURANCE`</td>
		<td>신규 보험 가입 상담 예약</td>
		<td>0개 (선택 필드만)</td>
		<td>없음</td>
		<td>**N**</td>
		<td>포함</td>
	</tr>
	<tr>
		<td>`FIN_11_FAVORITE`</td>
		<td>즐겨찾는 수취인 등록 · 관리</td>
		<td>`alias` `account_number`</td>
		<td>없음</td>
		<td>Y</td>
		<td>포함</td>
	</tr>
	<tr>
		<td>`FIN_12_MAIN_ACCOUNT`</td>
		<td>대표 계좌 등록 · 변경</td>
		<td>`account`</td>
		<td>없음</td>
		<td>Y</td>
		<td>포함</td>
	</tr>
	<tr>
		<td>`FIN_13_CANCEL_RESERVATION`</td>
		<td>대면 업무 예약 취소</td>
		<td>`reservation`</td>
		<td>없음</td>
		<td>Y</td>
		<td>포함</td>
	</tr>
	<tr>
		<td>`FIN_14_GUIDE`</td>
		<td>금융 업무 안내</td>
		<td>0개 (`topic`은 선택)</td>
		<td>없음</td>
		<td>Y</td>
		<td>포함</td>
	</tr>
	<tr>
		<td>`LIFE_01_SCHEDULE`</td>
		<td>생활 일정 등록 — **`voice_confirm = true`**</td>
		<td>`title` `date`</td>
		<td>없음</td>
		<td>Y</td>
		<td>포함</td>
	</tr>
	<tr>
		<td>`LIFE_04_SCHEDULE_EDIT`</td>
		<td>생활 일정 수정 · 삭제 — **`voice_confirm = true`**</td>
		<td>`schedule`</td>
		<td>없음</td>
		<td>Y</td>
		<td>포함</td>
	</tr>
</table>

`voice_confirm`은 위 두 행만 `true`이고 **나머지 15행과 게이트 6행은 전부 `false`**다(기본값).

★ **이 테이블이 레인 A 소유인 이유**: LLM 프롬프트의 action 카탈로그를 **여기서 SQL로 생성**하기 때문이다. 손으로 두 벌 관리하면 업무를 추가할 때 시드와 프롬프트를 **둘 다** 고쳐야 하고, 어긋나면 LLM이 존재하지 않는 `action_id`를 뱉거나 있는 업무를 못 찾는다.

```sql
SELECT a.action_id, t.domain, a.label, a.field_schema
FROM   ACTION_MASTER a
JOIN   TASK_STEP     s ON s.action_id = a.action_id
JOIN   TASK_TYPE     t ON t.task_type_id = s.task_type_id
WHERE  a.family = 'TASK_STEP'
  AND  s.step_order = 1          -- 진입 단계만: 업무당 정확히 1행
ORDER  BY t.domain, a.action_id;
```

**카탈로그는 진입 action 16행이다** — 업무유형 16종에 한 행씩. 조건 두 개가 이 숫자를 만든다.

- **`step_order = 1`만 넣는다.** 다단계 업무도 카탈로그에는 한 번만 나온다. 빠지는 것은 `FIN_07_REISSUE_PICKUP` 하나뿐이고, 2단계는 사용자가 발화로 부르는 대상이 아니라 **1단계 완료가 열어주는 단계**다.
- **`feasible = 'N'`인 진입 action도 넣는다.** 상담 예약 3종은 클라이언트로 내려가지 않지만, *"상품 상담 받고 싶어"*를 **분류는 해야** 방문 예약 흐름으로 갈 수 있다. 카탈로그에서 빠지는 기준은 대면 여부가 아니라 `step_order`다.

렌더링 결과가 프롬프트에 그대로 들어간다.

```
[FIN]  FIN_01_INQUIRY_ACCOUNT  계좌 조회       필드: (ref)
[FIN]  FIN_04_TRANSFER         송금           필드: recipient, amount
[FIN]  FIN_05_BILLPAY          공과금 납부     필드: payee, amount
[FIN]  FIN_09_CONSULT_LOAN     대출 상담 예약   필드: (loan_type), (preferred_datetime)
[FIN]  FIN_11_FAVORITE         즐겨찾기 등록    필드: alias, account_number
[LIFE] LIFE_01_SCHEDULE        생활 일정 등록   필드: title, date, (time), (place)
...
```

★ **LLM은 이 카탈로그의 키를 그대로 골라 돌려준다** — 의도 후보의 식별자가 `action_id`이고 enum으로 제한된다. 서버는 `ACTION_MASTER → TASK_STEP → TASK_TYPE` 조인으로 업무유형을 얻으므로, 프롬프트가 업무유형 ID를 따로 알 필요가 없다.

**레지스트리 한 곳이 프롬프트 카탈로그 · 런타임 필드 스키마 · 앱 화면 필드를 전부 먹인다.** 레인 B는 `action_id`로 읽기만 하고 고치지 않는다.

<callout icon="⚠️" color="yellow_bg">
	**상태로 카탈로그를 필터링하지 않는다.** 두 가지가 깨진다.
	1. **프롬프트 캐시가 무효화된다** — 카탈로그는 고정 영역이라 캐싱 대상인데 매 턴 달라지면 지연과 비용이 매 턴 늘어난다.
	2. **대화 갈래가 사라진다** — 출금동의가 없다고 송금을 빼면 *"딸한테 5만원 보내줘"*를 송금으로 **분류조차 못 하고**, 그러면 *"이 계좌는 보내기가 아직 안 되어 있어요. 지금 설정할까요?"*로 갈 길이 없다.
	사용 가능 여부는 필터가 아니라 **턴 컨텍스트**로 넘기고, 실제 차단과 대화 갈래 생성은 서버의 전제조건 검사가 담당한다.
</callout>

### 7-2. 업무유형 · 단계 마스터

업무 16종을 넣는다. 단계 수가 갈리는 곳만 주의한다. **모든 단계는 `TASK_STEP.action_id`로 7-1절의 action 행을 가리키고, 이 컬럼은 `NOT NULL`이다** — 16종 각 1단계 + 통장 재발급의 2단계 = 단계 17개, action 17행이 정확히 대응한다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>`task_type_id`</td>
		<td>이름</td>
		<td>domain</td>
		<td>단계</td>
		<td>게이트</td>
	</tr>
	<tr>
		<td>`FR-S-FIN-01~03`</td>
		<td>계좌 · 카드 · 보험 조회</td>
		<td>FIN</td>
		<td>1</td>
		<td>없음 (사전 게이트만)</td>
	</tr>
	<tr>
		<td>`FR-S-FIN-04`</td>
		<td>송금</td>
		<td>FIN</td>
		<td>1</td>
		<td>`SELF_AUTH`</td>
	</tr>
	<tr>
		<td>`FR-S-FIN-05`</td>
		<td>공과금 납부</td>
		<td>FIN</td>
		<td>1</td>
		<td>`SELF_AUTH`</td>
	</tr>
	<tr>
		<td>`FR-S-FIN-06`</td>
		<td>자동이체 등록 · 변경 · 해지</td>
		<td>FIN</td>
		<td>1</td>
		<td>`SELF_AUTH`</td>
	</tr>
	<tr>
		<td>**`FR-S-FIN-07`**</td>
		<td>**통장 재발급**</td>
		<td>FIN</td>
		<td>**2 — 신청(비대면) / 실물수령(대면)**</td>
		<td>단계1 `SELF_AUTH`</td>
	</tr>
	<tr>
		<td>`FR-S-FIN-08~10`</td>
		<td>상담 예약 (예금만기·대출·보험)</td>
		<td>FIN</td>
		<td>1</td>
		<td>없음 — **완전대면 고정**</td>
	</tr>
	<tr>
		<td>`FR-S-FIN-11~13`</td>
		<td>즐겨찾기 · 대표계좌 · 예약취소</td>
		<td>FIN</td>
		<td>1</td>
		<td>없음</td>
	</tr>
	<tr>
		<td>`FR-S-FIN-14`</td>
		<td>금융 업무 안내</td>
		<td>FIN</td>
		<td>1</td>
		<td>없음 — 실행할 단계가 없는 **답변**</td>
	</tr>
	<tr>
		<td>`FR-S-LIFE-01`</td>
		<td>생활 일정 등록</td>
		<td>**LIFE**</td>
		<td>1</td>
		<td>없음</td>
	</tr>
	<tr>
		<td>`FR-S-LIFE-04`</td>
		<td>생활 일정 수정 · 삭제</td>
		<td>**LIFE**</td>
		<td>1</td>
		<td>없음</td>
	</tr>
</table>

<callout icon="⚠️" color="yellow_bg">
	**`FR-S-FIN-07`만 2단계다.** 이 하나가 다단계 프로토콜 전체를 검증하는 유일한 케이스이므로 **시드가 틀리면 통합 지점 ②가 통째로 막힌다.**
</callout>

### 7-3. 지점 · 예약 슬롯 마스터

★ **데모 시나리오 5(방문 최적화)가 성립하려면 "집 근처"와 "병원 근처"가 다른 지점이어야 한다.** 최소 3곳을 좌표와 함께 넣는다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>지점</td>
		<td>성격</td>
		<td>좌표</td>
	</tr>
	<tr>
		<td>**A지점**</td>
		<td>**거주지에서 가장 가깝다** → 예약 초안이 기본으로 여기에 잡힌다</td>
		<td>거주지 반경 1km 내</td>
	</tr>
	<tr>
		<td>**B지점**</td>
		<td>**병원에서 반경 1.5km 내** → 방문 최적화가 찾아내는 후보</td>
		<td>병원 근처</td>
	</tr>
	<tr>
		<td>C지점</td>
		<td>둘 다에서 멀다</td>
		<td>대조군 — 목록에는 보이되 제안되지 않는다</td>
	</tr>
</table>

세 곳 모두 주간 운영 템플릿은 **월\~금 09:00\~16:00, 점심 12:00\~13:00 제외, 30분 단위, 슬롯당 2명**이다.

**예약 슬롯 실 row는 수기로 넣지 않는다.** 앱 기동 시 배치가 템플릿에서 **향후 4주치**를 생성한다. 시드는 템플릿까지만 책임진다.

### 7-4. 시연 페르소나 3명

<table header-row="true" fit-page-width="true">
	<tr>
		<td></td>
		<td>**A — 박정순**</td>
		<td>**B — 김순자**</td>
		<td>**C — 이말녀**</td>
	</tr>
	<tr>
		<td>나이 · 거주</td>
		<td>72세, 지방 읍 지역</td>
		<td>78세, 지방 면 지역</td>
		<td>81세, 지방 면 지역</td>
	</tr>
	<tr>
		<td>상황</td>
		<td>독거, 자녀 원거리</td>
		<td>독거, 자녀 원거리</td>
		<td>독거, 자녀 원거리</td>
	</tr>
	<tr>
		<td>앱 사용</td>
		<td>6개월째, 송금까지 혼자 한다</td>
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
		<td>이력 없음 → 22점</td>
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
		<td>**시나리오 3-B (대면 전환)**</td>
		<td>예비</td>
	</tr>
</table>

세 명 모두 같은 페르소나 설정(독거 · 70대 이상 · 자녀가 설치해준 앱만 간신히 사용)을 따르되 **앱 숙련도만 다르게** 두었다 — 개인화 점수가 재는 축은 *"그 사람이 어떤 사람인가"*가 아니라 *"이 업무를 지금 혼자 끝낼 수 있는 상태인가"*이기 때문이다.

★ **핵심은 B다.** 재시도 1회 + 혼란 표현 1회면 47점으로 떨어져 대면 전환 제안이 뜬다 — **시나리오 3-B가 이 시드 값에 그대로 의존**하므로 점수가 어긋나면 데모가 안 된다.

<callout icon="🧪" color="gray_bg">
	**SMS 인증을 어떻게 통과시킬 것인가.** 실제로 문자를 보내면 시연 기기로 받아야 하고 통신 상태에 데모가 걸린다. **로컬·데모 프로파일에서는 고정 코드(`000000`)를 통과시키는 우회로**를 둔다(`app.sms.bypass-code`). 운영 프로파일에서는 꺼진다.
</callout>

### 7-5. 금융 목데이터

**계좌 · 동의** — 페르소나별 계좌 1개. **셋 다 조회·이체 동의 모두 `active`**(데모 편의).

<table header-row="true" fit-page-width="true">
	<tr>
		<td>필드</td>
		<td>값</td>
		<td>왜 이 값인가</td>
	</tr>
	<tr>
		<td>은행</td>
		<td>국민은행</td>
		<td>해커톤은 단일 은행이라 은행을 판정 키로 두지 않는다</td>
	</tr>
	<tr>
		<td>**잔액**</td>
		<td>**320,000원**</td>
		<td>★ 의도적인 값이다 — 데모의 5만원 송금이 통과하고 *"보내고 나면 27만원"* 문구가 그대로 맞는다. 잔액 부족 분기를 보여주고 싶으면 50만원을 요청하면 된다</td>
	</tr>
	<tr>
		<td>대표계좌</td>
		<td>true</td>
		<td>조회 시 계좌 필드를 생략할 수 있게</td>
	</tr>
</table>

**거래 내역** — 최근 3\~5건. 조회 화면이 비어 보이지 않을 만큼만.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>날짜</td>
		<td>내용</td>
		<td>금액</td>
	</tr>
	<tr>
		<td>오늘 −3일</td>
		<td>국민연금공단 (입금)</td>
		<td>+850,000</td>
	</tr>
	<tr>
		<td>오늘 −5일</td>
		<td>전기요금 (출금)</td>
		<td>−42,300</td>
	</tr>
	<tr>
		<td>오늘 −9일</td>
		<td>○○마트 (출금)</td>
		<td>−31,500</td>
	</tr>
</table>

★ **연금 입금 1건은 반드시 넣는다** — 금융 일정 자동 감지가 이걸 근거로 "연금 수령일"을 만든다. 시드 거래는 전부 `status: completed`, `idempotency_key: null`, `task_instance_id: null`이다.

**카드 · 보험** — 각 1건씩. 조회가 빈 화면을 띄우지만 않으면 목적 달성이다. ★ 카드 결제일과 보험료 납입 예정일은 **일정 자동 감지의 입력**이므로 데모 시점 기준 **가까운 미래**로 잡는다.

**즐겨찾는 수취인 — "딸" 1건**

<table header-row="true" fit-page-width="true">
	<tr>
		<td>alias</td>
		<td>예금주</td>
		<td>계좌</td>
	</tr>
	<tr>
		<td>딸</td>
		<td>홍○○</td>
		<td>국민은행 (마스킹 표시)</td>
	</tr>
</table>

★ **데모 시나리오 3이 이것에 의존한다.** 즐겨찾기 관리 화면은 데모에서 노출하지 않고 "딸"이 사전 등록돼 있다고 가정하므로, **시드에 없으면 송금 시연이 막힌다.**

### 7-6. 병원 일정 시드 — 시나리오 1의 대안

⚠️ 시나리오 1은 **말벗 대화로 병원 일정을 등록**하는 것이라 **시드에 넣으면 안 된다** — 등록 장면 자체가 데모다.

다만 시나리오 5가 그 일정에 의존하므로, **시나리오 1이 실패했을 때를 대비해 "미리 등록된 병원 일정"을 시드로 넣어두고 데모용 플래그로 켜고 끌 수 있게** 한다.

<table header-row="true" fit-page-width="true">
	<tr>
		<td>항목</td>
		<td>값</td>
	</tr>
	<tr>
		<td>제목</td>
		<td>병원</td>
	</tr>
	<tr>
		<td>날짜 (`event_date`)</td>
		<td>**오늘 이후 가장 가까운 화요일**</td>
	</tr>
	<tr>
		<td>**시각 (`event_time`)**</td>
		<td>**`NULL`로 비워둔다** ★ 시각 추정 분기를 보여주기 위해 의도적으로</td>
	</tr>
	<tr>
		<td>장소</td>
		<td>○○정형외과, **B지점 반경 1.5km 내 좌표**</td>
	</tr>
</table>

★ **날짜와 시각이 두 컬럼으로 나뉘어 있다** — `event_date`는 `NOT NULL`, `event_time`은 `NULL` 가능이다. "시각 없음"이 표현 가능해야 `VISIT-03`의 시각 확인 분기가 성립한다.
★ **시각을 비워두는 것이 의도다** — "해당일 마지막 가용 슬롯 추정"과 예약 상세 화면의 추정 시각 안내가 **이 조건에서만 드러난다.**

### 7-7. 금융 업무 안내 콘텐츠

`FR-S-FIN-14`(금융 업무 안내)는 정적 콘텐츠로 시드 테이블에 넣는다(RAG 미사용). 업무유형별로 2\~3문장.

```
FR-S-FIN-07 통장 재발급
  "통장을 잃어버리셨거나 다 쓰셨을 때 새로 만드는 거예요.
   신청은 여기서 제가 해드릴 수 있고, 통장 실물은 지점에서 받으셔야 해요.
   신분증만 챙겨 가시면 되고 10분이면 끝나요."

FR-S-FIN-09 대출 상담
  "대출은 상담을 받으셔야 해서 지점에 예약을 잡아드려요.
   신분증과 소득을 확인할 수 있는 서류가 필요해요."
```

- 말투는 대화 설계의 기준을 따른다 — 2문장·40자 기준은 여기선 완화하되(설명이 목적이므로) **한자어·업계 용어 금지는 그대로**다.
- 대상은 **설명이 필요한 것만** — 대면이 얽힌 업무(`FIN-07~10`)와 자동이체(`FIN-06`) 정도. *"계좌 조회가 뭐냐"*를 설명할 일은 없다.
- 여기서 정하는 것은 **저장 위치(시드 테이블)와 형식**까지이고, 실제 문구 작성은 대화 설계 담당 몫이다.

### 7-8. 날짜 하드코딩 주의

<callout icon="⚠️" color="yellow_bg">
	**시드에 절대 날짜를 박으면 데모 당일에 과거가 된다.** 전부 기동 시점 기준 상대 날짜로 계산해 넣는다.
</callout>

<table header-row="true" fit-page-width="true">
	<tr>
		<td>데이터</td>
		<td>규칙</td>
	</tr>
	<tr>
		<td>거래 발생 시각</td>
		<td>오늘 −3일, −5일, −9일</td>
	</tr>
	<tr>
		<td>카드 결제일</td>
		<td>이번 달 남은 날 중 하나</td>
	</tr>
	<tr>
		<td>보험료 납입 예정일</td>
		<td>오늘 +19일</td>
	</tr>
	<tr>
		<td>병원 일정 날짜</td>
		<td>**오늘 이후 가장 가까운 화요일**</td>
	</tr>
	<tr>
		<td>예약 슬롯</td>
		<td>배치가 오늘부터 4주치 생성</td>
	</tr>
</table>

Flyway에서 `CURRENT_DATE` 기반 SQL로 넣거나 기동 시 `ApplicationRunner`에서 채운다. **후자를 권장한다** — SQL로 요일 계산을 하면 읽기 어렵다.

### 7-9. 시드가 틀리면 어떤 데모가 깨지는가

<callout icon="⚠️" color="yellow_bg">
	**데모 시나리오가 시드 값에 직접 의존하는 지점은 아래가 전부다. 하나라도 어긋나면 그 시나리오가 안 돈다.**
</callout>

<table header-row="true" fit-page-width="true">
	<tr>
		<td>시드</td>
		<td>틀리면 깨지는 것</td>
	</tr>
	<tr>
		<td>페르소나 B의 시작 점수 **61**</td>
		<td>**시나리오 3-B (대면 전환)** — 재시도 1 + 혼란 1로 47점이 나와야 제안이 뜬다. 값이 높으면 제안이 안 뜨고, 낮으면 첫 턴부터 떠서 흐름이 무너진다</td>
	</tr>
	<tr>
		<td>**"딸" 즐겨찾기**</td>
		<td>**시나리오 3 (음성 송금)** — 수취인 확정 단계에서 매칭에 실패해 되묻기로 빠진다. 데모의 핵심 발화가 안 된다</td>
	</tr>
	<tr>
		<td>병원 일정 좌표가 **B지점 반경 1.5km 내**</td>
		<td>**시나리오 5 (방문 최적화)** — 후보 지점을 못 찾아 초안이 A지점 그대로 남는다. "가는 길에 같이" 제안이 통째로 사라진다</td>
	</tr>
	<tr>
		<td>**`FR-S-FIN-07` 2단계 구성**</td>
		<td>**시나리오 4 + 통합 지점 ②** — 다단계 전환·최대 선처리·예약 생애주기가 전부 이 하나로만 검증된다. 단계2 `FIN_07_REISSUE_PICKUP`의 `feasible`이 `Y`로 들어가면 대면 판정이 나오지 않아 방문 흐름 자체가 생기지 않는다</td>
	</tr>
	<tr>
		<td>**`ACTION_MASTER` 업무 단계 17행이 다 있는지**</td>
		<td>**모든 시나리오** — 진입 action이 빠진 업무는 LLM 카탈로그에 없어 **분류 자체가 안 된다.** 조회·상담 예약·업무 안내 발화가 통째로 잡담으로 빠진다. `TASK_STEP.action_id`가 비어 있으면 진행 추적도 그 단계에서 멈춘다</td>
	</tr>
	<tr>
		<td>`LIFE_01_SCHEDULE`·`LIFE_04_SCHEDULE_EDIT`의 **`voice_confirm = true`**</td>
		<td>**시나리오 1** — 값이 `false`면 등록 화면에서 마이크가 닫혀 *"응"*으로 끝나는 장면이 안 나온다. 반대로 금융 action에 `true`가 들어가면 업무 중 마이크가 열려 오인식 사고의 문이 열린다</td>
	</tr>
	<tr>
		<td>**예약 슬롯이 데모 당일을 포함**</td>
		<td>**시나리오 4 · 5** — 초안 생성 자체가 실패해 예약 흐름 전체가 막힌다</td>
	</tr>
	<tr>
		<td>계좌 잔액 **320,000원**</td>
		<td>시나리오 3의 *"보내고 나면 27만원 남아요"* 문구가 틀어진다. 잔액 부족 분기 시연의 기준선도 함께 흔들린다</td>
	</tr>
	<tr>
		<td>거래 내역의 **연금 입금 1건**</td>
		<td>**시나리오 2** 금융 일정 자동 감지 — "연금 수령일" 일정이 생성되지 않는다</td>
	</tr>
</table>

테이블 스키마 전체는 <mention-page url="https://app.notion.com/p/3d421aaa2bcb81678c47d41dcb6b58ef">8. ERD (DB 설계)</mention-page>에 있다.

---

## 8. 빌드 순서

### 8-1. 백엔드 Day 0 (셋이 함께, 반나절)

**이 반나절이 남은 기간의 병렬성을 결정한다. 건너뛰면 매일 충돌한다.**

- **LLM 라이브러리 동작 확인** — 버전 호환은 이미 확인됐고, 구조화 출력 `strict`와 프롬프트 캐싱만 찍어본다 (9-1절)
- **`contract` 확정 · 동결** (3-4절)
- DB 스키마 초안 + **Flyway 대역 분배** (A: `V1xx` / B: `V2xx` / C: `V3xx`)
- **목데이터 · 시드 형태 합의** — 레인 C가 만드는 계좌·거래를 레인 A는 문구 생성에, 레인 B는 일정 자동 감지에 쓴다. 나중에 바꾸면 셋 다 영향받는다
- `common/` 소유자 지정 (한 명)
- `application-{lane}.yml` 분리
- 빈 프로젝트에 **패키지 골격만** 만들고 커밋 → 이후 각자 자기 패키지만 건드린다

### 8-2. 프론트엔드 Day 0 (둘이 함께)

- **공용 위젯 시그니처 합의 + `theme.dart` 확정** → F2가 만들고 F1이 쓰므로 **위젯이 접점**이다 (백엔드 `contract` 동결과 같은 역할)
- ★ **`ApiClient` 인터페이스 + `MockApiClient` 골격** — 이게 병렬의 전제다
- dio 인터셉터 + `secure_store` (**F1이 먼저 만들고 F2가 쓴다**)
- **화면 뼈대(빈 `Scaffold`) + `router.dart` 커밋** → 이후 각자 자기 파일만
- ★ **`kActionRoutes` 맵 커밋** — F1의 `NextHandler`와 F2의 라우트가 만나는 **유일한 지점**. 여기가 어긋나면 통합 ②가 통째로 막힌다
- fixture를 API 명세에서 그대로 복사

### 8-3. 병렬 구간 — 대기 없음

★ **남의 포트·남의 화면은 자기 테스트용 스텁과 임시 위젯으로 대체한다. 상대 완성을 기다리지 않는다.**

**레인 A — 대화 · 인지** (패키지 `conversation/`, `nlu/` · 외부 의존 OpenAI · Typecast)

```
1. 대화 API 골격 (POST 접수 → request_id, GET 폴링)   ← 목 응답으로 먼저
2. 인메모리 세션 저장소 + TTL 30분
   ★ ACTION_MASTER 시드 먼저 — LLM 카탈로그가 여기서 생성된다
3. 대화 세션 · 메시지 테이블
4. LLM 파싱 (구조화 출력 강제 확인 ★) → 프롬프트 조립
5. 금융 도메인 후처리 (용어사전 30~50개 + 숫자·날짜 정규화)
6. 업무 큐 판단 로직 + ActionHandler 디스패치 (Map 하나)
7. 응답 문구 템플릿 + 공감 한마디 조립
8. Typecast TTS + 오디오 서빙
```

**레인 B — 판정 · 방문 · 일정** (패키지 `channel/`, `visit/`, `schedule/` · 외부 의존 FCM)

```
1. 마스터 시드 3종 (업무유형 / 단계 / ACTION_MASTER)
2. CHN-01 순수 룰 + 단위 테스트          ← 외부 의존이 없어 제일 먼저 끝난다
3. CHN-02 점수 + ★페르소나 검산 테스트
4. TaskProgressPort 구현 (CHN-03)
5. 지점 · 예약 슬롯 마스터 + 슬롯 생성 배치
6. VISIT-02 초안 → VISIT-03 최적화 → VISIT-04 확정
7. 생활 일정 CRUD + 자동 감지
8. FCM 알림 스케줄러
```

**레인 C — 인증 · 금융** (패키지 `auth/`, `finance/` · 외부 의존 SOLAPI)

```
1. Security 설정 + JWT 필터 + 에러 형식 통일
2. SMS 인증번호 + ticket → 가입 · 로그인 · 토큰 갱신
3. credential (PIN 해시 / 생체 challenge 발급·서명 검증)
4. 민감정보 게이트 (AuthGatePort)
5. 계좌 연동 2단계 동의 + 조회 API
6. TransferPort + MockTransferAdapter (★실패 주입 포함)
7. 송금 검증 5단계 → 멱등성 → unknown 처리
8. 즐겨찾기 · 대표계좌 · 자동이체
```

**레인 F1 — 음성 · 대화 (앱의 심장)** — 폴더 `voice/`, `features/conversation/`, `app/next_handler.dart`

```
1. NextHandler 골격 (★ 화면보다 먼저) — kind 2종 × kActionRoutes 맵
   ★ 마이크 개폐는 next.data.voice_confirm 하나로 — 화면 ID로 분기하지 않는다
2. voice_session 루프 (STT → 전송 → 폴링 → 재생)     ← MockApiClient로 먼저
   ★ 턴 종료 시 마이크 다시 열기
3. stt_service (무음 2초 / 신뢰도 0.5 / 3회 판정)
4. tts_player (★ Authorization 헤더)
5. WaitingIndicator 연동 (1.5초 / 5초)
6. 대화 화면
7. ★ 업무 진입 화면 S-TASK-SLOT (송금·공과금·자동이체 공용) ← 통합 ②의 절반
      · 필드 배열을 순서대로 렌더 · 타입별 위젯 · 필드 갱신 호출
      · ★ 화면에서 마이크 닫힘(voice_confirm=false) + "잘 모르겠어요" 버튼
8. S-EXEC-CONFIRM ★ 시트로 (전체 화면 아님)
9. S-SENSITIVE-REAUTH (인터셉터 경로 + 대화 경로 둘 다)
10. S-CHANNEL-SWITCH-SUGGEST
11. 텍스트 입력 모드
```

**레인 F2 — 화면 · 흐름** — 폴더 `features/` 나머지, `widgets/`, `app/theme.dart`, `app/router.dart`

```
1. theme.dart + 공용 위젯 6종        ← ★ 이걸 먼저 하면 뒤가 전부 빨라진다
2. router.dart (21개 라우트 + 딥링크 2개)
3. 인증 · 온보딩 5화면                                  ← 통합 ①
4. 홈 + 설정 + 로그아웃 확인
5. 조회 결과 화면
6. 예약 5화면
7. 일정 2화면   ★ 일정 상세는 신규 등록 모드도 지원
8. 즐겨찾는 수취인 관리   ★ 대화 경로 진입 지원 — 설정 전용이 아니다
9. 재동의 안내 화면
10. ★ 기존 화면의 대화 경로 연결 — 계좌 목록·예약 목록이 진입 출처를 인자로 받아
       완료 후 복귀지를 구분한다 (설정 ↔ 대화)
```

<callout icon="💡" color="blue_bg">
	**레인을 이렇게 자른 이유.**
	· **A/B/C 사이에 실제 호출이 거의 없다.** A는 포트로만 B·C를 부르고, **B와 C는 서로를 전혀 부르지 않는다.**
	· **`schedule`을 B에 붙였다** — 방문 최적화가 생활 일정의 장소를 읽기 때문이다. C에 두면 레인 간 조회 포트가 하나 더 생긴다. **문서가 이미 말해준 커플링을 경계선이 가로지르지 않게** 맞췄다.
	· **`channel`과 `visit`을 한 레인에 뒀다** — 채널 판정이 "이 단계는 대면"이라고 한 **직후에** 방문 최적화가 시작된다. 두 사람에게 나누면 이 이음매가 곧 레인 경계가 된다.
	· **`auth`와 `finance`를 묶었다** — 송금 검증 순서가 출금동의 확인으로 시작해 `SELF_AUTH` 요구로 끝난다. 인증과 실행이 한 흐름이라 같은 사람이 들고 있는 편이 낫다.
	· **FE는 음성 계층이 나머지와 성격이 완전히 다르다.** 권한·플랫폼 차이·비동기 루프가 얽혀 있어 화면 작업과 섞으면 둘 다 느려진다. 그리고 **통합 ①을 F2 단독으로 끝낼 수 있게** 잘라, 백엔드 대화 API가 늦어져도 FE가 대기하지 않는다.
</callout>

### 8-4. 통합 지점 — 두 개만 둔다

해커톤에서 통합은 비용이 크다. **송금이 돌면 조회형·실행형 업무가 전부 같은 경로를 타고, 통장 재발급이 돌면 나머지 구조가 전부 검증된다.**

```mermaid
flowchart LR
    D0["Day 0<br>contract 동결 · kActionRoutes 커밋"] --> PAR["병렬 구간<br>A · B · C · F1 · F2"]
    PAR --> I1["통합 ①<br>발화 한 번 → 송금 한 건"]
    PAR --> IF1["통합 ①(FE)<br>로그인 → 계좌 연동 → 홈<br>F2 단독"]
    I1 --> I2["통합 ②<br>통장 재발급 2단계 + 예약"]
    IF1 --> I2
    I2 --> DONE["데모 시나리오 5개 점검"]
```

**통합 ① — "말 한마디 → 대화 응답 한 번 왕복" (송금)**

```
A: POST /conversations/messages → LLM 파싱 → ActionHandler 디스패치
   + POST /actions/{id}/complete · PATCH /actions/{id}/fields · GET /actions/{id}
C: 송금 핸들러 → 검증 5단계 → SELF_AUTH 신호
   POST /actions/{id}/complete (SELF_AUTH) → PIN 검증 → 송금 실행
   ※ 그 전에 FIN_04_TRANSFER action의 fields가 다 차야 한다 (PATCH → complete)
B: TaskProgressPort로 단계 완료 처리
A: TurnResumePort → 대화 응답 → 폴링 → TTS
```

완료 기준:
- "딸한테 5만원 보내줘" 한 번에 실행 전 확인까지 도달
- PIN 검증 실패가 **동기 401**로, 성공이 **202 + 폴링**으로 갈라지는지
- 잔액 부족이 **HTTP 에러가 아니라 대화 응답**으로 오는지
- `TRANSACTION.idempotency_key` 중복 시도가 막히는지
- `TASK_INSTANCE`가 `completed`가 되는지
- (FE 단독) 로그인 → SMS 인증 → PIN 등록 → 계좌 연동 → 홈까지 한 번에, **동의 항목 2개가 분리 표시**되는지, 계좌 연동 안내에 **이탈 경로가 없는지**, 토큰이 저장되고 인터셉터가 자동 첨부하는지
- (FE) "딸한테 돈 보내줘" → 업무 화면에 **금액만 빈 칸** → 숫자 패드로 채워지는지
- (FE) 업무 화면에서 **마이크가 닫혀 있는지**, "잘 모르겠어요"가 **화면을 유지한 채** 답하는지
- (FE) 제출 → 인증 **시트** → PIN → 완료 → **마이크가 다시 열리는지**
- (FE) 앱 강제 종료 후 재실행 → 진행 조회로 **프리필이 복원되는지**
- (FE) `display`가 **순서대로, 포맷 없이** 표시되는지 / `WaitingIndicator`가 1.5초 후 떴다 사라지는지
- (FE) PIN 실패가 **횟수 제한 없이** 재입력되는지 / 성공 후 홈으로 복귀하는지
- (FE) `context`의 진행 식별자를 **그대로 되돌려주는지**

**통합 ② — 통장 재발급 2단계 + 예약**

**프로토콜 전체(다단계 전환 · 예약 생애주기 · 최대 선처리)가 드러나는 유일한 시나리오다.**

```
A: "통장을 잃어버려서" → FIN-07 파싱
B: CHN-01 → 혼합형, 단계1 비대면 / 단계2 대면
C: 단계1 SELF_AUTH → 접수번호 발급 (TASK_STEP_PROGRESS.receipt_number)
B: 단계1 completed → VISIT-02 초안 → VISIT-03 최적화
A: 방문 패키지 안내 (★"대면이 필요합니다"를 먼저 말하지 않는지)
B: 초안 조회 → 예약 신청 → 슬롯 −1 + 단계2 completed
```

완료 기준:
- **"대면이 필요합니다"가 먼저 나오지 않는지** (최대 선처리 — 끝난 것 → 남은 것 → 준비물 순서)
- 접수번호가 `TASK_STEP_PROGRESS.receipt_number`에 남고 방문 패키지·예약 상세 화면과 예약 조회 응답에 실려 나오는지
- 병원 일정이 있을 때 초안이 **B지점으로 갱신**되고 최적화 사유가 채워지는지
- 병원 일정에 시각이 없어 **추정 시각 표시**가 오는지
- **예약 신청에서만** 슬롯이 차감되는지 (그 전엔 안 줄어드는지)
- 대면 단계가 예약 확정 시 `completed`가 되는지 / 취소 시 슬롯이 복원되는지
- (FE) 최적화 사유·추정 시각 안내가 **조건부로만** 노출되는지, "다른 지점/시간"이 **클라이언트 내부 이동**인지, `409` 후 초안 재조회가 도는지

### 8-5. action 모델 검증 체크리스트 (11항)

통합 지점과 별개로, **핸들러를 한 벌로 합친 구조가 실제로 그렇게 동작하는지**를 따로 확인한다.

1. `Map<ActionId, ActionHandler>` **하나로** 디스패치하는지 — 업무/게이트 분기가 없는지
2. `field_schema[].persist=false`인 필드(PIN·인증번호)가 **저장되지 않는지**
3. `failure_mode`대로 응답하는지 — `SELF_AUTH` 실패는 **동기 401**, 잔액 부족은 **대화 응답**
4. 인스턴스 생성 시 `ACTION_PROGRESS.field_values`에 **전 필드 골격**이 만들어지는지 (빈 건 `null`)
5. LLM 카탈로그가 **`ACTION_MASTER`에서 생성**되는지 — 프롬프트에 손으로 적지 않았는지, 그리고 **`step_order = 1` 조건으로 16행**이 나오는지
6. 카탈로그에 `[FIN]` / `[LIFE]` 도메인 태그가 붙는지
7. **상태로 카탈로그를 필터링하지 않는지** (캐시 무효화 + 대화 갈래 소실)
8. `action_progress_id` → `TASK_STEP_PROGRESS.progress_id` 매핑으로 **멱등성이 유지되는지**
9. 게이트가 없는 업무(`FIN_11/12/13`, `LIFE_01/04`)도 **완료 요청에서 확인을 거치는지**
10. **`voice_confirm = true`인 action**(`LIFE_01`·`LIFE_04`)에서만 `next.data.voice_confirm`이 `true`로 나가고, 앱이 그 값으로만 마이크를 여는지 — 화면 ID로 분기하지 않는지. 그 구간의 발화가 **예/아니오로만** 처리되고 필드를 바꾸지 못하는지
11. **`feasible = 'N'`인 action**(`FIN_07_REISSUE_PICKUP`·`FIN_08~10`)이 **와이어에 나가지 않고** 서버가 곧바로 `VISIT-02` 초안 생성으로 가는지 — 그러면서도 카탈로그에는 진입 action이 남아 분류가 되는지

### 8-6. 구현 순서 권장 — 데모 시나리오 순서를 따른다

시나리오 3(송금)이 돌면 실행형 업무가 전부 같은 경로를 타므로 **가장 먼저 끝내야 할 것은 송금이다.**

```
우선순위 1 — 시나리오 3이 도는 데 필요한 것
  A: 대화 API + LLM 파싱 + 문구 조립
  B: CHN-01/02/03 + 마스터 시드
  C: 인증 + 계좌 조회 + 송금
  F1: NextHandler + 음성 루프 + 업무 진입 화면
  F2: 테마 + 공용 위젯 + 온보딩 5화면

우선순위 2 — 시나리오 4·5
  B: VISIT-02/03/04 + 지점·슬롯
  A: 방문 패키지 문구
  F2: 예약 5화면

우선순위 3 — 시나리오 1·2
  B: 생활 일정 + 자동 감지
  C: 카드·보험 조회
  F2: 일정 2화면 + 조회 결과

우선순위 4 — 나머지
  즐겨찾기 관리 화면, 자동이체 해지, FCM 알림, 예약 목록
```

### 8-7. 데모 전 체크리스트

**백엔드**
- SOLAPI **발신번호 등록 완료** (안 되면 회원가입부터 막힌다)
- 환경변수 주입 확인
- **예약 슬롯이 데모 당일을 포함하는지**
- **페르소나 B의 시작 점수가 61인지**
- **"딸" 즐겨찾기 존재 확인**
- **병원 일정 좌표가 B지점 반경 1.5km 내인지**
- 목 어댑터 실패 주입이 동작하는지 (잔액 부족 · 타임아웃)
- `docker compose down -v` 후 재기동해서 **데모가 복구되는지**

**프론트엔드**
- ★ **기기 글꼴 크기 최대에서 22개 화면 전부 훑기** (버튼 글자 잘림)
- 마이크 · 위치 · 알림 권한이 **거부됐을 때도 앱이 돌아가는지**
- 시연 기기에서 **온디바이스 인식이 저속 발화를 알아듣는지**
- `audio_url` 재생이 실기기에서 되는지 (헤더 인증)
- FCM 딥링크 2개 동작
- **시연은 PIN 권장**

### 8-8. 이것만은 하지 마라

<table header-row="true" fit-page-width="true">
	<tr>
		<td>하지 말 것</td>
		<td>왜</td>
	</tr>
	<tr>
		<td>컨트롤러를 최상위 `controller/`에 모으기</td>
		<td>세 명의 공용 충돌 지점이 된다</td>
	</tr>
	<tr>
		<td>다른 모듈 서비스를 직접 주입</td>
		<td>R1 위반 — **가장 흔한 사고**</td>
	</tr>
	<tr>
		<td>다른 모듈 엔티티를 `@ManyToOne`으로</td>
		<td>R4 위반</td>
	</tr>
	<tr>
		<td>`contract`를 혼자 고치고 push</td>
		<td>나머지 둘의 빌드가 깨진다</td>
	</tr>
	<tr>
		<td>목 어댑터를 **성공 경로만** 구현</td>
		<td>데모 중 예외가 났을 때 대응 방법을 아무도 모른다</td>
	</tr>
	<tr>
		<td>수치를 코드에 상수로 흩뿌리기</td>
		<td>리허설에서 못 고친다</td>
	</tr>
	<tr>
		<td>PIN 실패 카운트를 세기 · 잠금 UI</td>
		<td>**시연 도중 잠기면 데모가 중단된다**</td>
	</tr>
	<tr>
		<td>시드에 절대 날짜 박기</td>
		<td>데모 당일에 과거가 된다</td>
	</tr>
	<tr>
		<td>성공 후에 거래 row insert</td>
		<td>"결과를 모르는" 상태를 기록할 곳이 없어진다</td>
	</tr>
	<tr>
		<td>예약 초안을 예약 테이블에 넣기</td>
		<td>슬롯 카운터 의미가 흐려지고 정리 배치가 필요해진다</td>
	</tr>
	<tr>
		<td>LLM을 채널 판정에 쓰기</td>
		<td>같은 입력에 같은 결과가 나와야 한다</td>
	</tr>
	<tr>
		<td>LLM 호출을 턴당 2회 이상으로</td>
		<td>지연·비용이 호출 수만큼 는다. ★ 금지는 아니다 — 정확도 이득이 크면 쪼개도 된다</td>
	</tr>
	<tr>
		<td>화면부터 만들고 `NextHandler`를 나중에</td>
		<td>**각 화면이 다음 화면을 알아야 한다고 착각하게 된다**</td>
	</tr>
	<tr>
		<td>앱에서 금액·날짜·거리를 포맷</td>
		<td>**음성과 화면이 갈라진다**</td>
	</tr>
	<tr>
		<td>`display`를 앱이 정렬·필터</td>
		<td>**순서가 계약이다**</td>
	</tr>
	<tr>
		<td>`error.message`를 사용자에게 노출</td>
		<td>개발자용 문구다</td>
	</tr>
	<tr>
		<td>`status: "failed"`를 에러로 처리</td>
		<td>**HTTP 200이다.** 본문에 할 말이 들어 있다</td>
	</tr>
	<tr>
		<td>인식 실패 시 서버에 요청 보내기</td>
		<td>폴링·LLM·TTS를 태울 이유가 없다</td>
	</tr>
	<tr>
		<td>`poll_after_ms` 하드코딩</td>
		<td>리허설에서 못 고친다</td>
	</tr>
	<tr>
		<td>대면 전환 이유를 앱이 만들기</td>
		<td>★ 응답 데이터에 **사유 필드 자체가 없다**</td>
	</tr>
	<tr>
		<td>목록에 검색·필터 UI 넣기</td>
		<td>시니어 대상 UI에서 조작이 많으면 그 자체로 나쁜 화면</td>
	</tr>
	<tr>
		<td>`textScaler` 막기</td>
		<td>OS에서 글씨를 키운 사용자를 되돌리면 안 된다</td>
	</tr>
	<tr>
		<td>헤더 미지원 오디오 플레이어</td>
		<td>`audio_url`이 `Authorization`을 요구한다 — **재생이 통째로 안 된다**</td>
	</tr>
</table>

---

## 9. Day 0에 반드시 먼저 확인할 것

### 9-1. LLM 라이브러리 — 버전 호환은 확인됐고, 동작 두 가지만 찍어본다

<callout icon="💡" color="blue_bg">
	**Spring Boot 4.1.1 + Spring AI 2.0.1(GA) 조합이 호환된다.** Initializr가 Spring AI BOM 2.0.1을 그대로 제공하므로 의존성을 맞추는 작업이 따로 없고, **대체안(프레임워크를 내리거나 OpenAI를 직접 호출하기)은 필요 없다.** 레인 A는 이 조합으로 바로 시작한다.
</callout>

버전이 맞는 것과 원하는 대로 도는 것은 다르므로, 두 가지는 실제로 찍어봐야 한다.
- **구조화 출력의 `strict` 모드가 실제로 켜지는가.** 스키마를 만들어 보내기만 하고 강제하지 않으면 "응답이 스키마를 벗어남" 실패 케이스가 되살아난다.
- **프롬프트 캐싱이 실제로 걸리는가.** 자동 캐싱은 요청 프리픽스가 매번 완전히 동일해야 걸린다. 라이브러리가 메시지를 조립하며 시스템 프롬프트 앞뒤를 바꾸면 캐시가 매번 빗나가 지연·비용이 예상보다 커진다. **실제 요청 본문을 한 번 찍어보고 프리픽스가 고정인지 확인한다.**

### 9-2. SMS 발신번호 사전 등록

<callout icon="⚠️" color="yellow_bg">
	**SOLAPI는 등록된 발신번호로만 발송한다.** 데모 전에 끝내야 하는 준비 작업이고, **안 돼 있으면 회원가입부터 막혀 데모 전체가 불가능하다.**
	그리고 오해하기 쉬운 점 하나 — **SOLAPI는 메시지를 보내기만 한다. 인증번호 생성 · 저장 · 검증은 우리 서버 몫이다.** 서버가 코드를 만들고, 3분 동안 보관하고, 검증 요청에서 비교한다. 발송사는 그 코드를 문자로 전달하는 채널일 뿐이다.
</callout>

### 9-3. 온디바이스 인식이 저속 발화·사투리를 견디는가

<callout icon="⚠️" color="yellow_bg">
	**아직 검증되지 않았다.** `NFR-ACC-01`이 겨냥한 바로 그 사용자층에서 OS 인식기가 얼마나 견디는지 실측한 적이 없다.
	**시연 기기로 실제 페르소나 발화를 직접 넣어보는 테스트가 필요하다.** 결과가 나쁘면 서버 STT 폴백을 붙이는 선택지를 남겨둔다.
	이 값이 나쁘면 영향이 큰 이유는, 인식기 자체를 우리가 튜닝할 수 없어 **서버의 금융 도메인 후처리가 품질을 끌어올릴 유일한 수단**이기 때문이다.
</callout>

---

## 10. 이 설계를 이렇게 정한 이유

<callout icon="💡" color="blue_bg">
	**모듈은 나누되 애플리케이션은 하나로.** 해커톤 기간에 마이크로서비스로 쪼갤 이유가 없고, 5명이 한 저장소에서 병렬로 일하기에는 패키지 경계만 명확하면 충분하다. 컴파일러가 의존 방향을 강제하게 만드는 선택지(멀티모듈)도 있었지만, 초기 설정 비용과 경계를 급히 바꿀 때의 마찰이 해커톤에서는 더 크다고 봤다.
</callout>

<callout icon="💡" color="blue_bg">
	**허브가 업무를 모르게 만든 것이 병렬 작업의 전제다.** 소박하게 짜면 업무를 하나 붙일 때마다 대화 오케스트레이터를 열어야 하고, 세 명이 같은 파일에서 반복해 만나면 레인을 나눈 의미가 사라진다. 레지스트리 구조로 두면 **업무 추가 = 자기 패키지에 구현체 1개 추가**가 되고, 허브는 Day 0 이후 거의 손대지 않는다.
</callout>

<callout icon="💡" color="blue_bg">
	**핸들러를 한 벌로 합친 이유.** 데이터 모델에서 업무 단계와 게이트를 한 벌로 합쳤는데 핸들러만 두 벌로 남기면 허브에 분기가 되살아난다. 계약에서 없앤 구분이 백엔드 안쪽에서 부활하는 셈이다. 클라이언트 입장에서도 인증과 송금은 같은 동작이다 — **열고, 값 채우고, 제출하고, 성공·실패를 받는다.**
</callout>

<callout icon="💡" color="blue_bg">
	**서버가 화면을 모르게 만든 이유.** 서버가 화면 ID를 말하면 화면을 추가·분할·개명할 때마다 서버 코드가 바뀌고, 공유 계약이 앱의 화면 목록을 들고 있게 된다. **서버는 "무엇이 일어났는지"를 말하고, 어느 화면을 열지는 앱이 정한다.** 그 결과 앱의 중심이 화면이 아니라 `NextHandler` 하나가 됐다.
</callout>

<callout icon="💡" color="blue_bg">
	**음성 인식을 기기에서 끝낸 이유.** 외부 STT 왕복이 통째로 사라져 남은 외부 호출이 둘(LLM · TTS)로 줄고, 원시 음성이 네트워크를 나가지 않으며, 오디오 업로드가 없어 읍·면 지역 회선에 유리하고, 인식 호출 비용이 0이 된다.
	대신 **인식 품질을 우리가 통제할 수 없다.** OS 인식기는 금융 도메인에 특화돼 있지 않아 계좌·상품명·기관명 오인식이 늘고 기기·OS 버전마다 성능이 다르다. 그래서 **서버의 금융 도메인 후처리 중요도가 오히려 올라간다.** 후처리를 서버에 두는 이유는 용어사전과 규칙이 자주 바뀌는 데이터라서다 — 클라이언트에 두면 갱신할 때마다 앱을 새로 배포해야 한다.
	이 선택이 책임 경계에 **유일한 예외**를 만든다. 서버가 오디오를 못 보므로 인식 성공·실패, 재시도, 터치 전환 판정을 클라이언트가 한다. 재시도 횟수도 클라이언트가 세어 보고하는 값인데, **점수를 조작해도 얻을 이득이 없어**(오히려 대면으로 전환될 뿐이라) 그대로 믿어도 무방하다.
</callout>

<callout icon="💡" color="blue_bg">
	**응답을 스트리밍이 아니라 접수 + 폴링으로 둔 이유.** 스트리밍을 붙이면 부분 응답의 취소·정합 처리가 늘고, 클라이언트가 오디오 스트림을 직접 받으려면 폴링 구조 밖의 별도 채널이 필요하며 **재생 실패 시 다시 받을 방법도 사라진다.** 체감 개선은 대기 피드백(1.5초부터)으로 처리하고 파이프라인은 단순하게 둔다.
</callout>

<callout icon="💡" color="blue_bg">
	**되돌릴 수 없는 것을 마지막에 두는 이유.** 검증을 PIN 뒤에 두면 시니어에게 PIN을 받아놓고 *"잔액이 부족해요"*라고 말하게 된다. 사용자는 자기가 뭘 잘못했는지 모른 채 실패를 겪고, 이건 이 서비스가 지키려는 접근성 원칙과 정면으로 어긋난다. 검증을 앞에 두면 **PIN 이후에 남는 실패는 외부 호출 실패 하나뿐**이 된다.
</callout>

<callout icon="💡" color="blue_bg">
	**거래 row를 실행 전에 먼저 만드는 이유.** 성공 후에 만들면 **"시도했는데 결과를 모르는" 상태를 기록할 곳이 없다.** 그리고 멱등성 키를 새로 만들지 않고 단계 진행 식별자를 그대로 쓰는 것은, 단계 하나가 이체 하나에 대응해 자연스럽게 1:1이기 때문이다. 클라이언트는 서버가 준 식별자를 되돌려주기만 하면 되고, 그래야 앱 재시작을 견딘다.
</callout>

<callout icon="💡" color="blue_bg">
	**어댑터 인터페이스만 정의하고 비워둔 이유.** 오픈뱅킹은 이용기관 등록이 전제라 해커톤 기간에 붙일 수 없다. **"실 서비스로 가려면 이 어댑터만 채우면 된다"**를 보여주는 편이 실현가능성 설명에 더 유효하다. 이건 제약이지 결함이 아니므로 발표에서 숨기지 않는다.
</callout>

<callout icon="💡" color="blue_bg">
	**목이 실패도 흉내내야 하는 이유.** 성공 경로만 구현하면 데모 중 예외가 났을 때 화면이 어떻게 되는지 아무도 모른다. 백엔드 목 어댑터와 앱의 목 클라이언트에 같은 원칙을 적용한다. 특히 앱 쪽은 **대면 전환 제안을 실 백엔드로 띄우려면 점수를 일부러 떨어뜨려야 하는데**, 목으로는 fixture만 바꾸면 된다.
</callout>

<callout icon="💡" color="blue_bg">
	**모든 수치를 한곳에 모은 이유.** 값이 여러 문서와 코드에 흩어지면 다시 어긋난다. 그리고 이 값들은 실측이 아니라 **동작하는 시스템을 만들기 위해 정한 초기값**이라, 리허설에서 어색하면 반드시 고치게 된다. 한곳에 모여 있어야 그때 한 번에 고칠 수 있다.
</callout>

<callout icon="💡" color="blue_bg">
	**시드를 마이그레이션에 넣은 이유.** 손으로 스크립트를 돌리는 방식은 리허설 중에 반드시 사고가 난다. DB를 지우고 다시 띄우면 데모가 그대로 복구되는 상태여야 한다. 같은 맥락에서 **절대 날짜를 시드에 박지 않는다** — 데모 당일에 과거가 된다.
</callout>

<callout icon="💡" color="blue_bg">
	**통합 지점을 두 개만 둔 이유.** 해커톤에서 통합은 비용이 크다. 송금이 돌면 조회형·실행형 업무가 전부 같은 경로를 타고, 통장 재발급이 돌면 다단계 전환·예약 생애주기·최대 선처리가 한 번에 검증된다. 그 둘 말고는 새로 드러나는 구조가 없다.
</callout>

---

## 11. 아직 정해지지 않은 것

<table header-row="true" fit-page-width="true">
	<tr>
		<td>항목</td>
		<td>상태</td>
	</tr>
	<tr>
		<td>**온디바이스 인식의 저속 발화·사투리 인식률**</td>
		<td>🔲 미검증. 시연 기기로 실제 발화를 넣어보는 테스트가 필요하다. 나쁘면 서버 STT 폴백을 검토</td>
	</tr>
	<tr>
		<td>**SMS 발신번호 사전 등록**</td>
		<td>🔲 데모 전 준비 작업. 안 되면 회원가입부터 막힌다</td>
	</tr>
	<tr>
		<td>레인별 실제 담당자 배정</td>
		<td>🔲 역량·선호에 맞춰 배정</td>
	</tr>
	<tr>
		<td>`common/` 소유자</td>
		<td>🔲 한 명을 지정한다. "공용이니 아무나"가 가장 잘 깨진다</td>
	</tr>
	<tr>
		<td>브랜치 전략</td>
		<td>🔲 레인이 패키지 단위로 갈려 충돌이 드물어 기본 브랜치 직접 push도 가능한 수준이지만, **통합 지점 전후로는 브랜치를 두는 편이 안전하다**</td>
	</tr>
	<tr>
		<td>Riverpod 세대 (코드 생성 vs 수동 Provider)</td>
		<td>🔲 코드 생성은 빌드 단계가 하나 늘어난다. FE 둘이 익숙한 쪽으로</td>
	</tr>
	<tr>
		<td>**대화 화면의 시각적 형태**</td>
		<td>🔲 말풍선 목록인지, **직전 한 턴만 크게** 보여줄지. 시니어 대상이면 후자가 나을 수 있다 — **디자인 판단**</td>
	</tr>
	<tr>
		<td>음성 자동 시작 여부</td>
		<td>🔲 앱을 켜면 바로 듣기 시작할지, "말하기"를 눌러야 할지. 호출어를 둘지도 같은 사안</td>
	</tr>
	<tr>
		<td>오프라인 · 네트워크 끊김 시 화면</td>
		<td>🔲 시연은 안정된 회선을 가정하므로 후순위</td>
	</tr>
	<tr>
		<td>TTS 화자 · 말하기 속도 실값</td>
		<td>🔲 또렷한 중년 화자 + 기본보다 느리게로 방향은 정했고, 최종 선택은 리허설</td>
	</tr>
	<tr>
		<td>실제 문자 발송을 데모에서 한 번은 보여줄지</td>
		<td>🔲 실현가능성 근거로는 유효하지만 통신 상태에 데모가 걸린다. 팀 판단</td>
	</tr>
	<tr>
		<td>`unknown` 상태의 사후 확인 주기</td>
		<td>🔲 즉시 1회 재조회 후 언제 다시 볼지. 해커톤에서는 발생하지 않으므로 후순위</td>
	</tr>
	<tr>
		<td>이체 수수료 처리</td>
		<td>🔲 해커톤 목데이터에서는 0으로 둔다</td>
	</tr>
	<tr>
		<td>한도 초과 문구 택일</td>
		<td>🔲 두 안 모두 원칙에 어긋나지 않는다. 리허설에서 하나를 고른다</td>
	</tr>
</table>

### 11-1. 범위 밖 · 실 서비스 전환 시 되돌려야 할 것

<callout icon="🧪" color="gray_bg">
	발표에서 *"이건 어떻게 하실 건가요"*를 받으면 이 목록으로 답한다.
	· 생체 인증을 **키페어 + 서명 검증** 방식으로 되돌리기
	· **PIN 잠금 정책** 신설 + 보안 도메인 비기능 요구사항 신설
	· 오픈뱅킹 어댑터 구현 (계좌실명조회 · 잔액 · 거래내역 · 출금이체)
	· **카드사 · 보험사 별도 연동** — 오픈뱅킹 범위 밖이다
	· 지오코딩 API (좌표 하드코딩 대체)
	· 세션 저장소 외부화 → 스케일아웃 가능하게
	· TTS 오디오를 오브젝트 스토리지로
	· 감사 로그 · 요청 제한
	· 금융 업무 안내를 정적 콘텐츠에서 검색 기반으로 (이때 pgvector가 쓰일 자리)
	· 자동이체 실행 스케줄러
	· 거리 계산을 직선거리에서 **이동시간 기반**으로
</callout>

<callout icon="🧪" color="gray_bg">
	**지금 범위에서 아예 만들지 않는 것**
	· **pgvector · 검색 기반 지식베이스** — 스택에 있다는 이유로 쓰임 없는 테이블을 만들지 않는다
	· **자동이체의 주기적 실행** — 규칙 등록까지만 시연한다
	· **`CERT_AUTH` · `VIDEO_CALL` · `E_SIGNATURE`** — 앞의 것은 신호가 발생하면 SMS 인증으로 대체되지만 현재 단계 중 이걸 부르는 것이 없고, 뒤의 둘은 신호 자체가 발생하지 않는다
	· **보호자 기능** — 스트레치 티어. 설정에 자리만 두고 화면을 만들지 않는다. 그 결과 개인화 점수의 보호자 요인은 항상 만점 고정이다
	· **감사 로그 · 요청 제한** — 근거로 삼을 보안 도메인 비기능 요구사항 자체가 없다
</callout>

---

용어가 헷갈리면 <mention-page url="https://app.notion.com/p/3d421aaa2bcb81469c63db5cb594cae8">10. 용어집</mention-page>을, 이 구조가 어떤 요구사항을 만족시키는지는 <mention-page url="https://app.notion.com/p/3d421aaa2bcb8118bc6ad9e0fe992a86">2. 요구사항</mention-page>을 본다.
