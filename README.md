# GF2Tool

언어: **[English](README_EN.md) | [日本語](README_JA.md)**

> 게임 **소녀전선2: 망명**의 캐릭터 정보를 등록하고 찾아볼 수 있는 웹 서비스입니다.

캐릭터의 기본 정보와 능력치를 데이터베이스에 저장하고, 웹 화면에서 목록과 상세 정보를 확인할 수 있습니다.

이 프로젝트는 상용 서비스가 아니라, C++·Go 서버 개발 경험을 바탕으로 **Java와 Spring Boot의 웹 개발 구조를 학습하기 위해 만든 개인 프로젝트**입니다.

## 프로젝트 한눈에 보기

| 항목 | 내용 |
| --- | --- |
| 형태 | 개인 학습 프로젝트 |
| 상태 | 개발 중 |
| 주요 기능 | 캐릭터 등록, 목록 조회, 능력치 조회, 페이징, 다국어 화면 |
| 중점 학습 | REST API, 계층 분리, JPA 연관관계, 입력값 검증, 예외 처리, 테스트 |
| 저장소 | [github.com/kkanyo/GF2Tool](https://github.com/kkanyo/GF2Tool) |

## 만든 이유

게임 캐릭터의 이름, 역할, 무기 종류, 능력치처럼 서로 관련된 정보를 한곳에서 관리하고 싶었습니다.

기능을 만드는 과정에서 다음과 같은 기본 흐름을 익히는 것을 목표로 했습니다.

1. 웹 화면이 서버에 정보를 요청합니다.
2. 서버가 요청이 올바른지 확인합니다.
3. 필요한 작업을 처리한 뒤 데이터베이스에서 정보를 저장하거나 찾습니다.
4. 처리 결과 또는 오류를 일정한 형식으로 돌려줍니다.

## 주요 기능

| 기능 | 설명 | 상태 |
| --- | --- | --- |
| 캐릭터 목록 조회 | 캐릭터 정보를 페이지 단위로 조회합니다. | 구현 |
| 캐릭터 능력치 조회 | 캐릭터 ID로 공격력, 방어력, 체력 등의 정보를 조회합니다. | 구현 |
| 캐릭터 등록 | 캐릭터 기본 정보와 능력치를 함께 저장합니다. | 구현 |
| 입력값 검증 | 이름 누락이나 잘못된 능력치 입력을 확인합니다. | 구현 |
| 공통 오류 응답 | 데이터가 없거나 요청이 잘못되었을 때 같은 모양의 오류를 반환합니다. | 구현 |
| 목록 필터 | 이름, 속성, 희귀도, 무기 종류, 역할로 화면의 목록을 좁혀 봅니다. | 구현 |
| 다국어 화면 | 한국어, 영어, 일본어를 지원합니다. | 구현 |
| 수정·삭제 | 저장된 캐릭터 정보를 바꾸거나 삭제합니다. | 예정 |
| 로그인·권한 | 관리자만 데이터를 관리할 수 있도록 제한합니다. | 예정 |

## 동작 구조

```mermaid
flowchart LR
    A[사용자] --> B[React 화면]
    B --> C[Spring Boot API]
    C --> D[Service]
    D --> E[(MySQL)]
```

백엔드는 역할에 따라 코드를 나누었습니다.

- **Controller**: 웹 요청을 받고 응답을 돌려줍니다.
- **Service**: 등록이나 조회처럼 실제로 해야 할 일을 처리합니다.
- **Repository**: 데이터베이스에 정보를 저장하거나 찾습니다.
- **DTO**: 화면과 서버가 주고받을 데이터의 모양을 정합니다.
- **Entity**: 데이터베이스에 저장할 데이터의 구조를 나타냅니다.

## 구현하며 고민한 부분

### 1. 캐릭터와 능력치를 나누어 저장

캐릭터의 이름·역할 같은 기본 정보와 공격력·체력 같은 능력치를 `Doll`, `DollStat` 두 Entity로 나누었습니다.

- 두 Entity를 1:1 관계로 연결했습니다.
- 캐릭터를 저장할 때 능력치도 함께 저장되도록 `CascadeType.ALL`을 사용했습니다.
- 목록에서는 불필요한 능력치 조회를 줄이기 위해 지연 로딩을 적용했습니다.
- 등록 작업은 하나의 트랜잭션 안에서 처리합니다.

### 2. 잘못된 입력과 오류를 일정하게 처리

등록 요청 DTO에 `@NotBlank`, `@NotNull`, `@Min` 검증 규칙을 적용했습니다.

예외는 `@RestControllerAdvice`에서 공통으로 처리하며, 오류가 발생하면 상태·메시지·오류 코드·시간·요청 주소를 같은 형식으로 반환합니다.

```json
{
  "status": "NOT_FOUND",
  "message": "Doll not found",
  "errorCode": "DOLL_NOT_FOUND",
  "timestamp": "2026-07-18T00:00:00Z",
  "path": "/api/v1/dolls/999/stat"
}
```

### 3. 조건이 달라져도 다시 쓸 수 있는 조회 코드

QueryDSL의 `BooleanExpression`을 이용해 이름, 속성, 희귀도, 무기 종류, 역할 조건을 필요한 만큼 조합할 수 있는 Repository 검색 기능을 작성했습니다.

현재 이 검색 로직은 Repository와 테스트에 구현되어 있지만 Controller API에는 아직 연결하지 않았습니다. 웹 화면의 필터도 현재는 받아온 데이터를 브라우저에서 걸러 보여주는 방식입니다. 다음 단계에서는 검색 조건과 페이징을 서버에서 함께 처리하도록 연결할 예정입니다.

### 4. API 명세로 프론트엔드 코드 생성

Springdoc OpenAPI로 백엔드 API 명세를 만들고, OpenAPI Generator로 TypeScript Axios 코드를 생성하도록 구성했습니다. 프론트엔드는 생성된 타입과 API 클래스를 사용해 서버와 통신합니다.

이를 통해 서버의 요청·응답 형식이 바뀌었을 때 프론트엔드의 타입 불일치를 더 쉽게 확인할 수 있도록 했습니다.

## 테스트

JUnit 5, Mockito, MockMvc, H2를 사용해 백엔드의 각 계층을 나누어 확인합니다.

| 대상 | 확인 내용 |
| --- | --- |
| Controller | HTTP 상태 코드, 응답 데이터, `Location` 헤더, 입력값 검증 |
| Service | 목록 변환, 상세 조회, 저장 호출, 데이터가 없을 때의 예외 |
| Repository | 1:1 연관 데이터 저장, 페이징, QueryDSL 단일·복합 조건 검색 |
| 예외 처리 | 비즈니스 오류 404, 예상하지 못한 오류 500, 검증 오류 400 |

현재 저장소에는 위 내용을 확인하는 **23개의 백엔드 테스트 메서드**가 작성되어 있습니다.

```bash
cd backend

# Windows
gradlew.bat test

# macOS / Linux
./gradlew test
```

## 기술 스택

### Backend

| 기술 | 사용 목적 |
| --- | --- |
| Java 21, Spring Boot 3.5 | REST API와 서버 로직 작성 |
| Spring Data JPA | Entity 저장과 기본 조회 |
| QueryDSL | 여러 검색 조건을 조합하는 조회 코드 작성 |
| Bean Validation | 요청 데이터 검증 |
| MySQL 8.0 | 서비스 데이터 저장 |
| Springdoc OpenAPI | API 명세와 Swagger UI 제공 |
| Gradle | 빌드와 라이브러리 관리 |

### Frontend

| 기술 | 사용 목적 |
| --- | --- |
| React 19, TypeScript | 웹 화면과 데이터 타입 작성 |
| Vite | 개발 서버와 프론트엔드 빌드 |
| Tailwind CSS | 반응형 화면 구성 |
| Axios | 백엔드 API 호출 |
| i18next | 한국어·영어·일본어 지원 |
| OpenAPI Generator | API 명세 기반 TypeScript 코드 생성 |

### Test & Environment

| 기술 | 사용 목적 |
| --- | --- |
| JUnit 5, AssertJ | 테스트 작성과 결과 확인 |
| Mockito, MockMvc | Service와 API를 분리해 테스트 |
| H2 | Repository 테스트용 데이터베이스 |
| Docker Compose | 로컬 MySQL 실행 |

## 주요 API

| Method | URL | 설명 |
| --- | --- | --- |
| `GET` | `/api/v1/dolls?page=0&size=10` | 캐릭터 목록 조회 |
| `GET` | `/api/v1/dolls/{id}/stat` | 캐릭터 능력치 조회 |
| `POST` | `/api/v1/dolls` | 캐릭터와 능력치 등록 |

서버 실행 후 `http://localhost:8080/swagger-ui/index.html`에서 API를 직접 확인할 수 있습니다.

## 실행 방법

### 1. 준비할 프로그램

- Java 21
- Node.js 20.19 이상 또는 22.12 이상
- Docker
- Git

### 2. 프로젝트 내려받기

```bash
git clone https://github.com/kkanyo/GF2Tool.git
cd GF2Tool
```

### 3. 환경변수 만들기

최상위 폴더의 `.env.example`을 복사해 `.env` 파일을 만들고 값을 입력합니다.

```env
DATASOURCE_URL_LOCAL=jdbc:mysql://localhost:3307/gf2tool_db
MYSQL_ROOT_PASSWORD=사용할_루트_비밀번호
MYSQL_USER=사용할_사용자명
MYSQL_PASSWORD=사용할_비밀번호
```

`.env`에는 비밀번호가 들어가므로 GitHub에 올리지 않습니다.

### 4. MySQL 실행

```bash
docker compose up -d
docker compose ps
```

로컬 PC의 `3307`번 포트가 MySQL 컨테이너의 `3306`번 포트로 연결됩니다.

### 5. 백엔드 실행

```bash
cd backend

# Windows
gradlew.bat bootRun

# macOS / Linux
./gradlew bootRun
```

- API: `http://localhost:8080`
- Swagger UI: `http://localhost:8080/swagger-ui/index.html`

### 6. 프론트엔드 실행

새 터미널에서 실행합니다.

```bash
cd frontend
npm install
npm run dev
```

- Web: `http://localhost:5173`

## 프로젝트 구조

```text
GF2Tool
├── backend
│   ├── src/main/java/com/kkanyo/gf2tool
│   │   ├── domain       # 캐릭터와 무기 관련 코드
│   │   └── global       # 공통 설정과 예외 처리
│   └── src/test         # 백엔드 테스트
├── frontend
│   └── src
│       ├── api          # OpenAPI로 생성한 API 코드
│       ├── components   # 공통 화면 부품
│       ├── pages        # 목록과 등록 화면
│       └── types        # 화면에서 사용하는 타입과 표시 이름
├── sql                  # 데이터베이스 관련 SQL
└── docker-compose.yml   # MySQL 실행 설정
```

## 현재 범위와 개선 계획

현재는 기본적인 등록·조회 흐름을 학습하고 검증하는 단계입니다. 다음 기능은 아직 구현하지 않았습니다.

- 서버 검색 API와 QueryDSL 조회 로직 연결
- 캐릭터 정보 수정·삭제
- 중복 데이터 검증
- 관리자 로그인과 권한 관리
- 프론트엔드 자동 테스트
- 애플리케이션 Docker 이미지와 운영 배포
- CI/CD, 로그 수집, 모니터링

## AI 활용 범위

개발 과정에서 AI 코딩 에이전트를 활용해 기능의 초안과 반복 코드를 작성했습니다. 특히 프론트엔드와 테스트 코드는 AI의 도움을 많이 받았습니다.

저는 프로젝트의 기능을 정하고, 실행 결과를 확인하며, 백엔드를 중심으로 생성된 코드의 흐름과 개념을 분석하는 방식으로 진행했습니다. 현재는 다음 내용을 직접 설명할 수 있도록 학습하고 있습니다.

- Controller, Service, Repository를 나누는 이유
- Spring의 IoC·DI와 생성자 주입
- Entity와 DTO를 분리하는 이유
- JPA 연관관계와 트랜잭션
- 입력값 검증과 공통 예외 처리 흐름
- 계층별 테스트의 목적과 차이

앞으로 추가하는 주요 백엔드 기능과 테스트는 직접 설계하고 구현하는 비중을 늘리는 것이 목표입니다.