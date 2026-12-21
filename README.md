# 김현지 프로젝트 기록

Java · Spring Boot로 만든 서비스 3개입니다 — 1인 프로젝트 **VANITY · JOBNOTE**, 2인 팀 프로젝트 **JEJURO**(서버·배포 담당).
카드를 누르면 각 프로젝트의 상세 README(왜 만들었나 → 설계·결정 → 구현·해결 → 운영·검증)로 바로 이동합니다.

**김현지** · [kh8080@naver.com](mailto:kh8080@naver.com) · [프로젝트 포트폴리오 보기 →](https://hyeonji-portfolio.pages.dev/from/github)

## 📂 프로젝트별 상세 보기

> **아래 카드의 GIF·제목이나 `상세 보기 →`를 누르면 기획·설계·코드·트러블슈팅·시연 GIF 상세 README로 바로 이동합니다.**

| [JEJURO 상세 보기 →](./JEJURO/README.md) | [VANITY 상세 보기 →](./VANITY/README.md) | [JOBNOTE 상세 보기 →](./JOBNOTE/README.md) |
|:---:|:---:|:---:|
| [![JEJURO 날짜별 일정](./JEJURO/gifs/jejuro_06_schedule.gif)](./JEJURO/README.md) | [![VANITY 나의 화장대](./VANITY/gifs/vanity_03_my_vanity.gif)](./VANITY/README.md) | [![JOBNOTE 지원 현황](./JOBNOTE/gifs/jobnote_02_applications.gif)](./JOBNOTE/README.md) |
| 🗺️ **JEJURO**<br>AI가 고른 제주 10곳을 **날짜별 일정과 이동 경로**까지 한 번에 짜 주는 맞춤 여행 플랫폼 | 💄 **VANITY**<br>성분표를 찍으면 성분이 채워지고 **피부 반응·루틴 충돌**까지 이어 주는 뷰티 케어 플랫폼 | 📋 **JOBNOTE**<br>3사 채용 공고를 매일 모아 **지원 현황·면접·이력서**까지 한곳에서 관리하는 취업 준비 플랫폼 |
| 두 탭에서 동시에 고쳐도 덮어쓰지 않고(**409**) · 길찾기가 멈춰도 일정은 계속 — 2인 팀 서버·배포 담당 | 4명이 동시에 저장해도 **500 0건** · 사진은 서버로 보내지 않고 브라우저에서만 처리 — 1인 개발 | 운영 **17일 53회 수집 성공률 100%** · ‘0건’이 공고 없음인지 수집 고장인지 구분하는 규칙 — 1인 개발 |

## 한눈에 보기

| 프로젝트 | 기간 | 팀 · 역할 | 주요 스택 |
|---|---|---|---|
| [**JEJURO**](./JEJURO/README.md) | 2026.09.21–10.09 (약 3주) | 2인 · 서버·배포 | Spring Boot · MySQL · FastAPI(AI) · Docker Compose · AWS EC2 |
| [**VANITY**](./VANITY/README.md) | 2026.10.13–10.20 (약 1주) | 1인 · 전체 | Spring Boot · React · MySQL · Flyway · GHCR |
| [**JOBNOTE**](./JOBNOTE/README.md) | 개발 10.21–10.29 + 운영 17일 | 1인 · 전체 | Spring Boot · React · MySQL · GitHub Actions 무중단 배포 |

**4막으로 바로 보기** — 1막 [JEJURO](./JEJURO/README.md#1막-왜-만들고-무엇을-풀었나) · [VANITY](./VANITY/README.md#1막-왜-만들고-무엇을-풀었나) · [JOBNOTE](./JOBNOTE/README.md#1막-왜-만들고-무엇을-풀었나) ｜ 2막 [JEJURO](./JEJURO/README.md#2막-어떻게-설계하고-결정했나) · [VANITY](./VANITY/README.md#2막-어떻게-설계하고-결정했나) · [JOBNOTE](./JOBNOTE/README.md#2막-어떻게-설계하고-결정했나) ｜ 3막 [JEJURO](./JEJURO/README.md#3막-어떻게-만들고-해결했나) · [VANITY](./VANITY/README.md#3막-어떻게-만들고-해결했나) · [JOBNOTE](./JOBNOTE/README.md#3막-어떻게-만들고-해결했나) ｜ 4막 [JEJURO](./JEJURO/README.md#4막-어떻게-운영하고-검증했나) · [VANITY](./VANITY/README.md#4막-어떻게-운영하고-검증했나) · [JOBNOTE](./JOBNOTE/README.md#4막-어떻게-운영하고-검증했나)

## 기술 스택

| 구분 | 기술 |
|---|---|
| Backend | Java 21 · Spring Boot · Spring Security · JPA · JWT · OAuth2 |
| Database | MySQL 8 · Flyway |
| Frontend | React · JavaScript |
| AI 연동 | FastAPI 추천 서버 연동 (REST · 타임아웃 · 502 처리) |
| DevOps | Docker · AWS EC2 · Nginx · GitHub Actions · GHCR |
| Test · Security | JUnit · Testcontainers · JaCoCo (CI 커버리지 게이트) · API 보안 테스트(401/403/404/200) |

> 코드는 비공개 저장소입니다 — VANITY·JOBNOTE는 **면접·요청 시 열람 가능**, JEJURO는 팀 저장소로 **코드 비공개 · 요청 시 설계/발표 자료 열람 가능**. 데모 서버는 모두 운영 종료(시연 GIF는 각 상세 문서). 수치는 코드 스냅샷 직접 집계(JEJURO 2026-10-16 · VANITY 2026-12-15 · JOBNOTE 2026-11-09) 기준이며, 발표 자료와 다른 항목은 각 README의 4막에 기준을 적었습니다.


<img src="https://hamzzy-jobs.pages.dev/px/gh/projectbyhj.gif" width="1" height="1" alt="">
