# GF2Tool

Language: **[한국어](README.md) | [日本語](README_JA.md)**

> A web service for registering and browsing character information from **GIRLS' FRONTLINE 2: EXILIUM**.

GF2Tool stores character profiles and stats in a database and lets users view lists and details through a web interface.

This is not a commercial service. It is a **personal learning project built to study Java and Spring Boot web application structure**, based on my previous C++ and Go server development experience.

## Project at a Glance

| Item | Details |
| --- | --- |
| Type | Personal learning project |
| Status | In progress |
| Main features | Character registration, list view, stat view, pagination, multilingual UI |
| Learning focus | REST APIs, layered structure, JPA relationships, validation, exception handling, testing |
| Repository | [github.com/kkanyo/GF2Tool](https://github.com/kkanyo/GF2Tool) |

## Why I Built It

Game characters have many related pieces of information, such as names, roles, weapon types, and stats. I wanted to manage them in one place.

While building the project, I focused on learning this basic flow:

1. The web page sends a request to the server.
2. The server checks whether the request is valid.
3. The server processes the request and saves or retrieves data from the database.
4. The server returns the result or an error in a consistent format.

## Main Features

| Feature | Description | Status |
| --- | --- | --- |
| Character list | Retrieves character information one page at a time. | Implemented |
| Character stats | Retrieves attack, defense, health, and other stats by character ID. | Implemented |
| Character registration | Saves a character profile and its stats together. | Implemented |
| Input validation | Checks for missing names and invalid stat values. | Implemented |
| Consistent error responses | Returns errors in the same format for missing data and invalid requests. | Implemented |
| List filters | Filters the screen by name, attribute, rarity, weapon type, and role. | Implemented |
| Multilingual UI | Supports Korean, English, and Japanese. | Implemented |
| Update and delete | Updates or deletes saved character data. | Planned |
| Login and authorization | Restricts data management to administrators. | Planned |

## How It Works

```mermaid
flowchart LR
    A[User] --> B[React UI]
    B --> C[Spring Boot API]
    C --> D[Service]
    D --> E[(MySQL)]
```

The backend is divided by responsibility.

- **Controller**: Receives web requests and returns responses.
- **Service**: Handles tasks such as registration and retrieval.
- **Repository**: Saves data to and retrieves data from the database.
- **DTO**: Defines the shape of data exchanged between the UI and server.
- **Entity**: Represents the data structure stored in the database.

## Implementation Decisions

### 1. Storing character profiles and stats separately

Basic information such as a character's name and role is stored in `Doll`, while attack, health, and other stats are stored in `DollStat`.

- The two entities have a one-to-one relationship.
- `CascadeType.ALL` saves the stats together with the character.
- Lazy loading avoids retrieving stat data when it is not needed in the list view.
- Registration is handled in a single transaction.

### 2. Handling invalid input and errors consistently

The registration request DTOs use `@NotBlank`, `@NotNull`, and `@Min` validation rules.

Exceptions are handled in one place with `@RestControllerAdvice`. Every error response follows the same structure: status, message, error code, timestamp, and request path.

```json
{
  "status": "NOT_FOUND",
  "message": "Doll not found",
  "errorCode": "DOLL_NOT_FOUND",
  "timestamp": "2026-07-18T00:00:00Z",
  "path": "/api/v1/dolls/999/stat"
}
```

### 3. Reusable queries for different search conditions

The Repository search uses QueryDSL `BooleanExpression` objects. This allows name, attribute, rarity, weapon type, and role conditions to be combined as needed.

The search logic is currently implemented and tested at the Repository layer, but it has not yet been connected to the Controller API. The web page also filters data in the browser after retrieving it. The next step is to process search conditions and pagination together on the server.

### 4. Generating frontend code from the API specification

Springdoc OpenAPI creates the backend API specification, and OpenAPI Generator creates TypeScript Axios code from it. The frontend uses the generated types and API classes to communicate with the server.

This makes it easier to detect type mismatches in the frontend when the server request or response format changes.

## Testing

JUnit 5, Mockito, MockMvc, and H2 are used to test each backend layer separately.

| Target | What is tested |
| --- | --- |
| Controller | HTTP status codes, response data, `Location` header, input validation |
| Service | List conversion, detail retrieval, save calls, exceptions for missing data |
| Repository | One-to-one data persistence, pagination, single and combined QueryDSL conditions |
| Exception handling | Business error 404, unexpected error 500, validation error 400 |

The repository currently contains **23 backend test methods** covering the cases above.

```bash
cd backend

# Windows
gradlew.bat test

# macOS / Linux
./gradlew test
```

## Technology Stack

### Backend

| Technology | Purpose |
| --- | --- |
| Java 21, Spring Boot 3.5 | REST APIs and server logic |
| Spring Data JPA | Entity persistence and basic queries |
| QueryDSL | Queries with combined search conditions |
| Bean Validation | Request data validation |
| MySQL 8.0 | Service data storage |
| Springdoc OpenAPI | API specification and Swagger UI |
| Gradle | Build and dependency management |

### Frontend

| Technology | Purpose |
| --- | --- |
| React 19, TypeScript | Web UI and typed data structures |
| Vite | Development server and frontend build |
| Tailwind CSS | Responsive UI styling |
| Axios | Backend API requests |
| i18next | Korean, English, and Japanese support |
| OpenAPI Generator | TypeScript client generation from the API specification |

### Test & Environment

| Technology | Purpose |
| --- | --- |
| JUnit 5, AssertJ | Test writing and assertions |
| Mockito, MockMvc | Isolated Service and API testing |
| H2 | Test database for Repository tests |
| Docker Compose | Local MySQL environment |

## Main APIs

| Method | URL | Description |
| --- | --- | --- |
| `GET` | `/api/v1/dolls?page=0&size=10` | Retrieve the character list |
| `GET` | `/api/v1/dolls/{id}/stat` | Retrieve character stats |
| `POST` | `/api/v1/dolls` | Register a character and its stats |

After starting the server, the APIs can be viewed and tested at `http://localhost:8080/swagger-ui/index.html`.

## Getting Started

### 1. Prerequisites

- Java 21
- Node.js 20.19+ or 22.12+
- Docker
- Git

### 2. Clone the project

```bash
git clone https://github.com/kkanyo/GF2Tool.git
cd GF2Tool
```

### 3. Set environment variables

Copy `.env.example` in the project root and create a `.env` file with your local values.

```env
DATASOURCE_URL_LOCAL=jdbc:mysql://localhost:3307/gf2tool_db
MYSQL_ROOT_PASSWORD=your_root_password
MYSQL_USER=your_username
MYSQL_PASSWORD=your_password
```

The `.env` file contains passwords and must not be committed to GitHub.

### 4. Start MySQL

```bash
docker compose up -d
docker compose ps
```

Port `3307` on the local machine is mapped to port `3306` in the MySQL container.

### 5. Start the backend

```bash
cd backend

# Windows
gradlew.bat bootRun

# macOS / Linux
./gradlew bootRun
```

- API: `http://localhost:8080`
- Swagger UI: `http://localhost:8080/swagger-ui/index.html`

### 6. Start the frontend

Open a new terminal and run:

```bash
cd frontend
npm install
npm run dev
```

- Web: `http://localhost:5173`

## Project Structure

```text
GF2Tool
├── backend
│   ├── src/main/java/com/kkanyo/gf2tool
│   │   ├── domain       # Character and weapon code
│   │   └── global       # Shared configuration and exception handling
│   └── src/test         # Backend tests
├── frontend
│   └── src
│       ├── api          # API code generated from OpenAPI
│       ├── components   # Shared UI components
│       ├── pages        # List and registration pages
│       └── types        # UI types and display labels
├── sql                  # Database-related SQL
└── docker-compose.yml   # MySQL configuration
```

## Current Scope and Roadmap

The project is currently focused on learning and verifying the basic registration and retrieval flow. The following features have not yet been implemented:

- Connect the server search API to the QueryDSL search logic
- Update and delete character information
- Duplicate data validation
- Administrator login and authorization
- Automated frontend testing
- Application Docker images and production deployment
- CI/CD, log collection, and monitoring

## How AI Was Used

AI coding agents were used to draft features and write repetitive code. The frontend and test code received particularly significant AI assistance.

I defined the project features, checked the results by running the application, and studied the generated code and concepts with a focus on the backend. I am working toward being able to explain the following topics in my own words:

- Why Controller, Service, and Repository are separated
- Spring IoC, DI, and constructor injection
- Why Entity and DTO are separated
- JPA relationships and transactions
- Input validation and the common exception-handling flow
- The purpose and differences of tests for each layer

For future backend features and tests, my goal is to increase the portion that I design and implement directly.
