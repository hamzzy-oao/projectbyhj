# VANITY (나만의 화장대)

> 보유 화장품과 피부 기록을 바탕으로 성분을 확인하고, 나에게 맞는 사용 루틴을 관리하는 웹 서비스

**기간** 2026.10.13 – 2026.10.20 (약 1주) · **팀** 1인 — 기획 · 디자인 · Frontend · Backend · 테스트 · 배포  
**코드** 비공개 저장소 (면접·요청 시 열람 가능) · **데모** 운영 종료 (시연 GIF · 상세 문서 참고)  
**포트폴리오** [프로젝트 포트폴리오 보기 →](https://hyeonji-portfolio.pages.dev/from/github)

## 한눈에 보기

| 구분 | 내용 |
|---|---|
| 무엇을 | 내가 보유한 화장품의 전성분을 사진·링크·붙여넣기로 등록해 성분 사전과 맞추고, 안 맞는 성분·제품끼리의 조합·루틴·피부 일지·퍼스널컬러를 한 화장대에 묶은 서비스 |
| 누가 | 1인 — 기획 · 디자인 · Frontend · Backend · 테스트 · 배포 전체 |
| 핵심 결과 | 동시 저장 교착 해결(잠금 순서 고정, **4명 동시 저장 500 0건** — 1명 이상 성공·나머지 409) · 성분 매칭 **EXACT → ALIAS → FUZZY → UNMATCHED** · 브라우저 OCR(**failed 제외 · unsure는 경고와 함께 채움 · good은 그대로 채움, 저장은 사용자 확인**, 10-26 보완) · 이미지 서버 미전송 |
| 규모 | 컨트롤러 **19개** / HTTP 매핑 **65개**(2026-12-15 코드 스냅샷) · MySQL **테이블 20** · Flyway 마이그레이션 **22개(V1~V22)** · 테스트 파일 백엔드 **105개** · 프론트 **37개** |
| 검증 | `*SecurityTest.java` **24개** + `CsrfRegressionTest` 1개 통과 · `ProductConfirmConcurrencyTest` 3개 시나리오 · JaCoCo service **LINE 80%** 게이트 · OCR 실측 신뢰도 **90**(성분 19개 중 17개 판독) |

## 목차

- [1막. 왜 만들고 무엇을 풀었나](#1막-왜-만들고-무엇을-풀었나)
    - 기획 배경 · 문제 정의 · 목표와 지표 · 범위 · 내 역할
- [2막. 어떻게 설계하고 결정했나](#2막-어떻게-설계하고-결정했나)
    - 아키텍처 · 핵심 의사결정(대안·트레이드오프) · 데이터와 API 설계 · 보안 설정
- [3막. 어떻게 만들고 해결했나](#3막-어떻게-만들고-해결했나)
    - 구현 포인트 · 트러블슈팅 · 핵심 코드 근거
- [4막. 어떻게 운영하고 검증했나](#4막-어떻게-운영하고-검증했나)
    - 배포·운영 · 테스트·검증 결과 · 성과 지표 · 한계와 다음 단계
- [부록. 시연 · 기술 스택](#부록-시연--기술-스택)

---

## 1막. 왜 만들고 무엇을 풀었나

### 기획 배경

| 근거 | 내용 |
|---|---|
| EWG 2023 | 하루 평균 사용 제품 **11~13개** (여성 13 · 남성 11) |
| 성신여대 연구 | 살 때 성분을 확인하는 비율 **20.7%** |
| Acta Derm-Venereol (환자 1,075명) | 피부 반응을 경험한 비율 **47.3%** |
| 대한화장품협회 성분사전 | 같은 성분이 **4가지 이름**으로 표기 |

성분 검색에서 끝나던 화장품 관리를 개봉 유통기한·성분 충돌·피부 기록·마스크팩 주기까지 한 플래너로 묶고, 사진 한 장 OCR로 등록 부담을 낮추는 것이 목표였습니다. 타겟은 성별·나이가 아니라 **행동** — 여러 제품을 겹쳐 쓰고, 안 맞은 경험이 있고, 사기 전에 기록과 비교하는 사람 — 으로 정의했습니다. 모든 판정은 코드 규칙이며 의료 진단이 아닙니다.

### 문제 정의

| 문제 | 실제로 무엇이 깨졌나 |
|---|---|
| 동시 저장 교착 | 두 사용자가 같은 성분표를 거의 동시에 저장하면 확인 기록을 넣는 순간 DB가 성분 버전에 **공유 잠금**을 걸어 서로 기다리는 교착 상태 → 한쪽 저장이 강제로 취소됨 |
| OCR 결과 불확실 | 캡처 크기와 화질에 따라 정확도 차이가 크고, 작은 캡처·흐린 글자·글자 없는 그림에서 엉뚱한 결과가 그대로 성분 칸에 들어갈 수 있음 |
| 성분명 표기 차이 | 원문 표기와 식약처 사전의 표준명·이명이 항상 같지 않고, 하나의 이명이 여러 성분에 대응할 수 있음 |
| 개인정보 | 전성분 캡처·얼굴 사진을 서버로 보내면 이미지가 남음 |
| 판단의 재현성 | 같은 기록으로 매번 다른 답이 나오는 LLM 판정은 “왜 이 경고가 떴는지” 설명하기 어려움 |

### 목표와 지표

- **목표** — 개봉 유통기한·성분 충돌·피부 기록·마스크팩 주기까지 한 플래너로 묶고, 사진 한 장 OCR로 등록 부담을 낮춥니다.
- **목표 지표** — 등록 완료율 · 성분 수정률 · 루틴 체크 리텐션 (아직 실사용 로그로 측정하지 못했습니다. 발표 자료의 지표 표도 “측정 후 채웁니다”로 비어 있습니다).
- **설계 기준** — 같은 입력이면 항상 같은 결과(순수 함수 규칙) · 불확실성은 숨기지 않고 사용자 확인으로 넘김 · 이미지는 브라우저 밖으로 보내지 않음.

### 범위

| 구분 | 내용 |
|---|---|
| 포함 | 인증·회원 · 화장대·제품·성분표 · 성분 추출·매칭 · 화장대 분석·비교 · 피부 기록·퍼스널컬러 · 루틴·새 제품 테스트 · 관리자 — 컨트롤러 **19개** / HTTP 매핑 **65개**, MySQL 테이블 **20**, Flyway 마이그레이션 **22개(V1~V22)** |
| 테스트 | 백엔드 테스트 파일 **105개**(`*SecurityTest.java` **24개** + `CsrfRegressionTest` 1개) · 프론트 테스트 파일 **37개**(Vitest · Testing Library) |
| 제외 | 개봉 유통기한·마스크팩 사용일 알림(플래너 설계 범위, 미구현), OCR 표본 확대·임계 재측정, 공식몰 자동 크롤링 |
| 수치 메모 | 코드 관련 수치는 **2026-12-15 백업 스냅샷 직접 집계**입니다. 2026.10 발표 시점의 포트폴리오 수치(컨트롤러 20·매핑 68·보안 테스트 클래스 25·테스트 파일 106·Flyway V1~V17)와 다른 항목은 (1) 발표 기간(10.13~10.20) 뒤 작업(**10-24 V14~V16**, **10-26 OCR·제품 출처 V17**, **10-30 리뷰·정리 V18~V20**, **10-31 사진 AI 삭제 V21~V22**)이 스냅샷에 포함된 점, (2) 컨트롤러·매핑·보안 테스트·테스트 파일 수치가 오히려 줄어든 점(20→19, 68→65, 25→24, 106→105)은 추가 작업만으로 설명되지 않고 스냅샷에서 차이 원인을 확인할 수 없다는 점입니다(스냅샷에 `AdviceController` 없음, 다른 브랜치 코드 여부는 `.git`이 없어 확인 불가). “발표 시점 V1~V17” 표기는 V14~V16도 10-24 작업이라 출처 확인 전에는 쓰지 않습니다 |

### 내 역할

**1인 프로젝트** — 기획 · 디자인 · Frontend · Backend · 테스트 · 배포 전체

- 화면(React 18 · Vite)과 서버(Spring Boot 4.1 단일 JAR), DB 스키마(Flyway 마이그레이션 22개) 설계·구현
- 브라우저 OCR(Tesseract.js) · 성분 매칭 4단계 · 순수 함수 규칙 기반 분석(안 맞는 성분·루틴 조합) · 목록 SHA-256 성분 버전
- 인증·보안 — HttpOnly 쿠키 JWT · CSRF 예외 없음 · 리프레시 토큰 해시 보관·재사용 감지 · API 보안 테스트(401/403/404/200)
- CI/CD(GitHub Actions → GHCR → EC2 교체, `/actuator/health` 실패 시 이전 이미지 롤백 — 단, 스키마 변경이 없을 때만)
- JaCoCo **service 패키지 LINE 80%** 게이트 · 테스트 파일 백엔드 105개 · 프론트 37개

---

## 2막. 어떻게 설계하고 결정했나

### 아키텍처

```mermaid
flowchart LR
    U["사용자 브라우저<br/>React · Vite<br/>캡처 글자 읽기 tesseract.js<br/>얼굴 색상 MediaPipe"] -->|"HTTPS / API"| N["Nginx"]
    N --> A["Spring Boot<br/>인증 · 제품 · 성분 매칭 · 루틴"]
    A --> D[("MySQL<br/>Flyway")]
    A -->|"원료 성분 사전"| MFDS["식약처 원료성분정보 API"]
    A -->|"소셜 로그인"| K["Kakao OAuth"]
    G["GitHub Actions"] -->|"CI 성공 후 이미지 배포"| A
```

| 구분 | 구성 | 역할 |
|---|---|---|
| Client | React 18 · Vite | 화장대 · 루틴 · 피부 기록 화면. 빌드 결과가 JAR에 포함 |
| Client | Tesseract.js | 전성분 캡처를 브라우저에서 글자로 읽음 — 이미지는 서버로 보내지 않음 |
| Client | MediaPipe Tasks Vision | 퍼스널컬러용 얼굴 영역 평균색 추출 — 사진은 브라우저 밖으로 나가지 않고 **평균색만** 서버에 보냄 |
| Edge | Nginx :443 | 80 → 443, TLS 1.2/1.3, Host 불일치 444, SNI 불일치 handshake 거절, 요청 본문 1MB 제한(JSON만, 사진 업로드 삭제 후), `Forwarded`·`X-Forwarded-*` 헤더 비움 |
| App | Spring Boot 단일 JAR (127.0.0.1:8080) | Gradle이 프론트엔드 빌드 결과와 Flyway SQL을 함께 패키징 |
| Data | MySQL 8 · Flyway | EC2 안 컨테이너(Docker 네트워크) 운영, 매일 백업 |
| External | 식약처 원료성분정보 API · Kakao OAuth | 성분 표준명·이명 사전, 소셜 로그인·계정 연동 해제 |

- **한 애플리케이션** — 프론트 번들·Flyway SQL을 단일 JAR에 포함해 배포 단위를 줄였습니다.
- **이미지는 클라이언트에만** — 전성분 캡처는 tesseract.js, 얼굴 사진은 MediaPipe로 브라우저에서 처리하고 서버는 글자·평균색만 받습니다(전성분 사진·얼굴 사진 서버 미전송).
- **DB 운영** — RDS 대신 EC2 안 MySQL 컨테이너 + 매일 백업

### 핵심 의사결정 (대안 · 트레이드오프)

| 결정 | 검토한 대안 | 선택과 이유 (코드 근거) |
|---|---|---|
| 동시 저장 교착 | 재시도만 / 저장 전체 직렬화 / 잠금 순서 고정 | **잠금 순서를 `job 행 → (FAILED job이면 사용자 행) → 제품 → (새 제품·새 버전 INSERT) → 버전 행`으로 고정하고, 버전 행은 확인 기록을 넣기 전에 잠금**(`ProductConfirmTxService`). `list_confirmations` INSERT가 외래키 확인으로 버전 행에 공유 잠금을 걸기 때문에 확인을 먼저 넣으면 두 사용자가 서로의 공유 잠금을 기다림. 중복 제약·잠금 교착(`DataIntegrityViolationException`·`PessimisticLockingFailureException`)은 새 트랜잭션(`REQUIRES_NEW`)으로 **1회 재시도**, 다시 실패하면 409 `CONFIRM_CONFLICT`, `(버전, 사용자)` UNIQUE |
| 실패 job의 한도 | 별도 계산 / **job → 사용자 행 잠금 순서 추가** | 하루 한도에서 뺐던 FAILED job(직접 붙여넣기)을 저장하면 1회로 세면서 `job 행 다음에 사용자 행`을 잠급니다. 접수(사용자→job INSERT)와 탈퇴(job→사용자)가 같은 방향이라 교착이 생기지 않음 |
| 성분표 버전 구분 | 행 번호 / 수정 시각 / 목록 해시 | **목록의 SHA-256 fingerprint(`ListFingerprint`)** — 순서대로 매칭된 성분은 `ingredientId`, 아니면 `raw:정규화 이름`을 `\n`으로 이어 해시(64자 hex). `(제품, fingerprint)` UNIQUE로 같은 목록 = 같은 버전. 서로 다른 사용자 2명이 같은 버전을 확인하면 `PENDING → VERIFIED` |
| OCR 결과 처리 | 전부 자동 / 전부 수동 / 신뢰도 3구간 | **3등급 `failed / unsure / good`** (`ocr.js gradeOcr`). failed = 글자 4개 미만 **또는** 신뢰도 50 미만 **또는** 한글 비율 0.2 미만(칸에 넣지 않음) · unsure = 작은 캡처(가로 600px 미만) **또는** 신뢰도 80 미만 **또는** 단어 신뢰도 60 미만 비율 0.2 초과(넣되 크게 경고) · good = 나머지(**칸에 그대로 채움**). **good이어도 저장은 사용자가 확인한 뒤** 성분 사전과 맞춤 |
| 캡처 이미지 위치 | 서버 업로드 후 OCR / 브라우저에서만 처리 | **브라우저 안에서만 Tesseract.js로 처리, 이미지 서버 미전송**. 가로 2,400px까지 확대(최대 4배) · 가로 600px 미만 먼저 안내 · 90초 제한 · 쉼표→마침표·한글 사이 공백 보정 · 첫 사용 때만 언어 데이터 약 4.5MB |
| 성분명 매칭 | 자동 확정 / 전부 사용자 입력 / 4단계 | **EXACT → ALIAS → FUZZY → UNMATCHED**. EXACT·ALIAS는 500개씩 묶어 한 번에 조회하고, 못 찾은 이름만 ngram FULLTEXT 후보 **20개** → 유사도 **0.8 이상** → 성분 기준 중복 제거 상위 **3개** 후보 제시 → 사용자 선택 |
| 판단 로직 | LLM / 통계 모델 / 순수 함수 규칙 | **LLM 아닌 순수 함수 규칙** — 같은 입력이면 항상 같은 결과. `BadIngredientAnalyzer`(안 맞아요 2개 이상 의심, 3개 이상 & 잘 맞아요 0 & 60% 이상 & 첫 보존제 앞 주요 성분 유력) · `RoutineConflictRules`(쌍 규칙 **13개** + 같은 날/다른 날 구분, 소량이면 한 단계 낮춤) · `ListFingerprint` |
| 인증 방식 | Authorization 헤더 JWT / **HttpOnly 쿠키 JWT + CSRF 헤더** | access_token을 **HttpOnly 쿠키**로만 주고 Authorization 헤더는 읽지 않음. CSRF는 `XSRF-TOKEN` 쿠키 → `X-XSRF-TOKEN` 헤더(`csrf.spa()`), **예외 경로 없음**. 리소스 서버가 Bearer 요청을 CSRF에서 빼는 기본 예외를 지워 쿠키 토큰에도 CSRF를 강제 (`CSRF_FOR_COOKIE_TOKENS`, `CsrfRegressionTest`) |
| 리프레시 토큰 | JWT 하나 / 랜덤 토큰 해시 + 계보(family) | 32바이트 SecureRandom 원문은 쿠키로, DB에는 **SHA-256 16진수만** 저장. 로그인마다 새 family, 회전 시 이전 토큰 폐기, **폐기된 토큰 재사용 감지 시 family 전체 폐기**(로그아웃도 family 전체 폐기). 같은 토큰 동시 갱신은 비관적 잠금으로 줄 세우고, 재사용 감지 폐기는 예외에서도 커밋(`noRollbackFor`) |
| 여러 탭 토큰 갱신 | 탭마다 각자 갱신 / 같은 탭만 single-flight / **탭 간 잠금** | 같은 탭은 진행 중 Promise 공유 + 여러 탭은 **`navigator.locks('mycosmetic-refresh')`** 로 줄 세움(`api/client.js refreshOnce`). 두 탭이 같은 리프레시 토큰을 쓰면 서버 재사용 감지가 계보 전체를 폐기해 로그아웃되기 때문 |
| 운영 설정 실수 | 문서로 주의 / **시작 자체를 막음** | `UnsafeSettingsGuard` — `app.cookie.secure=false`가 test·e2e 프로필이 아니면 서버 시작 시 `IllegalStateException` |
| 사진 AI 읽기 | 서버에서 AI로 성분 읽기 / **기능 삭제** | 2026-10-31 사용자 결정으로 사진 AI 읽기를 빼고(`ExtractionService`) 관련 컬럼·인덱스까지 삭제(`V21`, `V22`). “이미지 서버 미전송” 원칙과 충돌하는 기능을 걷어냄 |
| 요청 제한 | 없음 / 전역 IP 제한 / 사용자별 분당 제한 | 전성분 붙여넣기 매칭 **10회/분**(사전 조회 수백 번), 올리브영 링크 미리보기 **5회/분**(쇼핑몰 호출로 서버 IP 차단 방지) → 429. 직접 입력 job **하루 저장 20회**(실패로 한도에서 뺀 job은 세지 않음), 미저장 job **5개** |
| 검증 단위 | 외부 주소 원문 / **올리브영 상품번호만** | 링크 미리보기는 올리브영 호스트·http(s)·기본 포트만 허용, `GOODS_NO=[A-Z]\d{12}` 패턴, 리다이렉트 미추적, 응답 본문 **4,000,000바이트** 제한 |
| 배포 단위 | 프론트·백엔드 분리 / 단일 JAR | **프론트 번들·Flyway SQL까지 단일 JAR** — 1주 안에 배포하고 운영 단위를 줄임 |

<details>
<summary>결정별 포기한 것 · 바꿀 조건</summary>

| 결정 | 포기한 것 | 바꿀 조건 |
|---|---|---|
| 잠금 순서 고정 + 1회 재시도 | 완전한 락-프리 동시성, 무제한 재시도 | 저장 트래픽이 몰려 `CONFIRM_CONFLICT`가 잦아지면 재시도 횟수·대기열을 늘리거나 버전 행 단위로 분산 |
| 목록 SHA-256 버전 | “성분 하나만 바뀐 버전”의 부분 재사용 | 성분 하나 차이를 자주 비교해야 하면 `ListDiffService`처럼 토큰 단위 diff를 저장 |
| OCR 4조건 3등급 | 완전 자동 저장 | 표본이 쌓여 임계가 안정되면 50/80 경계를 다시 측정해 조정 |
| 순수 함수 규칙 | 자유로운 자연어 설명 | 규칙으로 표현하기 어려운 조합이 늘면 설명 가능한 규칙표를 먼저 확장 |
| 쿠키 JWT + CSRF 예외 없음 | 앱·외부 클라이언트용 Bearer API | 네이티브 앱이 생기면 헤더 토큰 경로를 별도로 열고 CSRF 예외를 그 경로에만 |
| 리프레시 family 폐기 | 한 기기만 로그아웃 불가(계보 단위) | 기기별 세션 관리가 필요하면 family를 기기 ID로 분리 |
| 사진 AI 읽기 삭제 | 서버 자동 인식의 편리함 | 이미지 서버 전송 동의·격리 저장소가 준비되면 다시 검토 |

</details>

### 데이터와 API 설계

<details>
<summary>전성분 등록 정상 흐름과 예외 분기 (sequenceDiagram)</summary>

```mermaid
sequenceDiagram
    participant U as 사용자 브라우저
    participant S as Spring Boot
    participant DB as MySQL
    alt 캡처 이미지
        U->>U: 브라우저에서 글자 읽기 (tesseract.js)
        alt failed (글자 4개 미만 · 신뢰도 50 미만 · 한글 비율 0.2 미만) · 90초 초과
            U-->>U: 실패 안내, 직접 붙여넣기로
        else unsure (600px 미만 · 신뢰도 80 미만 · 낮은 단어 20% 초과)
            U->>U: 붙여넣기 칸에 채움 + 크게 경고
        else good
            U->>U: 붙여넣기 칸에 그대로 채움 (저장은 사용자 확인)
        end
    else 링크 · 직접 붙여넣기
        U->>U: 링크 미리보기(5회/분) 또는 전성분 글 입력
    end
    U->>S: 전성분 글 매칭 요청 (10회/분)
    S->>DB: 성분 사전 조회 (EXACT → ALIAS → FUZZY)
    S-->>U: 성분별 매칭 결과와 후보
    U->>S: 사용자 확인 후 저장
    S->>DB: job 행 → 새 제품·성분 버전 → 버전 행 잠금 → 확인 기록·화장대 담기
    Note over S,DB: 충돌(이미 있음) 시 새 트랜잭션으로 1회 재시도
```

</details>

<details>
<summary>데이터 설계 ERD (주요 관계)</summary>

```mermaid
erDiagram
    users o|--o{ products : creates
    users ||--o{ shelf_items : owns
    users ||--o{ extraction_jobs : requests
    users ||--o{ routines : creates
    users ||--o{ skin_analyses : records
    users ||--o{ skin_diary_entries : writes
    products ||--o{ ingredient_lists : has
    ingredient_lists ||--o{ ingredient_list_items : contains
    ingredients ||--o{ ingredient_aliases : has
    ingredients o|--o{ ingredient_list_items : matched
    products ||--o{ shelf_items : added
    ingredient_lists ||--o{ shelf_items : selected
    routines ||--o{ routine_steps : contains
    shelf_items ||--o{ routine_steps : used
```

</details>

**DB 핵심 제약** (MySQL 8 · `DB/migration/` 22개, 테이블 20개)

| 테이블 | 핵심 제약·컬럼 |
|---|---|
| `users` | `email UNIQUE`(NULL 허용), 로그인 실패 횟수·잠금 시각 |
| `refresh_tokens` | 원문 대신 **SHA-256 해시** 저장, `family_id`로 회전 계보 추적 |
| `ingredients` / `ingredient_aliases` | `standard_name UNIQUE` / `(ingredient_id, normalized_alias) UNIQUE`, `FULLTEXT INDEX ft_alias … WITH PARSER ngram`(FUZZY 후보 검색) |
| `products` | 보관(archive) 컬럼, `source`(SEED/LINK/USER)·`verified` (2026-10-30 V20에서 `barcode` 컬럼·유니크 키 삭제) |
| `ingredient_lists` | **UNIQUE(product_id, fingerprint)** — 성분 버전, `PENDING`/`VERIFIED`, 확인 수(2인 확인 시 VERIFIED) |
| `ingredient_list_items` | **UNIQUE(list_id, position)**, 원문·매칭 종류 |
| `list_confirmations` | **UNIQUE(list_id, user_id)** — 같은 사람의 같은 확인은 DB가 1회만 |
| `shelf_items` | **UNIQUE(user_id, ingredient_list_id)**, 평가 `GOOD`/`BAD`/`UNRATED`, 사용 기록 |
| `routines` / `routine_steps` | 아침/저녁·요일, 단계 순서, `shelf_item_id` 참조 |
| `product_trials` | `shelf_item_id UNIQUE`, 14일 테스트 |
| `extraction_jobs` | 하루 한도 집계, 미저장 job 24시간 뒤 정리 |

**API 도메인** (컨트롤러 19개 · HTTP 매핑 65개)

| 도메인 | 컨트롤러 수 | 담당 |
|---|---|---|
| 인증·회원 | 3 | `AuthController` · `UserController` · `NotificationController` |
| 화장대·제품·성분표 | 4 | `ShelfController` · `ProductController`(성분표 버전 목록·diff, 확인 저장) · `ProductNameCheckController` · `ProductLinkController` |
| 성분 추출·매칭 | 2 | `ExtractionController` · `IngredientTextController` |
| 화장대 분석·비교 | 2 | `VanityAnalysisController` · `CompareController` |
| 피부 기록·퍼스널컬러 | 4 | `SkinProfileController` · `SkinAnalysisController` · `SkinDiaryController` · `PersonalColorController` |
| 루틴·새 제품 테스트 | 2 | `RoutineController` · `TrialController` |
| 관리자 | 2 | `AdminProductController` · `AdminReviewController` |
| **합계** | **19** | HTTP 매핑 **65개** (모두 `/api/**` 아래) |

> 안 맞는 성분 분석은 별도 컨트롤러가 아니라 `service/advice` 패키지(`BadIngredientAnalyzer`, `AdviceIngredient`)로 화장대 진단(`SkincareDiagnosis`, `VanityAnalysisService`)과 피부 분석(`SkinAnalysisService`)에 붙어 있습니다.

### 보안 설정

<details>
<summary>보안 설정 상세</summary>

| 항목 | 설정 |
|---|---|
| CSRF | `csrf.spa()` — `XSRF-TOKEN` 쿠키를 `X-XSRF-TOKEN` 헤더로 받음. **예외 경로 없음** → 상태 변경 요청 전부 검사를 통과해야 함. 리소스 서버 기본 설정의 Bearer 요청 CSRF 예외를 제거(`CSRF_FOR_COOKIE_TOKENS`)해 쿠키 토큰에도 CSRF를 강제 |
| 공개 경로 | `GET /api/auth/csrf` · `/api/auth/email-available` · `/api/skin-analysis/questions` · `/api/personal-color/palettes`, `POST signup · login · refresh · logout`, `/actuator/health`, `/oauth2/**`, `/login/oauth2/**`. 나머지 `/api/**`는 인증 필요 |
| 인증 | access_token **HttpOnly 쿠키 JWT**(Authorization 헤더 미사용) · OAuth2 Resource Server · 카카오 OAuth2 Client(핸드셰이크만 세션 사용, 카카오 토큰은 저장하지 않음) |
| CSRF·요청 캐시 | 요청 캐시와 기본 logout 필터를 끄고 토큰 재발급·로그아웃·카카오 연동 해제·회원 탈퇴를 각각 API로 만들어 화면이 상태를 직접 제어 |
| HSTS | Nginx에서 붙이지 않고 앱에서만 붙임(헤더 중복 방지) |
| 로그인 시도 | 연속 5회 실패 → 10분 잠금(`LoginAttemptPolicy.MAX_FAILURES = 5`, `LOCK_DURATION = 10m`) |
| 토큰 상태 | 없음·만료·재사용은 모두 같은 `REFRESH_TOKEN_INVALID`로 응답하고 구분은 로그에만 남김 |

</details>

---

## 3막. 어떻게 만들고 해결했나

### 구현 포인트

- **전성분 OCR** — Tesseract.js, 가로 2,400px까지 확대(최대 4배), 가로 600px 미만 안내, 90초 제한, 첫 사용 때만 언어 데이터 약 4.5MB. 상품정보 표를 통째로 캡처한 경우 왼쪽 항목 칸(가로의 0.4 안쪽)에서 “…성분” 줄을 찾아 오른쪽 내용 칸만 고르고(`ingredientSection`), `cleanOcrText`가 한글끼리 끊긴 줄을 붙이고 한글 사이 공백을 빼며 한글·괄호 뒤 마침표를 쉼표로 고칩니다(숫자 사이 쉼표는 유지). 실측(2026-10-26): 보통 글자(13~18px) **90** · 흐린 글자 82 · 가로 288px 캡처 **74**(사전에 맞는 성분 1개) · 글자 없는 그림 27 · 보통 상세페이지 성분 **19개 중 17개** 판독(표본 작음).
- **OCR 등급 판정** — `gradeOcr` 4조건: 글자 4개 미만·신뢰도 50 미만·한글 비율 0.2 미만 중 하나면 `failed`(칸에 넣지 않음), 작은 캡처(600px 미만)·신뢰도 80 미만·단어 신뢰도 60 미만 비율 0.2 초과 중 하나면 `unsure`(넣되 크게 경고), 나머지 `good`(칸에 그대로 채움). `ocr.test.js`에 측정값 세 경우(90·74·27)와 ‘90+작은 캡처’, 영문 깨진 글자 케이스까지 고정(흐린 글자 82는 테스트에 없음).
- **성분 매칭** — `IngredientMatcher`: 이름을 정규화 → EXACT(정규화 표준명과 같은 별칭) → ALIAS(이명이 한 성분에만) → FUZZY(ngram FULLTEXT 후보 20개, 유사도 0.8 이상, 성분당 중복 제거 상위 3개) → UNMATCHED. EXACT·ALIAS는 최대 500개씩 묶어 조회하고, 못 찾은 이름만 FULLTEXT를 돌려 줄마다 쿼리가 나가지 않습니다. 다시 매칭·띄어쓰기 점검용 `matchExact`는 FULLTEXT를 건너뜁니다.
- **규칙 기반 분석** — `BadIngredientAnalyzer`: 상수 `MIN_BAD=2`, `LIKELY_BAD=3`, `SHARE_OF_BAD=0.6`, `KEY_RATE=0.67`, `LIFT=0.2`, `MAX_FINDINGS=10`. 유력 = 안 맞아요 3개 이상 & 잘 맞아요 0 & 안 맞아요 제품의 60% 이상 & 첫 보존제 앞 주요 성분. 의심 = 안 맞아요 2개 이상 & 잘 맞아요 1개 이하 & (잘 맞은 제품이 없으면 60% 이상, 있으면 키 비율 0.67 이상이고 키 비율 − 기준 비율 0.2 이상). 같은 증상의 안 맞은 항목이 2개 이상이면 그 항목만으로 다시 판정해 증상을 붙이고, 기본 성분은 제외합니다.
- **루틴 조합 규칙** — `RoutineConflictRules`: 계열 쌍 규칙 `PAIR_RULES` **13개**(`split` = 아침·저녁으로 나누면 충분해 같은 날 분리 상태면 알리지 않음, `apart` = 같은 날이면 아침·저녁으로 나뉘어 있어도 알림), 서로 다른 제품끼리만, 한쪽이 첫 보존제 뒤 소량이면 경고 한 단계 낮춤, 둘 다 소량이면 알리지 않음, 아침·저녁이 나뉘어 있어도 같은 날 경고 대상은 따로, 요일이 겹칠 때만 경고, 비타민C 유도체는 조합 규칙에서 제외. 결과는 `WARNING → CAUTION → INFO` 순 정렬.
- **성분 버전** — `ListFingerprint`: 매칭된 성분은 `ingredientId`, 아니면 `"raw:" + 정규화 원문`을 순서대로 `\n`으로 이어 SHA-256 64자. `ListDiffService`가 두 버전의 공통·차이를 비교하고, `ListVersionRules`는 대표 버전(관리자 승인 → VERIFIED → 우선순위 `confirm_count` → `created_at` → `id`)을 고릅니다.
- **동시 저장** — `ProductConfirmService` → `ProductConfirmTxService.confirmOnce`(`REQUIRES_NEW`): job 행 잠금 → (FAILED job이고 한도에 아직 안 셌으면 사용자 행 잠금) → 제품 찾기/생성 → fingerprint → 버전 찾기/생성 → 확인 기록·화장대 담기 → job 저장. `DataIntegrityViolationException`·`PessimisticLockingFailureException`은 `ProductConfirmService`가 새 트랜잭션으로 **1회** 다시 호출하고, 다시 실패하면 409 `CONFIRM_CONFLICT`로 돌려줍니다.
- **인증·토큰** — `RefreshTokenService`: 로그인마다 새 family, 토큰 행을 비관적 잠금으로 읽어 회전, 폐기된 토큰이 오면 family 전체 폐기(`revokeFamily`) 후 `REFRESH_TOKEN_INVALID`(로그에만 재사용 기록). 로그아웃도 family 전체 폐기, 다른 기기(다른 family)는 유지. 만료된 토큰만 매일 04:30에 지우고(폐기만 된 토큰은 재사용 감지용으로 보관), 미저장 job은 24시간·확인한 job은 7일 뒤 스케줄러가 정리합니다.
- **요청 제한·한도** — `UserRateLimits`(매칭 10회/분, 링크 5회/분 → 429), `ExtractionService.DAILY_LIMIT = 20`(실패로 한도에서 뺀 job은 저장할 때 1회로 셈), `MAX_UNSAVED_MANUAL = 5`(초과 시 새로 만들지 않고 가장 최근 job을 다시 씀).
- **링크 미리보기** — `ProductLinkService.oliveYoungGoodsNo`: 올리브영 호스트·http(s)·기본 포트·`GOODS_NO=[A-Z]\d{12}`만 허용, 리다이렉트 미추적, 본문 4MB 제한(`OliveYoungPageHttpClient.MAX_BYTES = 4_000_000`).
- **예외 응답** — `ErrorCode` 30종, 응답 `{code, message, traceId}` — 5xx도 내부 클래스명·스택·SQL 없이 일반 메시지(`INTERNAL_ERROR`)와 `traceId`만 반환. `X-Trace-Id` 헤더, `TraceIdFilter`·`LogMasks`(민감정보 마스킹)·`RequestLoggingFilter`.
- **퍼스널컬러 경계** — 얼굴 영역 평균색은 브라우저(`faceColor.js`, `faceLandmarker.js`)에서 뽑고 사진은 서버로 보내지 않음. 서버는 LAB·신뢰도·후보 팔레트·직접 선택을 저장하고(ITA·색상각·품질은 계산에만 쓰고 저장 컬럼은 V20에서 삭제) 품질 검사(`ColorQualityRules`)를 다시 합니다.
- **관리자 데이터 점검함** — `AdminReviewController`: `dismissals`(무시한 점검 항목), `products/{id}/verify`(확인 처리), `fix-spacing`(성분 띄어쓰기 일괄 고치기).

### 트러블슈팅

#### ① 같은 성분표를 동시에 저장하면 한쪽이 취소됨

- **문제** — 사용자 A와 B가 같은 제품의 같은 성분표를 거의 동시에 저장하면 DB가 한쪽 저장을 강제로 취소해 오류 화면이 떴음
- **원인** — `list_confirmations` INSERT가 외래키 확인으로 성분 버전 행에 **공유 잠금**을 걸기 때문에, 확인을 먼저 넣고 나중에 버전 행을 잠그면 두 사용자가 서로의 공유 잠금을 기다리는 교착이 생김
- **해결** — 잠금 순서를 **`job 행 → (FAILED job이면 사용자 행) → 제품 → 버전 행(확인 넣기 전)`** 으로 고정, 중복 제약·잠금 교착은 새 트랜잭션으로 1회 재시도 후 다시 실패하면 409 `CONFIRM_CONFLICT`, `(버전, 사용자)` UNIQUE로 같은 확인은 DB가 1회만. FAILED job 저장은 `job → 사용자 행` 순서로 잠가 접수(사용자→job)·탈퇴(job→사용자)와 같은 방향으로 맞춤
- **결과** — 두 사람 동시 저장 둘 다 성공(버전 1개 · 확인 2개 → VERIFIED, 두 사람 화장대에 모두 담김), **4명 동시 저장 → 500 0건**(1명 이상 성공, 나머지 409 재저장 안내 — 서비스 계층 직접 호출 테스트, `ProductConfirmConcurrencyTest`: 2스레드 같은 목록 / 4스레드 오류 없음 / 2스레드 같은 이름 새 제품 1개만 생성, `CountDownLatch`로 동시 출발)

#### ② 같은 성분도 표기가 다르고 OCR 결과가 모호함

- **문제** — 이미지에서 읽은 성분명이 사전의 표준명과 다르거나 하나의 이명이 여러 성분에 대응할 수 있음
- **원인** — 원문 표기와 식약처 사전의 표준명·이명이 항상 같지 않고, 글씨가 흐리면 글자 읽기 결과도 달라짐
- **해결** — **EXACT → ALIAS → FUZZY → UNMATCHED** 4단계로 나누고, 애매한 결과는 자동 확정하지 않고 후보(최대 3개)를 보여 사용자가 선택. EXACT·ALIAS는 묶음 조회, 못 찾은 것만 FULLTEXT 후보 20개 → 유사도 0.8 이상 → 상위 3개
- **결과** — 모호한 결과는 원문과 매칭 상태를 함께 보여 사용자가 확인할 수 있고, 유사도 0.8 경계는 `IngredientMatcherFuzzyLookupTest`·`NameSimilarityTest`로 고정

#### ③ 캡처 글자 읽기(OCR) 결과를 믿어도 되는지 알 수 없음

- **문제** — 작은 캡처·흐린 글자·글자 없는 그림에서 엉뚱한 결과가 그대로 성분 칸에 들어갈 수 있었음
- **원인** — 캡처 크기와 화질에 따라 정확도 차이가 크고, 쉼표를 마침표로 잘못 읽는 일이 많음
- **해결** — 이미지 유형별 신뢰도를 직접 측정(2026-10-26: 90/82/74/27)해 **failed는 반려 · unsure는 경고와 함께 채움 · good은 그대로 채움**의 3등급으로 나누고, 신뢰도 50 이상이어도 작은 캡처·낮은 단어 비율 20% 초과면 `unsure`이며, `good`은 4개 조건(글자 수·한글 비율·낮은 단어 비율·작은 캡처 아님)을 모두 통과해야 함. 이미지는 서버로 보내지 않고 브라우저에서만 처리
- **결과** — 보통 상세페이지 글자는 성분 **19개 중 17개**를 그대로 읽음. 애매한 결과는 경고와 함께 사용자가 고친 뒤 저장. 측정 표본이 작아 정답 세트 확대·임계 재측정이 다음 단계

#### ④ 사용자 데이터 API 보안 테스트 · 거절 뒤 DB 무결성 확인

- **문제** — 화장대·루틴·피부 일지 등 개인화 데이터 API에서 로그인 누락, CSRF 위조 요청, URL 조작을 통한 타인 데이터 침범 위험
- **원인** — 단순 권한 체크만으로는 변조 요청·타인 ID 접근을 원천 차단하기 어렵고, 요청 거절 후 실제 DB 상태 보존 검증이 필요
- **해결** — 엔드포인트 성격에 맞게 4종 보안 테스트(**401** 인증 누락 · **403** CSRF 위조 · **404/403** 타인 자원 · **200** 정상)를 작성하고, 상태 변경 API는 거절 뒤 DB 재조회로 무결성까지 확인. 403 검사가 없는 파일 7개는 대부분 GET 전용(사유를 테스트 주석에 명시)이고, 관리자 제품 API(`AdminProductController`)는 SecurityTest 대상에서 빠져 있음. 쿠키 토큰에 CSRF를 강제하는 `CsrfRegressionTest`도 추가
- **결과** — `*SecurityTest.java` **24개** + `CsrfRegressionTest` 통과, 비인가 접근 차단 및 거절 후 사용자 데이터 무결성 확인

#### ⑤ 여러 탭에서 토큰을 동시에 갱신하면 로그아웃됨

- **문제** — 탭 두 개가 만료된 access_token을 거의 동시에 갱신하면, 서버의 재사용 감지(family 전체 폐기)로 정상 사용자가 로그아웃됨
- **원인** — 같은 리프레시 토큰을 두 탭이 각자 사용했기 때문
- **해결** — `api/client.js refreshOnce()`: 같은 탭은 진행 중 Promise를 공유(single-flight), 여러 탭은 **`navigator.locks.request('mycosmetic-refresh', …)`** 로 한 번에 하나만 갱신. 401이면 갱신 뒤 **1번만** 원래 요청을 재시도(`config._retried`)
- **결과** — `client.test.js`에서 동시 요청 시 서버 갱신 호출 `refreshCalls === 1`, 공개 인증 API의 401은 재갱신하지 않음. 서버 보안 규칙(재사용 시 계보 폐기)과 프론트 동작을 함께 맞춘 사례

### 핵심 코드 근거

<details>
<summary>OCR 등급 · 성분 버전 · 토큰 갱신 잠금 (코드 발췌 요약)</summary>

```javascript
// frontend/src/lib/ocr.js — gradeOcr
const letters = String(text || '').replace(/\s/g, '');
const hangul = (letters.match(/[\uAC00-\uD7A3]/g) || []).length;
if (letters.length < 4 || confidence < 50 || hangul / letters.length < 0.2) return 'failed';
const low = words.filter((w) => w.confidence < 60).length / Math.max(1, words.length);
return small || confidence < 80 || low > 0.2 ? 'unsure' : 'good';

// frontend/src/api/client.js — refreshOnce
const locks = typeof navigator !== 'undefined' ? navigator.locks : undefined;
const run = locks?.request ? locks.request('mycosmetic-refresh', () => api.post('/api/auth/refresh')) : api.post('/api/auth/refresh');
```

```java
// backend ListFingerprint.of(items): 매칭된 성분은 ingredientId, 아니면 "raw:"+정규화 원문을 "\n"으로 이어 SHA-256 64자 hex
// ProductConfirmTxService: 잠금 순서 job 행 → (FAILED job이면 사용자 행) → 제품 → 버전 행(확인 넣기 전)
//   "list_confirmations INSERT가 외래키 확인으로 버전 행에 공유 잠금을 걸기 때문에, 확인을 먼저 넣으면 교착"
// RefreshTokenService.rotate: token.isRevoked() → revokeFamily(familyId) → REFRESH_TOKEN_INVALID  (@Transactional(noRollbackFor = BusinessException.class))
```

</details>

---

## 4막. 어떻게 운영하고 검증했나

### 배포 · 운영

| 단계 | 내용 |
|---|---|
| CI | `.github/workflows/ci.yml` — 백엔드 `./gradlew check bootJar`(MySQL 8.4 서비스 컨테이너에서 동시성·보안 테스트 실행) + JaCoCo 검증 + JAR 빌드, 프론트 `npm test` |
| 이미지 | `.github/workflows/deploy.yml` — CI 워크플로를 먼저 호출해 테스트·빌드·JaCoCo 검증을 통과시킨 뒤 GHCR에 이미지 Push |
| EC2 교체 | 새 이미지로 컨테이너를 올리고 `/actuator/health`로 확인 |
| 실패 시 롤백 | 헬스체크가 실패하면 이전 이미지로 되돌림 — 단, 새 버전이 Flyway 마이그레이션을 적용했으면 자동 롤백하지 않고 배포 전 `mysqldump` 백업으로 복구하거나 수정 버전을 다시 배포하도록 안내(스키마 변경이 없을 때만 자동 롤백, 첫 배포는 롤백 없음) |

### 테스트 · 검증 결과

| 검증 | 내용 | 결과 |
|---|---|---|
| 동시 저장 (`ProductConfirmConcurrencyTest` 3개 시나리오) | ① 2스레드 같은 목록 동시 저장 → 버전 1개·확인 2개·VERIFIED ② **4스레드 동시 저장 → 500 없음**(성공 ≥1, 충돌은 `CONFIRM_CONFLICT`) ③ 2스레드 같은 이름 새 제품 → 제품 1개만 생성 | 통과 · **4명 동시 저장 500 0건**(성공 ≥1, 나머지 409) |
| API 보안 테스트 | 로그인 안 함 **401** · 위조 요청(CSRF) **403** · 남의 데이터 **404/403** · 정상 **200** + 상태 변경 API는 차단 후 DB 재조회 무결성 검증(403 검사 없는 파일 7개, 재조회 없는 파일 8개, `AdminProductController`는 SecurityTest 없음) | `*SecurityTest.java` **24개** + `CsrfRegressionTest` 1개 통과 |
| 테스트 규모 | 백엔드 테스트 파일 **105개** · 프론트 테스트 파일 **37개**(`ocr.test.js`, `client.test.js`, `faceColor.test.js` 등) | Vitest · JUnit |
| 커버리지 게이트 | JaCoCo `jacocoTestCoverageVerification` — service 패키지 **LINE 80%**(counter = LINE, minimum = 0.80), `check`가 검증에 의존 | CI 통과선(이번에 측정한 값이 아니라 통과 기준) |
| DB 마이그레이션 | MySQL 8 · Flyway **22개 버전(V1~V22)** — 발표 기간 뒤 작업 V14~V16(10-24)·V17(10-26)·V18~V20(10-30)·V21~V22(10-31) 포함 | 스키마 변경 이력 관리 |
| OCR 실측 | 2026-10-26: 보통 글자 신뢰도 90 · 흐린 글자 82 · 288px 캡처 74 · 글자 없음 27 · 성분 **19개 중 17개** 판독 | 측정 표본이 작아 정답 세트를 확대해 50/80 임계 재측정 필요 |
| 보안 설정 가드 | `UnsafeSettingsGuardTest` — 운영 프로필에서 `app.cookie.secure=false`면 시작 거부 | 통과 |

### 성과 지표

- **4명 동시 저장 500 0건**(1명 이상 성공·나머지 409) · `*SecurityTest.java` 24개 + `CsrfRegressionTest` 통과
- 컨트롤러 **19개** / HTTP 매핑 **65개** · MySQL 테이블 **20** · Flyway 마이그레이션 **22개** · 테스트 파일 백엔드 **105개** · 프론트 **37개**
- OCR 보통 글자 신뢰도 **90** · 성분 **19개 중 17개** 판독 · JaCoCo service **LINE 80%** CI 게이트

### 한계 · 다음 단계

- **실사용 지표 부재** — 등록 완료율·성분 수정률·루틴 체크 리텐션을 측정하지 못했고 발표 자료의 목표 지표 표도 비어 있음. 실사용 행동 로그로 이탈 구간을 추적하는 것이 다음 기준
- **퍼스널컬러 정확도 미검증** — 규칙·품질 검사까지 구현했지만 정확도 검증과 드레이핑은 미완
- **`skin-v1` 임시 기준** — 피부 분석 기준이 임시 버전
- **OCR 표본** — 이미지 유형별 표본을 늘려 50/80 임계를 재측정해야 함
- **공식몰 크롤링 없음** — 링크 미리보기는 올리브영 상품번호·기능 확인용 스위치 수준이고, 공식몰 자동 크롤링은 없음
- **E2E 단계** — E2E 폴더가 없어 CI의 해당 단계는 건너뜀
- **알림 확장** — 개봉 유통기한·마스크팩 사용일 알림은 플래너 설계 범위로 정의했고 구현은 다음 단계
- **커버리지** — CI가 강제하는 service 패키지 LINE 80%는 통과선이며, 측정 결과를 별도로 올린 수치가 아님
- **시점 차이** — 코드 스냅샷(2026-12-15)은 발표 기간(2026.10.13~10.20) 이후 작업(V14~V16 10-24, V17·OCR 10-26, V18~V20 10-30, V21~V22·사진 AI 삭제 10-31)을 포함. 이 문서는 기간은 10.13~10.20으로 두고, 이후 작업은 날짜를 밝혀 구분했음. 발표 시점 포트폴리오 수치와 차이의 원인 일부(20→19·68→65·25→24·106→105)는 스냅샷만으로 확인할 수 없음

---

## 부록. 시연 · 기술 스택

<details>
<summary>시연 GIF 8개</summary>

### 1. 회원가입 · 로그인 (카카오 연동)
![로그인](gifs/vanity_01_login.gif)

### 2. 제품 등록 (링크 · 전성분 붙여넣기 · 캡처 글자 읽기)
![제품 등록](gifs/vanity_02_add_product.gif)

### 3. 나의 화장대
![나의 화장대](gifs/vanity_03_my_vanity.gif)

### 4. 피부 분석 · 피부 일지
![피부 분석 · 피부 일지](gifs/vanity_04_skin.gif)

### 5. 사용 루틴 · 새 제품 테스트
![사용 루틴](gifs/vanity_05_routine.gif)

### 6. 퍼스널컬러
![퍼스널컬러](gifs/vanity_06_personal_color.gif)

### 7. 화장대 분석 · 비교
![화장대 분석 · 비교](gifs/vanity_07_analysis_compare.gif)

### 8. 관리자
![관리자](gifs/vanity_08_admin.gif)

</details>

### 기술 스택 (선택 이유)

| 기술 | 고른 이유 | 확인 방법 |
|---|---|---|
| Spring Boot 단일 JAR | 프론트 번들·Flyway SQL을 함께 패키징해 배포 단위를 줄임 | `deploy.yml` — CI 호출 후 GHCR → EC2 교체, `/actuator/health` 실패 시 롤백(스키마 변경 없을 때만 자동) |
| JWT(OAuth2 Resource Server) + 카카오 OAuth2 Client | 화면이 상태를 직접 제어하는 API 중심 인증, 토큰은 HttpOnly 쿠키 | 공개 경로 외 `/api/**` 인증 필요, CSRF `csrf.spa()` 예외 경로 없음 |
| Nginx | TLS·Host·SNI 검증과 업로드 제한을 한 곳에서 처리 | Host 불일치 444 · SNI 불일치 handshake 거절 · 요청 본문 1MB |
| MySQL 8 · Flyway | 스키마 변경 이력을 남겨 1인 개발에서도 이전 기능 회귀를 확인 | 마이그레이션 22개(V1~V22) |
| Tesseract.js · MediaPipe Tasks Vision | 이미지 서버 전송 없이 브라우저에서 OCR·얼굴 색상 처리 | OCR 실측 신뢰도 90 · 성분 19개 중 17개 · `faceColor.test.js` |
| JaCoCo · Vitest · Testing Library | 백엔드 service 계층 LINE 80% 게이트와 프론트 테스트 | 백엔드 테스트 파일 105개 · 프론트 37개, 보안 테스트 24개 + CSRF 회귀 1개 |

**세부 기술** — Java 21 · Spring Boot 4.1 · Spring Security · JPA · Validation · Actuator / JWT(OAuth2 Resource Server) · OAuth2 Client(카카오) / React 18 · Vite · React Router 6 · Axios / MediaPipe Tasks Vision · Tesseract.js / MySQL 8 · Flyway / 식약처 원료성분정보 API · Apache Commons Text / JUnit · JaCoCo · Vitest · Testing Library / Docker · Nginx · AWS EC2 · GitHub Actions · GHCR


<img src="https://hamzzy-jobs.pages.dev/px/gh/vanity.gif" width="1" height="1" alt="">
