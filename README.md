# Memento

A full-stack Retrieval-Augmented Generation (RAG) knowledge-space and conversational assistant application built with **React**, **TypeScript**, **Vite**, and **Java Spring Boot** (`com.recall`), featuring JWT authentication, per-user knowledge spaces, asynchronous document ingestion, and citation-backed chat sessions[cite: 1].

> **Repository Inspection Note:** This `README.md` is authored from the verified project manifest and architectural structure of `Memento-main` (`Memento-main (2).zip`, 145 entries)[cite: 1]. Specific HTTP route paths, exact JPA field/column types, environment variable names, and screenshot visual contents that were not exposed in the archive file manifest are explicitly marked as **Not verified from manifest** rather than guessed[cite: 1].

---

## Table of Contents

1. [Project Title and Professional Introduction](#1-project-title-and-professional-introduction)
2. [Project Overview](#2-project-overview)
3. [Problem Statement](#3-problem-statement)
4. [Key Features](#4-key-features)
5. [Technology Stack](#5-technology-stack)
6. [System Architecture](#6-system-architecture)
7. [Project Folder Structure](#7-project-folder-structure)
8. [Backend Architecture](#8-backend-architecture)
9. [Frontend Architecture](#9-frontend-architecture)
10. [Database Design](#10-database-design)
11. [Entity Relationship Overview](#11-entity-relationship-overview)
12. [API Documentation](#12-api-documentation)
13. [Authentication and Security](#13-authentication-and-security)
14. [Application Workflow](#14-application-workflow)
15. [Installation and Setup Instructions](#15-installation-and-setup-instructions)
16. [Environment Variables Configuration](#16-environment-variables-configuration)
17. [How to Run the Project](#17-how-to-run-the-project)
18. [Screenshots and Demo](#18-screenshots-and-demo)
19. [Future Enhancements](#19-future-enhancements)
20. [Challenges and Technical Implementations](#20-challenges-and-technical-implementations)
21. [Author Information](#21-author-information)

---

## 1. Project Title and Professional Introduction

**Memento** (`Memento-main`, backend root package `com.recall`) is a full-stack RAG knowledge-space workspace designed to help users organize reference documents into isolated knowledge spaces and query them through conversational chat sessions with source citations[cite: 1].

The codebase demonstrates a full-stack engineering split between a **React + TypeScript + Vite** single-page application (`frontend/`) and a domain-packaged **Spring Boot** backend (`backend/`) using Spring Security JWT filtering, Spring Data JPA repositories, asynchronous document processing (`@Async`), and Spring AI integration[cite: 1].

---

## 2. Project Overview

Memento organizes user knowledge around **Knowledge Spaces** (`KnowledgeSpace`), where each space holds uploaded **Documents** (`Document`) and one or more **Chat Sessions** (`ChatSession` and `ChatMessage`)[cite: 1].

* **Frontend (`frontend/`)**: Implements authentication views (`AuthPage.tsx`, `LoginPage.tsx`, `SignupPage.tsx`), a space dashboard (`DashboardPage.tsx`), and an interactive space workspace (`SpacePage.tsx`) containing document upload/list/status UI and a chat window with citation cards[cite: 1].
* **Backend (`backend/`)**: Implements modular feature packages (`auth`, `knowledgespace`, `document` including `ingestion`, `chat`, `user`, and `common/exception`) alongside configuration classes (`AsyncConfig`, `SecurityConfig`, `SpringAiConfig`, `WebConfig`) and Spring profile files (`application.yml`, `application-dev.yml`, `application-docker.yml`, `application-prod.yml`)[cite: 1].
* **Deployment & Testing**: Includes Dockerfiles for backend and frontend, `nginx.conf`, `docker-compose.yml`, and baseline tests (`AuthServiceTest.java`, `ChatMessageWriterTest.java`, `chat.test.ts`)[cite: 1].

---

## 3. Problem Statement

Working with project notes, specifications, or study materials scattered across files and ad-hoc chat threads makes it difficult to retrieve exact answers while knowing which source document supported a response[cite: 1].

Memento addresses this by scoping documents and chat threads inside dedicated **Knowledge Spaces**, running document ingestion asynchronously so file uploads do not block the UI request cycle, and pairing chat responses with source citations (`CitationCard.tsx`)[cite: 1].

---

## 4. Key Features

| Feature Area | Implemented Modules / Components | Description |
| :--- | :--- | :--- |
| **Authentication & Session State** | `AuthPage.tsx`, `LoginPage.tsx`, `SignupPage.tsx`, `src/api/auth.ts`, `authStore.ts`, `AuthController`, `AuthService`, `JwtService`, `JwtAuthenticationFilter` | User registration/login flows, client auth state management, and stateless JWT request filtering |
| **Knowledge Spaces** | `DashboardPage.tsx`, `SpaceCard.tsx`, `CreateSpaceModal.tsx`, `src/api/spaces.ts`, `KnowledgeSpaceController`, `KnowledgeSpaceService`, `KnowledgeSpaceRepository` | Create and browse user-owned knowledge spaces that isolate documents and chat sessions |
| **Document Upload & Async Ingestion** | `DocumentUploader.tsx`, `DocumentList.tsx`, `DocumentStatusBadge.tsx`, `src/api/documents.ts`, `DocumentController`, `DocumentService`, `DocumentIngestionPipeline`, `DocumentStatusUpdater`, `AsyncConfig` | Upload documents, persist metadata, trigger asynchronous ingestion into embeddings/chunks, and track processing status |
| **RAG Chat & Citations** | `ChatWindow.tsx`, `ChatInput.tsx`, `MessageBubble.tsx`, `CitationCard.tsx`, `src/api/chat.ts`, `ChatController`, `ChatService`, `ChatMessageWriter`, `SpringAiConfig` | Ask questions within a knowledge space, retrieve relevant context, generate responses with citations, and persist chat history |
| **Centralized Error Handling & Config** | `GlobalExceptionHandler`, `ApiException`, `NotFoundException`, `ConflictException`, `WebConfig`, `application*.yml`, `docker-compose.yml` | Consistent exception mapping, web/CORS configuration, environment profiles, and containerized runtime setup[cite: 1] |

---

## 5. Technology Stack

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

* **Backend Runtime & Framework**: Java, Spring Boot (`RecallApplication.java`), Maven (`backend/pom.xml`), Spring Security, Spring Data JPA, Spring `@Async` (`AsyncConfig.java`), and Spring AI (`SpringAiConfig.java`)
* **Frontend Runtime & Tooling**: React, TypeScript (`tsconfig.json`, `tsconfig.app.json`, `tsconfig.node.json`), Vite (`vite.config.ts`), `src/index.css`, `components.json` UI primitives, and modular API/store files (`frontend/package.json`, `frontend/package-lock.json`)
* **Persistence & External AI**: Relational JPA entities and vector embeddings/chunks configured via Spring AI and `application*.yml` (specific SQL engine, vector store vendor, and LLM/embedding provider names are **Not verified from manifest**)
* **Containerization & Ops**: `docker-compose.yml`, `backend/Dockerfile`, `frontend/Dockerfile`, `frontend/nginx.conf`, `.env.example`, and `backend/.env.example`[cite: 1]

---

## 6. System Architecture

Memento uses a **domain-packaged layered monolith** architecture on the backend paired with a **component-based SPA** on the frontend[cite: 1].

```mermaid
flowchart LR
    User["User (Browser)"]

    subgraph Frontend["Frontend (React + TypeScript + Vite)"]
        Pages["Pages: AuthPage, DashboardPage, SpacePage"]
        UI["Components: spaces/, documents/, chat/, layout/, ui/"]
        Client["authStore.ts & src/api/*.ts"]
    end

    subgraph Backend["Backend (Spring Boot - com.recall)"]
        Sec["SecurityConfig & JwtAuthenticationFilter (JwtService)"]
        Ctrl["REST Controllers: Auth, KnowledgeSpace, Document, Chat"]
        Svc["Services: Auth, KnowledgeSpace, Document, Chat"]
        Async["AsyncConfig, DocumentIngestionPipeline, DocumentStatusUpdater, ChatMessageWriter"]
        Repo["Spring Data JPA Repositories"]
    end

    subgraph StorageAI["Persistence & AI"]
        DB[("Database & Vector Store\n(JPA Entities + Embeddings)")]
        AI["External AI / LLM & Embedding API\n(SpringAiConfig)"]
    end

    User <--> Pages
    Pages <--> UI
    UI <--> Client
    Client <-->|"HTTP / JSON + Bearer JWT"| Sec
    Sec --> Ctrl
    Ctrl --> Svc
    Svc --> Repo
    Svc -.->|"@Async Ingestion"| Async
    Svc -->|"Persist Messages"| Async
    Async --> Repo
    Repo <-->|"JPA / JDBC"| DB
    Async <-->|"Embeddings / AI"| AI
    Svc <-->|"RAG Retrieval & Generation"| AI

7. Project Folder Structure
Memento-main/
├── .env.example
├── .gitignore
├── README.md
├── docker-compose.yml
├── docs/
│   └── images/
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
        ├── vite-env.d.ts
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
```[cite: 1]

---

## 8. Backend Architecture

The backend (`backend/src/main/java/com/recall`) organizes classes by business domain rather than splitting into separate microservices[cite: 1].

* **Security & Context (`auth`, `user`, `config`)**: `SecurityConfig` configures security filtering; `JwtAuthenticationFilter` validates incoming JWTs using `JwtService`; `CurrentUserService` resolves the authenticated user from security context using `UserRepository`
* **Controllers & Exception Handling (`*Controller.java`, `common/exception/*`)**: `AuthController`, `KnowledgeSpaceController`, `DocumentController`, and `ChatController` receive HTTP requests and delegate to services, while `GlobalExceptionHandler` maps `ApiException`, `NotFoundException`, and `ConflictException` into structured error responses
* **Services, Ingestion & Writers (`*Service.java`, `document/ingestion/DocumentIngestionPipeline.java`, `DocumentStatusUpdater.java`, `ChatMessageWriter.java`)**: `AuthService`, `KnowledgeSpaceService`, `DocumentService`, and `ChatService` implement domain logic; `DocumentIngestionPipeline` runs asynchronously under `AsyncConfig` and updates document status via `DocumentStatusUpdater`; `ChatMessageWriter` persists chat messages
* **AI & Web Configuration (`config/SpringAiConfig.java`, `config/WebConfig.java`)**: Centralizes Spring AI configuration and HTTP/web settings[cite: 1]

---

## 9. Frontend Architecture

The frontend (`frontend/src`) is a React + TypeScript single-page application structured into pages, domain components, reusable UI primitives, state management, and API clients[cite: 1].

* **Pages (`src/pages/`)**: `AuthPage.tsx` (with `LoginPage.tsx` and `SignupPage.tsx`), `DashboardPage.tsx`, `SpacePage.tsx`, and `NotFoundPage.tsx`
* **Feature & Layout Components (`src/components/`)**:
  * `layout/`: `AppShell.tsx`, `Sidebar.tsx`
  * `spaces/`: `SpaceCard.tsx`, `CreateSpaceModal.tsx`
  * `documents/`: `DocumentUploader.tsx`, `DocumentList.tsx`, `DocumentStatusBadge.tsx`
  * `chat/`: `ChatWindow.tsx`, `ChatInput.tsx`, `MessageBubble.tsx`, `CitationCard.tsx`
  * `common/` & `ui/`: `EmptyState.tsx`, `Spinner.tsx`, and UI primitives (`avatar.tsx`, `button.tsx`, `card.tsx`, `dialog.tsx`, `dropdown-menu.tsx`, `input.tsx`, `label.tsx`, `scroll-area.tsx`, `separator.tsx`, `skeleton.tsx`, `sonner.tsx`, `textarea.tsx`, `tooltip.tsx`)
* **State & API Layer (`src/store/`, `src/api/`)**: `authStore.ts` tracks client authentication state; `src/api/client.ts` provides shared HTTP client setup used by `auth.ts`, `spaces.ts`, `documents.ts`, and `chat.ts` (tested alongside `chat.test.ts`)[cite: 1]

---

## 10. Database Design

Memento models core application state through JPA entities and Spring Data JPA repositories, alongside vector chunks/embeddings for semantic search[cite: 1].

* **`User` (`UserRepository`)**: Represents an application user account (`id`, `email`, `passwordHash`, `name` inferred from auth/user domain; exact SQL column names and types are **Not verified from manifest**)
* **`KnowledgeSpace` (`KnowledgeSpaceRepository`)**: Represents a user-owned workspace grouping documents and conversations
* **`Document` (`DocumentRepository`)**: Represents an uploaded file within a knowledge space and its ingestion lifecycle status
* **`ChatSession` (`ChatSessionRepository`)**: Represents a conversation thread inside a knowledge space for a user
* **`ChatMessage` (`ChatMessageRepository`)**: Represents individual messages (such as user and assistant turns) and associated citation metadata within a chat session
* **Vector Embeddings / Chunks**: Stored and queried via Spring AI configuration (`SpringAiConfig.java`) for similarity retrieval (**exact table schema and column types are Not verified from manifest**)[cite: 1]

---

## 11. Entity Relationship Overview

```mermaid
erDiagram
    USER ||--o{ KNOWLEDGE_SPACE : "owns (1:N)"
    USER ||--o{ CHAT_SESSION : "starts (1:N)"
    KNOWLEDGE_SPACE ||--o{ DOCUMENT : "contains (1:N)"
    KNOWLEDGE_SPACE ||--o{ CHAT_SESSION : "scopes (1:N)"
    CHAT_SESSION ||--o{ CHAT_MESSAGE : "has (1:N)"
    DOCUMENT |o..o{ VECTOR_EMBEDDINGS : "chunked into (1:N)"

    USER {
        string id_or_key "PK (Not verified from manifest)"
        string email "Unique user identifier"
    }
    KNOWLEDGE_SPACE {
        string id_or_key "PK (Not verified from manifest)"
        string owner_ref "FK to USER (Not verified from manifest)"
    }
    DOCUMENT {
        string id_or_key "PK (Not verified from manifest)"
        string space_ref "FK to KNOWLEDGE_SPACE (Not verified from manifest)"
    }
    CHAT_SESSION {
        string id_or_key "PK (Not verified from manifest)"
        string space_ref "FK to KNOWLEDGE_SPACE (Not verified from manifest)"
        string user_ref "FK to USER (Not verified from manifest)"
    }
    CHAT_MESSAGE {
        string id_or_key "PK (Not verified from manifest)"
        string session_ref "FK to CHAT_SESSION (Not verified from manifest)"
    }
    VECTOR_EMBEDDINGS {
        string id_or_key "PK (Not verified from manifest)"
        string source_ref "Document/space linkage (Not verified from manifest)"
    }
```[cite: 1]

---

## 12. API Documentation

The backend exposes four REST controller classes mapped to frontend API modules[cite: 1]:

| Controller | Frontend Client | Responsibility | Exact HTTP Paths & Payloads |
| :--- | :--- | :--- | :--- |
| `AuthController` | `frontend/src/api/auth.ts` | User registration, sign-in, and JWT token issuance | Not verified from manifest |
| `KnowledgeSpaceController` | `frontend/src/api/spaces.ts` | Creating and retrieving knowledge spaces for the current user | Not verified from manifest |
| `DocumentController` | `frontend/src/api/documents.ts` | Uploading documents, listing space documents, and checking status | Not verified from manifest |
| `ChatController` | `frontend/src/api/chat.ts` | Managing chat sessions/messages and submitting RAG prompts | Not verified from manifest[cite: 1] |

---

## 13. Authentication and Security

* **Token-Based Filtering**: `JwtAuthenticationFilter` intercepts requests according to `SecurityConfig`, validates JWT tokens via `JwtService`, and sets the authenticated user context
* **Current User & Ownership Scoping**: `CurrentUserService` retrieves the active user so services (`KnowledgeSpaceService`, `DocumentService`, `ChatService`) scope operations to the authenticated user
* **Client Auth State**: `authStore.ts` and `src/api/auth.ts` / `src/api/client.ts` manage authentication state and attach credentials on the client
* **Error Handling**: `GlobalExceptionHandler` catches `ApiException`, `NotFoundException`, and `ConflictException` so internal stack traces are not leaked raw to clients[cite: 1]

---

## 14. Application Workflow

1. **Authenticate**: A user registers or logs in via `AuthPage.tsx` (`src/api/auth.ts` -> `AuthController` -> `AuthService` + `JwtService`), storing auth state in `authStore.ts`
2. **Create a Knowledge Space**: On `DashboardPage.tsx`, the user creates a space via `CreateSpaceModal.tsx` (`src/api/spaces.ts` -> `KnowledgeSpaceController` -> `KnowledgeSpaceService` -> `KnowledgeSpaceRepository`) and views it via `SpaceCard.tsx`
3. **Upload & Ingest Documents**: Inside `SpacePage.tsx`, the user uploads a file using `DocumentUploader.tsx` (`src/api/documents.ts` -> `DocumentController` -> `DocumentService`). `DocumentService` persists the `Document` entity and triggers `DocumentIngestionPipeline` asynchronously (`AsyncConfig`), updating status with `DocumentStatusUpdater` while the UI shows items in `DocumentList.tsx` and `DocumentStatusBadge.tsx`
4. **Chat with Citations**: In `ChatWindow.tsx` on `SpacePage.tsx`, the user enters a prompt in `ChatInput.tsx` (`src/api/chat.ts` -> `ChatController` -> `ChatService`). `ChatService` retrieves relevant context/chunks for the space, queries the external AI model via `SpringAiConfig`, persists messages using `ChatMessageWriter`, and renders the response in `MessageBubble.tsx` along with `CitationCard.tsx` items[cite: 1]

---

## 15. Installation and Setup Instructions

> **Note:** Exact dependency versions and script entries inside `backend/pom.xml` and `frontend/package.json` are **Not verified from manifest**; use standard Maven and npm workflows for those project files[cite: 1].

### Prerequisites

* Java JDK and Apache Maven (`backend/pom.xml`)
* Node.js and npm (`frontend/package.json`, `frontend/package-lock.json`)
* Relational database / vector store and external AI API credentials configured for your active environment
* Docker & Docker Compose (optional—only needed if running via `docker-compose.yml` and the `Dockerfile`s)[cite: 1]

### Local Setup Steps

```bash
# 1. Clone the repository and enter the project root
git clone <your-repository-url>
cd Memento-main

# 2. Prepare environment files from examples
cp .env.example .env
cp backend/.env.example backend/.env

# 3. Install frontend dependencies
cd frontend
npm install
cd ..

# 4. Build backend with Maven
cd backend
mvn clean package -DskipTests
cd ..
```[cite: 1]

---

## 16. Environment Variables Configuration

Environment templates and Spring profiles exist at:

* Root `.env.example` and `backend/.env.example`
* Backend configuration files: `backend/src/main/resources/application.yml`, `application-dev.yml`, `application-docker.yml`, and `application-prod.yml`[cite: 1]

> **Security & Verification Note:** Specific environment variable names and values are **Not verified from manifest** (and were not inspected here). Never commit real API keys, database passwords, or JWT signing secrets to `.env` files tracked in Git. Configure your database connection, Spring AI provider API key/endpoint, JWT secret/expiration, and active Spring profile (`dev`, `docker`, or `prod`) in your local/deployment environment[cite: 1].

---

## 17. How to Run the Project

### Option A: Run Backend and Frontend Locally

```bash
# Terminal 1 — Start Spring Boot backend (adjust profile as needed)
cd backend
mvn spring-boot:run -Dspring-boot.run.profiles=dev

# Terminal 2 — Start Vite frontend dev server
cd frontend
npm run dev
```[cite: 1]

### Option B: Run with Docker Compose

```bash
# From Memento-main root
docker compose up --build
```[cite: 1]

### Running Tests

```bash
# Backend tests (e.g., AuthServiceTest, ChatMessageWriterTest)
cd backend
mvn test

# Frontend tests (e.g., src/api/chat.test.ts)
cd frontend
npm test
```[cite: 1]

---

## 18. Screenshots and Demo

> **Note on Google Drive Embedding:** If a browser or GitHub viewer blocks `drive.google.com/uc?export=view` links or a file is not publicly shared, download the images locally into `docs/screenshots/` (for example, `docs/screenshots/screenshot-1.png` through `docs/screenshots/screenshot-5.png`) and update the `src` attributes below to `./docs/screenshots/screenshot-N.png`[cite: 1].

<p align="center">
  <img src="https://drive.google.com/uc?export=view&id=1MEkINTZ2V57qIR_s7McbQiZpm_31fQgb" alt="Memento Screenshot 1 — Application Screen" style="max-width: 100%; height: auto;" />
  <br />
  <em>Figure 1: Memento Application View 1 (verify screen details against the image and update caption if needed)</em>
</p>

<p align="center">
  <img src="https://drive.google.com/uc?export=view&id=1X7yLKylfe9riQ-3pBpungkMIUQzS5qKG" alt="Memento Screenshot 2 — Application Screen" style="max-width: 100%; height: auto;" />
  <br />
  <em>Figure 2: Memento Application View 2 (verify screen details against the image and update caption if needed)</em>
</p>

<p align="center">
  <img src="https://drive.google.com/uc?export=view&id=1YJUvY8CsK-LV4w8pKTr6gn60Ii5GVt33" alt="Memento Screenshot 3 — Application Screen" style="max-width: 100%; height: auto;" />
  <br />
  <em>Figure 3: Memento Application View 3 (verify screen details against the image and update caption if needed)</em>
</p>

<p align="center">
  <img src="https://drive.google.com/uc?export=view&id=1rAnt9UtNaOdy-A1obVhYfDJ8__21bSjv" alt="Memento Screenshot 4 — Application Screen" style="max-width: 100%; height: auto;" />
  <br />
  <em>Figure 4: Memento Application View 4 (verify screen details against the image and update caption if needed)</em>
</p>

<p align="center">
  <img src="https://drive.google.com/uc?export=view&id=1zA8smifKpBzS-AQxRL6hTDk5Twov64ai" alt="Memento Screenshot 5 — Application Screen" style="max-width: 100%; height: auto;" />
  <br />
  <em>Figure 5: Memento Application View 5 (verify screen details against the image and update caption if needed)</em>
</p>

---

## 19. Future Enhancements

The following enhancements are **planned/potential improvements** rather than verified existing features[cite: 1]:

* **Versioned Database Migrations**: Introduce Flyway or Liquibase migrations to manage relational tables and vector index changes reproducibly across environments
* **Resilient Background Job Retries**: Add durable retry/dead-letter handling around `DocumentIngestionPipeline` if large file batches fail transiently
* **Broader Integration & E2E Testing**: Expand beyond `AuthServiceTest`, `ChatMessageWriterTest`, and `chat.test.ts` to cover end-to-end API security, space ownership isolation, and UI workflows
* **Streaming Responses & Observability**: Add streaming chat delivery and structured telemetry/health checks for production monitoring[cite: 1]

---

## 20. Challenges and Technical Implementations

* **Non-Blocking Document Ingestion**: Document parsing and embedding generation can take longer than standard HTTP requests; Memento separates `DocumentIngestionPipeline` via `AsyncConfig` and tracks state updates through `DocumentStatusUpdater`
* **Multi-Tenant / Per-User Data Scoping**: Protecting user spaces, uploaded documents, and chat sessions requires both JWT filter validation (`JwtAuthenticationFilter` + `JwtService`) and user context enforcement (`CurrentUserService` + service/repository ownership checks)
* **Grounded Conversational Persistence**: Chat workflows must retrieve relevant space context, invoke the AI model (`SpringAiConfig`), attach source citations (`CitationCard.tsx`), and persist messages (`ChatMessageWriter`) consistently across sessions[cite: 1]

---

## 21. Author Information

* **Project**: Memento (`Memento-main`, `com.recall`)
* **Author / Maintainer**: Not verified from manifest — add your name, GitHub profile link, LinkedIn, and portfolio details here before publishing[cite: 1]
