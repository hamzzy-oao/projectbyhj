# 김현지 프로젝트 기록

Java · Spring Boot 기반으로 1인 프로젝트 2개(VANITY·JOBNOTE)와 2인 팀 프로젝트 1개(JEJURO · 서버·배포 담당)를 정리했습니다.

**김현지** · **이메일** [kh8080@naver.com](mailto:kh8080@naver.com) · **포트폴리오** [프로젝트 포트폴리오 보기 →](https://hyeonji-portfolio.pages.dev/from/github)

## 📂 프로젝트별 상세 보기

> **아래 프로젝트를 누르면 기획·설계·코드·트러블슈팅·시연 GIF 상세 문서로 이동합니다.**

### [📂 JEJURO 상세 보기 → (제주 AI 맞춤 여행 · 2인 서버/배포)](./JEJURO/README.md)

### [📂 VANITY 상세 보기 → (나만의 화장대 · 1인 전과정)](./VANITY/README.md)

### [📂 JOBNOTE 상세 보기 → (취업 준비 관리 · 1인 전과정 + 운영 17일)](./JOBNOTE/README.md)

## 한눈에 보기

| 프로젝트 | 기간 · 팀 | 한 줄 정의 | 핵심 기술 · 성과 | 상세 |
|---|---|---|---|---|
| [**JEJURO**](./JEJURO/README.md) | 2026.09.21–10.09 (약 3주) · 2인 | 제주 개인 AI 맞춤 여행 — AI 관광지 10곳 추천 · 날짜별 일정 · 이동 경로 | Spring Boot · MySQL · FastAPI(CatBoost) · Docker/AWS EC2<br>경로 버전 SHA-256 + 행 잠금 **409** · 8! = 40,320 전수 / 9곳 이상 **2-opt** · 직선거리 **× 1.3 ÷ 40km/h** 추정 · AI 매핑 0건 **502** | [JEJURO](./JEJURO/README.md) |
| [**VANITY**](./VANITY/README.md) | 2026.10.13–10.20 (약 1주) · 1인 | 나만의 화장대 — 성분 확인 · 피부 기록 · 루틴 관리 | Spring Boot · MySQL · React · Tesseract.js(브라우저 OCR)<br>잠금 순서 고정으로 동시 저장 교착 해결(**4명 동시 저장 500 0건**) · 성분 매칭 4단계 · 쿠키 JWT + CSRF 예외 없음 | [VANITY](./VANITY/README.md) |
| [**JOBNOTE**](./JOBNOTE/README.md) | 개발 10.21–10.29 + 운영 17일 · 1인 | 취업 준비 관리 — 공고 수집 · 지원 현황 · 이력서 | Spring Boot · MySQL · React · Jsoup · PDFBox<br>**검색 결과 화면 인식 0회** 조용한 실패 감지 · 커밋 후 비동기 보강 · **예약 수집 DB 조건부 UPDATE** · CI 커버리지 게이트 | [JOBNOTE](./JOBNOTE/README.md) |

- 각 프로젝트 상세 문서는 **4막 구조**(1막 왜 만들고 무엇을 풀었나 → 2막 어떻게 설계하고 결정했나 → 3막 어떻게 만들고 해결했나 → 4막 어떻게 운영하고 검증했나)로 적었습니다.
- 코드 관련 수치는 코드 스냅샷 직접 집계(JEJURO 2026-10-16 · VANITY 2026-12-15 · JOBNOTE 2026-11-09) 기준이며, 발표 자료와 다른 항목은 각 README의 4막에 기준을 적었습니다.

> 코드 공개: VANITY·JOBNOTE는 **비공개 저장소 (면접·요청 시 열람 가능)**, JEJURO는 팀 저장소로 **코드 비공개 · 요청 시 설계/발표 자료 열람 가능**입니다. 데모 서버는 모두 운영 종료(시연 GIF는 각 상세 문서).

## 부록. 기술 스택

| 구분 | 기술 |
|---|---|
| Backend | Java 21 · Spring Boot · Spring Security · JPA · JWT · OAuth2 |
| Database | MySQL 8 · Flyway |
| Frontend | React · JavaScript |
| AI 연동 | FastAPI 추천 서버 연동 (REST · 타임아웃 · 502 처리) |
| DevOps | Docker · AWS EC2 · Nginx · GitHub Actions · GHCR |
| Test · Security | JUnit · Testcontainers · JaCoCo (CI 커버리지 게이트) · API 보안 테스트(401/403/404/200) |

시연 GIF는 각 프로젝트 상세 문서 부록에서 볼 수 있습니다 — [JEJURO](./JEJURO/README.md) · [VANITY](./VANITY/README.md) · [JOBNOTE](./JOBNOTE/README.md)
