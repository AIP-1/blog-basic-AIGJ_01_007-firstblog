<div align="center">
  <img width="160" height="160" alt="OwnLog 캐릭터" src="images/ownlog-logo.png" />
  <h1>OwnLog (온로그)</h1>
  <p><strong>기록이 시간과 연결로 자라는 멀티유저 블로그 플랫폼입니다.</strong></p>
  <p>누구나 가입해서 자기 블로그를 운영하는 티스토리형 서비스를 1인으로 기획, 설계, 구현, 배포, 운영했습니다.<br/>
  글을 시간 축(타임캡슐)과 연결 축(<code>[[글]]</code> 링크, 기록 우주)으로 이어 줍니다.</p>
  <p>📅 <b>개발 기간</b> : 2026.10.01 ~ 2026.10.14 (2주) &nbsp;·&nbsp; 🚀 <b>운영 버전</b> : v1.3.2 (2026.11.04 배포)</p>
</div>

## 📖 개요

| 항목 | 내용 |
|---|---|
| 서비스 | <a href="https://ownlog.java21.net/">https://ownlog.java21.net/</a> |
| 코드 버전 | v1.3.2 (<a href="CHANGELOG.md">CHANGELOG</a>) |
| 구성 | 화면(React)과 API(Spring Boot)를 Docker 이미지 하나로 배포 |
| 문서 저장소 | <a href="https://gitlab.com/nayoungjun0327/ownlog-docs">nayoungjun0327/ownlog-docs</a> |

기존 블로그는 글이 최신순 목록으로 쌓이기만 합니다. OwnLog는 글에 시간 축과 연결 축을 더해 기록이 어떻게 자라 왔는지 보이게 합니다.

## 화면

로컬에서 목업 데이터로 띄워 캡처했습니다.

| 메인 | 블로그 홈(기록 잔디, 곧 열리는 타임캡슐) |
|---|---|
| <img alt="메인" src="images/screen-main.png" /> | <img alt="블로그 홈" src="images/screen-blog.png" /> |

| 기록 우주 | 글 상세(이 글을 언급한 글) |
|---|---|
| <img alt="기록 우주" src="images/screen-universe.png" /> | <img alt="백링크" src="images/screen-backlinks.png" /> |

봉인 중인 타임캡슐은 본문 대신 카운트다운만 보입니다.

<img alt="봉인된 타임캡슐" src="images/screen-capsule.png" />

## ✨ 주요 기능

### 기록 유니버스

| 기능 | 내용 |
|---|---|
| 타임캡슐 | 정한 시각에 열리는 글입니다. 봉인 중에는 카운트다운만 보이고, 시간이 되면 새로고침 없이 열립니다. |
| 받는 사람 타임캡슐 | 다른 회원에게 보내는 캡슐입니다. 열리면 받는 사람만 읽습니다. |
| `[[글]]` 연결 | 본문에서 다른 글을 연결하고, 이 글을 언급한 글(백링크)과 링크 미리보기를 보여 줍니다. |
| 기록 우주 | 글은 별, 링크와 내용이 비슷한 글은 선으로 잇는 그래프입니다. 타임랩스로 우주가 자라는 과정을 볼 수 있습니다. |
| 기록 잔디 | 1년 잔디와 연속 기록을 보여 줍니다. |

### 블로그 기본 기능

- 회원가입, 로그인(JWT), 소셜 로그인(카카오, 네이버, 구글, 깃허브)
- 마크다운 글쓰기, 이미지 업로드
- 카테고리, 태그, 토픽
- 댓글, 좋아요, 북마크, 신고

### 구현에서 지킨 원칙

| 원칙 | 방법 |
|---|---|
| 비공개 글이 새는 경로를 구조로 차단 | 공개 판단을 `PostCardQueries.PUBLIC_CONDITION`(JPQL)과 `Post.isViewableBy()`(엔티티) 두 곳에만 두고 모든 조회가 재사용합니다. |
| 동시 요청은 DB가 처리 | 좋아요, 조회수를 `UPDATE ... SET like_count = like_count + 1`로 DB가 직접 더하고, 중복은 `UNIQUE`와 `ON CONFLICT`로 막습니다. |
| 소셜 로그인 계정 안전 | 같은 이메일이어도 자동 연결하지 않습니다. 로그인 뒤 JWT 대신 60초짜리 1회용 코드를 교환합니다. |
| 관련 글 기준 | 제목, 요약, 태그의 TF-IDF 유사도 0.3 이상, 별마다 상위 3개만 잇습니다. |

## 💻 Tech Stacks

| 구분 | 기술 스택 (Tech Stack) |
| :--- | :--- |
| **Backend** | ![Java](https://img.shields.io/badge/Java_21-007396?style=flat&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot_4.1-6DB33F?style=flat&logo=springboot&logoColor=white) ![Spring Security](https://img.shields.io/badge/Spring_Security_+_OAuth2_Client-6DB33F?style=flat&logo=springsecurity&logoColor=white) ![Spring Data JPA](https://img.shields.io/badge/Spring_Data_JPA-6DB33F?style=flat&logo=spring&logoColor=white) ![JWT](https://img.shields.io/badge/JWT-000000?style=flat&logo=jsonwebtokens&logoColor=white) ![Gradle](https://img.shields.io/badge/Gradle-02303A?style=flat&logo=gradle&logoColor=white) |
| **Frontend** | ![React](https://img.shields.io/badge/React_19-61DAFB?style=flat&logo=react&logoColor=black) ![Vite](https://img.shields.io/badge/Vite_8-646CFF?style=flat&logo=vite&logoColor=white) ![React Router](https://img.shields.io/badge/React_Router-CA4245?style=flat&logo=reactrouter&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_4-06B6D4?style=flat&logo=tailwindcss&logoColor=white) ![d3-force](https://img.shields.io/badge/d3--force-F9A03C?style=flat&logo=d3dotjs&logoColor=white) |
| **Database** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL_17-4169E1?style=flat&logo=postgresql&logoColor=white) ![Flyway](https://img.shields.io/badge/Flyway-CC0200?style=flat&logo=flyway&logoColor=white) |
| **Test** | ![JUnit5](https://img.shields.io/badge/JUnit_5-25A162?style=flat&logo=junit5&logoColor=white) ![Testcontainers](https://img.shields.io/badge/Testcontainers-2496ED?style=flat&logo=docker&logoColor=white) ![Chrome](https://img.shields.io/badge/Headless_Chrome_(CDP)-4285F4?style=flat&logo=googlechrome&logoColor=white) |
| **Infrastructure** | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white) ![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat&logo=nginx&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white) |

## 🏗 구조

```
브라우저 ──https──▶ 공용 Nginx (HTTPS 종료)
                        ▼
                  ownlog-proxy (Nginx)
                        │ 활성인 쪽으로만
              ┌─────────┴─────────┐
       ownlog-blue          ownlog-green      ← Spring Boot (화면 + API)
              └─────────┬─────────┘
                        ▼
                  PostgreSQL 17 (Flyway V1~V7)
```

```
├── backend/src/main/java/com/ownlog/   auth, user, blog, category, post, tag, topic, comment,
│                                       reaction, report, image, link, universe, global
├── backend/src/main/resources/db/migration/   V1 초기 테이블 ~ V7 소셜 로그인 공유 상태 (Flyway)
├── frontend/src/                       api, auth, components, hooks, pages, utils
├── e2e/                                화면 점검 스크립트 (헤드리스 Chrome)
├── deploy/deploy.sh                    블루-그린 배포 스크립트
├── .github/workflows/                  ci.yml, deploy.yml, rollback.yml
├── docs/                               이미지 처리 흐름, 공부 노트
├── Dockerfile                          화면 + API 이미지 (Node 빌드 → Gradle 빌드 → JRE 실행)
└── docker-compose.yml                  로컬 PostgreSQL
```

## 🚀 배포와 운영

```mermaid
flowchart LR
  P["push"] --> CI["ci.yml<br/>테스트 · lint · build"]
  M["main 병합"] --> T["deploy.yml<br/>테스트"]
  T --> I["이미지 빌드"]
  I --> S["서버 배포<br/>deploy.sh"]
  S --> H["헬스 체크 통과 시<br/>프록시 전환"]
```

| 항목 | 내용 |
|---|---|
| 브랜치 | Git Flow(`feature/*`, `develop`, `release/*`, `main`, `hotfix/*`), 병합은 `--no-ff`, 커밋은 Conventional Commits |
| 버전 | SemVer, 태그 v0.1.0 ~ v1.3.2, 버전별 CHANGELOG |
| CI | 작업 브랜치와 `develop` 푸시마다 테스트, lint, build. 배포하지 않습니다. |
| CD | `main` 푸시 후 테스트가 통과하면 배포합니다. 문서와 화면 점검만 바뀌면 배포하지 않습니다. |
| 무중단 | 공용 Nginx 뒤에 프록시 컨테이너를 두고 blue와 green을 번갈아 전환합니다. 새 버전의 헬스 체크(`curl -fs`)가 실패하면 전환하지 않습니다. |
| 롤백 | Rollback 워크플로로 직전 이미지로 다시 빌드 없이 되돌립니다. |
| 동시 배포 | Actions `concurrency`와 서버 `flock`으로 한 번에 하나만 실행합니다. |
| 이미지 정리 | 매일 04:00(한국 시간)에 24시간이 지나도 쓰이지 않는 업로드 파일을 지웁니다. |

운영 배포 결과입니다.

| 측정 | 조건 | 요청 | 실패 |
|---|---|---:|---:|
| 로컬, 블루-그린 배포 2회 | 요청을 쉬지 않고 전송 | 13,308 | 0 |
| 로컬, 새 버전이 뜨지 못하는 배포 | 전환하지 않음 | 10,395 | 0 |
| 로컬, 기존 방식(끄고 켜기) | 같은 조건 | 3,966 | 308 |
| 운영, 블루-그린 배포 3회 (2026.11.04~05) | 외부 PC에서 GET 초당 15건, 실패 기준 5xx·연결 실패·5초 타임아웃 | 20,173 | 0 |

운영 배포 4회(v1.2.0~v1.3.1)는 공용 서버의 8361 포트 충돌로 실패했고, v1.3.2에서 blue와 green 포트를 18361, 18362로 분리해 해결했습니다. 프록시를 처음 설치한 회차의 502 5건은 위 측정에서 제외했습니다. 응답 시간은 p95 0.34~0.42초였습니다.

## ✅ 테스트

| 구분 | 내용 |
|---|---|
| 백엔드 통합 테스트 212개 | 정상, 권한(남의 것, 비공개, 비로그인), 경계값, 동시성, 롤백, 보안 회귀를 확인합니다. H2 대신 Testcontainers의 실제 PostgreSQL 17을 씁니다. |
| 화면 점검 125개 | 헤드리스 Chrome으로 가입, 글쓰기, 캡슐, 우주, 탈퇴를 실제로 누릅니다. 별도 스키마에서 실행합니다. |
| 보안 기본값 | 마크다운 sanitize, 존재를 숨기는 404, 탈퇴 회원 토큰 거부, 오픈 리다이렉트 방지 |

## ▶ 실행 방법

준비물은 Java 21, Node.js 24, Docker입니다.

```bash
cp .env.example .env                        # DB_PASSWORD, JWT_SECRET 설정 (JWT_SECRET: openssl rand -base64 48)
docker compose up -d                        # PostgreSQL
cd backend && ./gradlew bootRun             # http://localhost:8080 (첫 실행에 Flyway가 테이블 생성)
cd frontend && npm install && npm run dev   # http://localhost:5173 (/api, /uploads는 8080으로 프록시)
```

테스트는 다음 명령으로 실행합니다.

```bash
cd backend && ./gradlew test                # Docker 필요
cd frontend && npm run lint && npm run build
node e2e/run-all.mjs                        # Chrome 필요
```

시연 데이터는 `LOCAL_SQL=1 node scripts/seed-demo.mjs`로 넣습니다. 화면 점검을 별도 스키마에서 돌리는 방법은 <a href="e2e/README.md">e2e/README.md</a>에 있습니다.

## 📋 문서

문서는 <a href="https://gitlab.com/nayoungjun0327/ownlog-docs">nayoungjun0327/ownlog-docs</a>에서 관리합니다. 코드 저장소는 `main`에 푸시하면 배포가 돌기 때문에 문서를 분리했습니다.

- 설계: <a href="https://gitlab.com/nayoungjun0327/ownlog-docs/-/blob/main/요구사항.md">요구사항</a> · <a href="https://gitlab.com/nayoungjun0327/ownlog-docs/-/blob/main/docs/ERD.md">ERD</a> · <a href="https://gitlab.com/nayoungjun0327/ownlog-docs/-/blob/main/docs/API명세서.md">API 명세</a> · <a href="https://gitlab.com/nayoungjun0327/ownlog-docs/-/blob/main/docs/기록유니버스-설계.md">기록 유니버스 설계</a>
- 보고서: <a href="https://gitlab.com/nayoungjun0327/ownlog-docs/-/blob/main/docs/프로젝트-보고서.md">프로젝트 보고서</a>
- 운영: <a href="https://gitlab.com/nayoungjun0327/ownlog-docs/-/blob/main/docs/트러블슈팅.md">트러블슈팅 24건</a> · <a href="https://gitlab.com/nayoungjun0327/ownlog-docs/-/blob/main/docs/점검-보고서.md">전체 코드 점검 보고서</a>
- 가이드: <a href="https://gitlab.com/nayoungjun0327/ownlog-docs/-/blob/main/docs/guide/README.md">개념 가이드 목차</a>
- 이 저장소: <a href="CHANGELOG.md">CHANGELOG</a> · <a href="CLAUDE.md">CLAUDE.md</a> · <a href="docs/image-flow.md">이미지 처리 흐름</a>

## 🗺 다음 단계

알림(캡슐 열림, 내 글 연결, 댓글), 관리자 기능(신고 처리, 회원 정지), 인증 강화(Refresh Token, 로그인 시도 제한), 이미지 리사이즈, 백업과 모니터링을 계획하고 있습니다.

---

<div align="center">
  <sub>OwnLog · 나영준</sub>
</div>
