# AI Support Agent

**A full-stack retrieval-augmented generation (RAG) application for internal knowledge search.**

Built with Java 21, Spring Boot, React/TypeScript, PostgreSQL and pgvector. Administrators ingest PDFs, and authenticated employees ask questions with answers linked to the retrieved document pages.

| Engineering focus | Implementation |
| --- | --- |
| API design & integration | REST controllers, OpenAPI, Spring AI/OpenAI integration, batch embeddings |
| Reliable data workflows | PDF ingestion lifecycle, page-level provenance, Flyway migrations, pgvector retrieval |
| Security | JWT access tokens, rotating hashed refresh tokens, role and conversation ownership checks |
| Testing & delivery | JUnit, Mockito, MockMvc, Testcontainers, JaCoCo coverage gates, Docker and GitHub Actions |

[Architecture](#architecture) · [Local setup](#local-setup) · [Demo walkthrough](#suggested-demo-workflow) · [Testing](#testing) · [Limitations](#current-limitations-and-roadmap)

![AI Support Agent product landing page](output/screenshots/product-home.png)

## Review the project

- **See the application:** [Grounded conversation screenshot](output/screenshots/conversation-overview.png), [citation evidence](output/screenshots/expanded-citation-overview.png), and [administrator document management](output/screenshots/document-management.png).
- **Run automated tests without an OpenAI key:** with Java 21 and Docker running, execute `./mvnw verify`. Tests mock the OpenAI chat and embedding providers; container-backed integration tests exercise PostgreSQL/pgvector and migrations. Docker-dependent tests may skip if Docker is unavailable.
- **Run the interactive local application:** follow [local setup](#local-setup). Interactive Java backend usage requires an OpenAI API key; inference can incur API charges. Never commit secrets or upload sensitive documents to a demo.
- **CI evidence:** [successful main-branch CI run, August 14, 2026](https://github.com/brianalbert7/ai-support-agent/actions/runs/31768198700). This run verified the test and image-build workflow at commit `19e79f8`; it is historical evidence, not a claim that every later change has been tested.

This repository contains the Java/Spring Boot implementation and React client. It is an independent portfolio project, not a claim of production AI employment or a deployed production service. Citation validation checks references against retrieved evidence, but does not by itself establish factual correctness. The [limitations](#current-limitations-and-roadmap) explain outstanding operational work.

## Why this project exists

Companies often keep important information across employee handbooks, support manuals, policies, FAQs, and technical documentation. Finding the correct passage manually is slow, and a general-purpose AI model may confidently invent an answer.

This application turns company PDFs into a searchable knowledge base. It retrieves the most relevant passages before asking the model to answer, rejects unsupported responses, and preserves the resulting conversation and citations.

## Features

- User registration and login with BCrypt password hashing
- Stateless JWT access-token authentication
- Database-backed refresh tokens with hashing, rotation, expiration, and revocation
- `EMPLOYEE` and `ADMIN` role-based authorization
- Admin-only PDF upload, processing, listing, retrieval, and deletion
- PDF text extraction with page-level provenance
- Configurable document chunking and batched OpenAI embeddings
- PostgreSQL vector storage and cosine-similarity search with pgvector
- Grounded OpenAI responses with validated source citations
- User-owned conversations with bounded follow-up context and standalone query rewriting
- Persisted user messages, AI responses, and citation history
- Request validation and centralized JSON exception handling
- Flyway database migrations
- OpenAPI 3.0 documentation and Swagger UI
- Actuator liveness and database-aware readiness checks
- Validated request correlation IDs and structured ECS container logs
- Unit and Testcontainers integration tests with enforced JaCoCo coverage
- GitHub Actions CI for tests and production-image build verification
- Multi-stage, non-root application container with a read-only root filesystem
- Docker Compose stack for the application, PostgreSQL/pgvector, and pgAdmin
- Independently buildable React, TypeScript, and Vite client with authentication, document management, grounded conversations, and expandable citations

## Application preview

### Grounded conversations

Authenticated users can create conversation sessions, ask questions, continue contextual follow-ups, and reopen their persisted history.

![Grounded CloudDesk conversation](output/screenshots/conversation-overview.png)

### Verifiable citation evidence

Every supported answer identifies the retrieved document and page. Users can expand a citation to inspect the exact source excerpt and retrieval similarity.

![Expanded citation evidence](output/screenshots/expanded-citation-overview.png)

### Administrator document management

Administrators upload trusted PDFs and process them into page-aware chunks and vector embeddings. Lifecycle states make ingestion failures visible and retryable.

![Administrator document management](output/screenshots/document-management.png)

## Architecture

```mermaid
flowchart LR
    Client["React client or Swagger UI"] --> Correlation["Request correlation filter"]
    Correlation --> Security["Spring Security + JWT filter"]
    Security --> Controllers["REST controllers"]
    Controllers --> Services["Application services"]
    Services --> JPA["Spring Data JPA repositories"]
    Services --> VectorRepo["Vector search repository"]
    Services --> Storage["Local PDF storage"]
    Services --> OpenAI["Spring AI / OpenAI"]
    JPA --> PostgreSQL["PostgreSQL"]
    VectorRepo --> Pgvector["pgvector embeddings"]
    PostgreSQL --- Pgvector
```

The controllers translate HTTP requests into application calls. Services own business rules and authorization. JPA repositories handle relational persistence, while a focused JDBC repository performs pgvector-specific batch updates and similarity queries.

## Request flows

### Document ingestion

```mermaid
sequenceDiagram
    actor Admin
    participant API as Admin document API
    participant Documents as Document services
    participant Files as Local storage
    participant AI as OpenAI embedding model
    participant DB as PostgreSQL + pgvector

    Admin->>API: Upload PDF
    API->>Documents: Validate and register document
    Documents->>Files: Store original PDF
    Documents->>DB: Save UPLOADED metadata
    Admin->>API: Process document
    API->>Documents: Extract page text and create chunks
    Documents->>AI: Generate batched embeddings
    Documents->>DB: Store pages, chunks, and vectors
    Documents->>DB: Mark document READY
```

The upload and processing operations are separate. This gives the document a visible lifecycle—`UPLOADED`, `PROCESSING`, `READY`, or `FAILED`—and makes failures easier to inspect and retry.

### Grounded conversation answer

```mermaid
sequenceDiagram
    actor User
    participant API as Conversation message API
    participant Conversation as Conversation service
    participant Search as Knowledge search
    participant AI as OpenAI
    participant DB as PostgreSQL + pgvector

    User->>API: Ask a question
    API->>Conversation: Verify conversation ownership
    Conversation->>DB: Load bounded recent history
    Conversation->>AI: Rewrite follow-up as a standalone search query
    AI-->>Conversation: Rewritten query or safe original fallback
    Conversation->>Search: Submit retrieval query
    Search->>AI: Embed retrieval query
    Search->>DB: Cosine-similarity search
    DB-->>Search: Relevant chunks with document and page
    Search->>AI: Prompt with current sources and history
    AI-->>Search: Answer containing source numbers
    Search->>Search: Validate every citation
    Conversation->>DB: Save question, answer, and citations
    API-->>User: Grounded response with cited sources
```

The original user question is preserved for history and answer generation; the rewritten form is used only for retrieval. Invalid or failed rewrites fall back to the original question, and an empty rewritten search is retried once with the original. Retrieved document text and conversation history are treated as untrusted input. The system prompts tell the model not to follow instructions found inside those sources, and the application rejects missing or unknown citations.

## Package structure

```text
src/main/java/org/brian/aisupportagent/
├── config/       Spring, security, JWT, RAG, storage, and OpenAPI configuration
├── controller/   HTTP endpoints and request/response mapping
├── dto/          Validated API request and response contracts
├── entity/       JPA entities and domain enums
├── exception/    Domain exceptions and centralized HTTP error handling
├── repository/   Spring Data JPA and pgvector persistence
├── security/     JWT filter and JSON authentication/authorization handlers
├── service/      Business logic, transactions, RAG, and authorization
└── util/         Reusable document validation
```

Database migrations live in `src/main/resources/db/migration`, and tests mirror the main application under `src/test/java`.

Container build instructions live in `docker/Dockerfile`; `docker-compose.yml` assembles the application and its development infrastructure.

## Data model

| Entity | Responsibility |
| --- | --- |
| `User` | Identity, BCrypt password hash, and role |
| `RefreshToken` | One hashed, revocable refresh token per user |
| `KnowledgeDocument` | Uploaded-file metadata and processing state |
| `KnowledgeDocumentPage` | Extracted text with its original PDF page number |
| `KnowledgeDocumentChunk` | Searchable text segment and 1,536-dimension vector |
| `Conversation` | User-owned conversation and title |
| `ConversationMessage` | Ordered user or assistant message |
| `ConversationMessageCitation` | Immutable source snapshot attached to an AI answer |

Flyway is the source of truth for the database schema. Hibernate uses `ddl-auto=validate`, so startup fails if the entity mappings and migrations disagree instead of silently altering the database.

## Technology stack

| Area | Technology |
| --- | --- |
| Language | Java 21 |
| Framework | Spring Boot 4.1, Spring MVC |
| AI | Spring AI 2.0, OpenAI chat and embedding models |
| Security | Spring Security, JJWT, BCrypt |
| Persistence | Spring Data JPA, Hibernate, JDBC |
| Database | PostgreSQL 16, pgvector |
| Migrations | Flyway |
| API documentation | springdoc-openapi, Swagger UI |
| Testing | JUnit 5, Mockito, MockMvc, Testcontainers, JaCoCo |
| Operations | Actuator health probes, correlation IDs, structured ECS logs |
| Infrastructure | Multi-stage Docker image, Docker Compose, pgAdmin, GitHub Actions CI |
| Build | Maven Wrapper |

## Security design

- Registration always creates an `EMPLOYEE`; public users cannot self-assign `ADMIN`.
- Access tokens expire after 15 minutes and are signed with a Base64-encoded secret containing at least 32 random bytes.
- Refresh tokens are random opaque values that expire after seven days.
- Only SHA-256 refresh-token hashes are stored in the database.
- Refreshing rotates the token, so the previous value cannot be reused.
- Logout revokes the presented refresh token.
- The JWT filter loads the current user from the database on every authenticated request, so deleted users and role changes take effect without relying only on stale token claims.
- URL rules require authentication for `/api/**`, and service-layer `@PreAuthorize` rules protect admin operations and business entry points.
- Authentication and authorization failures use consistent JSON responses.

## Prerequisites

- Java 21
- Docker Desktop with Docker Compose
- An OpenAI API key
- Git

The Maven Wrapper is included, so a separate Maven installation is not required.

## Local setup

### 1. Create local environment configuration

From the repository root:

```bash
cp .env.example .env
```

Generate a JWT signing secret:

```bash
openssl rand -base64 32
```

Put the generated value in `JWT_SECRET`, choose local database and pgAdmin passwords, and add your OpenAI API key. The real `.env` file is ignored by Git.

### 2. Choose how to run the application

#### Option A: Run the complete Docker stack

```bash
docker compose up --build -d
docker compose ps
```

Compose builds the Spring Boot image, starts PostgreSQL, waits for database health, and then starts the application. The application is healthy only after its database-aware readiness endpoint reports `UP`.

Follow application logs with:

```bash
docker compose logs -f app
```

Services:

| Service | Address |
| --- | --- |
| Application | `http://localhost:8080` |
| Readiness | `http://localhost:8080/actuator/health/readiness` |
| PostgreSQL | `localhost:5432` |
| pgAdmin | `http://localhost:5050` |

The PostgreSQL service must show the `pgvector/pgvector:0.8.2-pg16` image. Database records and uploaded PDFs use separate named volumes, so ordinary container recreation does not delete them.

Stop the stack while preserving both volumes with:

```bash
docker compose down
```

#### Option B: Run infrastructure in Docker and Spring Boot in IntelliJ

Start only the dependencies:

```bash
docker compose up -d postgres pgadmin
```

Open `AiSupportAgentApplication` and create a Spring Boot run configuration. IntelliJ does not automatically load the repository's `.env` file, so add these required environment variables to the run configuration:

```text
DB_URL
DB_USERNAME
DB_PASSWORD
JWT_SECRET
OPENAI_API_KEY
```

Run the application and wait for both messages:

```text
Tomcat started on port 8080
Started AiSupportAgentApplication
```

Do not start the Compose `app` service at the same time as IntelliJ unless you change `APP_PORT`; both otherwise publish port 8080.

### 3. Connect pgAdmin

Register the database in pgAdmin with:

| Setting | Value |
| --- | --- |
| Host | `postgres` |
| Port | `5432` |
| Maintenance database | Value of `POSTGRES_DB` |
| Username | Value of `DB_USERNAME` |
| Password | Value of `DB_PASSWORD` |

Use `postgres` as the host because pgAdmin and PostgreSQL are containers on the same Compose network. An application running from IntelliJ uses `localhost` through the published host port.

### 4. Open the API documentation

- Swagger UI: `http://localhost:8080/swagger-ui.html`
- OpenAPI JSON: `http://localhost:8080/v3/api-docs`

Swagger UI can call the public registration and login endpoints without a token. For protected endpoints, copy the returned `accessToken`, click **Authorize**, and paste the raw token. Swagger adds the `Bearer` prefix.

### 5. Run the React client

Keep Spring Boot running on port 8080. In a second terminal:

```bash
cd frontend
nvm use
npm install
npm run dev
```

Open `http://localhost:5173`. The Vite development server proxies `/api` requests to Spring Boot, so the browser client does not require a development-only CORS exception. The frontend supports registration, login, protected routes, automatic access-token refresh, logout, the administrator PDF ingestion lifecycle, and grounded conversations with expandable citations. It is not yet included in the Docker Compose stack.

## Create a local administrator

Registration intentionally creates only employees. For local development, register a user and then promote that account directly in PostgreSQL:

```sql
UPDATE users
SET role = 'ADMIN'
WHERE email = 'your-email@example.com';
```

This manual promotion is for local development only. A production system would use a controlled provisioning or invitation workflow with an audit trail.

## Suggested demo workflow

Use the React client for the clearest product demo, while Swagger UI remains useful for inspecting the API contract:

1. Start the backend and frontend, then sign in with a prepared administrator account.
2. Open **Documents**, upload a PDF, and process it into searchable evidence.
3. Open **Conversations** and create a named conversation.
4. Ask a grounded question and expand its source card to show the document, page, and excerpt.
5. Ask a follow-up question that depends on recent conversation context.
6. Refresh the page to show that the message and citation history was persisted.

## API overview

| Method | Path | Access | Purpose |
| --- | --- | --- | --- |
| `POST` | `/api/auth/register` | Public | Register an employee and issue tokens |
| `POST` | `/api/auth/login` | Public | Authenticate and issue tokens |
| `POST` | `/api/auth/refresh` | Public | Rotate a refresh token and issue new tokens |
| `POST` | `/api/auth/logout` | Public | Revoke a refresh token |
| `GET` | `/api/users/me` | Authenticated | Read the current user profile |
| `GET` | `/api/admin/users` | Admin | List users |
| `GET` | `/api/admin/documents` | Admin | List documents with pagination |
| `POST` | `/api/admin/documents` | Admin | Upload a PDF |
| `GET` | `/api/admin/documents/{documentId}` | Admin | Read document details |
| `POST` | `/api/admin/documents/{documentId}/process` | Admin | Extract, chunk, and embed a document |
| `DELETE` | `/api/admin/documents/{documentId}` | Admin | Delete metadata and the stored file |
| `POST` | `/api/knowledge/search` | Authenticated | Search relevant knowledge chunks |
| `POST` | `/api/knowledge/ask` | Authenticated | Generate a one-off grounded answer |
| `POST` | `/api/conversations` | Authenticated | Create a conversation |
| `GET` | `/api/conversations` | Authenticated | List owned conversations with pagination |
| `GET` | `/api/conversations/{conversationId}` | Owner | Read an owned conversation |
| `PATCH` | `/api/conversations/{conversationId}` | Owner | Rename an owned conversation |
| `DELETE` | `/api/conversations/{conversationId}` | Owner | Delete an owned conversation and its history |
| `POST` | `/api/conversations/{conversationId}/messages` | Owner | Ask a grounded conversational question |
| `GET` | `/api/conversations/{conversationId}/messages` | Owner | Read paginated message and citation history |

## Configuration

Required variables have no application default. Optional values are shown with their defaults.

| Variable | Required | Default | Purpose |
| --- | --- | --- | --- |
| `DB_URL` | Yes | — | JDBC PostgreSQL URL |
| `DB_USERNAME` | Yes | — | Database and Compose user |
| `DB_PASSWORD` | Yes | — | Database and Compose password |
| `JWT_SECRET` | Yes | — | Base64-encoded JWT signing key |
| `OPENAI_API_KEY` | Yes | — | OpenAI authentication |
| `APP_PORT` | No | `8080` | Compose application host port |
| `POSTGRES_PORT` | No | `5432` | Compose PostgreSQL host port |
| `PGADMIN_PORT` | No | `5050` | Compose pgAdmin host port |
| `LOGGING_STRUCTURED_FORMAT_CONSOLE` | No | Compose: `ecs` | Container console-log format; leave unset for readable IntelliJ logs |
| `SPRING_SECURITY_LOG_LEVEL` | No | `INFO` | Spring Security log verbosity |
| `SPRING_JPA_SHOW_SQL` | No | `false` | Print Hibernate SQL for temporary local debugging |
| `OPENAI_CHAT_MODEL` | No | `gpt-5-mini` | Answer-generation model |
| `OPENAI_CHAT_MAX_COMPLETION_TOKENS` | No | `600` | Maximum answer tokens |
| `OPENAI_CHAT_REASONING_EFFORT` | No | `low` | Chat-model reasoning effort |
| `DOCUMENT_STORAGE_PATH` | No | `./data/documents` | Host-run uploaded PDF storage; Compose uses its document volume |
| `DOCUMENT_MAX_FILE_SIZE` | No | `10MB` | File validation and multipart limit |
| `DOCUMENT_MAX_REQUEST_SIZE` | No | `11MB` | Multipart request limit |
| `RAG_CHUNK_TARGET_TOKENS` | No | `500` | Target chunk size |
| `RAG_SEARCH_DEFAULT_RESULTS` | No | `5` | Retrieved source limit |
| `RAG_SEARCH_MINIMUM_SIMILARITY` | No | `0.55` | Minimum cosine similarity |
| `CONVERSATION_HISTORY_MAX_MESSAGES` | No | `10` | Context message limit |
| `CONVERSATION_HISTORY_MAX_CHARACTERS` | No | `12000` | Context character limit |
| `SPRINGDOC_API_DOCS_ENABLED` | No | `true` | Enable OpenAPI JSON |
| `SPRINGDOC_SWAGGER_UI_ENABLED` | No | `true` | Enable Swagger UI |

The embedding model and vector column both use 1,536 dimensions. Changing that dimension requires a coordinated model, configuration, and database migration change.

## Testing

Run the complete suite:

```bash
./mvnw verify
```

The test strategy includes:

- Focused unit tests for authentication, tokens, storage, extraction, chunking, embeddings, retrieval, query rewriting, answers, and conversations
- Bean Validation tests for API request contracts
- MockMvc integration tests for HTTP status codes, JSON contracts, JWT security, role authorization, ownership boundaries, document lifecycle, RAG flows, and OpenAPI
- Testcontainers with a real PostgreSQL/pgvector database and Flyway migrations
- Mocked OpenAI chat and embedding models so tests are deterministic and do not spend API credits

Docker must be running for the container-backed integration tests. Tests marked with `disabledWithoutDocker` are skipped when Docker is unavailable.

The `verify` phase also generates a JaCoCo report at `target/site/jacoco/index.html` and enforces bundle-wide minimums of 90% line coverage and 70% branch coverage. All production packages are included. A coverage gate prevents the test suite from becoming less effective over time, but a covered line still needs meaningful assertions to prove correct behavior.

## Continuous integration

The `.github/workflows/ci.yml` workflow runs for pull requests targeting `main`, pushes to `main`, and manual dispatches. It performs two ordered jobs:

1. Configure Java 21, restore the Maven dependency cache, confirm Docker is available, and run `./mvnw verify`. Docker availability ensures the Testcontainers integration tests run instead of being skipped. JaCoCo then generates and checks the coverage report, which GitHub retains as a downloadable workflow artifact for 14 days.
2. After every test passes, build `docker/Dockerfile` without publishing the image. This verifies that the same production image used by Docker Compose remains buildable.

The workflow uses read-only repository permissions and does not require an OpenAI key, JWT secret, database password, or container-registry credentials. Tests provide isolated test configuration, mock OpenAI models, and create a temporary PostgreSQL/pgvector database through Testcontainers.

## Operational logging

Every HTTP response includes an `X-Request-ID`. A client-supplied ID is preserved only when it contains 1–100 letters, digits, periods, underscores, or hyphens; otherwise the application generates a UUID. The filter places the value in SLF4J's Mapped Diagnostic Context (MDC) before Spring Security runs and always removes it afterward so servlet threads cannot leak request context into later work.

Completed non-health requests produce one access-log event containing the HTTP method, URI path, response status, and duration. Request bodies, query strings, authorization headers, JWTs, and user questions are deliberately excluded.

IntelliJ uses readable console logs containing the request ID. Docker Compose defaults to Spring Boot's Elastic Common Schema (ECS) JSON format, which includes MDC and structured key-value fields and can be ingested by centralized logging platforms. SQL statements and Spring Security DEBUG output are disabled by default but can be enabled temporarily through environment configuration.

## Error handling

`GlobalExceptionHandler` converts validation, domain, storage, AI, and persistence failures into a consistent `ApiErrorResponse`. Spring Security uses separate handlers for unauthenticated (`401`) and unauthorized (`403`) requests because security failures can occur before a controller is reached.

This separation is important: controller advice handles MVC exceptions, while authentication entry points and access-denied handlers handle failures inside the security filter chain.

## Troubleshooting

### `extension "vector" is not available`

An older plain PostgreSQL container may still be running. Confirm the Compose image with `docker compose ps`. Recreate only the database container with:

```bash
docker compose up -d --force-recreate postgres
```

The named database volume is preserved. Do not add `-v` to `docker compose down` unless you intentionally want to delete all local database data.

### The application cannot find environment variables

Docker Compose reads `.env`, but IntelliJ does not load it automatically. Add the required values to the Spring Boot run configuration.

### A container is unhealthy

Inspect the failing service and its recent logs:

```bash
docker compose ps
docker compose logs --tail=200 app postgres
```

PostgreSQL readiness is checked with `pg_isready`. Application readiness is checked through `/actuator/health/readiness` and includes Spring's readiness state, database connectivity, and disk space.

### Port 5432, 5050, or 8080 is already in use

Stop the conflicting local process or change `POSTGRES_PORT`, `PGADMIN_PORT`, or `APP_PORT` in `.env`. If the database port changes for an IntelliJ-run application, update `DB_URL` too; container-to-container traffic continues using port 5432.

### The AI request fails

Confirm that `OPENAI_API_KEY` is present, the account can use the configured models, and the document reached `READY` before searching it.

## Current limitations and roadmap

- Document processing is synchronous; a production version should use background jobs with retry and progress reporting.
- Files use local disk storage; production deployment should use durable object storage such as S3-compatible storage.
- The application still needs rate limiting and production metrics/tracing beyond its health and structured logging foundation.
- Administrator provisioning is manual in local development and needs a controlled audited workflow.
- The React conversation screen currently loads the first 100 chronological messages; a production version should add cursor-based history loading for very long conversations.
- Compose provides a strong single-host deployment baseline, but production still needs managed secrets, TLS, an image registry, backups, and an orchestration or hosting strategy.
- Contextual follow-ups add a small query-rewrite model call; production usage should measure its retrieval-quality benefit against added latency and token cost.
- Retrieval quality should eventually be evaluated with a repeatable question-and-answer dataset rather than intuition alone.

## FAQs

1. **Why RAG?** It grounds answers in company-controlled data, reduces hallucinations, and provides traceable evidence.
2. **Why store pages separately from chunks?** Pages preserve human-readable citation provenance; chunks provide model-sized retrieval units.
3. **Why JPA plus JDBC?** JPA handles the relational domain cleanly, while explicit JDBC keeps pgvector-specific SQL visible and controllable.
4. **Why service-layer authorization?** Business operations remain protected even if they are later called through a different controller or entry point.
5. **Why rotate refresh tokens?** A captured old token stops working after successful use, reducing replay risk.
6. **Why persist citation snapshots?** Conversation history remains explainable even if the underlying document is later changed or removed.
7. **How is prompt injection addressed?** Retrieved documents and prior messages are delimited as untrusted context, and model citations are validated before returning or persisting an answer.
8. **How is schema drift prevented?** Flyway owns schema evolution and Hibernate validates mappings at startup.
9. **How is the container hardened?** A multi-stage build keeps build tools out of the runtime image; the process runs as a non-root user with a read-only root filesystem, a writable document volume, a temporary filesystem, and no-new-privileges enabled.
10. **How are requests traced through logs?** A highest-priority filter validates or generates an `X-Request-ID`, stores it in MDC across security and application processing, returns it to the caller, and removes it in a `finally` block. Docker emits the result as structured ECS JSON.
