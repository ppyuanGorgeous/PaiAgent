# PaiAgent Backend

Java 21 and Spring Boot APIs for workflow storage and execution, authentication, model/tool configuration, knowledge operations, and media upload.

## Structure

- `controller/`: REST endpoints and SSE workflow events.
- `engine/dag/`, `engine/langgraph/`: workflow execution engines.
- `engine/executor/`, `engine/agent/`, `engine/skill/`: nodes, agent tools, and skill loading.
- `service/`, `mapper/`, `entity/`: application logic and MyBatis-Plus persistence.
- `src/main/resources/schema.sql`: MySQL schema and node definitions.

MySQL stores workflow and execution data. Redis holds refresh tokens. Agent memory currently uses process-local storage and resets on restart. MinIO serves media storage, while provider clients handle configured model and media requests.

## Setup and start

Use Java 21 and set `JAVA_HOME` to that JDK; the Maven configuration uses it for compilation and tests. Run the following from `backend/`, with MySQL and Redis available:

```bash
mysql -u root -p < src/main/resources/schema.sql
cp .env.example .env
```

Set the MySQL password, Redis connection, private JWT secret, and local login credentials in `.env`. The schema initializes `paiagent`; configure `MYSQL_DATABASE` consistently. Configure MinIO before using media endpoints.

```bash
bash ./mvnw spring-boot:run
```

Default API port: **8084**. Configuration is in [application.yml](src/main/resources/application.yml), which imports local `.env` files.

## Configuration

| Variables | Purpose |
| --- | --- |
| `SERVER_PORT` | HTTP port |
| `MYSQL_HOST`, `MYSQL_PORT`, `MYSQL_DATABASE`, `MYSQL_USERNAME`, `MYSQL_PASSWORD` | MySQL connection |
| `REDIS_HOST`, `REDIS_PORT`, `REDIS_PASSWORD` | Redis connection |
| `JWT_SECRET` | Access-token signing key |
| `APP_AUTH_DEFAULT_USERNAME`, `APP_AUTH_DEFAULT_PASSWORD` | Configured local login account |
| `MINIO_ENDPOINT`, `MINIO_ACCESS_KEY`, `MINIO_SECRET_KEY`, `MINIO_PUBLIC_URL` | Media storage and public object URL |
| `OPENAI_API_KEY` | Optional default provider credential |

Model and node configurations select the credentials and endpoints required by each integration. Login uses the configured local account; a registration endpoint is not present.

## API overview

| Route | Behavior |
| --- | --- |
| `POST /api/auth/login`, `POST /api/auth/refresh` | Issue or refresh tokens |
| `POST /api/auth/logout`, `GET /api/auth/current` | Revoke a refresh token or inspect the current user |
| `/api/workflows` | List, create, update, and delete workflows |
| `POST /api/workflows/{id}/execute` | Execute a stored workflow |
| `GET /api/workflows/{id}/execute/stream` | Stream execution events over SSE |
| `/api/workflows/{id}/executions/{executionId}` | Snapshot, variable, and resume operations |
| `/api/node-types`, `/api/skills` | Node and skill discovery |
| `/api/llm-config`, `/api/mcp-tools` | Integration configuration |
| `/api/knowledge-bases`, `/api/media/images` | Knowledge and media operations |

Use **http://localhost:8084/swagger-ui.html** or `/v3/api-docs` for method schemas and details. Protected API calls use a JWT bearer token; the browser SSE client uses the stream route's supported token parameter.

## Build and test

```bash
bash ./mvnw test
bash ./mvnw clean package
```

Tests include workflow parsing/routing, engine behavior, authentication, knowledge services, and selected provider clients. Context/service tests can require local dependencies. Live integrations require configured services and credentials.

See [the application README](../README.md) for the frontend and overall architecture.
