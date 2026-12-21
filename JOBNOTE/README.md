# JOBNOTE (취업 준비 관리)

> 채용 공고 탐색부터 지원 현황, 이력서, 면접 기록까지 취업 준비 과정을 한곳에서 관리하는 웹 서비스

**기간** 개발 2026.10.21 – 2026.10.29 (약 1주) + 운영 2026.10.29 – 11.14 (17일) · **팀** 1인 — 기획 · 디자인 · Frontend · Backend · 테스트 · 배포  
**코드** 비공개 저장소 (면접·요청 시 열람 가능) · **데모** 운영 종료 (시연 GIF · 상세 문서 참고)  
**포트폴리오** [프로젝트 포트폴리오 보기 →](https://hyeonji-portfolio.pages.dev/from/github)

## 한눈에 보기

| 구분 | 내용 |
|---|---|
| 무엇을 | 사람인·잡코리아·고용24 공고를 조건별로 모아 오늘 올라온 공고만 보여 주고, 공고 정리(급여·경력·학력·근무지·직원 수·통근 시간) → 지원 현황 → 면접·이력서·할 일까지 한곳에서 관리 |
| 누가 | 1인 — 기획 · 디자인 · Frontend · Backend · 테스트 · 배포 전체 |
| 핵심 결과 | 수집 **조용한 실패 감지**(한 사이트 검색어 3개 이상인데 **검색 결과 화면을 알아본 횟수 0** + 다른 실패 없음) · 선응답 + **DB 커밋 후 비동기 보강** · **무중단 교체 배포** + `check-migrations.sh` · JaCoCo Service **분기 80% + 줄 85%** CI 게이트 |
| 규모 | REST 컨트롤러 **17개** / HTTP 매핑 **84개** · 엔티티 **25개** · 수집 3사 · 외부 조회 API 4종 · 마이그레이션 22개(V1~V22, V14는 Java) |
| 검증 | 운영 기록 17일 **공고 3,256건 · 53회 수집 성공률 100%(실패 0건)** · 백엔드 `@Test` **408개** + `@ParameterizedTest` 2개(테스트 파일 51개 — `*Test.java` 기준, `JobnoteApplicationTests` 포함 시 52개) · 프론트 **301개**(38파일) |

## 목차

- [1막. 왜 만들고 무엇을 풀었나](#1막-왜-만들고-무엇을-풀었나)
    - 기획 배경 · 문제 정의 · 목표와 지표 · 범위 · 내 역할
- [2막. 어떻게 설계하고 결정했나](#2막-어떻게-설계하고-결정했나)
    - 아키텍처 · 핵심 의사결정(대안·트레이드오프) · 데이터와 API 설계
- [3막. 어떻게 만들고 해결했나](#3막-어떻게-만들고-해결했나)
    - 구현 포인트 · 트러블슈팅 · 핵심 코드·쿼리 근거
- [4막. 어떻게 운영하고 검증했나](#4막-어떻게-운영하고-검증했나)
    - 배포·운영 · 테스트·검증 결과 · 성과 지표 · 한계와 다음 단계
- [부록. 시연 · 기술 스택](#부록-시연--기술-스택)

---

## 1막. 왜 만들고 무엇을 풀었나

### 기획 배경

| 근거 | 내용 |
|---|---|
| 국가데이터처 2026.5 청년층 부가조사 | 첫 취업까지 평균 **11.2개월** · 미취업 졸업자 중 <strong>48.6%</strong>가 1년 이상(2009년 이후 최고) · 미취업자 주된 활동 <strong>39.3%</strong>가 직업교육·취업시험 준비 |
| 채용 앱 이용자 (2026년 1분기 누적, 앱별) | 잡코리아 **554만** · 사람인 **487만** · 리멤버 **239만** |
| van Hooft 외(2021), Journal of Applied Psychology 106(5) 메타분석 | 구직 과정의 자기 조절·계획 |

구직 중에는 공고(사람인·잡코리아·고용24)·지원 현황(수기)·통근 시간·이력서가 각각 다른 곳에 흩어져 있습니다. 오늘 올라온 공고를 한 화면에서 확인하고 지원·면접·이력서까지 이어서 관리하는 것을 목표로 했습니다.

### 문제 정의

| 문제 | 실제로 무엇이 깨졌나 |
|---|---|
| 조용한 수집 실패 | 채용 사이트 HTML 구조가 바뀌면 파서가 공고를 찾지 못하고, **예외 없이 빈 목록**을 반환해 실제 “공고 없음”과 구분할 수 없음 |
| 외부 조회가 응답을 붙잡음 | 공고 정리 결과에 직원 수(국민연금·DART)·통근 시간(카카오 로컬·ODsay)까지 기다리면 외부 API 속도에 화면이 묶임 |
| 실패와 미발견 혼동 | ‘기업을 찾지 못함’과 ‘외부 호출 실패’를 구분하지 않으면 실패한 조회를 다시 시도할 수 없음 |
| 배포 중 끊김 | 서버 교체 중 기존 요청이 끊기거나, 구버전·신버전이 같은 DB를 잠시 함께 사용할 수 있음 |
| 반복 수집 부담 | 같은 검색어를 사용자마다 반복 요청하면 사이트에 부담이 가고, 사이트 입장에서는 자동 수집이 문제가 될 수 있음 |

### 목표와 지표

- **목표** — 오늘 올라온 공고를 한 화면에서 확인하고 지원·면접·이력서까지 이어서 관리합니다.
- **목표 지표** — 수집 성공률과 수집 → 지원 → 면접 전환(실사용 전환은 미측정).
- **기획 목표 G1~G5** — 한곳에서 이어지는 관리 / 외부 실패 기록 / 먼저 응답 / 확인하고 바꾸기 / 테스트로 확인.

### 범위

| 구분 | 내용 |
|---|---|
| 포함 | 수집 3사(사람인·잡코리아·고용24 — 원티드는 자동화 수집 금지 명시 → 제외) · 외부 조회 API 4종(카카오 로컬·ODsay·국민연금·DART) · REST 컨트롤러 **17개** / HTTP 매핑 **84개** · 엔티티 **25개** |
| 수집 원칙 | 같은 사이트 연속 요청 사이 2초(`app.collect.delay-ms=2000`) · 오늘 공고가 있는 동안 사이트별 최대 2·20·4쪽(사람인·잡코리아·고용24) · 최소 필드(번호·제목·회사·링크·지역) · 원티드 제외 · 재게시 안 함 · 영리 목적 없음. 링크 검사 쿨다운은 5초. 공개 서비스로 운영하려면 고용24 오픈API 같은 공식 API 전환을 먼저 검토합니다 |
| 보관 기간 | 수집 기록 **90일** · 마지막으로 검색에 보인 지 **30일** 지난 공고 삭제(마감, `lastSeenAt`) · 만료 토큰은 만료 하루 뒤 삭제 · 매일 새벽 4시(KST) 정리 |
| 제외 | 포트폴리오·이력서 분석 코칭, 실사용 전환 지표 측정 |

### 내 역할

**1인 프로젝트** — 기획 · 디자인 · Frontend · Backend · 테스트 · 배포 전체

- 수집 파서(3사), 공고 정리·비동기 보강, 지원 현황·면접·이력서(PDF), 할 일, 관리자, 카카오 로그인·JWT
- Docker Compose·Nginx 운영, 무중단 교체 배포와 `check-migrations.sh`
- 테스트: 2026-11-09 코드 스냅샷 직접 집계로 백엔드 `@Test` **408개** + `@ParameterizedTest` 2개(테스트 파일 51개 — `*Test.java` 기준, `JobnoteApplicationTests` 포함 시 52개, Testcontainers MySQL) · 프론트 **301개**(38파일) · JaCoCo Service **분기 80% + 줄 85%** CI 게이트(분기 80.3% 달성 — 코드가 아닌 운영·리포트 측정값)

---

## 2막. 어떻게 설계하고 결정했나

### 아키텍처

```mermaid
flowchart LR
    U["사용자 브라우저"] --> N["Nginx · React"]
    N -->|"/api"| S["Spring Boot"]
    S --> DB[("MySQL 8 · Flyway")]
    S --> J["사람인 · 잡코리아 · 고용24"]
    S --> K["카카오 로그인 · 카카오 로컬"]
    S --> O["ODsay 대중교통"]
    S --> C["국민연금 · DART"]
    G["GitHub Actions"] -->|"main push 배포"| S
```

| 구분 | 구성 | 역할 |
|---|---|---|
| Client | React 19 · Vite | 새 공고·지원 현황·이력서·할 일·관리자 화면 |
| Edge | Nginx — 한 주소 | React 정적 파일과 `/api` 프록시를 같은 주소로 제공 → 쿠키·CORS 설정이 단순해짐 |
| App (동기) | Spring Boot | 공고 URL·본문 파싱(Jsoup), 급여·경력·학력·근무지 정리, 이력서 PDF(PDFBox 3) — 저장 후 즉시 응답 |
| App (커밋 후 비동기) | Spring Boot `TransactionSynchronizationManager.registerSynchronization(...).afterCommit()` + `@Async` | DB 커밋 뒤 직원 수(국민연금·DART, 공고 페이지 표기는 잡코리아만)와 통근 시간(카카오 로컬·ODsay)을 조회해 확인된 값만 갱신 |
| 인증·캐시 | JWT access·refresh (jjwt 0.13) · 카카오 로그인 · Caffeine | 토큰 재발급, 반복 조회 완화, 키워드 결과 공유 캐시 |
| Data | MySQL 8 · Flyway | Flyway 마이그레이션 + JPA 스키마 검증, Docker Compose로 MySQL·백엔드·Nginx 실행 |
| External | 사람인·잡코리아·고용24 · 카카오 로컬·ODsay · 국민연금·DART | 공고 수집, 주소 좌표·대중교통 통근 시간, 기업 직원 수 |

### 핵심 의사결정 (대안 · 트레이드오프)

| 결정 | 검토한 대안 | 선택과 이유 (코드 근거) |
|---|---|---|
| 공고 적합도 | ATS 적합도 점수 / 객관 조건 구조화 | **가중치 기준이 모호한 억지 점수를 내지 않고** 급여·경력·학력·근무지 같은 객관 조건을 구조화하는 쪽으로 범위를 좁힘 |
| 수집 실패 감지 | 예외·로그만 / 0건이면 실패 / 전체 수집 중단 / 브라우저 크롤링 | **한 사이트에서 키워드 묶음의 검색어 수(`searches`, 최대 8 — 실제 요청 수와 다를 수 있음)가 3개 이상인데, 검색 결과 화면을 알아본 횟수(`recognized`)가 0이고 다른 실패도 없으면 구조 변경 가능성으로 기록**(`PostingCollectService.warnIfAllEmpty`, `MIN_KEYWORDS_FOR_EMPTY_WARNING = 3`). 오늘 공고만 받으므로 0건 자체는 흔하기 때문에 받은 수가 아니라 **화면을 알아봤는지**로 판단 |
| 외부 조회 속도 | 모두 동기 / 모두 비동기 / 선응답 + 커밋 후 보강 | **급여·경력·학력·근무지 저장 후 즉시 응답, 직원 수·통근 시간은 DB 커밋 후 비동기 보강** (`FitService`의 `TransactionSynchronization.afterCommit` → `HeadcountLookup`·`CommuteLookup` `@Async`). 조회 중인 결과 id는 메모리 `pending`에 두고 화면은 `headcountPending`/`commutePending` 동안 다시 조회 |
| 실패 구분 | 모두 ‘미발견’으로 저장 / 실패와 미발견 분리 | **‘기업을 찾지 못함’과 ‘외부 호출 실패’를 구분** → 실패는 영구 미발견으로 저장하지 않아 다시 조회 가능. `company_infos` 캐시는 **찾은 회사 30일 / 못 찾은 회사 7일**, 조회 실패는 저장하지 않음 |
| 직원 수 조회 | 한 곳만 / 순차 조회 / 병렬 조회 | 국민연금·DART를 동시에 조회(`CompletableFuture.supplyAsync`, 가상 스레드)하고 **국민연금 우선**. 공고 페이지에 사원 수가 적혀 있으면 그 값을 먼저 활용 |
| URL 읽기 | 임의 URL 허용 / 화이트리스트 | **지원하는 3개 사이트의 공고 주소 패턴만 허용**(`FitPageReader.sourceOf`: https/http, 기본 포트, userInfo 없음, 사람인 `rec_idx`·잡코리아 `GI_Read`·고용24 경로). 링크 검사는 5초에 1번으로 제한(`LINK_COOLDOWN_SECONDS = 5`) |
| 수집 부담 제한 | 요청마다 수집 / 사용자별 / 공유+간격 | 같은 뜻 검색어 묶음(`KeywordVariants`), 같은 키워드는 사용자 간 결과 공유(Caffeine `recentByKeyword`, `share-minutes` 기본 60분, **일부 사이트 실패 시 공유하지 않음**), 같은 사이트 연속 요청 간격(`delay-ms`), 수집 전체는 한 번에 하나(`ReentrantLock`, 겹치면 429), 사용자+키워드 쿨다운. 사이트끼리는 가상 스레드로 동시에 찾음 |
| 예약 수집 중복 실행 | 서버 메모리 락 / 분산 락(Redis·ShedLock) / **DB 조건부 UPDATE** | **`scheduled_job_runs` 행을 조건부 `UPDATE … WHERE last_started_at IS NULL OR last_started_at < now - minGap`으로 먼저 바꾼 쪽만 실행**(`ScheduledJobLock.tryStart`). 배포 중에는 백엔드가 2대라 같은 시각에 둘 다 시작하려 하므로 MySQL 행 잠금으로 한쪽만 1행 갱신. 정리 스케줄러도 같은 잠금 사용 |
| 품질 기준 | 라인 커버리지 / 분기 커버리지 게이트 | **Service 계층 분기 80% + 줄 85% 중 하나라도 미달이면 `./gradlew check` 실패**(`build.gradle` `jacocoTestCoverageVerification`, counter `BRANCH` 0.80 · `LINE` 0.85). PDF 내보내기·공고 링크 읽기 예외 보강으로 분기 73% → **80.3%**(운영·리포트 측정값) |
| 배포 | 중단 교체 / 교체식 무중단 | **새 백엔드를 기존 옆에 띄워 health 확인 후 교체**, 이전 요청 유예 시간, 직전 버전 assets 유지, `check-migrations.sh`로 호환성 깨는 마이그레이션 검사(CI `test` 잡, main push 배포는 기다리지 않음) |
| 인증 | 서버 세션 / JWT access·refresh | **JWT access·refresh(jjwt 0.13) + 카카오 로그인**. 리프레시 토큰 회전(잠금 순서 회원 → 토큰), 이미 회전된 토큰이 **30초 유예(`REUSE_GRACE`) 뒤** 다시 오면 탈취로 보고 모든 기기 로그아웃(`sessionRevoker.endAllSessions`). 유예 안에 다시 와도 새 토큰 없이 `TOKEN_EXPIRED`이고, 차이는 전 기기 로그아웃을 하지 않는 것뿐이다. `users.sessions_valid_from`으로 비밀번호 변경·모든 기기 로그아웃 전 토큰 일괄 거절, 정지 계정 토큰 거절, 관리자 `/api/admin/**`는 DB의 최신 권한 확인. 위험한 작업(카카오 연동·탈퇴 등)은 **5분·1회용 재인증 표**(`ReauthTickets`, 해시만 저장)로 한 번 더 확인 |
| 로그인 시도 제한 | 없음 / IP만 | **계정+IP 5회 · 계정 전체 50회 · IP 30회**(15분 창, `application.properties`의 `app.login.*`), 비밀번호 확인도 회원별 5회. 서버 메모리 캐시라 재시작 시 초기화 |
| 재게시·날짜 보기 | 모든 공고 유지 / 매일 삭제 | 최근 30일 안에 받은 회사·제목이 같은 공고는 **“다시 올라온 공고”**(`REPOST_WINDOW = 30일`)로 넣고 NEW로 세지 않음. 하루 최대 **700건**(`MAX_PER_DAY`), 최근 **7일** 날짜 목록, 검색 조건 최대 **10개** |

<details>
<summary>결정별 포기한 것 · 바꿀 조건</summary>

| 결정 | 포기한 것 | 바꿀 조건 |
|---|---|---|
| 수집 실패 감지 = 화면 인식 0회 | 0건 자체를 실패로 보는 단순함 | 사이트가 빈 결과 화면도 “결과 페이지”로 인식하게 되면 `SearchParser.isResultPage` 규칙을 다시 봐야 함 |
| 선응답 + 커밋 후 보강 | 요청 하나에서 직원 수·통근까지 모두 확정 | 즉시 정확한 통근 정보가 꼭 필요한 화면이 생기면 요청 안 조회 옵션을 별도로 |
| DB 조건부 UPDATE 잠금 | 분산 락 라이브러리 없이 구현 단순 | MySQL이 아닌 저장소로 옮기면 같은 조건부 UPDATE 의미를 다시 구현 |
| 분기 80% + 줄 85% 게이트 | 커버리지를 빠르게 올리는 속도 | 테스트 사이클이 길어지면 Service 계층 범위·임계를 조정 검토(단, 낮추면 회귀 위험) |
| 무중단 교체 배포 | 단순한 단일 컨테이너 배포 | 배포 대상이 늘면 Blue/Green을 오케스트레이터로 |
| JWT + 카카오만 | 자체 비밀번호 계정의 편리함 | 오픈 전 자체 로그인을 켤 경우 이메일 인증·비밀번호 정책 추가 |

</details>

### 데이터와 API 설계

<details>
<summary>공고 정리 처리 흐름 (sequenceDiagram)</summary>

```mermaid
sequenceDiagram
    participant U as 사용자
    participant S as Spring Boot
    participant DB as MySQL
    participant E as 외부 API
    U->>S: 공고 URL 또는 본문 입력
    alt URL 입력
        S->>S: 허용 사이트·경로 검사 (3사 패턴만)
        S->>E: 공고 페이지 읽기 (트랜잭션 밖)
        E-->>S: 본문과 메타데이터
    else 본문 직접 입력
        S->>S: 입력 텍스트 사용
    end
    S->>S: 급여·경력·학력·근무지 등 정리
    S->>DB: 결과 저장 · 응답
    S-->>U: 공고 정리 결과 반환 (즉시)
    Note over S,E: 커밋 뒤 비동기 보강
    S->>E: 직원 수(국민연금·DART) · 통근(카카오·ODsay)
    E-->>S: 결과 또는 실패
    S->>DB: 확인된 값만 갱신 (실패는 저장 안 함)
```

</details>

**DB 핵심 테이블** (엔티티 25개 · 테이블 28개 · 마이그레이션 22개 — SQL `CREATE TABLE` 27개 + V14 Java 마이그레이션 `company_memos`)

| 테이블 | 핵심 컬럼·제약 |
|---|---|
| `users` | `email` UNIQUE, `password_hash`(BCrypt), `kakao_id` UNIQUE, `role`(USER/ADMIN), `status`(ACTIVE/SUSPENDED), `sessions_valid_from`(이전 토큰 거절) |
| `applications` | 한 지원 카드, `user_id` FK, `company_name`·`company_key`(회사 묶음), `position`, `url`, `source`, `stage`·`failed_stage`, `applied_at`·`deadline`, `memo`, `fit_check_id` |
| `application_interviews` | 회차 `sort_order`, `round_name`, `scheduled_at`, `location`, `questions`·`regrets`, `memo` |
| `new_postings` | **공용 수집 공고**: `source`, `external_id`, `title`, `company_name`, `url`, `region`, `first_seen_at`, `last_seen_at`(마감 판단) |
| `crawl_logs` | 수집 기록(90일 보관): `source`, `keyword`, `started_at`, `finished_at`, `status`, `found_count`, `new_count`, `error_message` |
| `fit_checks` | 공고 정리 결과: `user_id`·`resume_id`, `source`·`url`, `title`, `company_name`, `salary_min`·`salary_max`, `career_min_years`, `education_req`, `employee_count`, `work_lat`·`work_lng`, `commute_minutes` |
| `company_infos` | 직원 수 캐시(찾은 회사 30일 / 못 찾은 회사 7일) |
| `search_conditions` | 사용자별 검색 조건, 사용자당 최대 10개(`MAX_CONDITIONS`) |
| `user_new_postings` | 사용자별 새 공고·읽음 상태(공용 `new_postings`와 분리) |
| `resumes` + 하위 8종 | 이력서·경력·학력·활동·자격(자격증·어학·수상 구분)·인·적성·자소서·포트폴리오·스킬 |
| `scheduled_job_runs` | 스케줄러 실행 기록(조건부 UPDATE 잠금·중복 실행 방지) |

> 엔티티로 매핑되지 않은 테이블 3개: `scheduled_job_runs`(JDBC)·`resume_skills`(@JoinTable)·`interview_checklist_items`(@CollectionTable). 여기에 V14 Java 마이그레이션의 `company_memos`를 더해 테이블은 총 28개입니다.

**API 도메인** (REST 컨트롤러 17개 · HTTP 매핑 84개)

| 도메인 | 담당 | 컨트롤러 |
|---|---|---|
| 인증·계정 | 가입·로그인·재발급·로그아웃, 카카오 로그인, 프로필·비밀번호·탈퇴·재인증 | `AuthController`, `AccountController`, `ProfileController` |
| 새 공고·수집 | 오늘 공고·날짜별 보기·읽음, 검색 조건 CRUD·지금 찾아보기, 제외 단어, 기술 사전 | `PostingController`, `SearchConditionController`, `ExcludeWordController`, `SkillController` |
| 지원·면접·메모·할 일 | 지원 카드 CRUD, 링크로 등록, 단계 이동(단건/벌크), 면접, 중복 검사, 가져오기, 통계 | `JobApplicationController`, `CompanyMemoController`, `ReminderController` |
| 공고 정리(Fit) | 정리 요청·목록·상세·삭제, 첨삭 프롬프트, 지원 현황으로 추가 | `FitController` |
| 이력서 | CRUD, PDF 업로드·다운로드·내보내기, 사진, 포트폴리오 파일 | `ResumeController` |
| 관리자 | 수집 사이트 토글·지금 수집·수집 기록, 회원 상태·통계, 기술 키워드, 핑 | `AdminCollectController`, `AdminUserController`, `AdminSkillController`, `AdminPingController` |
| 헬스체크 | 공개 헬스체크(`GET /api/health`) | `HealthController` |

**요청·응답 계약 메모**

- 공고 정리 결과는 저장 후 즉시 반환하고, 직원 수·통근은 `headcountPending`/`commutePending`이 true인 동안 화면이 다시 조회합니다. 보강 실패는 공고 기본 응답을 막지 않습니다.
- 오늘 공고는 하루 최대 700건·최근 7일 날짜 목록, 아침(정오 전) 수집은 **어제 18시 이후** 공고까지 포함합니다(`TodayPostings.Window`).
- 수집 기록은 사이트·키워드별 성공/실패(`CrawlLog`)이고, 여러 검색어가 모두 실패로 보일 때만 `ALL_KEYWORDS` 실패 1건을 남깁니다.
- `check-migrations.sh`로 V13 이후 마이그레이션을 CI `test` 잡에서 검사합니다(아래 4막 참고). 이 검사는 `test` 잡에만 있고 `deploy` 잡은 `needs: test`가 없어, PR에서는 검사 실패로 표시되지만 main push 배포는 마이그레이션 검사·테스트·커버리지 결과를 기다리지 않습니다.

---

## 3막. 어떻게 만들고 해결했나

### 구현 포인트

- **수집** — 사이트별 파서 분리(`SearchParser`, `SaraminSearchParser`, `JobkoreaSearchParser`, `Work24SearchParser`, `JsoupPageFetcher`). 오늘 공고가 있는 동안 사이트별 `maxPages()`까지 쪽을 넘깁니다(사람인 2 · 잡코리아 20 · 고용24 4쪽). 사이트마다 파서가 구조를 못 알아보면 예외 대신 빈 목록을 돌려주고, 1쪽에서 파싱 결과가 있거나 `parser.isResultPage(html)`이면 `recognized`로 셉니다. 같은 사이트 연속 요청 사이 2초(`app.collect.delay-ms=2000`), 같은 뜻 검색어는 `KeywordVariants`로 묶고, 본문 전체를 찾는 사이트는 띄어쓰기·하이픈·대소문자만 다른 검색어를 한 번만 찾습니다. 실패하면 1번 다시 시도하고, 두 번째 쪽부터 실패하면 그때까지 읽은 공고만 사용합니다.
- **조용한 실패 감지** — `collectSource()`에서 사이트별로 `searches`(키워드 묶음의 검색어 수, 최대 8 — 본문 전체를 찾는 사이트는 철자만 다른 검색어를 한 번만 요청하므로 실제 요청 수와 다를 수 있음)와 `recognized`·`failed` 증분을 세고, `warnIfAllEmpty(source, searches, recognized, anyFailed)`가 `searches >= 3 && recognized == 0 && !anyFailed`일 때만 `CrawlLog.fail(source, ALL_KEYWORDS, now, "키워드 N개 모두 공고 0건: 사이트 구조가 바뀌었는지 확인이 필요해요")`을 저장하고 `SourceSetting.recordFailure(now)`를 호출합니다. 관리자는 수집 기록과 연속 실패 수를 보고 “지금 수집”으로 꺼진 사이트도 점검할 수 있습니다.
- **오늘 공고·재게시** — 9시 수집은 어제 18시 이후 공고까지, 18시 수집은 오늘 공고만 읽습니다. 수동 수집은 정오 전이고 그날 9시 수집이 아직 안 끝났으면 9시 규칙(어제 18시 이후)을, 그 뒤면 오늘 공고만 읽습니다(`manualTally`). 등록 시각을 아는 사이트(잡코리아)는 시각으로, 날짜만 아는 사이트는 어제 18시 수집에서 이미 받은 번호(`EveningRun`)로 자릅니다. 최근 30일 안에 같은 회사·제목으로 받은 공고는 “다시 올라온 공고”로 표시하고 NEW로 세지 않습니다(숨기지 않음).
- **공고 정리** — URL 또는 본문 입력 → `FitPageReader.sourceOf()` 허용 사이트·경로 검사 → 페이지 읽기(트랜잭션 밖) → `FitTextParser`가 급여·경력·학력·근무지 등 정리 → 저장 후 즉시 응답 → 커밋 후(`TransactionSynchronization.afterCommit`) `HeadcountLookup`·`CommuteLookup` 비동기 실행. 주소가 “서울 영등포구”처럼 시·구까지만 있으면 회사 위치를 찾아 바꾸고, 못 찾으면 구 중심으로 통근을 계산하지 않습니다(엉뚱한 값 방지).
- **직원 수·통근 보강** — 국민연금·DART 동시 조회(국민연금 우선), 잡코리아 공고 페이지의 사원 수 표기 활용(사람인·고용24는 전달 없음), `company_infos` 캐시(찾음 30일/못 찾음 7일), 조회 실패는 저장하지 않음. 통근은 카카오 로컬 좌표 → ODsay 대중교통, 집 주소를 못 찾으면 이유와 카카오맵 링크를 안내합니다. 목록을 볼 때 통근 계산이 안 된 결과는 한 번 더 시도하되 같은 결과를 반복 호출하지 않도록 `commuteRetried`로 막습니다.
- **지원 현황·면접·이력서** — 지원 카드·단계 이력·벌크 단계 이동, 링크로 지원 등록, 중복 검사, 공고 정리에서 카드 생성. 이력서는 작성·PDF 가져오기(PDFBox 3, 사람인 PDF 파싱은 화면 `parseSaraminPdf.js`도 사용)·PDF 내보내기(`ResumeExportService`)·사진·포트폴리오 파일. 파일 저장은 DB 변경과 묶어 **커밋 뒤 삭제**(`ResumeFileStorage`의 `afterCommit`/`deleteOnRollback`)로 개인정보 파일이 남지 않게 합니다.
- **할 일·관리자** — 취업 준비 항목 등록·진행 관리 / 이용 현황, 회원 상태, 수집 사이트 토글, 지금 수집(진행 중 429), 수집 기록, 기술 사전. 관리자 계정을 정지하면 400, 관리자 아닌 요청은 403입니다.
- **인증** — JWT access·refresh(jjwt 0.13), 리프레시 쿠키(`app.cookie.secure`), 토큰 해시 저장(`TokenHash`), 재발급은 **회원 행 → 토큰 행** 잠금 순서(비밀번호 변경의 토큰 전체 폐기와 겹쳐도 폐기를 피하지 못함). 이미 회전된 토큰이 30초 유예 밖에서 다시 오면 모든 기기 세션 종료, `sessions_valid_from`으로 모든 기기 로그아웃 전 토큰 거절, 정지 회원 토큰 거절, 재인증 표(5분·1회용·해시 보관). 로그인 시도 제한은 계정+IP 5회·계정 전체 50회·IP 30회(15분 창).
- **정리 스케줄러** — 매일 새벽 4시(KST), `ScheduledJobLock.tryStart("cleanup", 1시간)`으로 다중 서버에서도 한 번만 실행. 만료 토큰(만료+1일)·수집 기록(90일)·마지막으로 검색에 보인 지 30일 지난 공고(`lastSeenAt`)·빈 회사 키 보정을 단계별 트랜잭션으로 처리해 한 단계가 실패해도 나머지는 계속합니다.

### 트러블슈팅

#### ① 채용 사이트 구조가 바뀌면 수집 0건이 성공처럼 보임

- **문제** — 채용 사이트 HTML 구조가 바뀌면 파서가 공고를 찾지 못하고, 예외 없이 빈 목록을 반환해 실제 “공고 없음”과 구분하기 어려움
- **원인** — 사이트별 HTML 구조를 기준으로 제목·회사·링크를 추출하므로 외부 사이트 화면 변경에 영향을 받음. 파서가 구조를 못 알아보면 예외 없이 빈 목록을 돌려주는 것이 설계였음
- **해결** — 한 사이트에서 **검색어 3개 이상을 실제로 찾았는데 검색 결과 화면을 알아본 횟수(`recognized`)가 0이고 다른 실패도 없을 때** 구조 변경 가능성을 기록(`CrawlLog.fail` + `SourceSetting.recordFailure`). “오늘 공고만 받으므로 0건 자체는 흔하다. 그래서 받은 수가 아니라 화면을 알아봤는지로 본다.” 파서 검증용 페이지와 `SearchParserTest`(fixture HTML) 보관
- **결과** — 새 공고가 없는 날은 성공, 화면 구조가 바뀐 날만 관리자 수집 기록에 “확인 필요” 신호가 남음. 확정 판정이 아니라 사람이 확인하는 신호

#### ② 직원 수 · 통근 시간 조회가 공고 정리 응답을 늦춤

- **문제** — 공고를 읽은 뒤 외부 API로 기업·통근 정보를 모두 받아야 결과를 보여주면 외부 응답 속도에 화면이 묶임
- **원인** — 직원 수는 국민연금·DART, 통근 시간은 주소 좌표와 대중교통 경로처럼 별도 외부 조회가 필요함
- **해결** — 급여·경력·학력·근무지 등은 저장 후 즉시 반환, 직원 수·통근 시간은 **DB 커밋 뒤** `@Async`로 보강(`FitService`의 `TransactionSynchronization.afterCommit`). ‘기업을 찾지 못함’과 ‘외부 호출 실패’를 구분하고, 실패는 저장하지 않아 다시 시도 가능. 캐시는 찾음 30일/못 찾음 7일
- **결과** — 외부 정보가 늦어도 공고의 기본 내용은 먼저 확인 가능. 조회 중인 결과는 `pending` 플래그로 화면이 다시 조회

#### ③ 새 버전 배포 중 기존 요청과 DB 변경이 겹침

- **문제** — 서버를 교체하는 동안 기존 요청이 끊기거나, 구버전과 신버전이 같은 DB를 잠시 함께 사용할 수 있음
- **원인** — 컨테이너 교체·프론트 자산·DB 마이그레이션 호환성을 따로 맞춰야 함
- **해결** — 새 백엔드를 기존 옆에 띄워 health 확인 후 기존 컨테이너 종료, 이전 요청 유예 시간(graceful shutdown 최대 20초), Nginx가 거절된 요청을 새 백엔드로 재전송, 새 화면은 옛 백엔드가 내려간 뒤 링크 교체, 직전 버전 assets 7일 유지. CI `test` 잡에서 `check-migrations.sh`로 **V13 이후** 마이그레이션의 `DROP TABLE/COLUMN`(인덱스·제약 제외), `RENAME`/`CHANGE`/`MODIFY`/`ALTER COLUMN`, 기본값 없는 `NOT NULL ADD`를 검사해 검사 실패로 표시하고(PR에서는 검사 실패로 표시), 꼭 필요하면 파일에 `-- zero-downtime: reviewed`를 적게 함. Java 마이그레이션(`V14__company_key.java`)은 자동 검사가 안 되므로 반드시 표시
- **결과와 한계** — 일반적인 백엔드 교체 중단을 줄임. MySQL 설정 변경으로 DB 컨테이너를 다시 만들 때는 중단 가능. main push에서 `test`와 `deploy` 잡이 **서로 의존 없이 병렬**(deploy에 `needs: test` 없음)이라 테스트·마이그레이션 검사·커버리지 성공을 기다리지 않고 배포가 시작됨

#### ④ 테스트 분기 커버리지 80.3% 상향 및 CI 품질 게이트 구축

- **문제** — 공고 수집 파싱·다중 지원 상태 변경 등 복잡한 로직에서 예외 분기가 누락되면 운영 중 NPE·데이터 정합성 오류가 발생할 수 있음
- **원인** — 단순 라인 커버리지만으로는 조건문·예외 처리의 모든 경로(Branch)를 검증하기 어려움
- **해결** — JaCoCo로 Service 계층 **분기 80%와 줄 85%를 둘 다** `jacocoTestCoverageVerification`으로 강제하고 `check`가 이를 의존하게 해 `./gradlew build`(CI)가 미달이면 실패. PDF 내보내기·공고 링크 읽기의 예외 경우를 테스트로 채워 분기 커버리지 **73% → 80.3%**
- **결과** — 예외 분기 누락으로 인한 잠재 결함을 CI 검사 실패로 표시(커버리지 미달 시 PR CI 검사 실패로 표시). GitHub 브랜치 보호 설정으로 병합 자체를 막는지는 저장소 설정이라 코드로 확인하지 못했고, main push 배포는 이 검사 결과를 기다리지 않음

#### ⑤ 같은 키워드를 여러 사용자가 눌러도 사이트에는 한 번만 요청

- **문제** — 사용자마다 같은 검색어를 반복 수집하면 사이트 부담이 커지고 차단 위험이 높아짐
- **원인** — 사용자 조건별로 매번 사이트를 호출하는 구조였음
- **해결** — `KeywordVariants.groupKey`로 같은 뜻 검색어를 묶어 조건을 합치고, “지금 찾아보기” 결과를 `recentByKeyword`(Caffeine)에 `share-minutes` 동안 저장해 다른 사용자가 같은 키워드를 누르면 사이트를 다시 부르지 않고 결과를 나눠 줌. 일부 사이트가 실패한 결과는 공유하지 않음. 사이트에는 같은 사이트 연속 요청 사이 2초·사이트별 최대 2·20·4쪽·허용 경로만
- **결과** — 사이트 요청 수를 줄이고, 같은 공고를 두 사용자가 동시에 저장하다 고유키가 충돌하지 않도록 수집 전체를 `ReentrantLock` 한 번에 하나로 제한(겹치면 429)

### 핵심 코드·쿼리 근거

<details>
<summary>조용한 실패 판정 · 스케줄러 잠금 · 마이그레이션 검사 규칙 (코드 발췌 요약)</summary>

```java
// PostingCollectService.warnIfAllEmpty — 파서가 구조를 못 알아보면 빈 목록을 돌려줘서 "성공 0건"으로만 남는다
if (keywords < MIN_KEYWORDS_FOR_EMPTY_WARNING /* 3 */ || recognized > 0 || anyFailed) return;
crawlLogRepository.save(CrawlLog.fail(source, CrawlLog.ALL_KEYWORDS, now,
        "키워드 " + keywords + "개 모두 공고 0건: 사이트 구조가 바뀌었는지 확인이 필요해요"));
sourceSettingRepository.findBySource(source).ifPresent(s -> s.recordFailure(now));

// ScheduledJobLock.tryStart — 배포 중 백엔드 2대가 같은 시각에 깨어도 1행 갱신을 얻은 한쪽만 실행
int updated = jdbc.update("UPDATE scheduled_job_runs SET last_started_at = ? "
        + "WHERE name = ? AND (last_started_at IS NULL OR last_started_at < ?)", now, job, now.minus(minGap));
return updated == 1;
```

- 마이그레이션 검사(`docker/check-migrations.sh`): `CHECK_FROM = 13`, `-- zero-downtime: reviewed`가 있는 파일은 건너뜀, Java 마이그레이션은 reviewed 표시가 없으면 실패. ALTER 문 안의 변경을 한 줄씩 나눠 검사하고 인덱스·제약·기본값 관련 `DROP`은 허용.
- 하루 한도·표시 규칙: `MAX_PER_DAY = 700`, `RECENT_DAYS = 7`, `MAX_CONDITIONS = 10`, `REPOST_WINDOW = 30일`.
- `build.gradle`: `jacocoTestCoverageVerification` — Service 패키지 `BRANCH` 0.80 · `LINE` 0.85, `check`가 의존.

</details>

---

## 4막. 어떻게 운영하고 검증했나

### 배포 · 운영

1. 새 백엔드를 기존 백엔드 옆에 띄우고 health 응답을 확인한 뒤 기존 컨테이너 종료
2. 이전 요청이 끝날 유예 시간(graceful shutdown 최대 20초)을 두고, Nginx가 거절된 요청을 새 백엔드로 다시 보냄. 프론트 빌드는 새 백엔드 확인 후 공개
3. 오래된 화면이 지연 로딩하는 파일도 찾을 수 있도록 직전 버전 assets 7일 유지
4. CI `test` 잡에서 `check-migrations.sh` 실행 — V13 이후 마이그레이션의 컬럼·테이블 삭제, 이름·형식 변경, 기본값 없는 NOT NULL 추가를 검사해 검사 실패로 표시(예외: `-- zero-downtime: reviewed`, Java 마이그레이션은 사람이 확인 후 표시). 단 이 검사는 `test` 잡에만 있고 `deploy` 잡은 `needs: test`가 없어 main push 배포가 검사 결과를 기다리지 않음

### 운영 지표 (2026.10.29 – 11.14, 17일)

| 항목 | 값 | 측정 조건 |
|---|---|---|
| 수집 공고 | **3,256건** | 2026.10.29 – 11.14 · 30일 보관 |
| 수집 성공률 | **53회 100% (실패 0건)** | 한 번 수집 시 3개 사이트 모두 목록을 불러오면 성공(새 공고가 없어도 성공)으로 기록 |
| 테스트 | 백엔드 `@Test` **408개** + `@ParameterizedTest` 2개(테스트 파일 51개 — `*Test.java` 기준) · 프론트 **301개**(38파일) | 2026-11-09 코드 스냅샷 직접 집계. 발표 시점 덱 기준은 백엔드 350개(44파일) · 프론트 267개 |

> 운영 수치(공고 3,256건·53회·성공률 100%)는 운영 로그 기록이고, 분기 73% → 80.3%는 기존 측정 리포트 기준입니다(2026-11-09 스냅샷에 리포트 파일은 없어 코드로는 확인할 수 없음).
| 규모 | REST 컨트롤러 **17개** / HTTP 매핑 **84개** · 엔티티 **25개** | 3사 수집 · 1주 개발 + 17일 운영 · 1인 |

### 테스트 · 검증 결과

| 검증 | 내용 | 결과 |
|---|---|---|
| 수집 운영 | 2026.10.29~11.14 17일 운영 기록 | **공고 3,256건 · 53회 · 성공률 100%(실패 0건)** |
| 조용한 실패 감지 | 한 사이트 검색어 3개 이상 & `recognized == 0` & 다른 실패 없음 | 관리자가 확인할 수 있는 ‘확인 필요’ 신호 저장 · `SearchParserTest` + fixture HTML 보관 |
| 테스트 | 백엔드 `@Test` 408개 + `@ParameterizedTest` 2개(테스트 파일 51개 — `*Test.java` 기준, Testcontainers MySQL) · 프론트 301개(38파일) | 통과 · 주요: `Controller/*ApiTest`, `SessionSecurityTest`, `TokenLifecycleTest`, `DoubleSubmitTest`, `AdminAccessTest`, `SearchParserTest`, `PostingRepostTest`, `TodayPostingsTest`, `FitCommuteApiTest`, `ResumePdfApiTest`, `Repository/CompanyKeyMigrationTest` |
| 커버리지 게이트 | JaCoCo Service 계층 **분기 80% + 줄 85% 중 하나라도 미달이면** `./gradlew build`(=`check`) 실패. 분기 73% → **80.3%**(측정값) | CI 검사에서 자동 검증 · main push 배포는 결과를 기다리지 않음 (GitHub 브랜치 보호 설정으로 merge 자체를 막는지는 미확인) |
| 마이그레이션 | `check-migrations.sh` (V13 이후, CI `test` 잡) | PR에서는 검사 실패로 표시(main push 배포는 결과를 기다리지 않음) |
| 미검증 | 실사용 트래픽의 수집 → 지원 → 면접 전환, 지원 후 확정 전환 | 미측정 |

### 성과 지표

- 운영 **공고 3,256건** · **17일 53회 수집 성공률 100%(실패 0건)**
- **Service 계층 분기 73% → 80.3%**(측정값) · CI 게이트 **분기 80% + 줄 85%** · 백엔드 `@Test` **408개** · 프론트 **301개** (2026-11-09 스냅샷 집계)
- REST 컨트롤러 **17개** / HTTP 매핑 **84개** · 엔티티 **25개** · 조용한 실패 감지(검색 결과 화면 인식 0회 규칙)

### 한계 · 다음 단계

- **배포 파이프라인** — main push에서 `test`와 `deploy` 잡이 병렬(`deploy`에 `needs: test` 없음)이라 테스트 성공 후 배포가 보장되지 않음 → `needs: test` 한 줄로 순서를 고정하는 것이 다음 단계
- **DB 컨테이너** — MySQL 설정 변경으로 DB 컨테이너를 다시 만들 때 중단이 생길 수 있음
- **수집 잠금·상태의 범위** — **예약 수집(9시·18시)·정리 스케줄러는 `scheduled_job_runs` 조건부 UPDATE로 DB에서 중복 실행을 막음**(백엔드 2대에서도 한 번만) / **“지금 찾아보기”·관리자 지금 수집의 `ReentrantLock`, 키워드 공유 캐시(Caffeine), 직원 수·통근 진행 상태(`pending`), 아침/저녁 수집 기준 시각(`morningRunDoneOn`, `eveningRunFinishedAt`), 로그인 시도 제한, 재인증 표(`ReauthTickets` Caffeine — 배포 중 2대면 다른 서버에서 발급한 표를 거절), 링크·키워드 쿨다운(`PostingService`·`FitService`·`ApplicationLinkService`)은 서버 메모리**라 재시작·다중 서버에서는 보장되지 않음
- **사용자 지표** — 실사용 트래픽의 수집 → 지원 → 면접 전환과 지원 후 확정 전환 지표는 미측정
- **수집 권리·약관** — 저장은 번호·제목·회사·링크·지역만, 원티드는 직접 읽지 않고, 같은 사이트 연속 요청 사이 2초·사이트별 최대 2·20·4쪽·허용 경로만 요청(링크 검사는 5초에 1번). 공개 서비스로 운영하려면 고용24 오픈API 같은 공식 API 전환을 먼저 검토
- **다음 기능** — 지금 올린 공고 기준으로 포트폴리오·이력서를 분석해 보완점을 코칭하는 기능을 다음 단계로 둠
- **수치 기준 메모** — 이 문서의 코드 관련 수치는 2026-11-09 코드 스냅샷 직접 집계이고, 2026.10 발표 자료의 수치(백엔드 350·프론트 267·REST API 78개)와 다른 항목은 발표 뒤 스냅샷 시점 차이임. 운영 수치(공고 3,256건·53회·100%)는 운영 로그, 분기 73% → 80.3%는 기존 측정 리포트 기준(스냅샷에 리포트 없음)

---

## 부록. 시연 · 기술 스택

<details>
<summary>시연 GIF 6개</summary>

### 1. 새로운 채용 공고 (사람인 · 잡코리아 · 고용24 수집)
![새 공고](gifs/jobnote_01_new_postings.gif)

### 2. 지원 현황과 면접 기록
![지원 현황과 면접 기록](gifs/jobnote_02_applications.gif)

### 3. 이력서 (작성 · PDF 가져오기 · 내보내기)
![이력서](gifs/jobnote_03_resume.gif)

### 4. 공고 정리와 통근 정보
![공고 정리와 통근 정보](gifs/jobnote_04_posting_summary.gif)

### 5. 할 일
![할 일](gifs/jobnote_05_todo.gif)

### 6. 관리자
![관리자](gifs/jobnote_06_admin.gif)

</details>

### 기술 스택 (선택 이유)

| 기술 | 고른 이유 | 확인 방법 |
|---|---|---|
| Spring Boot · JPA · Flyway | 3사 수집·공고 정리·지원 현황을 한 애플리케이션에서 다루고 스키마 변경 이력을 남김 | Flyway 마이그레이션 22개 + JPA 스키마 검증 · Docker Compose(MySQL·백엔드·Nginx) |
| Jsoup · PDFBox 3 | 채용 공고 HTML 파싱과 이력서 PDF 가져오기·내보내기 | PDF 내보내기·공고 링크 읽기 예외 테스트 보강 |
| JUnit · Testcontainers(MySQL) · JaCoCo | 실제 MySQL 컨테이너에 붙여 회귀 검증, Service 분기 80%·줄 85% 커버리지 게이트 | 백엔드 `@Test` 408개(테스트 파일 51개) · 분기 80.3%(측정값) · `./gradlew build` 실패 기준 |
| Vitest | 프론트 컴포넌트·화면 테스트 | 프론트 301개(38파일) |
| Nginx · Docker Compose | 화면과 API를 한 주소로 제공하고 컨테이너로 실행 | 한 주소 구성 · 무중단 교체 배포 |
| GitHub Actions | PR 검사·마이그레이션 검사와 main 배포 자동화 | `check-migrations.sh`(CI `test` 잡) · 배포 워크플로(`deploy`는 `needs: test` 없음) |
| JWT(jjwt 0.13) · 카카오 로그인 | access·refresh 토큰 재발급, 세션 무효화(`sessions_valid_from`), 소셜 로그인 | 인증 모듈 테스트(`TokenLifecycleTest`, `DoubleSubmitTest`, `SessionSecurityTest` 등) |

**세부 기술** — Java 21 · Spring Boot 4.1 · Spring Security · JPA · Validation · Caffeine / JWT(jjwt 0.13, access·refresh) · 카카오 로그인 / React 19 · Vite · React Router 6 · Axios · Phosphor Icons / MySQL 8 · Flyway / Jsoup · PDFBox 3 / Docker Compose · Nginx · GitHub Actions / 카카오 로컬 · ODsay · 국민연금 · DART


<img src="https://hamzzy-jobs.pages.dev/px/gh/jobnote.gif" width="1" height="1" alt="">
