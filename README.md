# PaiAgent

A visual AI workflow application with a React/TypeScript editor and a Java 21 Spring Boot backend. Workflows combine model, condition, skill, knowledge, memory, web, and media nodes, with execution progress streamed to the browser.

## Features

- A ReactFlow canvas, node palette, configurable nodes, and a debug drawer.
- Workflow creation, editing, storage, deletion, and execution.
- DAG parsing with cycle detection and topological ordering, plus a selectable LangGraph4j execution engine.
- Execution records, node snapshots, variable inspection, and resume endpoints.
- Model configuration, progressive skill loading, knowledge-document ingestion/search, and MCP tool configuration.
- JWT access tokens and Redis-backed refresh tokens, with configurable local login credentials.
- Media upload through MinIO and provider-specific image/video integrations.

Provider-backed nodes require their own credentials, supported models, and services. Available executors and routes describe implemented integrations; they do not imply every provider is configured in a new installation.

Agent memory currently uses process-local storage and resets when the backend restarts. Workflow execution snapshots are stored separately in MySQL.

## Architecture

```text
React + ReactFlow + Zustand
          | REST and SSE
          v
Spring Boot controllers -> workflow services -> DAG / LangGraph engines
          |                                  -> node executors and tools
          +-> MySQL: workflows, execution state, configuration, knowledge
          +-> Redis: refresh tokens
          +-> MinIO: media objects
```

| Directory | Contents |
| --- | --- |
| `backend/` | Spring Boot API, execution engines, integrations, and Java tests |
| `frontend/` | Vite application, editor, knowledge/MCP pages, and API clients |
| `docs/` | Usage, execution, and integration notes |

## Run locally

Prerequisites: Java 21 with `JAVA_HOME` set, Node.js/npm, MySQL 8+, and Redis. Configure MinIO for media upload and storage.

From the repository root, initialize a local MySQL database and configure the backend:

```bash
mysql -u root -p < backend/src/main/resources/schema.sql
cp backend/.env.example backend/.env
```

Edit `backend/.env` with your MySQL/Redis settings, a private `JWT_SECRET`, and the local account you want to use. The schema targets a database named `paiagent`; keep `MYSQL_DATABASE` aligned with the database you initialize.

Start the backend:

```bash
cd backend
bash ./mvnw spring-boot:run
```

In another terminal, from the repository root:

```bash
cd frontend
cp .env.example .env.local
npm ci
npm run dev
```

Open **http://localhost:5173** and sign in with `APP_AUTH_DEFAULT_USERNAME` / `APP_AUTH_DEFAULT_PASSWORD` from your backend configuration. The frontend's default `/api` proxy targets **http://localhost:8084**.

## Configuration

| Area | Settings |
| --- | --- |
| Backend port | `SERVER_PORT` |
| MySQL | `MYSQL_HOST`, `MYSQL_PORT`, `MYSQL_DATABASE`, `MYSQL_USERNAME`, `MYSQL_PASSWORD` |
| Redis | `REDIS_HOST`, `REDIS_PORT`, `REDIS_PASSWORD` |
| Authentication | `JWT_SECRET`, `APP_AUTH_DEFAULT_USERNAME`, `APP_AUTH_DEFAULT_PASSWORD` |
| Media storage | `MINIO_ENDPOINT`, `MINIO_ACCESS_KEY`, `MINIO_SECRET_KEY`, `MINIO_PUBLIC_URL` |
| Default OpenAI connection | `OPENAI_API_KEY`; node/global model settings can override connection details |
| Frontend routing | `VITE_API_BASE_URL`, optional `VITE_API_PROXY_TARGET` |

The backend imports `.env` from its working directory or `backend/.env` when launched from the repository root. Keep provider credentials on the backend. Configure the local account explicitly; this snapshot does not expose a registration API.

## API entry points

The OpenAPI UI is at **http://localhost:8084/swagger-ui.html** and its JSON is at `/v3/api-docs`.

| Path group | Purpose |
| --- | --- |
| `/api/auth` | Login, refresh, logout, and current user |
| `/api/workflows` | Workflow CRUD and execution |
| `/api/workflows/{id}/execute/stream` | SSE workflow execution |
| `/api/workflows/{id}/executions/{executionId}` | Snapshots, variables, and resume |
| `/api/node-types`, `/api/skills` | Node definitions and skill discovery |
| `/api/llm-config`, `/api/mcp-tools` | Model and MCP tool configuration |
| `/api/knowledge-bases`, `/api/media/images` | Knowledge operations and image upload |

## Development checks

```bash
# From backend/
bash ./mvnw test
bash ./mvnw clean package

# From frontend/
npm run lint
npm run build
```

Java tests cover parsing, branch routing, execution engines, authentication, knowledge services, and selected provider adapters. The frontend package currently provides lint/build commands without a test script. Backend context or service tests may need configured dependencies; no live-provider or performance result is implied by this guide.

See [backend setup](backend/README.md) and [frontend setup](frontend/README.md) for component-specific commands.
