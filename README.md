<div align="center">

# 🧠 Memento

**A full-stack RAG knowledge-space and conversational assistant.**
Organize documents into isolated knowledge spaces and chat with them, with answers backed by source citations.

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)

</div>

---

## Table of Contents

1. [Overview](#1-overview)
2. [Problem Statement](#2-problem-statement)
3. [Key Features](#3-key-features)
4. [Tech Stack](#4-tech-stack)
5. [System Architecture](#5-system-architecture)
6. [Project Structure](#6-project-structure)
7. [Frontend](#7-frontend)
8. [Backend](#8-backend)
9. [Data Model](#9-data-model)
10. [API Overview](#10-api-overview)
11. [Authentication & Authorization](#11-authentication--authorization)
12. [Application Workflow](#12-application-workflow)
13. [Getting Started](#13-getting-started)
14. [Environment Variables](#14-environment-variables)
15. [Running the Application](#15-running-the-application)
16. [Testing](#16-testing)
17. [Screenshots](#17-screenshots)
18. [Roadmap](#18-roadmap)
19. [Technical Challenges & Solutions](#19-technical-challenges--solutions)
20. [Author](#20-author)

---

## 1. Overview

**Memento** lets users group reference files into dedicated **Knowledge Spaces** and query them through chat sessions that return answers with **source citations**.

- **Frontend:** React + TypeScript + Vite single-page app (`frontend/`).
- **Backend:** Spring Boot application (`backend/`, root package `com.recall`) with JWT security, Spring Data JPA, asynchronous document ingestion, and Spring AI.
- **Deployment:** Dockerfiles for both apps, an Nginx config for the frontend, and a root `docker-compose.yml`.

## 2. Problem Statement

Reference documents, notes, and conversations are often scattered across different tools. That makes it hard to find an answer quickly or to check which source supports it.

Memento addresses this by:

- Scoping documents and chats inside isolated **knowledge spaces**.
- Ingesting uploads **asynchronously**, so large files don't block requests.
- Showing **citations** next to each answer so users can verify it.

## 3. Key Features

| Area | What it does | Main components |
| :--- | :--- | :--- |
| **Authentication** | Registration, login, JWT validation, client auth state | `AuthPage`, `LoginPage`, `SignupPage`, `authStore.ts`, `AuthController`, `AuthService`, `JwtService`, `JwtAuthenticationFilter` |
| **Knowledge Spaces** | Create and list user-owned spaces | `DashboardPage`, `SpaceCard`, `CreateSpaceModal`, `KnowledgeSpaceController/Service/Repository` |
| **Document Ingestion** | Upload files, ingest asynchronously, track status | `DocumentUploader`, `DocumentList`, `DocumentStatusBadge`, `DocumentController/Service`, `DocumentIngestionPipeline`, `DocumentStatusUpdater`, `AsyncConfig` |
| **RAG Chat & Citations** | Ask questions in a space and get cited answers | `ChatWindow`, `ChatInput`, `MessageBubble`, `CitationCard`, `ChatController/Service`, `ChatMessageWriter`, `SpringAiConfig` |
| **Error Handling** | Consistent API error responses | `GlobalExceptionHandler`, `ApiException`, `NotFoundException`, `ConflictException` |
| **Config & Deployment** | Spring profiles, CORS/web config, Docker | `application*.yml`, `WebConfig`, `docker-compose.yml` |

## 4. Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend** | Java, Spring Boot, Spring Security (JWT), Spring Data JPA, Spring `@Async`, Spring AI, Maven |
| **Frontend** | React, TypeScript, Vite, component primitives (`components.json`), Sonner toasts |
| **Data** | Relational database via JPA, plus a vector store via Spring AI (see `application*.yml` for the exact providers) |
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
        Async["DocumentIngestionPipeline, DocumentStatusUpdater, ChatMessageWriter"]
        Repo["Spring Data JPA Repositories"]
    end

    subgraph Storage["Persistence & AI"]
        DB[("Database + Vector Store")]
        AI["LLM & Embedding Provider (Spring AI)"]
    end

    User <--> Pages
    Pages <--> UI
    UI <--> Client
    Client <-->|"HTTP/JSON + Bearer JWT"| Sec
    Sec --> Ctrl --> Svc --> Repo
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
├── docker-compose.yml
├── docs/
│   └── screenshots/
├── backend/
│   ├── Dockerfile
│   ├── .env.example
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
    ├── Dockerfile
    ├── nginx.conf
    ├── components.json
    ├── index.html
    ├── package.json
    ├── vite.config.ts
    └── src/
        ├── App.tsx
        ├── main.tsx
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

## 7. Frontend

| Area | Contents |
| :--- | :--- |
| **Pages** (`src/pages/`) | `AuthPage` (with `LoginPage`, `SignupPage`), `DashboardPage`, `SpacePage`, `NotFoundPage` |
| **Layout** | `AppShell`, `Sidebar` |
| **Spaces** | `SpaceCard`, `CreateSpaceModal` |
| **Documents** | `DocumentUploader`, `DocumentList`, `DocumentStatusBadge` |
| **Chat** | `ChatWindow`, `ChatInput`, `MessageBubble`, `CitationCard` |
| **Common / UI** | `EmptyState`, `Spinner`, plus primitives (`button`, `card`, `dialog`, `dropdown-menu`, `input`, `textarea`, `tooltip`, `sonner`, …) |
| **State** | `store/authStore.ts` holds client auth state |
| **API layer** | `api/client.ts` (HTTP wrapper) used by `auth.ts`, `spaces.ts`, `documents.ts`, `chat.ts` |

## 8. Backend

| Package | Responsibility |
| :--- | :--- |
| `auth` | `AuthController`, `AuthService`, `JwtService`, `JwtAuthenticationFilter` |
| `user` | `User` entity, `UserRepository`, `CurrentUserService` |
| `knowledgespace` | `KnowledgeSpace` entity, controller, service, repository |
| `document` | `Document` entity, controller, service, repository |
| `document.ingestion` | `DocumentIngestionPipeline` (async), `DocumentStatusUpdater` |
| `chat` | `ChatSession` and `ChatMessage` entities, `ChatController`, `ChatService`, `ChatMessageWriter` |
| `common.exception` | `GlobalExceptionHandler`, `ApiException`, `NotFoundException`, `ConflictException` |
| `config` | `SecurityConfig`, `AsyncConfig`, `SpringAiConfig`, `WebConfig` |

## 9. Data Model

> Conceptual relationships. See the JPA entities in `backend/src/main/java/com/recall/` for exact fields and types.

```mermaid
erDiagram
    USER ||--o{ KNOWLEDGE_SPACE : owns
    USER ||--o{ CHAT_SESSION : starts
    KNOWLEDGE_SPACE ||--o{ DOCUMENT : contains
    KNOWLEDGE_SPACE ||--o{ CHAT_SESSION : scopes
    CHAT_SESSION ||--o{ CHAT_MESSAGE : has
    DOCUMENT ||--o{ VECTOR_CHUNK : "chunked into"
```

- **User:** account data and credentials.
- **KnowledgeSpace:** a user-owned container for documents and chats.
- **Document:** uploaded file metadata and ingestion status.
- **ChatSession / ChatMessage:** conversation threads and their messages, including citation data.
- **Vector chunks:** embeddings used for similarity search, managed through Spring AI.

## 10. API Overview

| Controller | Frontend client | Responsibility |
| :--- | :--- | :--- |
| `AuthController` | `src/api/auth.ts` | Register, login, JWT issuance |
| `KnowledgeSpaceController` | `src/api/spaces.ts` | Create and list knowledge spaces |
| `DocumentController` | `src/api/documents.ts` | Upload documents, list them, track ingestion status |
| `ChatController` | `src/api/chat.ts` | Manage chat sessions and messages, submit RAG prompts |

> `TODO:` Add the exact routes, request bodies, and response examples from the controllers. Consider adding OpenAPI/Swagger for generated docs.

Authenticated requests send the JWT as `Authorization: Bearer <token>`.

## 11. Authentication & Authorization

- `JwtAuthenticationFilter` extracts and validates the token via `JwtService`, then populates the security context.
- `SecurityConfig` defines which routes are public and which are protected.
- `CurrentUserService` resolves the authenticated user, so services scope spaces, documents, and chats to their owner.
- On the client, `authStore.ts` keeps auth state and `api/client.ts` attaches credentials to requests.
- `GlobalExceptionHandler` converts `ApiException`, `NotFoundException`, and `ConflictException` into structured error responses.

## 12. Application Workflow

1. **Sign in:** `AuthPage` → `api/auth.ts` → `AuthController` → `AuthService` + `JwtService`; `authStore` is updated.
2. **Create a space:** `CreateSpaceModal` → `api/spaces.ts` → `KnowledgeSpaceController` → `KnowledgeSpaceService`.
3. **Upload a document:** `DocumentUploader` → `api/documents.ts` → `DocumentController` → `DocumentService`. The `Document` record is saved, then `DocumentIngestionPipeline` runs asynchronously and `DocumentStatusUpdater` reports progress to `DocumentList` / `DocumentStatusBadge`.
4. **Chat with citations:** `ChatInput` → `api/chat.ts` → `ChatController` → `ChatService`. Relevant chunks are retrieved, the model generates an answer, `ChatMessageWriter` persists it, and `MessageBubble` + `CitationCard` render it.

## 13. Getting Started

### Prerequisites

- Java JDK (version per `backend/pom.xml`) and Maven
- Node.js and npm
- A relational database and a vector store (as configured in `application*.yml`)
- Credentials for your LLM/embedding provider
- Docker and Docker Compose (optional)

### Setup

```bash
git clone <your-repository-url>
cd Memento-main

# Environment files
cp .env.example .env
cp backend/.env.example backend/.env

# Frontend dependencies
cd frontend && npm install && cd ..

# Backend build
cd backend && mvn clean package -DskipTests && cd ..
```

## 14. Environment Variables

Templates live in `.env.example` and `backend/.env.example`. Spring profiles are defined in `backend/src/main/resources/`:

| File | Purpose |
| :--- | :--- |
| `application.yml` | Shared defaults |
| `application-dev.yml` | Local development |
| `application-docker.yml` | Docker Compose |
| `application-prod.yml` | Production |

Configure at minimum:

- Database connection
- AI provider key and endpoint
- JWT secret and expiration
- Active Spring profile (`dev`, `docker`, or `prod`)

> ⚠️ Never commit real API keys, database passwords, or JWT secrets.

## 15. Running the Application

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

## 17. Screenshots

> Save images in `docs/screenshots/` and update the paths below.

| Login / Sign up | Dashboard |
| :---: | :---: |
| ![Auth](./docs/screenshots/screenshot-1.png) | ![Dashboard](./docs/screenshots/screenshot-2.png) |

| Space & Documents | Chat with Citations |
| :---: | :---: |
| ![Space](./docs/screenshots/screenshot-3.png) | ![Chat](./docs/screenshots/screenshot-4.png) |

## 18. Roadmap

- [ ] Flyway/Liquibase migrations for relational tables and vector indexes
- [ ] Retry and dead-letter handling for failed ingestion
- [ ] Broader integration and end-to-end tests
- [ ] Streaming chat responses
- [ ] Metrics, health checks, and structured logging
- [ ] OpenAPI/Swagger documentation

## 19. Technical Challenges & Solutions

| Challenge | Approach |
| :--- | :--- |
| **Non-blocking ingestion** | Parsing and embedding run in `DocumentIngestionPipeline` under `AsyncConfig`; `DocumentStatusUpdater` tracks state so uploads return quickly. |
| **Per-user data isolation** | JWT validation plus `CurrentUserService` and owner-scoped service/repository access across spaces, documents, and chats. |
| **Citation-backed answers** | Retrieval, generation (`SpringAiConfig`), persistence (`ChatMessageWriter`), and rendering (`CitationCard`) are coordinated so each answer links back to its sources. |

## 20. Author

**Your Name**
GitHub: [@your-username](https://github.com/your-username) · LinkedIn: [your-profile](https://linkedin.com/in/your-profile) · Portfolio: [your-site](https://your-site.com)

---

<div align="center">
If you find this project useful, consider giving it a ⭐
</div>
