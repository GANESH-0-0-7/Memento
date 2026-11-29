<div align="center">

# 🧠 Memento

**A full-stack RAG knowledge-space and conversational assistant.**
Organize documents into isolated knowledge spaces, then chat with them and get answers backed by source citations.

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white)
![Spring Data JPA](https://img.shields.io/badge/Spring_Data_JPA-6DB33F?style=for-the-badge&logo=spring&logoColor=white)
![Maven](https://img.shields.io/badge/Apache_Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)

</div>

---

## Highlights

- 🔐 **JWT authentication** with per-user data ownership
- 🗂️ **Knowledge spaces** that isolate documents and chats
- ⚡ **Asynchronous ingestion**, so uploads don't block requests
- 💬 **RAG chat** with **citation cards** for answers
- 🐳 **Docker-ready**, with Dockerfiles for both apps and a Compose file

---

## Table of Contents

1. [Overview](#1-overview)
2. [Problem Statement](#2-problem-statement)
3. [Key Features](#3-key-features)
4. [Tech Stack](#4-tech-stack)
5. [System Architecture](#5-system-architecture)
6. [Project Structure](#6-project-structure)
7. [Backend](#7-backend)
8. [Frontend](#8-frontend)
9. [Data Model](#9-data-model)
10. [API Overview](#10-api-overview)
11. [Authentication & Security](#11-authentication--security)
12. [Application Workflow](#12-application-workflow)
13. [Getting Started](#13-getting-started)
14. [Configuration](#14-configuration)
15. [Running the Project](#15-running-the-project)
16. [Testing](#16-testing)
17. [Troubleshooting](#17-troubleshooting)
18. [Screenshots](#18-screenshots)
19. [Roadmap](#19-roadmap)
20. [Technical Challenges & Solutions](#20-technical-challenges--solutions)
21. [Contributing](#21-contributing)
22. [License](#22-license)
23. [Author](#23-author)

---

## 1. Overview

**Memento** lets users group reference documents into dedicated **Knowledge Spaces** and query them through chat sessions that return answers with **source citations**.

| Part | Description |
| :--- | :--- |
| **Frontend** (`frontend/`) | React + TypeScript + Vite single-page app: auth pages, a space dashboard, and a space workspace with document management and chat. |
| **Backend** (`backend/`) | Spring Boot app (root package `com.recall`) organized by feature domain, with JWT security, Spring Data JPA, `@Async` ingestion, and Spring AI. |
| **Deployment** | Dockerfiles for both apps, an Nginx config for the frontend, and a root `docker-compose.yml`. |

## 2. Problem Statement

Project notes, specifications, and study materials are often scattered across files and ad-hoc chat threads. It is hard to find an exact answer, and just as hard to tell which source supports it.

Memento addresses this by:

- Scoping documents and chats inside isolated **knowledge spaces**.
- Ingesting uploads **asynchronously**, so large files don't block requests.
- Showing **citations** next to answers so they can be verified.

## 3. Key Features

| Area | What it does | Main components |
| :--- | :--- | :--- |
| **Authentication** | Registration, login, JWT validation on requests, client auth state | `AuthPage`, `LoginPage`, `SignupPage`, `authStore.ts`, `AuthController`, `AuthService`, `JwtService`, `JwtAuthenticationFilter` |
| **Knowledge Spaces** | Create and browse user-owned spaces | `DashboardPage`, `SpaceCard`, `CreateSpaceModal`, `KnowledgeSpaceController` / `Service` / `Repository` |
| **Document Ingestion** | Upload files, ingest in the background, track status | `DocumentUploader`, `DocumentList`, `DocumentStatusBadge`, `DocumentController` / `Service`, `DocumentIngestionPipeline`, `DocumentStatusUpdater`, `AsyncConfig` |
| **RAG Chat & Citations** | Ask questions in a space and get cited answers | `ChatWindow`, `ChatInput`, `MessageBubble`, `CitationCard`, `ChatController` / `Service`, `ChatMessageWriter`, `SpringAiConfig` |
| **Error Handling** | Consistent API error responses | `GlobalExceptionHandler`, `ApiException`, `NotFoundException`, `ConflictException` |
| **Config & Deployment** | Spring profiles, web/CORS config, Docker | `application*.yml`, `WebConfig`, `docker-compose.yml` |

## 4. Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend** | Java, Spring Boot, Spring Security (JWT), Spring Data JPA, Spring `@Async`, Spring AI, Maven |
| **Frontend** | React, TypeScript, Vite, `components.json`-based UI primitives, Sonner toasts |
| **Data & AI** | Relational database through JPA, plus vector storage and LLM/embedding providers configured through Spring AI (see `application*.yml`) |
| **DevOps** | Docker, Docker Compose, Nginx |

## 5. System Architecture

A domain-packaged layered monolith on the backend, with a component-based SPA on the frontend.

```mermaid
flowchart LR
    User["User (Browser)"]

    subgraph Frontend["Frontend: React + TypeScript + Vite"]
        Pages["Pages: Auth, Dashboard, Space"]
        UI["Components: spaces, documents, chat, layout, ui"]
        Client["authStore.ts + src/api/*.ts"]
    end

    subgraph Backend["Backend: Spring Boot (com.recall)"]
        Sec["SecurityConfig + JwtAuthenticationFilter"]
        Ctrl["Controllers: Auth, KnowledgeSpace, Document, Chat"]
        Svc["Services"]
        Async["DocumentIngestionPipeline<br/>DocumentStatusUpdater<br/>ChatMessageWriter"]
        Repo["Spring Data JPA Repositories"]
    end

    subgraph Storage["Persistence & AI"]
        DB[("Database + Vector Store")]
        AI["LLM & Embedding Provider<br/>(Spring AI)"]
    end

    User <--> Pages
    Pages <--> UI
    UI <--> Client
    Client <-->|"HTTP/JSON + Bearer JWT"| Sec
    Sec --> Ctrl
    Ctrl --> Svc
    Svc --> Repo
    Svc -.->|"@Async"| Async
    Async --> Repo
    Repo <--> DB
    Async <-->|"Embeddings"| AI
    Svc <-->|"Retrieval + Generation"| AI
```

## 6. Project Structure

```text
Memento-main/
├── .env.example
├── .gitignore
├── README.md
├── docker-compose.yml
├── docs/
│   ├── images/
│   │   ├── reposnes_from_model.png
│   │   └── worng_email.png
│   ├── Create_space.png
│   ├── created_space.png
│   ├── login_page.png
│   └── uplod_pdf.png
├── backend/
│   ├── .dockerignore
│   ├── .env.example
│   ├── Dockerfile
│   ├── pom.xml
│   └── src/
│       ├── main/
│       │   ├── java/com/recall/
│       │   │   ├── RecallApplication.java
│       │   │   ├── auth/
│       │   │   ├── chat/
│       │   │   ├── common/exception/
│       │   │   ├── config/
│       │   │   ├── document/
│       │   │   │   └── ingestion/
│       │   │   ├── knowledgespace/
│       │   │   └── user/
│       │   └── resources/
│       │       ├── application.yml
│       │       ├── application-dev.yml
│       │       ├── application-docker.yml
│       │       └── application-prod.yml
│       └── test/java/com/recall/
│           ├── auth/
│           └── chat/
└── frontend/
    ├── .dockerignore
    ├── Dockerfile
    ├── components.json
    ├── index.html
    ├── nginx.conf
    ├── package.json
    ├── package-lock.json
    ├── tsconfig*.json
    ├── vite.config.ts
    └── src/
        ├── App.tsx
        ├── main.tsx
        ├── index.css
        ├── types.ts
        ├── api/
        ├── store/
        ├── pages/
        └── components/
            ├── chat/
            ├── common/
            ├── documents/
            ├── layout/
            ├── spaces/
            └── ui/
```

## 7. Backend

The backend (`backend/src/main/java/com/recall`) is a modular monolith organized by business domain.

| Package | Responsibility |
| :--- | :--- |
| `auth` | `AuthController`, `AuthService`, `JwtService`, `JwtAuthenticationFilter` |
| `user` | `User` entity, `UserRepository`, `CurrentUserService` (resolves the authenticated user) |
| `knowledgespace` | `KnowledgeSpace` entity, controller, service, repository |
| `document` | `Document` entity, controller, service, repository |
| `document.ingestion` | `DocumentIngestionPipeline` (async processing), `DocumentStatusUpdater` |
| `chat` | `ChatSession` / `ChatMessage` entities, `ChatController`, `ChatService`, `ChatMessageWriter` |
| `common.exception` | `GlobalExceptionHandler`, `ApiException`, `NotFoundException`, `ConflictException` |
| `config` | `SecurityConfig`, `AsyncConfig`, `SpringAiConfig`, `WebConfig` |

## 8. Frontend

| Area | Contents |
| :--- | :--- |
| **Pages** (`src/pages/`) | `AuthPage` (with `LoginPage`, `SignupPage`), `DashboardPage`, `SpacePage`, `NotFoundPage` |
| **Layout** | `AppShell`, `Sidebar` |
| **Spaces** | `SpaceCard`, `CreateSpaceModal` |
| **Documents** | `DocumentUploader`, `DocumentList`, `DocumentStatusBadge` |
| **Chat** | `ChatWindow`, `ChatInput`, `MessageBubble`, `CitationCard` |
| **Common / UI** | `EmptyState`, `Spinner`, and primitives: `avatar`, `button`, `card`, `dialog`, `dropdown-menu`, `input`, `label`, `scroll-area`, `separator`, `skeleton`, `sonner`, `textarea`, `tooltip` |
| **State** | `store/authStore.ts` holds client auth state |
| **API layer** | `api/client.ts` is the shared HTTP client used by `auth.ts`, `spaces.ts`, `documents.ts`, and `chat.ts` (`chat.test.ts` covers chat) |

## 9. Data Model

Conceptual relationships between the main entities. For exact fields and types, see the JPA entities under `backend/src/main/java/com/recall/`.

```mermaid
erDiagram
    USER ||--o{ KNOWLEDGE_SPACE : owns
    USER ||--o{ CHAT_SESSION : starts
    KNOWLEDGE_SPACE ||--o{ DOCUMENT : contains
    KNOWLEDGE_SPACE ||--o{ CHAT_SESSION : scopes
    CHAT_SESSION ||--o{ CHAT_MESSAGE : has
    DOCUMENT ||--o{ VECTOR_CHUNK : "chunked into"
```

| Entity | Purpose |
| :--- | :--- |
| `User` | Application account and credentials |
| `KnowledgeSpace` | A user-owned container for documents and chats |
| `Document` | Uploaded file metadata and ingestion status |
| `ChatSession` | A conversation thread within a space |
| `ChatMessage` | Individual user/assistant messages, including citation data |
| Vector chunks | Embedded document chunks used for similarity search, managed through Spring AI |

## 10. API Overview

| Controller | Frontend client | Responsibility |
| :--- | :--- | :--- |
| `AuthController` | `src/api/auth.ts` | Register, log in, issue JWTs |
| `KnowledgeSpaceController` | `src/api/spaces.ts` | Create and list the current user's spaces |
| `DocumentController` | `src/api/documents.ts` | Upload documents, list them, check ingestion status |
| `ChatController` | `src/api/chat.ts` | Manage chat sessions and messages, submit RAG prompts |

Authenticated requests send the token as a header:

```http
Authorization: Bearer <jwt>
```

<!-- TODO: add the exact routes, request bodies, and example responses from the controllers, or generate OpenAPI/Swagger docs. -->

## 11. Authentication & Security

- **Token filtering:** `JwtAuthenticationFilter` validates the JWT through `JwtService` and sets the authenticated user for the request. `SecurityConfig` defines which routes are public.
- **Ownership scoping:** `CurrentUserService` resolves the current user so that `KnowledgeSpaceService`, `DocumentService`, and `ChatService` operate only on that user's data.
- **Client state:** `authStore.ts` keeps auth state and `api/client.ts` attaches credentials to requests.
- **Error handling:** `GlobalExceptionHandler` maps `ApiException`, `NotFoundException`, and `ConflictException` to structured error responses.

## 12. Application Workflow

1. **Authenticate:** `AuthPage` → `api/auth.ts` → `AuthController` → `AuthService` + `JwtService`. `authStore` is updated.
2. **Create a space:** `CreateSpaceModal` → `api/spaces.ts` → `KnowledgeSpaceController` → `KnowledgeSpaceService`. The space appears as a `SpaceCard`.
3. **Upload and ingest:** `DocumentUploader` → `api/documents.ts` → `DocumentController` → `DocumentService`. The `Document` record is saved, then `DocumentIngestionPipeline` runs asynchronously and `DocumentStatusUpdater` updates the status shown in `DocumentList` and `DocumentStatusBadge`.
4. **Chat with citations:** `ChatInput` → `api/chat.ts` → `ChatController` → `ChatService`. Relevant context is retrieved, the model answers through Spring AI, `ChatMessageWriter` saves the messages, and `MessageBubble` + `CitationCard` render the result.

```mermaid
sequenceDiagram
    actor U as User
    participant FE as Frontend
    participant API as Spring Boot API
    participant ING as Ingestion Pipeline
    participant AI as LLM / Embeddings
    participant DB as DB + Vector Store

    U->>FE: Upload document
    FE->>API: Upload request (Bearer JWT)
    API->>DB: Save Document (pending)
    API-->>FE: Accepted
    API-)ING: Start async ingestion
    ING->>AI: Embed chunks
    ING->>DB: Store chunks, update status
    FE->>API: Check document status
    API-->>FE: Ready

    U->>FE: Ask question
    FE->>API: Send message
    API->>DB: Retrieve relevant chunks
    API->>AI: Generate answer with context
    API->>DB: Persist messages + citations
    API-->>FE: Answer + citations
    FE-->>U: MessageBubble + CitationCard
```

> The diagram shows the intended flow. Exact HTTP methods and how the frontend refreshes document status are defined in `src/api/*.ts` and the controllers.

## 13. Getting Started

### Prerequisites

- Java JDK (version per `backend/pom.xml`) and Maven
- Node.js and npm
- A relational database and vector store, as configured in `application*.yml`
- API credentials for your LLM/embedding provider
- Docker and Docker Compose (optional)

### Quick Start

```bash
# 1. Clone
git clone <your-repository-url>
cd Memento-main

# 2. Create environment files
cp .env.example .env
cp backend/.env.example backend/.env
#    then edit both files (see Configuration)

# 3. Install frontend dependencies
cd frontend && npm install && cd ..

# 4. Build the backend
cd backend && mvn clean package -DskipTests && cd ..
```

## 14. Configuration

Templates are in `.env.example` and `backend/.env.example`. Spring profiles live in `backend/src/main/resources/`:

| File | Purpose |
| :--- | :--- |
| `application.yml` | Shared defaults |
| `application-dev.yml` | Local development |
| `application-docker.yml` | Docker Compose |
| `application-prod.yml` | Production |

At minimum, configure:

- Database connection
- AI provider API key and endpoint
- JWT secret and expiration
- Active Spring profile (`dev`, `docker`, or `prod`)

<!-- TODO: replace this list with a table of the exact variable names from .env.example -->

> ⚠️ **Never commit real API keys, database passwords, or JWT secrets.** Keep `.env` files out of version control.

## 15. Running the Project

**Locally**

```bash
# Terminal 1: backend
cd backend
mvn spring-boot:run -Dspring-boot.run.profiles=dev

# Terminal 2: frontend
cd frontend
npm run dev
```

**With Docker Compose**

```bash
docker compose up --build
```

## 16. Testing

```bash
# Backend (AuthServiceTest, ChatMessageWriterTest)
cd backend && mvn test

# Frontend (src/api/chat.test.ts)
cd frontend && npm test
```

## 17. Troubleshooting

| Symptom | Things to check |
| :--- | :--- |
| Backend fails on startup | Database is reachable, the required env vars are set, and the right Spring profile is active |
| `401 Unauthorized` from the API | Token is missing or expired, and the JWT secret matches the one that issued it |
| CORS errors in the browser | Allowed origins in `WebConfig` / `application*.yml` match the frontend URL |
| Document stays in a pending/processing state | Check backend logs for ingestion errors, and confirm the AI/embedding credentials are valid |
| Chat answers have no citations | Confirm the document finished ingesting before asking |
| Docker build or run fails | Confirm `.env` files exist and that you ran `docker compose up --build` from the repo root |

## 18. Screenshots

A walkthrough of the main user flow.

<table>
  <tr>
    <td align="center" width="50%">
      <img src="./docs/login_page.png" alt="Login page" width="100%" />
      <br /><em>1. Login page</em>
    </td>
    <td align="center" width="50%">
      <img src="./docs/images/worng_email.png" alt="Error shown for a wrong email" width="100%" />
      <br /><em>2. Error feedback for an incorrect email</em>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="./docs/Create_space.png" alt="Create knowledge space dialog" width="100%" />
      <br /><em>3. Creating a knowledge space</em>
    </td>
    <td align="center" width="50%">
      <img src="./docs/created_space.png" alt="Dashboard with a created knowledge space" width="100%" />
      <br /><em>4. Dashboard after the space is created</em>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="./docs/uplod_pdf.png" alt="Uploading a PDF document" width="100%" />
      <br /><em>5. Uploading a PDF into a space</em>
    </td>
    <td align="center" width="50%">
      <img src="./docs/images/reposnes_from_model.png" alt="Chat response from the model" width="100%" />
      <br /><em>6. Chat answer generated from the uploaded document</em>
    </td>
  </tr>
</table>

## 19. Roadmap

- [ ] Flyway/Liquibase migrations for relational tables and vector indexes
- [ ] Durable retry and dead-letter handling for failed ingestion
- [ ] Broader integration and end-to-end tests (security, space isolation, UI flows)
- [ ] Streaming chat responses
- [ ] Metrics, health checks, and structured logging
- [ ] OpenAPI/Swagger documentation

## 20. Technical Challenges & Solutions

| Challenge | Approach |
| :--- | :--- |
| **Non-blocking ingestion**: parsing and embedding can outlast a normal HTTP request | `DocumentIngestionPipeline` runs under `AsyncConfig`, and `DocumentStatusUpdater` records progress so uploads return quickly |
| **Per-user data isolation** | JWT validation (`JwtAuthenticationFilter` + `JwtService`) combined with `CurrentUserService` and owner-scoped service/repository access |
| **Grounded, cited answers** | Retrieval, generation (`SpringAiConfig`), persistence (`ChatMessageWriter`), and rendering (`CitationCard`) are coordinated so answers link back to their sources |

## 21. Contributing

1. Fork the repository and create a branch: `git checkout -b feature/your-feature`
2. Make your changes and run the backend and frontend tests
3. Commit with a clear message and open a pull request describing the change

## 22. License

<!-- TODO: add a LICENSE file (e.g. MIT), then change this line to link to it -->
No license has been specified yet.

## 23. Author

**Your Name**
GitHub: [@your-username](https://github.com/your-username) · LinkedIn: [your-profile](https://linkedin.com/in/your-profile) · Portfolio: [your-site](https://your-site.com)

---

<div align="center">

If you find this project useful, consider giving it a ⭐

</div>
