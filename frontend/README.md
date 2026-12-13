# PaiAgent Frontend

A React 18 and TypeScript interface for building and running AI workflows. Vite provides development/build tooling; ReactFlow renders the editor, Ant Design supplies UI components, and Zustand stores application state.

## Features

- Login and token-refresh handling.
- A workflow canvas, node palette, model configuration, and execution debug drawer.
- SSE updates for workflow and node execution.
- Execution snapshots and resume controls.
- Knowledge-base and MCP tool configuration pages.

The application uses the backend for persistence, authentication, and provider calls. Start the backend before using these flows.

## Run locally

From `frontend/`, with Node.js and npm installed:

```bash
cp .env.example .env.local
npm ci
npm run dev
```

Open the URL printed by Vite, normally **http://localhost:5173**. Sign in with the account configured by the backend's `APP_AUTH_DEFAULT_USERNAME` and `APP_AUTH_DEFAULT_PASSWORD`.

## API configuration

The default configuration is:

```dotenv
VITE_API_BASE_URL=/api
# Optional development proxy override:
# VITE_API_PROXY_TARGET=http://localhost:8084
```

Vite forwards `/api` requests to `http://localhost:8084`. `VITE_API_PROXY_TARGET` changes that development target. `VITE_API_BASE_URL` can also be an absolute backend origin when deployment routing requires it. Production hosting must provide the appropriate API routing; Vite's development proxy is not part of the built assets.

REST calls use the Axios wrapper in `src/utils/request.ts`. The SSE client in `src/api/workflow.ts` builds its URL with `src/config/api.ts` and manages execution events through `EventSource`. Provider secrets belong on the backend, not in `VITE_*` variables.

## Main routes and source layout

| Route / directory | Purpose |
| --- | --- |
| `/login` | Sign-in page |
| `/editor`, `/editor/:id` | Workflow editor |
| `/knowledge` | Knowledge-base management |
| `/mcp-tools` | MCP configuration |
| `src/api/` | Backend API clients |
| `src/components/` | Canvas, node panel, debug drawer, and supporting UI |
| `src/store/` | Authentication, model, and workflow state |
| `src/utils/` | Request, token, provider, and workflow helpers |

## Development checks and build

```bash
npm run lint
npm run build
npm run preview
```

The build runs TypeScript project checks and Vite bundling, producing `dist/`. `preview` serves that build locally. The package does not currently define a test script.

See [backend setup](../backend/README.md) for API configuration and [the application README](../README.md) for the full stack.
