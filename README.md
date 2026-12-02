# SKALA Shop

포인트와 Fake PG 결제를 지원하는 쇼핑몰을 Java 21, Spring Boot와 Vanilla JavaScript로
구현한 모노레포입니다. 회원·상품·주문·결제 등 핵심 도메인은 하나의 RDS를 사용하는
**모듈러 모놀리스**로 유지하고, 검색과 알림은 Kafka를 사용하는 독립 서비스로
분리했습니다. Search Service는 Elasticsearch를, Notification Service는 별도
PostgreSQL을 소유하며 모놀리스 안에서도 모듈별 공개 API와 데이터 소유권을
구분합니다.

## 김지원의 기여

- 주문이 한꺼번에 들어와도 같은 재고를 두 번 팔지 않도록 주문·재고·포인트를 한 트랜잭션으로 묶었습니다. 재고 5개에 고객 20명이 주문하는 통합 테스트를 작성했습니다. [주문 동시성 테스트](https://github.com/xixvivji/SKALA-shop-api/commit/ba14760b6b37d14dee87c29a6ca4037f5c24ef99)
- 주문을 처리한 뒤 검색 색인과 알림을 갱신하도록 Kafka 소비자를 분리했습니다. 재입고 알림 이벤트는 원본 변경과 같은 트랜잭션에서 Outbox에 기록합니다. [재입고 이벤트 발행](https://github.com/xixvivji/SKALA-shop-api/commit/e7dfaf8d3b0d3604e0ec229d2fcb055a1a428332)

![SKALA Market 쇼핑 홈 · 저장소의 E2E 테스트 데이터로 실행](<docs/images/service-home.webp>)

*SKALA Market 쇼핑 홈 · 저장소의 E2E 테스트 데이터로 실행*

[쇼핑 화면 실행](#shop-home) · [API·Swagger 실행](#api-demo)

시연 환경은 Vercel 프론트, AWS EC2 백엔드, 사설 RDS PostgreSQL로 구성했습니다. 이전 Vercel 주소는 2026-12-02 확인 시 404를 반환했습니다.

<a id="shop-home"></a>

### 쇼핑 화면 실행

저장소를 내려받은 뒤 루트에서 다음 두 명령을 순서대로 실행합니다. Docker Compose v2와 Python 3가 필요합니다.

```bash
docker compose -f compose.demo.yml up -d --wait
python3 -m http.server 3000 --bind 127.0.0.1 --directory frontend
```

[쇼핑 홈](http://localhost:3000)을 열면 브라우저가 로컬 백엔드(8080번 포트)에 연결됩니다. 첫 실행 시 상품 목록은 비어 있습니다. 예시 상품을 채우려면 [데모 데이터 설정](deploy/README.md#공개-docker-데모)을 따르세요.

<a id="api-demo"></a>

## Docker Hub 공개 이미지로 실행

이 명령은 백엔드 API와 PostgreSQL을 시작합니다.

Swagger UI의 상단 API 선택 메뉴에서 모듈러 모놀리스의 `Backend API`와 독립
프로세스의 `Search Service API` 명세를 구분해 확인할 수 있습니다.

소스를 빌드하지 않고 Docker Hub의 공개 이미지
[`xixii/skala-shop-api:demo`](https://hub.docker.com/r/xixii/skala-shop-api)와
PostgreSQL을 로컬에서 실행할 수 있습니다. 저장소 루트에서 다음 한 명령을 실행합니다.

```bash
docker compose -f compose.demo.yml up -d --wait
```

Docker Hub 로그인과 로컬 Java·Gradle 설치는 필요하지 않습니다. 실행 조건은 Docker
Engine과 `--wait`를 지원하는 Docker Compose v2 plugin, 사용 가능한 `localhost:8080`
포트입니다. 공개 Backend 이미지는 **`linux/amd64`와 `linux/arm64`를 함께
지원**하므로 Intel·AMD64 환경과 Apple Silicon·ARM64 환경에서 각각 네이티브로
실행할 수 있습니다.

| 용도 | 주소 |
| --- | --- |
| API | <http://localhost:8080> |
| Swagger UI | <http://localhost:8080/swagger-ui.html> |
| OpenAPI JSON | <http://localhost:8080/v3/api-docs> |
| Health | <http://localhost:8080/actuator/health> |

최초 실행 시 Flyway가 스키마만 생성하며 **관리자, 회원, 카테고리, 상품과 주문
데이터는 만들지 않습니다.** 관리자나 예제 상품이 필요하면
[`.env.demo.example`](.env.demo.example)을 `.env.demo`로 복사한 뒤 관리자 bootstrap
값을 직접 설정합니다. 관리자가 한 번 생성되면 bootstrap을 다시 끄고, 필요할 때만
Node.js 22로 카탈로그 seed 도구를 실행합니다. 전체 절차는
[공개 Docker 데모 안내](deploy/README.md#공개-docker-데모)에 정리했습니다.

[`compose.demo.yml`](compose.demo.yml)은 API를 `127.0.0.1`에만 바인딩하고 PostgreSQL
포트를 호스트에 공개하지 않습니다. 공개 이미지와 데모 Compose에는 AWS 자격 증명,
운영 RDS 정보, 운영 JWT secret, 관리자 비밀번호 같은 운영 비밀값이 포함되어 있지
않습니다. 대신 localhost 전용으로 알려진 데모 기본값을 사용하므로 운영 배포나 외부
공개 서버에는 사용하지 마세요.

## 주요 기능

### 고객

- 회원가입, 로그인·로그아웃, 프로필 수정과 회원 탈퇴
- HttpOnly Access JWT, Redis Refresh Token Rotation과 CSRF 보호
- 상품명·카테고리·가격 검색, 옵션(SKU) 선택과 옵션별 재고 확인
- 저장 배송지와 기본 배송지 관리
- 장바구니와 다중 상품 주문
- 주문 내역, 결제 승인·실패, 부분 취소와 포인트·Fake PG 환급
- 배송 완료 상품의 항목별 반품 신청과 진행 상태 확인
- 회원별 1회 쿠폰, 위시리스트, 구매 인증 상품 리뷰와 재입고 알림
- 포인트 잔액과 거래 원장 조회

### 관리자

- 카테고리와 상품 등록·수정·삭제
- 상품 설명, 이미지 URL과 초기 재고 관리
- 재고 증감 조정과 변경 이력 조회
- 고객·전체 주문 조회
- 결제 이력·재처리와 반품 회수·검수·승인·환불 관리
- Elasticsearch 전체 상품 재색인
- `PAID → PREPARING → SHIPPED → DELIVERED` 배송 상태와 운송장·예상 배송일 관리

### 안정성

- 주문·취소·결제·반품·재고 명령의 UUID 멱등성과 최초 결과 재생
- 포인트 차감, 재고 예약과 주문 저장의 단일 트랜잭션
- 결제 원장, PG 거래 ID, 승인·환불 멱등성과 Fake PG 중복 웹훅 처리
- Transactional Outbox, Kafka 발행 재시도와 DEAD 상태 보존
- 모든 주문의 필수 배송지와 주문 시점 상품명·가격·배송지 스냅샷
- 공통 Validation·예외 응답과 인증 요청 제한
- 민감정보를 기록하지 않는 API 처리 시간 AOP 로그
- Flyway 마이그레이션과 PostgreSQL 통합 테스트
- 실패 배포 자동 롤백과 known-good 릴리스 보존

### 운영 관측

- Spring Boot Actuator와 Micrometer Prometheus 형식의 애플리케이션 메트릭
- HTTP 요청 수·상태·지연 시간, JVM·프로세스·시스템과 DB connection pool 관측
- 비즈니스 오류, 결제 결과·환불·재처리와 Fake PG webhook 결과 counter
- Prometheus 3일·512MB 보존 제한과 Grafana Backend overview dashboard
- API 포트와 분리된 내부 management 포트, 외부 Prometheus 원본 메트릭 차단
- Grafana 자체 로그인 필수, anonymous access와 사용자 임의 가입 비활성화

## 전체 구성

```mermaid
flowchart LR
    U[사용자 브라우저] --> V[Vercel 정적 프론트]
    V -->|/api, health proxy| N[Nginx + TLS<br/>EC2 Docker Compose]
    N --> B[Spring Boot API<br/>Modular Monolith]
    B --> R[(Private RDS<br/>PostgreSQL 17)]
    B --> RD[(Redis<br/>Auth session/rate limit)]
    B --> K[Kafka EC2<br/>Outbox events]
    B -->|private HTTP| S[Search Service EC2<br/>Independent process]
    K -->|ProductSearchChanged| S
    S --> E[(Elasticsearch<br/>Search-owned store)]
    B -->|management 9090| P[Prometheus<br/>internal scrape]
    P --> GR[Grafana dashboard]
    N -->|/grafana/| GR
    G[GitHub Actions] -->|Docker image| D[Docker Hub]
    G -->|OIDC + SSM| N
    C[Certbot container] --> N
```

브라우저는 Vercel의 같은 Origin으로 `/api`를 호출합니다. Vercel rewrite가 EC2의
HTTPS API로 전달하므로 브라우저에서 별도 API 주소나 mixed-content 문제를 만들지
않습니다. 애플리케이션 EC2에는 Backend, Redis, Nginx와 Certbot이 실행됩니다.
Kafka는 별도 EC2에서 실행하고, Search EC2에는 Search Service와 전용 Elasticsearch가
함께 실행됩니다. Backend는 사설망으로 Search Service만 호출하며 Elasticsearch에는
직접 접근하지 않습니다. DB는 외부에 공개하지 않은 RDS를 사용합니다.
Prometheus와 Grafana는 애플리케이션 EC2의 같은 내부 네트워크에서 실행합니다.
Prometheus는 외부 포트를 열지 않고 Backend의 9090
management 포트를 수집하며, Grafana만 Nginx의 `/grafana/` 경로와 자체 로그인을
통해 접근합니다.

## 기술 스택

| 영역 | 기술 |
| --- | --- |
| Backend | Java 21, Spring Boot 3.5.16, Spring Modulith 1.4.12 |
| 분리 서비스 | Search Service, Notification Service, Spring Kafka |
| Security | Spring Security, OAuth2 Resource Server, JWT, BCrypt, CSRF |
| Data | Spring Data JPA, PostgreSQL 17, Redis, Elasticsearch, Flyway |
| Messaging | Transactional Outbox, Apache Kafka |
| API | Spring MVC, Bean Validation, Springdoc OpenAPI, Swagger UI |
| Test | JUnit 5, Testcontainers, Spring Modulith Test, Playwright |
| Frontend | HTML5, CSS3, Vanilla JavaScript, Vercel |
| Infrastructure | AWS EC2 3대/RDS, Docker Compose, Nginx, Certbot, Docker Hub |
| CI/CD | GitHub Actions, GitHub OIDC, AWS Systems Manager |
| Monitoring | Spring Boot Actuator, Micrometer, Prometheus, Grafana |

## 저장소 구조

```text
.
├── src/main/java/com/skala/shopping/   # 도메인 모듈과 Spring Boot 코드
├── src/main/resources/                 # profile 설정과 Flyway V1~V26
├── src/test/                           # 단위·통합·모듈 경계 테스트
├── search-service/                     # Kafka Consumer와 Elasticsearch 검색 서비스
├── notification-service/               # Kafka Consumer와 독립 PostgreSQL 알림 서비스
├── frontend/                           # Vercel 정적 프론트와 Playwright E2E
├── deploy/                             # EC2 Compose, Nginx, 모니터링, 배포·롤백
├── docs/                               # 아키텍처, API 사용법과 테스트 전략
├── tests/                              # 실행 명령, 시나리오, 부하 코드와 결과 증적
├── .github/workflows/                  # CI, 운영 배포, 운영 smoke
├── compose.demo.yml                    # 공개 Docker Hub 이미지 기반 로컬 데모
├── compose.local.yml                   # 로컬 PostgreSQL
├── .env.demo.example                   # 선택적인 데모 관리자·환경 설정 예시
└── Dockerfile                          # 운영 Backend 이미지
```

처음 코드를 읽는다면 다음 순서가 가장 빠릅니다.

1. [아키텍처와 모듈 경계](docs/architecture.md)
2. [API 사용 가이드](docs/api-guide.md)
3. [프론트엔드 구조와 실행](frontend/README.md)
4. [테스트 전략](docs/testing.md)
5. [테스트 실행 명령·시나리오·결과](tests/README.md)
6. [EC2 운영과 배포](deploy/README.md)

DB 구조는 [도메인 ERD](docs/erd/skala-shopping-erd-overview.svg)와
[전체 테이블 ERD](docs/erd/skala-shopping-erd-full.svg)에서 바로 확인할 수 있습니다.

## 백엔드 모듈

| 모듈 | 책임 |
| --- | --- |
| `auth` | 계정, BCrypt 비밀번호, JWT 쿠키와 인증 요청 제한 |
| `member` | 고객 프로필과 저장 배송지 |
| `catalog` | 카테고리, 상품과 상품 생명주기 이벤트 |
| `inventory` | SKU별 주문 가능 재고와 재고 변경 원장 |
| `cart` | 회원별 장바구니와 상품·재고 검증 |
| `wallet` | 포인트 계정과 거래 원장 |
| `order` | 주문, 취소, 스냅샷, 배송 상태와 이력 |
| `payment` | 포인트·Fake PG 결제 준비, 승인, 환불과 결제 원장 |
| `returns` | 배송 후 항목별 반품, 회수·검수와 환불 |
| `outbox` | 도메인 이벤트 영속화, Kafka 발행·재시도 |
| `search` | 검색 API 유지, Search Service 호출과 PostgreSQL 장애 폴백 |
| `coupon` | 쿠폰 규칙과 회원별 사용 이력 |
| `wishlist` | 회원별 관심 상품 |
| `review` | 구매 이력을 확인한 상품 리뷰 |
| `stockalert` | 품절 상품 구독과 재입고 알림 상태 |
| `storefront` | 여러 모듈을 조합하는 고객용 호환 API |
| `common` | 공통 오류와 페이지 응답 등 최소 공통 코드 |

검색과 알림은 핵심 주문 트랜잭션에서 분리했습니다. Search Service는 상품 이벤트를
Elasticsearch에 반영하고, Notification Service는 주문 완료와 재입고 알림 이벤트를
Kafka로 소비해 자신의 PostgreSQL에 저장합니다. 알림 소비 이력과 알림 본문은 같은
로컬 트랜잭션에 기록되므로 Kafka가 같은 메시지를 다시 전달해도 한 번만 생성됩니다.

구현 클래스, Entity, Repository와 HTTP DTO는 각 모듈의 `internal` 아래에 있습니다.
다른 모듈은 공개 인터페이스·이벤트·View만 사용합니다.

## 로컬 실행

필요한 도구:

- Java 21
- Docker와 Docker Compose plugin
- Node.js 22 이상: 프론트 빌드·E2E를 실행할 때만 필요

PostgreSQL과 백엔드를 실행합니다.

```bash
docker compose -f compose.local.yml up -d
./gradlew bootRun
```

다른 터미널에서 프론트를 실행합니다.

```bash
python3 -m http.server 3000 --directory frontend
```

| 용도 | 로컬 주소 |
| --- | --- |
| Frontend | <http://localhost:3000> |
| API | <http://localhost:8080> |
| Swagger UI | <http://localhost:8080/swagger-ui.html> |
| OpenAPI JSON | <http://localhost:8080/v3/api-docs> |
| Health | <http://localhost:8080/actuator/health> |
| PostgreSQL | `localhost:5432/skala_shop` |

로컬 기본 DB 계정은 `skala / skala`입니다. 환경변수 목록은
[`.env.example`](.env.example)에 있으며 실제 비밀번호와 JWT secret은 커밋하지
않습니다. `application.yml`의 기본 profile은 `local`, 운영 Compose는
`SPRING_PROFILES_ACTIVE=prod`를 명시합니다.

## 요청 처리 흐름

```mermaid
sequenceDiagram
    participant F as Frontend
    participant C as Controller
    participant S as Application Service
    participant R as Repository / Module API
    participant DB as PostgreSQL
    F->>C: Request DTO JSON
    C->>C: Bean Validation + 인증/인가
    C->>S: 검증된 값 전달
    S->>R: 도메인 로직과 데이터 요청
    R->>DB: JPA/SQL
    DB-->>R: Entity/Projection
    R-->>S: Domain View
    S-->>C: 처리 결과
    C-->>F: Response DTO JSON
```

Controller는 HTTP와 DTO 변환을, Application Service는 트랜잭션과 비즈니스 규칙을,
Repository는 해당 모듈의 DB 접근을 담당합니다. JPA Entity를 HTTP 응답으로 직접
노출하지 않습니다.

## API 규칙

- 정확한 HTTP operation 수와 계약은 실행 중인 `/v3/api-docs`를 기준으로 합니다.
- Swagger UI의 도메인 그룹명, API 요약과 상세 설명은 한국어로 제공합니다.
- 상태 변경 요청은 CSRF 토큰과 `credentials: "include"`가 필요합니다.
- 주문·취소·결제·반품과 재고 초기화·조정은 `X-Idempotency-Key` UUID가 필수입니다.
- 목록의 `page`는 0부터 시작하며 `size`는 1~100입니다.
- 모든 API 오류는 `code`, `message`, `status`, `timestamp`, `fieldErrors` 형식입니다.
- 관리자 API는 `ADMIN`, 고객 주문·장바구니·포인트 API는 `CUSTOMER` 역할이 필요합니다.

상세 요청·응답 예시와 오류 코드는 [API 사용 가이드](docs/api-guide.md)와 Swagger를
참고합니다.

## 테스트

백엔드 전체 테스트:

```bash
./gradlew test
```

프론트 정적 검사와 로컬 브라우저 E2E:

```bash
node frontend/scripts/validate-static.mjs
npm --prefix frontend ci
npm --prefix frontend run test:e2e
```

현재 백엔드 134개, Search Service 13개, Notification Service 4개 테스트와
데스크톱·모바일 브라우저 E2E
10개가 모듈 경계, 인증, Validation, PostgreSQL 트랜잭션, 동시 주문·반품, 멱등
재시도와 프론트 고객·관리자
흐름을 검증합니다. 실제 Vercel·EC2·RDS를 사용하는 live E2E는 운영 데이터를
변경하므로 명시적으로 활성화할 때만 실행합니다. 자세한 구분은
[테스트 전략](docs/testing.md)에 정리했습니다. 그대로 재현할 수 있는 명령어,
시나리오별 통과 기준과 실행 결과는 [테스트 증적](tests/README.md)에서 확인할 수
있습니다.

## GitFlow와 배포

```text
feature/* → develop → main → production
```

- `feature/*`: 기능 단위 개발
- `develop`: 다음 운영 버전 통합과 전체 CI
- `main`: 운영 배포 기준
- `hotfix/*`: 운영 긴급 수정

`main` 병합 후 GitHub Actions가 테스트를 다시 실행하고 Docker Hub에 commit SHA
태그를 게시합니다. Docker Hub에서 로그아웃한 상태로 새 digest를 다시 받아 데모
Compose의 Health와 OpenAPI를 확인하고, 검증을 통과한 digest만 공개 데모용 `demo`
태그로 승격합니다. 운영 배포는 가변 태그가 아닌 이미지 digest를 고정합니다. GitHub
OIDC로 AWS의 단기 권한을 얻은 뒤 SSM으로 EC2에 필요한
배포 파일만 전송합니다. Candidate health와 Nginx 검사가 모두 통과한 뒤 current로
승격하며 실패하면 known-good 릴리스로 복구합니다.

모니터링 구성이 포함된 릴리스에서는 Prometheus와 Grafana health뿐 아니라
Prometheus가 Backend target을 실제로 `UP`으로 수집했는지도 확인한 뒤 edge를
전환합니다. `/actuator/prometheus`는 Docker 내부에서만 접근할 수 있고 공개
Nginx에서는 404로 차단합니다.

운영 환경변수, 최초 TLS, bootstrap 관리자, 초기 상품, smoke와 롤백 방법은
[배포 문서](deploy/README.md)를 참고합니다.

운영 카탈로그는 카테고리·상품 이미지·옵션 SKU·옵션별 재고를 seed로 관리합니다.
기본 카탈로그와 쇼케이스 카탈로그를 함께 적재하면 약 30개의 상품과 옵션 재고가
구성됩니다. 구매·결제 이력이 있는 시연 회원과 리뷰 데이터도 별도 도구로 생성할 수
있습니다. `Production smoke` workflow는 공개 API 확인, 카탈로그 적재, 회원가입 →
장바구니 → 카드 결제 → 배송 완료 → 반품·환불까지 운영 환경의 전체 흐름을
검증합니다.

## Kafka 사용 방식

주문 생성, 상품 생성과 재입고 이벤트는 원본 데이터 변경과 같은 PostgreSQL
트랜잭션에서 `outbox.outbox_events`에 저장됩니다. Outbox Relay는 `PENDING` 이벤트를
Kafka의 `skala-shop.domain-events` 토픽으로 발행하고 성공하면 `PUBLISHED`, 반복
실패하면 `DEAD`로 상태를 변경합니다. aggregate ID를 Kafka key로 사용해 같은
aggregate 이벤트의 partition 순서를 유지합니다.

상품 등록·수정·삭제 시 `ProductSearchChanged`도 같은 트랜잭션의 Outbox에 저장됩니다.
Relay는 이벤트 타입을 Kafka header에 넣어 발행하고, 독립 Search Service Consumer가
해당 이벤트만 골라 Elasticsearch 읽기 모델을 갱신합니다. 처리 실패는 재시도한 뒤
`skala-shop.domain-events.DLT`에 보존합니다. Notification Service는 주문 완료와
재입고 구독 대상 이벤트를 골라 별도 PostgreSQL에 저장합니다. Kafka의 at-least-once
전달에 대비해 이벤트 fingerprint Inbox와 알림을 한 트랜잭션으로 기록합니다.

## 선택적 확장 방향

현재 시스템은 모듈러 모놀리스와 독립 Search Service·Notification Service로
구성됩니다. 회원·주문·결제·재고 ERD와 기존 RDS 구조는 그대로 유지하고, 검색과
알림의 읽기 데이터만 각 서비스가 소유합니다. 이후 분리는 배송이나 결제처럼 핵심
트랜잭션에 가까운 모듈보다 이메일·푸시 발송 어댑터처럼 비동기 경계부터 검토합니다.
