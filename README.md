# Study Backend

SSAFY 스터디원 20명이 함께 사용하는 스터디 플랫폼 서비스의 백엔드입니다.
강의형 학습 콘텐츠, 포스트 기반 AI 퀴즈, SSE 실시간 알림을 제공하며, **온라인 강의(YouTube) + Issue 기반 과제 · PR 코드리뷰 + 오프라인 실습 및 Q&A** 결합 방식으로 스터디를 운영했습니다.

🌐 **배포 주소:** [www.ssafy-study.site](https://www.ssafy-study.site) · 🎬 **YouTube 강의:** [@서울_17반_김해찬](https://www.youtube.com/@%EC%84%9C%EC%9A%B8_17%EB%B0%98_%EA%B9%80%ED%95%B4%EC%B0%AC) · 💻 **Frontend:** [SSAFY-SPRING-STUDY/study_frontend](https://github.com/SSAFY-SPRING-STUDY/study_frontend) · 🏛️ **Study Org:** [SSAFY-SPRING-STUDY](https://github.com/SSAFY-SPRING-STUDY)

---

## 서비스 화면

<table>
  <tr>
    <td align="center" width="50%">
      <img src="docs/images/service-main.png" alt="서비스 메인 대시보드" />
      <br /><sub><b>메인 대시보드</b> — 로그인 후 스터디·공지·관리자 진입</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/images/service-curriculum.png" alt="스터디 상세 및 커리큘럼" />
      <br /><sub><b>스터디 &amp; 커리큘럼</b> — 주차별 커리큘럼 및 강의 목록</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="docs/images/service-post.png" alt="마크다운 강의 포스트 상세" />
      <br /><sub><b>강의 포스트</b> — 마크다운 학습 본문 · 코드 블록 · AI 퀴즈 진입</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/images/service-quiz.png" alt="AI 퀴즈 응시 화면" />
      <br /><sub><b>AI 퀴즈</b> — Groq(Llama 3.3-70B) 기반 포스트 자동 생성 객관식 퀴즈</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="docs/images/service-notifications.png" alt="SSE 실시간 알림 드롭다운" />
      <br /><sub><b>실시간 알림 (SSE)</b> — 새 공지·강의·퀴즈 생성 시 헤더 실시간 수신</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/images/service-admin-members.png" alt="관리자 회원 관리" />
      <br /><sub><b>관리자 회원 관리</b> — 스터디원 검색 · 레벨/권한 관리</sub>
    </td>
  </tr>
</table>

---

## 스터디 운영 (온라인 강의 · Issue 과제 · PR 코드리뷰 · 오프라인 실습)

플랫폼 개발과 병행하여 **SSAFY Spring 백엔드 스터디(20명)**를 직접 리딩하며, 이론 학습부터 실무 협업·현장 디버깅까지 이어지는 **3단계 하이브리드 운영 모델**로 스터디를 진행했습니다.

- **① 온라인 강의 (YouTube + 플랫폼 교안 · AI 퀴즈):** 직접 촬영한 유튜브 강의와 플랫폼 마크다운 교안·AI 퀴즈로 핵심 개념 선행 학습
- **② Issue 기반 과제 & PR 인라인 코드리뷰:** 표준 Issue 템플릿 기반 과제 발행, `feature/{Name}/{Issue}` 브랜치 작업, PR 인라인 코드리뷰 후 `main` 병합
- **③ 오프라인 실습 및 Q&A:** 스터디원들과 함께하는 오프라인 실습 세션에서 구현 중 막히는 이슈를 실시간 디버깅하고 설계 Q&A 진행

### 전체 스터디 진행 흐름

```mermaid
flowchart LR
    L["1. 온라인 강의\n(YouTube · 플랫폼 교안 · AI 퀴즈)"] --> I["2. Issue 과제 발행\n(Day 1~5 템플릿)"]
    I --> B["3. 브랜치 구현 & PR\nfeature/{Name}/{Issue}"]
    B --> R["4. PR 인라인 코드리뷰\n(설계 · 보안 · 컨벤션 · CS)"]
    R -->|피드백 반영| B
    R -->|Approve & Merge| O["5. 오프라인 실습 & Q&A\n(실시간 디버깅 · 심화 토론)"]
```

### 온라인 강의 (YouTube)

스터디 플랫폼 교안을 기반으로 직접 제작·업로드한 유튜브 강의 영상으로 개념과 실습을 사전 학습할 수 있도록 지원했습니다.

📺 **강의 채널:** [서울_17반_김해찬 (`@서울_17반_김해찬`)](https://www.youtube.com/@%EC%84%9C%EC%9A%B8_17%EB%B0%98_%EA%B9%80%ED%95%B4%EC%B0%AC)

| # | 강의 제목 | 재생 시간 | 링크 |
|---|-----------|-----------|------|
| 1 | 백엔드 기초 / 인터넷과 웹의 이해 1 | 23:32 | [시청하기](https://www.youtube.com/watch?v=Z1hg8EuXi8k) |
| 2 | 백엔드 기초 / 인터넷과 웹의 이해 2 | 15:44 | [시청하기](https://www.youtube.com/watch?v=aAbP12QoTzw) |
| 3 | 백엔드 기초 / 웹 서버와 웹 어플리케이션 서버 1 | 13:54 | [시청하기](https://www.youtube.com/watch?v=SCwvkXX8ZEo) |
| 4 | 백엔드 기초 / 웹 서버와 웹 어플리케이션 서버 2 | 14:52 | [시청하기](https://www.youtube.com/watch?v=ANCwNlhHfr8) |
| 5 | 과제 1 실습영상 | 28:20 | [시청하기](https://www.youtube.com/watch?v=VUPNUoiCIG0) |

<p align="center">
  <img src="docs/images/study-youtube-lectures.png" alt="YouTube 스터디 온라인 강의 채널 화면" width="90%" />
</p>

### Issue 과제 & PR 코드리뷰 운영 규모

| 항목 | 누적 실적 | 설명 |
|------|-----------|------|
| **스터디원 개별 레포지토리** | **21개** | 스터디원 20명 + 리더 1명 (`SSAFY-SPRING-STUDY` 조직) |
| **Issue 기반 과제 발행** | **103건** | Day 1 ~ Day 5 표준 Issue Template 기반 과제 배포 |
| **과제 제출 Pull Request** | **107건** | PR Template(실행 결과 스크린샷 + 질문사항) 기반 제출 |
| **PR 코드리뷰** | **195건** | 설계·보안·컨벤션·CS/DB 중심 코드리뷰 진행 |
| **인라인 코드리뷰 코멘트** | **181건** | 코드 라인 단위 피드백 및 스터디원 수정 반영 루프 (+ 일반 코멘트 19건) |

### 단계별 과제 커리큘럼 (Day 1 ~ Day 5)

| 단계 | 과제 주제 | 핵심 학습 내용 |
|------|-----------|----------------|
| **Day 1** | Spring Boot 기초 — Hello API 구현 | 프로젝트 초기 세팅 및 첫 번째 REST API 작성 |
| **Day 2** | Post CRUD API 구현 (인메모리) | 계층 분리(Controller-Service-Repository), Lombok, DTO 설계 |
| **Day 3** | 회원가입 / 로그인 / 로그아웃 / 내 정보 조회 | 세션 기반 인증(`SessionManager`), `Authorization: Bearer` 헤더 처리 |
| **Day 4** | 공통 응답 DTO · 전역 예외처리 · 인증 리팩토링 | `ApiResponse` 통일, `@RestControllerAdvice` 예외 처리, 작성자 권한 검증 |
| **Day 5** | Spring Data JPA를 활용한 DB 영속화 | Docker Compose MySQL 8.0, `.env` 분리, `JpaRepository`, `@Transactional` Dirty Checking |

<p align="center">
  <img src="docs/images/study-issue-assignment.png" alt="Issue 기반 Day 5 과제 템플릿 화면" width="90%" />
</p>

### PR 코드리뷰 핵심 피드백 포인트

| 영역 | 주요 코드리뷰 내용 |
|------|-------------------|
| **보안 & 예외 설계** | 로그인 실패 시 브루트포스 계정 열거 방지를 위해 `404` 대신 `401 Unauthorized` 반환 유도, 세션 토큰 만료·탈취 시나리오 점검 |
| **레이어 책임 & RESTful** | 로그인 검증을 DB 쿼리가 아닌 Service 계층에서 처리하는 유지보수 기준, `PUT /posts/{id}`의 RESTful 의미와 세션 기반 작성자 주입 |
| **자료구조 · DB 인덱스** | Repository 조회 구현 방식별 시간복잡도 비교 및 MySQL B-Tree 인덱스 구조 학습 유도 |
| **객체지향 & 컨벤션** | Entity ID Setter 금지(불변성), 방어적 복사, `record` DTO + `fromEntity` 정적 팩토리 메서드, `@ResponseStatus` vs `ResponseEntity` 기준 |
| **JPA & 트랜잭션** | `@RequiredArgsConstructor` + `private final` 생성자 주입, `JpaRepository`의 `@Repository` 생략 이유, `@Transactional(readOnly = true)` 분리 |

<details open>
<summary><b>실제 PR 인라인 코드리뷰 사례 ① — 레이어 책임 · RESTful 설계 · 상태코드 리뷰</b></summary>
<br />
<p align="center">
  <img src="docs/images/study-pr-review-architecture.png" alt="PR 인라인 코드리뷰 사례 1 — 아키텍처 및 RESTful 설계" width="90%" />
</p>
</details>

<details>
<summary><b>실제 PR 인라인 코드리뷰 사례 ② — Java Record DTO · Stream 리팩토링 상호 피드백 루프</b></summary>
<br />
<p align="center">
  <img src="docs/images/study-pr-review-feedback.png" alt="PR 인라인 코드리뷰 사례 2 — DTO Record 및 Stream 상호 피드백" width="90%" />
</p>
</details>

---

## 기술 스택

| 분류 | 기술 |
|------|------|
| **Framework** | Spring Boot 4.0.3, Java 21 |
| **Database** | MySQL 8.0, Redis |
| **ORM / Migration** | Spring Data JPA, Flyway |
| **Security** | Spring Security, JWT (JJWT 0.13.0), BCrypt |
| **AI** | Groq API (Llama 3.3-70B) |
| **Storage** | AWS S3 (Presigned URL) |
| **Docs** | SpringDoc OpenAPI 3.0.1 (Swagger UI) |
| **Build** | Gradle |

---

## 주요 기능 및 설계 하이라이트

- **인증/인가** — Cookie 기반 JWT Access/Refresh 토큰, Redis 토큰 관리, Spring Security 역할(`ROLE_USER`/`ROLE_ADMIN`) 분리
- **회원 관리** — 회원가입, 프로필·비밀번호 수정, 관리자 회원 조회/레벨·권한 수정
- **학습 콘텐츠** — 스터디 · 커리큘럼 · 마크다운 포스트 · 댓글/대댓글 CRUD
- **AI 퀴즈 파이프라인** — `GroqClient`(Llama 3.3-70B)로 포스트 본문을 객관식 퀴즈(`Quiz`/`QuizQuestion`/`QuizOption`)로 자동 생성하고, 응시 제출 시 서버 자동 채점 및 시도 이력(`QuizAttempt`) 저장
- **S3 Presigned URL & 고아 이미지 정리** — 클라이언트가 S3에 직접 업로드하도록 Presigned URL 발급 후, `ImageStatus`로 임시/확정 상태를 추적하고 `ImageCleanupScheduler`로 미연결 고아 이미지를 주기적으로 정리
- **이벤트 기반 비동기 실시간 알림 (SSE)** — `NotificationCreatedEvent` → `NotificationEventListener` → `NotificationPushService` 구조로 도메인 로직과 알림 전송을 디커플링하고, `EmitterRepository`로 SSE 연결 관리
- **공지사항** — 공지 CRUD 및 등록 시 알림 발행

---

## 시작하기

### 사전 요구사항

- Java 21
- MySQL 8.0
- Redis 7
- AWS S3 버킷
- Groq API 키

### 환경 변수 설정

```bash
cp .env.example .env
```

`.env` 파일에서 아래 값을 설정합니다.

```env
# Database
DB_HOST=localhost
DB_PORT=3306
DB_NAME=your_db
DB_USERNAME=your_user
DB_PASSWORD=your_password

# Redis
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=

# JWT
JWT_ACCESS_SECRET=your_access_secret
JWT_REFRESH_SECRET=your_refresh_secret

# Cookie
COOKIE_DOMAIN=localhost
COOKIE_SECURE=false
COOKIE_SAME_SITE=Lax

# AWS S3
BUCKET_NAME=your_bucket
REGION=ap-northeast-2

# CORS
APP_CORS_ALLOWED_ORIGINS=http://localhost:3000

# Groq
GROQ_API_KEY=your_groq_api_key
```

### 실행

```bash
# 인프라 실행 (MySQL, Redis)
docker-compose -f docker-compose.dev.yml up -d

# 빌드
./gradlew build

# 애플리케이션 실행
./gradlew bootRun
```

서버가 실행되면:
- API: `http://localhost:8080`
- Swagger UI: `http://localhost:8080/swagger-ui.html`
- Health Check: `http://localhost:8080/actuator/health`

### 테스트

```bash
./gradlew test
```

테스트는 H2 인메모리 DB를 사용하며 `test` 프로파일로 실행됩니다.

---

## API 구조

### 인증

| Method | Endpoint | 설명 |
|--------|----------|------|
| POST | `/api/v1/auth/login` | 로그인 |
| POST | `/api/v1/auth/logout` | 로그아웃 |
| POST | `/api/v1/auth/refresh` | 토큰 갱신 |

### 회원

| Method | Endpoint | 설명 |
|--------|----------|------|
| POST | `/api/v1/members/signup` | 회원가입 |
| GET | `/api/v1/members/me` | 내 정보 조회 |
| PATCH | `/api/v1/members/me` | 내 정보 수정 |
| PATCH | `/api/v1/members/me/password` | 비밀번호 수정 |
| GET | `/api/v1/admin/members` | (관리자) 회원 목록 |
| PATCH | `/api/v1/admin/members/{memberId}` | (관리자) 회원 정보 수정 |

### 학습 콘텐츠

| Method | Endpoint | 설명 |
|--------|----------|------|
| GET/POST | `/api/v1/studies` | 스터디 목록 조회 / 생성 |
| GET/PUT/DELETE | `/api/v1/studies/{studyId}` | 스터디 상세 / 수정 / 삭제 |
| GET/POST | `/api/v1/studies/{studyId}/curriculums` | 커리큘럼 목록 / 생성 |
| GET/PUT/DELETE | `/api/v1/curriculums/{curriculumId}` | 커리큘럼 상세 / 수정 / 삭제 |
| GET/POST | `/api/v1/curriculums/{curriculumId}/posts` | 포스트 목록 / 생성 |
| GET/PUT/DELETE | `/api/v1/posts/{postId}` | 포스트 상세 / 수정 / 삭제 |

### 퀴즈

| Method | Endpoint | 설명 |
|--------|----------|------|
| POST | `/api/v1/posts/{postId}/quiz/generate` | (관리자) AI 퀴즈 생성 |
| GET | `/api/v1/posts/{postId}/quiz` | 퀴즈 문제 조회 |
| POST | `/api/v1/posts/{postId}/quiz/submit` | 퀴즈 제출 및 채점 |
| GET | `/api/v1/posts/{postId}/quiz/attempts/me` | 내 최근 시도 조회 |

### 알림

| Method | Endpoint | 설명 |
|--------|----------|------|
| GET | `/api/v1/notifications/subscribe` | SSE 구독 |
| GET | `/api/v1/notifications` | 알림 목록 |
| PATCH | `/api/v1/notifications/{notificationId}/read` | 알림 읽음 처리 |

> 전체 API 명세는 Swagger UI에서 확인하세요.

---

## 프로젝트 구조

```
src/main/java/ssafy/study/backend/
├── domain/
│   ├── auth/          # 인증/인가 (JWT, 로그인/로그아웃/갱신)
│   ├── member/        # 회원 및 관리자 회원 관리
│   ├── edu/           # 교육 콘텐츠 (study, curriculum, post, quiz, comment, image, notice)
│   └── notification/  # 이벤트 기반 SSE 실시간 알림
└── global/
    ├── security/      # JWT, Security, CORS 설정
    ├── aws/           # S3 Presigned URL 연동
    ├── ai/            # Groq API 클라이언트
    ├── cookie/        # JWT 쿠키 유틸
    ├── config/        # JPA, Async, Schedule 설정
    ├── exception/     # 전역 예외 처리
    └── response/      # 공통 응답 포맷
```

---

## 인프라 아키텍처

```mermaid
graph TB
    subgraph Client["클라이언트"]
        User(["👤 사용자"])
    end

    subgraph VercelCloud["Vercel"]
        FE["⚡ Next.js"]
    end

    subgraph GitHub["GitHub"]
        subgraph Actions["GitHub Actions"]
            CI["🔨 CI\n테스트 · 이미지 빌드"]
            CD["🚀 CD\nSSM → deploy.sh"]
        end
        GHCR["📦 GHCR\nContainer Registry"]
    end

    subgraph AWSCloud["AWS"]
        subgraph EC2Box["EC2"]
            Nginx["🔀 Nginx\nReverse Proxy  :80"]
            Blue["🔵 app-blue  :8081"]
            Green["🟢 app-green  :8082"]
            Redis[("🔴 Redis\nSession / Cache")]
        end
        RDS[("🗄️ RDS\nMySQL 8.0")]
        S3["🪣 S3\n이미지 저장"]
    end

    subgraph ExternalSvc["외부 서비스"]
        Groq["🤖 Groq API\nLlama 3.3-70B"]
    end

    User -- "HTTPS" --> FE
    FE -- "REST API" --> Nginx
    Nginx -- "Active" --> Blue
    Nginx -. "Standby" .-> Green
    Blue --> RDS
    Blue --> Redis
    Blue -- "Presigned URL" --> S3
    Blue -- "AI 퀴즈 생성" --> Groq

    CI -- "docker push" --> GHCR
    CI --> CD
    CD -- "AWS SSM" --> EC2Box
    GHCR -- "docker pull" --> EC2Box
```

---

## CI/CD

### 전체 배포 흐름

```
push to main
    │
    ▼
[CI Workflow]
    ├─ 1. Gradle 테스트
    └─ 2. Docker 이미지 빌드 → GHCR 푸시
            (ghcr.io/{owner}/{repo}:{sha} + :latest)

GitHub Release 발행
    │
    ▼
[CD Workflow]
    └─ AWS SSM으로 EC2에 deploy.sh 실행
            │
            ▼
    [deploy.sh — Blue/Green 전환]
            ├─ 새 이미지 Pull
            ├─ 비활성 컨테이너(blue/green) 기동
            ├─ /actuator/health 헬스 체크
            ├─ Nginx upstream 전환 (nginx -s reload)
            └─ 이전 컨테이너 종료
```

### Workflows

| 파일 | 트리거 | 역할 |
|------|--------|------|
| `.github/workflows/ci.yml` | `main` 브랜치 push | 테스트 → Docker 이미지 빌드 → GHCR 푸시 |
| `.github/workflows/cd.yml` | GitHub Release 발행 | SSM으로 EC2에서 `deploy.sh` 실행 |

### Blue/Green 무중단 배포

두 개의 컨테이너(blue / green)를 교대로 사용해 배포 중 다운타임을 없앱니다.

```
                    ┌─────────────────────────────────────┐
  Client            │              EC2                    │
    │               │                                     │
    │  :80          │  ┌─────────┐    upstream.conf       │
    └──────────────►│  │  Nginx  │──────────────────┐    │
                    │  └─────────┘                  │    │
                    │                               ▼    │
                    │              ┌──────────────────────┤
                    │              │  app-blue  :8081  ◄──┘  ← 활성
                    │              ├──────────────────────┤
                    │              │  app-green :8082      │  ← 대기
                    │              └──────────────────────┘
                    └─────────────────────────────────────┘

배포 시:
  1. 대기 컨테이너(green)에 새 이미지로 기동
  2. 헬스 체크 통과 확인
  3. upstream.conf → green(:8082) 으로 교체 후 nginx reload
  4. 기존 blue 컨테이너 종료
  5. .active 파일에 "green" 기록

다음 배포 시: green → blue 로 반전
```

배포 스크립트 위치: `server/deploy.sh`

### Nginx 설정

Nginx는 EC2에 직접 설치하며, 두 파일로 구성됩니다.

**`/etc/nginx/conf.d/service.conf`** — 서버 블록 (고정)

```nginx
server {
    listen 80;
    server_name _;

    location / {
        proxy_pass         http://backend;
        proxy_http_version 1.1;
        proxy_set_header   Host              $host;
        proxy_set_header   X-Real-IP         $remote_addr;
        proxy_set_header   X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header   X-Forwarded-Proto $scheme;
        proxy_set_header   Connection        "";
        proxy_connect_timeout 60s;
        proxy_read_timeout    60s;
    }
}
```

**`/etc/nginx/conf.d/upstream.conf`** — upstream 블록 (`deploy.sh`가 자동 교체)

```nginx
upstream backend {
    server 127.0.0.1:8081;  # blue 활성 시
}
```

### EC2 초기 설정

EC2에 처음 접속했을 때 한 번만 수행합니다.

```bash
# 1. Docker 설치
sudo apt-get update
sudo apt-get install -y docker.io
sudo systemctl enable --now docker
sudo usermod -aG docker ssm-user

# 2. Nginx 설치
sudo apt-get install -y nginx

# 3. 앱 디렉터리 구성
sudo mkdir -p /home/ssm-user/app/deploy
sudo chown -R ssm-user:ssm-user /home/ssm-user/app

# 4. 환경 변수 파일 작성
vi /home/ssm-user/app/.env

# 5. 배포 스크립트 배치 (저장소의 server/deploy.sh 복사)
cp server/deploy.sh /home/ssm-user/app/deploy/deploy.sh
chmod +x /home/ssm-user/app/deploy/deploy.sh

# 6. Nginx 설정 파일 배치
sudo cp deploy/nginx/service.conf /etc/nginx/conf.d/service.conf
echo 'upstream backend { server 127.0.0.1:8081; }' \
  | sudo tee /etc/nginx/conf.d/upstream.conf

sudo nginx -t && sudo systemctl reload nginx
```

### GitHub Secrets / Variables 설정

| 종류 | 이름 | 설명 |
|------|------|------|
| Secret | `AWS_ACCOUNT_ID` | AWS 계정 ID |
| Secret | `EC2_INSTANCE_ID` | 배포 대상 EC2 인스턴스 ID |
| Variable | `AWS_ROLE_NAME` | OIDC로 assume할 IAM Role 이름 |

> GHCR 푸시는 `GITHUB_TOKEN`을 사용하므로 별도 설정이 필요 없습니다.

---

## 데이터베이스 마이그레이션

Flyway를 사용하며, 애플리케이션 시작 시 자동으로 마이그레이션이 실행됩니다.
마이그레이션 파일 위치: `src/main/resources/db/migration/`
