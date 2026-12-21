# JEJURO (개인 AI 맞춤 여행)

> 여행 조건과 취향을 바탕으로 AI가 제주 관광지 10곳을 추천하고, 날짜별 일정과 이동 경로까지 함께 계획하는 웹 서비스

**기간** 2026.09.21 – 2026.10.09 (약 3주) · **팀** 2인 — 서버·배포: 김현지 / AI: 팀원 A(AI 담당)  
**코드** 코드 비공개 · 요청 시 설계/발표 자료 열람 가능 (팀 저장소) · **데모** 운영 종료 (시연 GIF · 상세 문서 참고)  
**포트폴리오** [프로젝트 포트폴리오 보기 →](https://hyeonji-portfolio.pages.dev/from/github)

## 한눈에 보기

| 구분 | 내용 |
|---|---|
| 무엇을 | 제주 관광지 **536곳 중 AI 추천 275곳**을 점수로 좁혀 **10곳**을 추천하고, 담기 → 날짜별 일정 → 이동 경로·택시비 → 확정 → 후기까지 한 여행 단위로 이어 주는 서비스 |
| 누가 | 2인 팀 — **김현지: 서버·배포**(REST 컨트롤러 21개, AI 연동, 지도·경로, 인증·보안, 배포) / **팀원 A: AI**(CatBoost 모델·FastAPI 추천 서버, 회원가입·로그인 기본 기능) |
| 핵심 결과 | 경로 버전 **SHA-256** + 여행 행 잠금으로 동시 저장 충돌 **409** · **고정 제외 가운데 8곳 이하 전수 비교(8! = 40,320) / 9곳 이상 2-opt** · 길찾기 실패 시 **직선거리 × 1.3 ÷ 40km/h** 추정 + 원인 장소 안내 |
| 규모 | REST 컨트롤러 **21개** · MySQL **테이블 30 · 뷰 3 · 저장 프로시저 2 · 트리거 2** · 외부 연동 4종 · Docker Compose **4개 컨테이너** |
| 검증 | 보안 관련 테스트 **3클래스(컨트롤러 1 + 단위 2) · 15케이스**(로컬 MySQL 기준) · `RecommendServiceTest` 3개 · 동시 수정 409 내부 시나리오 확인 (실사용 로그는 미측정) |

## 목차

- [1막. 왜 만들고 무엇을 풀었나](#1막-왜-만들고-무엇을-풀었나)
    - 기획 배경 · 문제 정의 · 목표와 지표 · 범위 · 내 역할
- [2막. 어떻게 설계하고 결정했나](#2막-어떻게-설계하고-결정했나)
    - 아키텍처 · 핵심 의사결정(대안·트레이드오프) · 데이터와 API 설계 · AI 추천 계약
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
| 2025 제주 방문관광객 실태조사 (내국인) | 제주 개별여행 **96.8%** · 최근 3년 재방문 **90.1%** |
| Zehrer & Crotts (2012) | 여행 계획 자체가 출발 전 스트레스 |
| Shin et al. (2025) | 선택 과부하 · 사람과 AI가 섞어 결정하는 방식(실험 5개) |

제주를 찾는 내국인 대부분은 개별여행이고 재방문 비율도 높은데, 일정은 여행자가 직접 짜야 하고 지도·AI·SNS 정보가 흩어져 있습니다. **AI가 좁히고 사람이 결정한다**는 원칙으로 추천 → 일정 → 경로를 한 흐름에 묶고, 추천과 기록의 단위를 ‘회원’이 아니라 <strong>‘한 번의 여행’</strong>으로 다시 정의했습니다. 날짜·권역·동행자·설문이 여행마다 달라서, 같은 회원이라도 여행이 바뀌면 추천의 근거도 바뀌기 때문입니다.

### 문제 정의

| 문제 | 실제로 무엇이 깨졌나 |
|---|---|
| 일정 자동 저장 덮어쓰기 | 같은 일정을 두 탭에서 고치면 나중 저장이 앞의 수정을 말없이 지움. “전체 덮어쓰기” API는 요청이 어떤 상태를 보고 만들어졌는지 서버가 알 수 없음 |
| 길찾기 실패 | 카카오모빌리티가 섬·산처럼 도로 탐색이 안 되는 곳에서 실패해 경로선·이동 시간·택시 요금이 비고, 방문 순서는 직접 맞춰야 함 |
| 추천 서버 장애 | FastAPI 추천이 늦거나 형식이 다르거나 관광지 ID 연결이 0개일 수 있음. 그대로 노출하면 여행·일정 전체가 멈춤 |
| 관심 없음이 많으면 추천이 줄어듦 | AI가 10곳을 고른 뒤 Spring에서 관심 없음·숨김 장소를 빼면 10곳이 7곳·5곳으로 줄어듦 |
| 계획과 기록의 단절 | 계획했지만 못 간 곳이 사라지고, 만족도 하나로는 재학습 데이터를 만들기 어려움 |

### 목표와 지표

- **목표** — 추천 → 담기 → 배치 → 확정 → 후기까지 한 여행 안에서 이어지게 합니다.
- **지표 설계** — 추천 채택률 · 6단계 여정 퍼널(여행 생성·설문 → 추천 받음 → 장소 담음 → 모두 배치 → 일정 확정 → 후기 작성) · 주별 추이(최근 8주) · 못 간 이유 · 과추천/놓친 관광지 Top5 · 재학습 데이터 **100건** 기준(`admin.retrain-threshold`). (세그먼트별 채택률은 설계만 해 두고 코드에는 미구현)
- **이탈 확정 기준** — 계획 단계(추천~일정 확정)에서 멈춘 채 출발일이 지나면, 확정했는데 여행 종료일 + 14일까지 후기가 없으면 이탈로 확정합니다(`travel_funnel` 뷰, `FunnelDropService.REVIEW_GRACE_DAYS = 14`).
- 관리자 화면의 숫자는 **테스트 데이터**이며 실사용 로그·리텐션은 아직 측정하지 않았습니다.

### 범위

| 구분 | 내용 |
|---|---|
| 포함 | 여행 · 일정·경로 · AI 추천 · 커뮤니티 · 회원·인증(OAuth2 3사) · 관리자 — REST 컨트롤러 **21개**, MySQL **테이블 30 · 뷰 3**(+ 저장 프로시저 2 · 트리거 2), 외부 연동 4종 |
| 제외 | 실시간 동시 편집, 자동 재학습·자동 배포(운영 절차), 계절 변수(`TRAVEL_SEASON`)의 모델 반영 |
| DB 메모 | SQL 덤프에는 `auth_session`(리프레시 토큰 해시·만료·폐기) 테이블이 1개 더 있지만 Java 코드에서 한 번도 참조하지 않습니다(0건). 실제 로그인은 **서버 세션 + CSRF**라 사용 테이블을 30개로 셉니다 |

### 내 역할

2인 팀에서 **서버·배포**를 맡았습니다.

- **REST API** — 여행 · 일정·경로 · 추천 · 커뮤니티 · 회원 · 관리자 컨트롤러 **21개**
- **소셜 로그인** — 카카오 · 네이버 · 구글 OAuth2 로그인과 계정 연동·해제 (연동된 회원만 로그인, 자동 가입·자동 연결 없음)
- **AI 서버 연동** — 입력 변환, 실패 대응(502), 동시 요청 잠금, 추천 기록과 관리자 KPI, 재학습 CSV
- **지도·경로** — 카카오모빌리티 길찾기, 방문 순서 계산(전수 비교 / 2-opt), 직선거리 추정, 택시 요금
- **인증·보안** — 서버 세션 + CSRF, 로그인 시도 제한, 이메일 인증 제한, 관리자 권한 재확인, CSV 수식 주입 중화
- **배포·운영** — Docker Compose 4개 컨테이너, AWS EC2, HTTPS, GitHub Actions 자동 배포
- **기획·지표 설계** — ‘한 번의 여행’ 단위, 관리자 KPI, 재학습 CSV
- 그 외 — 팀원 A가 만든 회원가입·로그인 기본 기능의 문제 해결과 보완

**팀원 A (AI 담당)** — CatBoost 추천 모델 학습·재학습, FastAPI 추천 서버(`/recommend`), 동반자 18-slot 피처 설계, 회원가입·로그인 기본 기능 구현  
**AI 서버 안의 코드 경계** — 유사 장소 중복 제거·보충(`is_similar_place`), 관심 없음 제외 후 상위 10곳 선택(`exclude_place_names`), 18-slot 정렬은 팀원 A가 쓴 FastAPI 코드입니다. 이 문서에서는 <strong>Spring이 맡은 연동 계약(요청·응답 필드, 실패 처리)</strong>의 관점으로만 적었습니다.

---

## 2막. 어떻게 설계하고 결정했나

### 아키텍처

```mermaid
flowchart LR
    U["사용자 브라우저"] -->|HTTPS| W
    subgraph EC2["AWS EC2 · Docker Compose"]
        W["web<br>Nginx :443 + React"] -->|"/api, /oauth2"| A["api<br>Spring Boot :8080"]
        A --> D[("db<br>MySQL 8")]
        A --> AI["ai<br>FastAPI + CatBoost"]
    end
    A -.-> X["외부 연동<br>카카오모빌리티 · OAuth 3사<br>Open-Meteo · Gmail SMTP"]
```

| 컨테이너 | 하는 일 | 외부 노출 |
|---|---|---|
| web | Nginx :443 + React 빌드 결과물. TLS 종료(Let's Encrypt), 정적 파일, API 프록시 | 443 / 80 |
| api | Spring Boot :8080. REST 컨트롤러 21개, 세션 + CSRF, 소셜 로그인, 추천 연동 | 내부만 — web 뒤 |
| ai | FastAPI + CatBoost. `POST /recommend`로 관광지 10곳 추천 | 내부만 — api가 호출 |
| db | MySQL 8. 테이블 30 · 뷰 3 · 저장 프로시저 2 · 트리거 2 | 내부만 |

- **한 주소로 통합** — Nginx가 `/api`, `/oauth2`, `/login/oauth2`만 Spring Boot로 넘기고 나머지는 React로 보냅니다. 화면과 API가 같은 주소라 세션 쿠키(`JSESSIONID`, HttpOnly, SameSite=Lax, 30분)와 CSRF가 로컬과 똑같이 동작합니다.
- **AI 서버 분리** — Spring Boot만 내부 네트워크로 FastAPI를 호출하고 AI·DB는 외부에 포트를 열지 않습니다. 모델이 Python 생태계라 추천 기능만 컨테이너로 분리했고, 추천 서버가 멈춰도 여행·일정 기능은 계속 동작합니다.
- **외부 연동 4종** — 카카오모빌리티 · OAuth2 3사(카카오·네이버·구글) · Open-Meteo(날씨) · Gmail SMTP(이메일 인증)
- **데이터 3층** — `travel`(여행) 아래 `travel_route`(여행당 경로 1개) → `route_day`(일차) → `route_spot`(방문 순번)의 계층 구조이고, 추천 기록은 `recommend_request` → `recommend_item`(순위·노출 여부·매핑 결과)으로 분리되어 있습니다.

### 핵심 의사결정 (대안 · 트레이드오프)

| 결정 | 검토한 대안 | 선택과 이유 (코드 근거) |
|---|---|---|
| 자동 저장 동시 수정 | 실시간 동시 편집 / 전체 덮어쓰기 유지 / 버전 비교 + 409 | **경로 내용(이름·일차·방문 순서) SHA-256 앞 12바이트 hex를 `version`으로** (`RouteService.version()`). 요청 `baseVersion`과 다르면 **409**, 자동 저장 중지 + 최신 경로 다시 불러오기. DB 칸 추가 없이 말없는 덮어쓰기를 막음 |
| 격리 수준 | REPEATABLE READ / READ COMMITTED | **READ COMMITTED** (`RouteService.save()` 주석). REPEATABLE READ에서는 여행 행을 잠그기 전 스냅샷을 읽어 버전 비교가 틀어질 수 있음 |
| 경로 중복 생성 방지 | UNIQUE 위반 후 재시도 / 행 잠금 하나로 묶기 | **여행 행 `SELECT … FOR UPDATE`를 트랜잭션 첫 조회로** (`ensureRoute()`). React StrictMode 개발 모드의 이중 호출도 두 번째 요청이 첫 요청이 만든 경로를 그대로 돌려받음 |
| 방문 순서 최적화 | 모든 경우 전수 비교 / 근사만 / 경우별 분기 | **바꿀 수 있는 가운데 방문지가 8곳 이하: 전수 비교(8! = 40,320, EXACT) / 9곳 이상: 최근접 이웃 + 2-opt(HEURISTIC)**. 1번(출발) 고정, `fixEnd`면 마지막도 고정 (`RouteOptimizer.EXACT_LIMIT = 8`) |
| 길찾기 실패 | 오류 표시만 / 재시도 / 대체 계산 | **직선거리 × 1.3(DETOUR) ÷ 시속 40km(도보 4km/h)** 로 거리·시간·택시 요금을 계산 (`DirectionsService`). “직선거리 추정값으로 표시”를 명시하고, 카카오 실패 메시지에 ‘도로’와 출발/도착이 있으면 **그 장소 이름**을 안내(경유는 이름 없이 “경유지”로만 표시) |
| 길찾기 요청 한도 | 제한 없음 / 전체 거절 / 하루 단위로 자름 | 카카오 다중 경유지 **하루 최대 32곳**(`KakaoMobilityClient.MAX_POINTS = 32`) 초과는 자동차 모드이고 카카오 키가 있을 때만 **400**으로 미리 거절 (`DirectionsService.compute()`) |
| 추천 서버 장애 | 단일 애플리케이션 / 컨테이너 분리 | **FastAPI 컨테이너 분리**. 연결 5초·응답 30초, 타임아웃·형식 오류·관광지 ID 매핑 0개는 **502**(`HttpAiClient`, `RecommendService`), 같은 여행 동시 요청은 잠금으로 1건씩, **AI 호출 중 트랜잭션 미사용**, 실패는 기록 |
| 동시 추천 잠금 | AI 호출 30초 동안 DB `FOR UPDATE` / 서버 메모리 잠금 | **64칸 `ReentrantLock` 스트라이프** (`RecommendService`: 여행 ID 해시로 64칸). AI 호출 중 DB 커넥션·행 잠금을 잡지 않음. 이미 성공한 추천은 `savedResult`로 다시 부르지 않고 저장 결과를 재사용 |
| 관심 없음 제외 위치 | AI가 10곳을 준 뒤 Spring에서 빼기 / **AI가 점수 예측 후 제외하고 상위 10곳 선택** | (팀원 A AI 코드 · 연동 계약) `exclude_place_names`를 AI에 넘겨 **점수 예측 → 제외 → 정렬 → 상위 10곳** (`main.py` 10-1절). Spring은 제외 이름 목록과 `SHOW_COUNT = 10` 전달, 매핑 후 숨김·관심 없음 필터를 안전장치로 한 번 더 적용하는 일을 맡음 |
| 비슷한 장소 겹침 | 점수순 상위 10곳 그대로 / 카테고리 할당 / 이름 유사도 제거 | (팀원 A AI 코드 · 연동 계약) 대표 관광지 8개 그룹(한라산·성산일출봉·우도·섭지코지·천지연폭포·정방폭포·협재해수욕장·함덕해수욕장), 이름 포함 관계, `SequenceMatcher` **0.65** 이상이면 같은 곳으로 보고 제외 → 10곳 미만이면 빠진 장소를 점수순으로 보충(이름 완전일치만 확인) → 최종 `top_n = 10` |
| ‘빼기’와 ‘관심 없음’ | 하나로 통합 | **‘이번 여행에서 빼기’와 ‘관심 없음(다음 추천부터 제외)’을 분리** — 이번 여행의 선택과 다음 추천의 피드백을 섞지 않음 |
| 출발일부터 잠금 | 출발 후에도 수정 허용 | **확정한 일정은 출발일 당일부터 잠금**(`Travel.isStartLocked`, `RouteService.ensureNotLocked`). 당일에 못 간 곳을 지우면 ‘계획했지만 못 간 곳’이 사라지기 때문. 확정한 일정의 **마지막 장소는 뺄 수 없음**(`ensureKeepsSpot`). ‘날짜·동행 바꿔 다시 만들기’로 새 여행을 만드는 중이면 변경 전 여행은 읽기 전용(수정 409) |
| 후기 데이터 | 만족도 하나 | **실행 여부(`COMPLETED`/`PARTIAL`/`NOT_TAKEN`)와 만족도 분리** → 재학습 라벨 **0 추천만 · 1 일정 확정 · 2 실제 방문 · 3 방문+좋았어요**. `NOT_TAKEN`이면 만족도 NULL을 DB CHECK로 강제 |
| 로그인 방식 | JWT access·refresh / 서버 세션 + CSRF | **서버 세션 + CSRF**. 같은 주소(Nginx) 안에서 쿠키 하나로 끝나고 토큰 회전·탈취 대응 로직을 따로 두지 않음. 로그인 시 세션 ID와 CSRF 토큰을 함께 회전(`ChangeSessionIdAuthenticationStrategy` + `CsrfAuthenticationStrategy`), `/api/admin/**`는 요청마다 DB에서 관리자 여부 재확인 |
| 신고 처리 | 누적 신고 후 가림 / **1건 즉시 가림** | **신고 1건이면 즉시 가림**(`hidden_at`), 목록·상세 제목을 “신고된 게시글입니다”로 바꾸고 내용·사진·경로를 가림. 내 글 신고는 **403**, 같은 대상 재신고·이미 차단된 대상은 409, 관리자 처리는 대상 행 `FOR UPDATE` |

<details>
<summary>결정별 포기한 것 · 바꿀 조건 (코드·문서 근거)</summary>

| 결정 | 포기한 것 | 바꿀 조건 |
|---|---|---|
| 자동 저장 버전 비교 | 실시간 공동 편집, 저장 전 즉시 동기화 | 화면을 여럿이 동시에 오래 편집하게 되면 CRDT·WebSocket 기반 실시간 편집으로 |
| 8곳 이하 전수 / 9곳 이상 2-opt | 모든 경우의 최단 경로 보장 | 가운데 방문지가 9곳 이상이면서 최단이 꼭 필요해지면 홀드-카프·분기한정으로 |
| 길찾기 추정(×1.3 ÷ 40km/h) | 도로 실제 거리·정체 반영 | 카카오 키 오류·한도가 풀리면 추정 대신 실측값을 우선하고, 섬·산간은 추정 상수를 지역별로 보정 |
| 64칸 메모리 잠금 | 다중 서버에서의 동시 추천 보장 | 서버를 2대 이상으로 늘리면 DB 행 잠금 또는 분산 잠금으로 (경로 저장은 이미 DB 행 잠금이라 안전) |
| AI 제외 후 상위 10곳 (팀원 A AI 코드) | AI 서버 없이 Spring만으로 추천 | 추천 후보 점수를 Spring이 미리 받아 캐시할 수 있게 되면 제외를 Spring에서 처리 |
| 서버 세션 + CSRF | JWT처럼 앱이 아닌 클라이언트와의 토큰 API | 모바일 네이티브 앱이 생기면 토큰 인증을 별도 계약으로 추가 |

</details>

### 데이터와 API 설계

**DB 핵심 제약** (MySQL 8 · `DB/jejuro_*.sql`, `jejuro_routines.sql`에서 확인)

| 테이블 | 핵심 컬럼 · 제약 |
|---|---|
| `travel` | `travel_no` UNIQUE(user_id, travel_no), `CHECK(start_date <= end_date)`, `region_mode` CHECK(`ALL`/`SELECTED`), `adopted_route_id`·`adopted_at` 둘 다 NULL 또는 둘 다 값(`ck_travel_adopted_pair`), `adopted_route_id`는 `(travel_id, route_id)` 복합 FK, `source_post_id` FK SET NULL(커뮤니티에서 가져온 여행은 학습 제외) |
| `travel_route` | **UNIQUE(travel_id)** → 여행당 경로 1개, UNIQUE(travel_id, route_id) |
| `route_day` | **UNIQUE(route_id, day_no)**, `day_no >= 1`, `primary_region_id` FK |
| `route_spot` | **UNIQUE(route_day_id, visit_order)**, **UNIQUE(route_day_id, poi_id)**, `visit_order >= 1` — 화면 순서 = DB 순번 |
| `poi` | `hidden_at`(검색·AI 추천 제외), `deleted_at`(삭제 표시만; 과거 기록 보존), `ai_recommend`(**AI 학습 275곳** = 1) |
| `recommend_request` | `model_version`, `status` CHECK(`SUCCESS`/`FAIL`), `response_ms`, `result_count`, `unmapped_count`, `error_message` |
| `recommend_item` | **UNIQUE(request_id, rank_no)**, `poi_id` NULL 허용(매핑 실패), `shown`(화면 노출 10곳 = 1) |
| `travel_feedback` | **UNIQUE(travel_id)**, `execution_status` CHECK(`COMPLETED`/`PARTIAL`/`NOT_TAKEN`), `NOT_TAKEN`이면 `satisfaction_score` NULL을 강제하는 CHECK |
| `travel_feedback_spot` | **UNIQUE(feedback_id, poi_id)**, `reaction` CHECK(`LIKE`/`DISLIKE`, 방문=1일 때만) |
| `user` | **UNIQUE(email)**, **UNIQUE(nickname)**, `role` CHECK(`USER`/`ADMIN`), `status` CHECK(`ACTIVE`/`WITHDRAWAL_PENDING`) ↔ `withdrawn_at` 짝 CHECK |

**뷰 3 · 저장 프로시저 2 · 트리거 2** — `ai_training_dataset`(후기 → 재학습 라벨 0~3), `ai_travel_input`(여행 1건 → AI 요청 1행), `travel_funnel`(KPI 6단계 이탈), `sp_delete_travel`(여행 삭제 순서), `sp_purge_user`(회원 퍼지, 탈퇴 30일 뒤 매일 04:00 KST 실행), `tr_travel_preference_max_insert`·`tr_travel_preference_max_update`(설문 선택 최대 개수 제한).

**API 도메인** (REST 컨트롤러 21개)

| 도메인 | 범위·주요 계약 | 컨트롤러 |
|---|---|---|
| 여행 | 여행 생성·목록·상세, 권역, 동반자(최대 18명) 관리 | `TravelController` |
| 일정·경로 | 일차별 장소 배치, 자동 저장(0.7초), `version` / `baseVersion`, 방문 순서 추천, 경로선·이동 시간·택시 요금 | `RouteController`, `DirectionsController`, `BookmarkController` |
| 추천 | FastAPI `POST /recommend`(`top_n 10`), 제외 목록 전달, 관광지 ID 매핑, 요청 기록, 관리자 KPI | `RecommendController`, `DislikeController` |
| 관광지·날씨·숙소 | 관광지 검색·카테고리·추천 대상, 날씨, 일차별 주변 숙소 | `PoiController`, `WeatherController`, `LodgingController` |
| 커뮤니티 | 후기·질문 게시판, 다른 사람 경로 가져오기(`IMPORT`), 댓글·좋아요·신고 | `CommunityController`, `CommunityCommentController`, `ReportController` |
| 회원·인증 | 카카오·네이버·구글 OAuth2 로그인과 계정 연동·해제, `GET /api/auth/csrf`, 이메일 인증 | `AuthController`, `EmailVerificationController`, `SocialController`, `MeController`, `ProfileController` |
| 후기 | 실행 여부·만족도·관광지별 반응·못 간 이유 저장 | `FeedbackController` |
| 관리자 | 신고된 글·댓글 처리, 관광지 수정·깨진 사진 교체, 추천 KPI, CSV 내보내기 | `AdminKpiController`, `AdminPoiController`, `AdminReportController` |

**요청·응답 계약 메모**

- 자동 저장 요청은 `baseVersion`(화면이 마지막으로 받은 `version`)을 함께 보내고, 응답의 `version`을 다시 저장해 다음 요청에 씁니다. 서버는 `baseVersion`이 null이 아니면 비교하고(화면은 항상 보냄), 다르면 **409**와 함께 화면이 최신 경로를 다시 불러오고, 저장 못 한 변경은 `sessionStorage`에 보관해 버전이 같아질 때만 복구합니다.
- 일정 확정(`adoptRoute`)은 **모든 여행 장소를 경로에 배치**해야 가능하고, 기간이 겹치는 다른 여행(확정 여부와 관계없이)은 사용자가 확인(`deleteOverlapping`)한 경우에만 지우고 확정합니다. 후기를 남긴 여행과 기간이 겹치면 409입니다.
- 후기는 여행 **종료일부터** 쓸 수 있고, `COMPLETED`는 만족도 필수·사유 없음, `PARTIAL`은 만족도+사유 1개 이상·못 간 곳 1곳 이상, `NOT_TAKEN`은 만족도 없음+사유 1개 이상입니다.
- 관리자 CSV는 **80열**(식별 2 + 여행자·취향 12 + 동행자 18칸 54 + 관광지 8 + 추천·정답 4), UTF-8 BOM, 값이 `= + - @` 등으로 시작하면 앞에 `'`를 붙여 엑셀 수식 실행을 막습니다(`neutralize`).

### AI 추천 계약

<details>
<summary>AI 추천 요청 처리 흐름 (sequenceDiagram)</summary>

```mermaid
sequenceDiagram
    participant U as 화면
    participant S as Spring Boot
    participant DB as MySQL
    participant AI as FastAPI
    U->>S: 추천 요청
    S->>S: 여행별 잠금 (64칸, 동시 요청 한 줄로)
    alt 이미 성공한 추천 있음
        S-->>U: 저장된 결과 반환
    else 처음 요청
        S->>DB: VIEW ai_travel_input 조회
        alt 설문 미완료 또는 커뮤니티에서 가져온 여행
            S-->>U: 409
        else 설문 완료
            S->>AI: POST /recommend (제외 이름, top_n 10)
            alt 시간 초과(연결 5초·응답 30초) · 형식 오류
                S->>DB: 실패 기록 (response_ms, error_message)
                S-->>U: 502
            else 정상 응답
                AI-->>S: place_name 10개
                S->>S: POI_SOURCE_MAP으로 poi_id 변환 (순서 유지, 중복·매핑 없는 이름 제외)
                alt 연결된 곳 0개
                    S->>DB: 실패 기록
                    S-->>U: 502 (매핑 장애)
                else 연결 성공
                    S->>DB: recommend_request · recommend_item 기록 (shown=1)
                    S-->>U: 추천 10곳
                end
            end
        end
    end
```

</details>

| 항목 | 내용 (코드 기준) |
|---|---|
| 요청 필드 | `gender_code`, `age_group_code`, `income_code`, `TRAVEL_MISSION_PRIORITY_WEB`(테마 1순위), `TRAVEL_STYL_1·3·5·6·7·8`, `TRAVEL_MOTIVE_1`(동기 1순위), `region_mode`, `regions`, `companions[{relation_code, gender_code, age_group_code}]`, `exclude_place_names`, `top_n` |
| 설문 → 피처 | 101 자연↔도시→`TRAVEL_STYL_1` · 102 새로운↔익숙한→`_3` · 103 숨은↔유명→`_6` · 104 휴식↔체험→`_5` · 105 사진 중요도→`_8` · 106 계획↔상황→`_7`. 동기·테마는 3순위까지 받지만 AI에는 **1순위만** 전송 |
| 동반자 | DB 코드를 그대로 넘기고 **정렬·18-slot 변환은 AI 서버**가 함(비어 있는 칸 `NONE`, 최대 18명) |
| 응답 | `recommendations[{rank, place_name, region, score…}]` → `place_name` 목록(순서 유지) → `POI_SOURCE_MAP.source_poi_id`로 우리 `poi_id`와 연결 |
| 실패 처리 | 연결 5초·응답(read) 30초, HTTP 4xx·5xx·연결 실패·`recommendations` 목록 없음 → **502**, 매핑 0건 → **502 + 실패 기록**, 추천 기록 저장 실패는 결과에 영향 없음 |
| 모델(팀원 A) | CatBoost 회귀 · 입력 피처 **76개**(동행자 54) · 후보 **275곳 → 10곳** · **Recall@10 27.07%**(AIHub 데이터 오프라인 평가 `recall_at_10_aihub`, 936 여행, 후보 10곳 미만 207 여행) · 라벨 0~3 |

<details>
<summary>관리자 AI KPI · 재학습 데이터 상세</summary>

| 구분 | 내용 |
|---|---|
| 요약 카드 6개 | 추천 요청 · 추천 채택률 · 일정 반영률 · 실제 방문률 · 평균 만족도 · 재학습 데이터 |
| 6단계 여정 퍼널 | 여행 생성·설문 → 추천 받음 → 장소 담음 → 모두 배치 → 일정 확정 → 후기 작성. 계획 단계는 출발일이 지나도록 다음 단계로 못 가면, 후기는 종료일 + 14일까지 없으면 이탈로 확정 |
| 주별 추이 | 최근 8주 주별 추천 항목 수·채택률(`AdminKpiResponse.Trend`) |
| 못 간 이유 | 일부만 다녀옴(`PARTIAL`)의 못 간 이유 코드별 건수·비율·자주 못 간 장소(`AdminKpiResponse.MissReasons`) |
| 세그먼트 (설계만, 미구현) | 여행 5건 미만 데이터 부족 / 채택률 80% 미만 재학습 보강 필요 / 80~90% 관찰 / 90% 이상 양호 (전체 평균 대비, 동행 유형·연령대·권역·동기 1순위·여행 일수 5가지) — 집계 코드는 없고 `AdminKpiService` 주석에만 언급 |
| 관광지 진단 | 과추천 관광지 5곳(추천 3회 이상·채택률 낮은 순) · AI가 놓친 관광지 5곳(검색으로 직접 담음·많은 순) |
| 재학습 라벨 | **0** 추천만 · **1** 일정 확정(못 감) · **2** 실제 방문 · **3** 방문+좋았어요 |
| CSV | 학습용 VIEW 조회 시 계산(별도 저장 없음) · **80열** · UTF-8 BOM · 수식 중화 |
| 재학습 기준 | 후기를 마친 여행 **100건**(`admin.retrain-threshold`) · `TRAVEL_SEASON`은 CSV에 적재하지만 현재 모델 입력 76개에는 미반영 |
| 표본 주의 | 관리자 화면의 숫자는 **테스트 데이터**이며 이 지표들은 설계 기준임 |

</details>

---

## 3막. 어떻게 만들고 해결했나

### 구현 포인트

- **자동 저장** — 변경 후 **0.7초** 뒤 저장합니다. 경로 내용(이름 + 방문지가 있는 일차와 방문 순서)을 `"이름|1:[poiId, …];"` 형태로 이어 붙여 SHA-256의 **앞 12바이트(24자 hex)** 를 `version`으로 계산합니다(`RouteService.version()`). 저장은 여행 행을 `SELECT … FOR UPDATE`로 잠근 뒤 최신 경로로 버전을 다시 계산해 `baseVersion`과 비교하고, 다르면 **409**(“다른 화면(탭)에서 이 경로가 먼저 바뀌었어요…”), 같으면 기존 일차를 지우고 1부터 다시 씁니다(`writeDays`). 같은 관광지 중복은 `UNIQUE(route_day_id, poi_id)`가 한 번 더 막습니다.
- **방문 순서** — 외부 API 없이 서버에서 계산합니다. 출발지(1번)는 고정하고, 바꿀 수 있는 가운데 방문지가 **8곳 이하**이면 가능한 순서를 전부 비교(8! = 40,320, EXACT), **9곳 이상**이면 최근접 이웃 → 2-opt(근사, HEURISTIC)를 씁니다. `fixEnd`를 켜면 마지막 방문지도 고정합니다. 결과와 함께 `EXACT`/`HEURISTIC`과 절약 거리를 화면에 돌려줍니다.
- **길찾기 추정** — 카카오 실패·키 없음이면 구간마다 `직선거리 × DETOUR(1.3)` 후 `40km/h`(도보 `4km/h`)로 나눠 거리·시간을 계산하고 택시 요금을 계산합니다. 실패 메시지에 “도로”와 “도착/출발”이 있으면 그 장소 이름을 넣어 “자동차 경로를 찾지 못했어요. 도착 지점(…) 주변에 차가 다닐 수 있는 도로가 없어요…” 문구를 만들고, “경유”는 이름 없이 “경유지”로만 표시하며, 섬·산은 `PlaceNote`로 따로 안내합니다. 하루 32곳을 넘으면 자동차 모드이고 카카오 키가 있을 때만 카카오를 부르기 전에 400으로 거절합니다.
- **AI 추천 연동** — `POST /recommend` · `top_n 10` · 연결 5초 · 응답 30초 · 타임아웃/형식 오류 **502** · 관광지 ID 매핑 **0개면 502**(매핑 결과가 0개면 정상적인 “추천 0개”가 아니라 매핑 장애로 기록) · 같은 여행 동시 요청은 64칸 `ReentrantLock`으로 1건씩 · AI 호출 중 트랜잭션 미사용 · 이미 성공한 추천은 `savedResult()`로 재사용. 실패해도 `RecommendLogService.fail()`의 기록 실패가 원래 오류를 가리지 않습니다.
- **설문 → 피처** — DB 설문 코드와 모델 피처 이름의 순서가 달라 `HttpAiClient.toFastApiBody()`에서 따로 매핑합니다(101→`TRAVEL_STYL_1` …). 권역 코드와 동반자 DB 코드 목록을 그대로 넘기고 18-slot 정렬·변환은 AI 서버가 하며, 관심 없음·숨김 장소는 제외 이름 목록(`exclude_place_names`)으로 전달해 AI가 점수 예측 후 빼고 상위 10곳을 고릅니다. 요청·응답 JSON은 클래스 대신 `Map`으로 주고받아 Spring Boot의 Jackson 2/3 차이와 응답 필드 추가에 안전합니다.
- **OAuth2 3사** — 카카오·네이버·구글. `SocialLoginHandler`가 **연동된 회원만 로그인**시키고 자동 가입·자동 연결은 하지 않습니다. 연동은 회원정보 수정에서 시작한 경우에만 허용(요청 만료·다른 제공자 검사)하고, `uk(provider, provider_user_id)`로 중복 연동을 막습니다. 해제는 언제든 가능합니다.
- **인증·세션·보안** — Spring Security 세션 + CSRF(세션 쿠키 HttpOnly·SameSite=Lax·30분). `SecurityConfig`: BCrypt(12), 로그인 성공 시 세션 ID·CSRF 토큰 회전, `/api/admin/**` 요청마다 DB에서 `isAdmin` 재확인, 401/403 JSON 응답. 공개 경로는 인증 API 일부·`GET /api/pois/**`·커뮤니티 이미지·OAuth2 경로·Swagger(`/v3/api-docs/**`, `/swagger-ui/**`)뿐입니다(운영 Nginx가 `/api`·`/oauth2`만 넘겨 외부에는 노출되지 않음).
- **이메일 인증** — 6자리, 5분 만료, 다시 받으면 이전 번호 무효, 같은 번호 5회 오답 시 무효. 발송은 이메일 60초에 1번·1시간 5번, IP 1시간 20번 제한. 번호는 이메일과 묶어 SHA-256으로 저장하고, 인증 완료 표시는 인증한 브라우저의 서버 세션에만 남깁니다(다른 사람이 같은 이메일로 가입 시도해도 가입 불가).
- **로그인 시도 제한** — 같은 이메일 15분 내 5회 실패 → 15분 차단(맞는 비밀번호도 막음), 같은 IP 15분 내 30회 실패 → 15분 차단, 남은 횟수·대기 시간 안내(429).
- **관리자 CSV 수식 중화** — `FunnelDropService.neutralize`·`AdminKpiService.neutralize`가 `=`, `+`, `@`, 탭(`\t`)·CR(`\r`), 숫자가 아닌 `-`로 시작하는 값 앞에 `'`를 붙입니다(`\n`은 검사하지 않음).
- **확정·잠금** — 확정은 모든 여행 장소 배치가 필수, 기간이 겹치는 다른 여행(확정 여부와 관계없이)은 확인(`deleteOverlapping`) 후에만 삭제·확정, 후기 남긴 여행은 바꿔 만들기 불가, 확정 일정의 마지막 장소는 뺄 수 없음, 확정한 일정은 출발일 당일부터 수정 409(확정 전 여행은 잠기지 않음), ‘날짜·동행 바꿔 다시 만들기’로 새 여행을 만드는 중이면 변경 전 여행은 읽기 전용 409.
- **신고** — 신고 1건이면 즉시 가림(`hidden_at`)하고 목록·상세 제목을 “신고된 게시글입니다”로 바꿉니다. 내 글 신고는 403, 같은 대상 재신고·이미 차단된 대상은 409이고, 관리자 처리는 대상 행을 `FOR UPDATE`로 잠그고 처리합니다.
- **탈퇴 정리** — 탈퇴 후 30일 대기(`WITHDRAWAL_PENDING`), 매일 04:00 KST에 `sp_purge_user`를 회원별 트랜잭션으로 실행합니다. 한 명이 실패해도 로그를 남기고 다음 회원으로 넘어갑니다.

### 트러블슈팅

#### ① 자동 저장이 다른 탭의 수정을 덮어씀

- **문제** — 같은 일정을 두 탭에서 고치면 나중에 저장된 탭이 앞 탭의 수정을 말없이 지움
- **원인** — “일정 전체 덮어쓰기” 저장 API는 서버가 요청이 어떤 상태를 보고 만들어졌는지 알 수 없음
- **해결** — 경로 버전 **SHA-256**(이름 + 일차별 방문 순서, 앞 12바이트 hex)과 `baseVersion` 비교, 여행 행 `SELECT … FOR UPDATE`로 저장·장소 빼기·확정을 한 줄로 세움, 격리 수준 **READ COMMITTED**로 잠금 뒤 최신 데이터를 읽음. 다르면 **409** + 자동 저장 중지
- **결과** — 말없는 덮어쓰기 → “다른 화면(탭)에서 이 경로가 먼저 바뀌었어요” 알림 + 최신 경로 다시 불러오기 + `sessionStorage` 보관 후 버전이 같을 때만 복구

#### ② 길찾기 API가 실패해도 일정 화면은 멈추지 않게

- **문제** — 카카오모빌리티가 섬·산처럼 도로 탐색이 안 되는 곳에서 실패해 경로선·이동 시간·택시 요금이 비고, 방문 순서는 사용자가 직접 맞춰야 했음
- **원인** — 외부 길찾기 API에 화면 동작이 그대로 묶여 있었음
- **해결** — 실패 시 **직선거리 × 1.3(DETOUR) ÷ 40km/h** 추정값으로 대체하고 “추정값”을 명시. 실패 메시지에서 출발·도착은 원인 장소(우도·한라산 등)를 이름으로 안내하고, 경유는 “경유지”로만 표시하며 섬·산 안내를 덧붙임. 방문 순서는 서버에서 계산(8곳 이하 8! = 40,320 전수 비교 / 9곳 이상 **2-opt**). 하루 32곳 초과는 자동차 모드이고 카카오 키가 있을 때만 카카오를 부르기 전에 400
- **결과** — 외부 API가 실패해도 일정 편집은 계속 동작하고, 계산 결과가 정확값인지 근사값인지 함께 알려 줌

#### ③ 관심 없음이 많으면 추천이 10곳보다 줄어듦

- **문제** — AI가 10곳을 돌려준 뒤 Spring에서 관심 없음·숨김 장소를 빼면 7곳·5곳으로 줄어듦
- **원인** — 제외를 점수 계산·정렬 뒤에 했기 때문
- **해결** — (팀원 A AI 코드) `exclude_place_names`를 AI 요청에 포함해 **점수 예측 → 제외 → 정렬 → 상위 top_n** 순서로 바꿈(`main.py` 10-1절). 유사 장소 제거 후 10곳 미만이면 빠진 장소를 점수순으로 다시 채움(이름 완전일치만 확인, 유사 제거 재호출 없음). Spring은 제외 이름 목록·`top_n` 전달과 매핑 후 숨김·관심 없음 안전 필터를 맡음
- **결과** — 관심 없음이 많아도 추천 **10곳이 유지**됨. AI가 준 이름이 우리 관광지와 하나도 연결되지 않으면 정상 “0개”가 아니라 매핑 장애로 보고 **502 + 실패 기록**

#### ④ 경로가 동시에 두 번 만들어지는 문제

- **문제** — React StrictMode 개발 모드에서 같은 요청이 두 번 나가면 여행당 경로가 2개 생길 수 있었음
- **원인** — 경로 존재 확인과 생성 사이에 다른 요청이 끼어들 수 있음
- **해결** — `ensureRoute()`가 **여행 행을 먼저 `FOR UPDATE`로 잠그고** 경로가 없을 때만 생성. 잠금이 그 트랜잭션의 첫 조회여야 뒤의 조회가 최신 데이터를 봄
- **결과** — 동시 요청의 두 번째 요청은 첫 요청이 만든 경로를 그대로 돌려받음. 같은 경로 저장도 같은 행 잠금으로 직렬화

#### ⑤ 배포하며 겪은 문제

- **문제** — 설정 파일이 폴더로 바뀌거나, 재배포 직후 502가 났음
- **원인** — 없는 파일을 컨테이너에 연결하면 Docker가 같은 이름의 빈 폴더를 만들고, api 컨테이너가 새로 만들어지면 Nginx가 예전 주소를 기억함
- **해결** — 배포 첫 단계에서 파일 존재를 확인하고 없으면 중단, api를 다시 만든 뒤 web(Nginx)도 다시 시작
- **결과** — 같은 원인으로 배포가 반복 실패하지 않음

### 핵심 코드·쿼리 근거

<details>
<summary>경로 버전 해시 · 저장 잠금 · 격리 수준 (코드 발췌 요약)</summary>

```java
// RouteService.version(routeName, days)
StringBuilder sb = new StringBuilder(routeName == null ? "" : routeName).append('|');
days.stream().filter(d -> !d.poiIds().isEmpty())
    .sorted(Comparator.comparing(DayReq::dayNo))
    .forEach(d -> sb.append(d.dayNo()).append(':').append(d.poiIds()).append(';'));
// SHA-256 → HexFormat.of().formatHex(digest, 0, 12)  (앞 12바이트 = 24자)

// RouteService.save(...)  ⓘ Isolation.READ_COMMITTED — 여행 행 잠금 뒤 최신 데이터를 읽도록
Travel travel = travelRepository.findOwnedByRouteForUpdate(routeId, userId)...;
if (req.baseVersion() != null && !req.baseVersion().equals(version(route.getRouteName(), currentDays(routeId)))) {
    throw new ApiException(HttpStatus.CONFLICT, "다른 화면(탭)에서 이 경로가 먼저 바뀌었어요...");
}
```

- 잠금: `TravelRepository.findOwnedForUpdate` / `findOwnedByRouteForUpdate` = `SELECT … FOR UPDATE` (여행 행).
- 버전 해시 대상은 **이름 + 방문지가 있는 일차의 `dayNo:poiIds`** 이고, 방문지가 없는 일차는 해시에서 뺍니다.
- DB 제약이 한 번 더 막습니다: `UNIQUE(route_day_id, visit_order)`, `UNIQUE(route_day_id, poi_id)`, `UNIQUE(route_id, day_no)`, `UNIQUE(travel_id)`.

</details>

<details>
<summary>추천 제외 위치 · 2-opt 경계 · 길찾기 실패 문구</summary>

```python
# (팀원 A AI 코드) fastapi/main.py — 10-1) 관심없음·숨김 관광지 제외: 점수 예측 → 제외 → 점수순 정렬 → 상위 top_n
if request.exclude_place_names:
    excluded_names = {str(name).strip() for name in request.exclude_place_names}
    candidates = candidates[~candidates["VISIT_AREA_NM"].astype(str).str.strip().isin(excluded_names)]
# 13) 유사 장소 제거(8그룹·포함 관계·SequenceMatcher 0.65) → 15) 부족하면 보충 → 16) 최종 top_n
```

```java
// RouteOptimizer: 가운데 방문지 수 ≤ EXACT_LIMIT(8)이면 exact(모든 순열), 아니면 twoOpt(nearestNeighbor(...))
// DirectionsService: d = round(distanceTo * DETOUR(1.3)); t = round(d / CAR_SPEED_MPS(40km/h) or WALK_SPEED_MPS(4km/h))
// failureNotice: "자동차 경로를 찾지 못했어요. " + "도착 지점(우도)" + " 주변에 차가 다닐 수 있는 도로가 없어요. … 직선거리로 계산한 추정값이에요."
```

- 추천 제외·유사 장소 제거·보충은 팀원 A의 `fastapi/main.py`이고, Spring은 `exclude_place_names`·`top_n` 전달과 매핑 후 안전 필터를 맡습니다.

</details>

---

## 4막. 어떻게 운영하고 검증했나

### 배포 · 운영

| 단계 | 내용 |
|---|---|
| 1 | main 푸시 → GitHub Actions 실행. 배포가 겹치면 앞 배포가 끝난 뒤 진행 |
| 2 | EC2 접속(SSH) — 호스트·키는 GitHub Secrets로 관리, 최신 코드 받기 |
| 3 | 사전 검사 — 비밀 설정 파일이 없으면 배포 중단 |
| 4 | 다시 빌드·실행 — docker compose로 web · api · ai · db 4개 컨테이너, db 헬스 체크 통과 후 api 시작 |
| 5 | 응답 확인 — `curl -fsS http://localhost/api/auth/csrf`를 5초 간격 최대 3분 확인. 단, 80번 Nginx가 무조건 301로 보내고 `curl`은 301도 성공으로 처리하므로 확인 단계는 있으나 실제 API 응답은 보장하지 못합니다(개선 과제) |

### 테스트 · 검증 결과

| 검증 | 내용 | 결과 |
|---|---|---|
| 보안 관련 테스트 (3클래스: 컨트롤러 1 + 단위 2 · 15케이스) | `AuthControllerTest`(컨트롤러, `@WebMvcTest`) **8** — 가입·세션·로그아웃, 로그인 세션 회전, 5회 실패 차단·남은 횟수, 중복·CSRF 누락 거부, 헤더 위조·일반 회원 admin 403, CSRF 발급, 탈퇴 비번·CSRF, 탈퇴 후 세션 무효 · `LoginAttemptLimiterTest`(단위) **5** — 이메일 5회 차단, 남은 횟수, 남은 시간 안내, 성공 시 초기화, IP 차단 · `CsvNeutralizeTest`(단위) **2** — 수식 중화, 숫자·글자 유지 | **15케이스 — 로컬 MySQL 환경 기준 통과**(스냅샷에 결과 리포트 없음, CI에 테스트 단계 없음) |
| AI 연동 (`RecommendServiceTest` 3개) | ① `mapsAiNamesAndKeepsAiOrder` — AI 이름 → `POI_SOURCE_MAP` → `poi_id` 매핑, 매핑 없는 이름·중복·추천 불가(숨김·삭제·직접 선택) 제외, AI 순서 유지 ② `dislikedPoisAreExcluded` — 관심 없음 제외 ③ `noMappedPlaceIsRecordedAsFailure` — 매핑 0건은 **502** + 실패 기록, 성공 기록 없음 | 3개 통과. **타임아웃·형식 오류 502는 `HttpAiClient` 코드로 처리하며 자동 테스트는 아직 없음(다음 단계)** |
| 그 외 테스트 | `WeatherCoordinateTest` 2 · `WaitTextTest` 1 · `ProfileCommunityIntegrationTest` · `JejuroApplicationTests` — 테스트 파일 8개 | 로컬 MySQL 환경 기준 실행 |
| 동시 저장 | 내부 시나리오로 두 탭 동시 수정 재현 | 버전 다르면 **409** (자동화된 동시성 단위 테스트는 다음 단계) |
| 배포 | GitHub Actions → EC2 → `/api/auth/csrf` 확인 | 확인 단계는 있으나 80번 301도 성공 처리돼 실제 API 응답은 보장 못 함 |
| 관리자 KPI | KPI 화면 동작 확인 | 숫자는 **테스트 데이터** · 실사용 로그·리텐션 미측정 |

### 성과 지표

- 경로 버전 **SHA-256** + 행 잠금으로 동시 저장 충돌 **409** 제어
- 고정(출발·옵션 마지막) 제외 가운데 **8곳 이하 전수 비교(8! = 40,320)** / 9곳 이상 **2-opt**
- 추천 후보 **275곳 → 10곳**(입력 피처 76개, **Recall@10 27.07%** — AIHub 데이터 오프라인 평가, 팀원 A 모델)
- 보안 관련 테스트 **3클래스(컨트롤러 1 + 단위 2) · 15케이스**(로컬 MySQL 기준)

### 한계 · 다음 단계

- **실사용 로그** — 관리자 KPI는 테스트 데이터로 동작을 확인한 상태. 실제 사용자 로그가 쌓이면 퍼널·채택률을 실데이터로 다시 읽고 사용자 수·리텐션을 측정해야 함
- **재학습** — 후기를 마친 여행 100건 도달 시 같은 규칙으로 재학습·모델 교체 예정. 계절 변수(`TRAVEL_SEASON`)는 CSV에 적재했지만 현재 모델 입력 76개에는 미반영
- **자동화** — 자동 학습·자동 배포는 미구현이고 운영 절차로 남아 있음
- **동시성 테스트** — 두 탭 동시 수정은 내부 시나리오로 확인했고, 자동화된 동시성 단위 테스트는 다음 단계. AI 타임아웃·형식 오류 502도 코드 처리만 있고 자동 테스트 없음
- **테스트 실행 환경** — CI는 배포 워크플로만 있고 테스트 단계가 없어, 테스트 25개는 로컬 MySQL 환경에서 실행한 기준입니다(`@SpringBootTest` 2개는 MySQL 필요)
- **메모리 잠금** — 추천 동시 요청 잠금은 서버 1대 기준의 64칸 `ReentrantLock`이라 서버를 2대 이상으로 늘리면 보장되지 않음(경로 저장은 DB 행 잠금이라 다중 서버에서도 안전). 로그인 시도 제한도 서버 메모리 기준
- **길찾기 추정 오차** — 직선거리 × 1.3 보정 상수 하나라 섬·산간에서는 오차가 큼. 원인 장소 안내와 섬·산 안내로 보완했지만, 카카오 키·한도가 풀리면 실측값 우선으로 전환 필요
- **개발 기간 표기** — 원천 팀 README에는 2026.09.12~10.18로 적혀 있으나 이 문서와 포트폴리오는 2026.09.21~10.09(약 3주) 기준

---

## 부록. 시연 · 기술 스택

<details>
<summary>시연 GIF 8개</summary>

> ⭐ 표시는 트러블슈팅과 연결되는 화면

### 1. 메인 화면
![메인 화면](gifs/jejuro_01_main.gif)

### 2. 여행 만들기
![여행 만들기](gifs/jejuro_02_create_trip.gif)

### 3. 취향 설문
![취향 설문](gifs/jejuro_03_survey.gif)

### 4. AI 맞춤 추천 ⭐
![AI 맞춤 추천](gifs/jejuro_04_ai_recommend.gif)

### 5. 관광지 검색 · 담기
![관광지 검색 · 담기](gifs/jejuro_05_search_add.gif)

### 6. 날짜별 일정 짜기 ⭐
![날짜별 일정 짜기](gifs/jejuro_06_schedule.gif)

### 7. 일정 확정
![일정 확정](gifs/jejuro_07_confirm.gif)

### 8. 여행 후기 작성
![여행 후기 작성](gifs/jejuro_08_review.gif)

</details>

### 기술 스택 (선택 이유)

| 기술 | 고른 이유 | 확인 방법 |
|---|---|---|
| Spring Security 세션 + CSRF | 화면과 API가 같은 주소 → 토큰을 브라우저에 저장하지 않는 쿠키 세션, 상태 변경 요청은 CSRF로 보호. 로그인 시 세션 ID·CSRF 토큰 회전, 관리자 권한은 요청마다 DB 재확인 | `AuthControllerTest` 8개 · `LoginAttemptLimiterTest` 5개 |
| 보안 관련 테스트 | 무차별 대입 공격 차단, 관리자 CSV 수식 주입 방지, 비인가 요청 방어 | `LoginAttemptLimiterTest`(단위) 5개 · `CsvNeutralizeTest`(단위) 2개 · `AuthControllerTest`(컨트롤러) 8개 (합계 15케이스) |
| JPA + 행 잠금 | 같은 여행에 저장·장소 빼기·확정 요청이 겹칠 수 있음 | 내부 시나리오로 두 탭 동시 수정 재현 확인 · `RouteService.ensureRoute` 잠금 |
| FastAPI 분리 | 모델이 Python 생태계 · Spring과 장애·배포 단위를 나눔 | `RecommendServiceTest` 3개 · `HttpAiClient` 타임아웃·502 처리 |
| Docker Compose · GitHub Actions | 서버 4개를 한 EC2에서 같은 설정으로 다시 만들 수 있게 | 배포마다 `/api/auth/csrf` 확인 단계(80번 301도 성공 처리돼 실제 API 응답 보장은 못 함) |
| MySQL 8 · JPA · React 18 | 여행·일정·추천 기록을 한 스키마(테이블 30 · 뷰 3 · 프로시저 2 · 트리거 2)로 관리, 화면은 React SPA | 관리자 KPI 화면 테스트 데이터 확인 |

**세부 기술** — Java 21 · Spring Boot 4.1 · Spring Security · JPA · Validation · Mail · springdoc-openapi / OAuth2 Client(카카오·네이버·구글) / React 18 · React Router 6 · Axios / Python 3.11 · FastAPI · CatBoost · pandas(팀원 A) / MySQL 8 / Docker Compose · Nginx · AWS EC2 · Let's Encrypt · GitHub Actions / 카카오모빌리티 · OAuth2 3사(카카오·네이버·구글) · Open-Meteo · Gmail SMTP


<img src="https://hamzzy-jobs.pages.dev/px/gh/jejuro.gif" width="1" height="1" alt="">
