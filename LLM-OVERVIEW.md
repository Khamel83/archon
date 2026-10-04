# LLM-OVERVIEW — archon
> Current compressed briefing. Updated 2026-09-27. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
Archon is an AI coding assistant command center and knowledge hub. It exposes custom project knowledge bases, context indexing, and task management to external coding agents via the Model Context Protocol (MCP), a REST/Socket.IO backend service, and a browser-based management UI. The project is tracked as a `homelab.project/v1` service owned by `homelab` under active development (`lifecycle: development`, monitoring in `standby`).

## Machine & Host Ownership
- Production hosting is formally undeclared in local configuration (`homelab.yaml` lists `runtime.production.host: unknown`, `managed_by: unknown`, `unit: archon`).
- Live status probe output was disabled (`JANITOR_RUN_STATUS_PROBE=1` required).
- Operational dispatch endpoints documented in `AGENTS.md` designate `oci-ts` and `macmini-ts` as execution hosts for remote worker CLI commands, and an internal homelab node at `100.112.130.100:8270` for the Argus search API.

## What is actually built
- **Backend Core (`python/`)**:
  - **`archon-server` (FastAPI / Uvicorn)**: Asynchronous REST and Socket.IO service running on port `8181` (`ARCHON_SERVER_PORT`). Exposes health probes (`/`, `/health`, `/api/health`), crawl/task progress tracking via `ProgressTracker` (`src.server.utils.progress`), and integration with Supabase for data persistence and authentication.
  - **`archon-mcp` (Model Context Protocol Service)**: Dedicated MCP server running on port `8051` (`ARCHON_MCP_PORT`). Mounts the host Docker socket (`/var/run/docker.sock`) to manage and inspect tool execution containers.
  - **`archon-agents` (Agent Runner)**: Specialized multi-agent execution service running on port `8052` (`ARCHON_AGENTS_PORT`), disabled by default (`AGENTS_ENABLED=false`) and activated via Compose profile `agents`.
  - **RAG & Search Subsystem**: `RAGService` implementation supporting hybrid retrieval, reranking, and agentic RAG flows querying Supabase (`SUPABASE_URL`, `SUPABASE_SERVICE_KEY`) and OpenAI embedding/completion models (`OPENAI_API_KEY`).
  - **Observability & Configuration**: Integrates Logfire tracing (`LOGFIRE_TOKEN`), runtime settings store (`credential_service`), and configurable logging levels (`LOG_LEVEL`). Dependencies are locked using `uv` (`pyproject.toml`, `uv.lock`).
- **Frontend Management UI (`archon-ui-main/`)**:
  - Single-page application built on Vite, React, and Tailwind CSS.
  - Code hygiene and linting managed via Biome (`biome.json`).
  - Runtime environment configuration supports `ARCHON_UI_PORT`, `VITE_ALLOWED_HOSTS`, and `VITE_SHOW_DEVTOOLS`.
- **Database & Schemas (`migration/`)**:
  - PostgreSQL / Supabase migration definitions (`0.1.0`, `RESET_DB.sql`, `backup_database.sql`, `complete_setup.sql`).
  - Automated migration runners located in `scripts/auto-migrate.sh` and `scripts/run-all-migrations.sh`.
- **Documentation Platform (`docs/`)**:
  - Docusaurus documentation workspace (`docusaurus.config.js`, Babel, static assets) containerized via `docker-compose.docs.yml`.
- **Deployment & Ancillary Utilities**:
  - Environment validator (`check-env.js`) ensuring `.env` integrity prior to execution.
  - Test mock server (`test_backend.py`) for decoupled FastAPI health check verification on port `8181`.
  - Universal Caddy file-serving utility (`serve-solution.py`) bound to port `8888`.
  - Shell harnesses for automation and access setup (`bin/setup-archon.sh`, `bin/dev-gate.sh`, `VAULT_SETUP.sh`).

## Canonical entry points
- **Make Targets (`Makefile`)**:
  - `make dev`: Recommended hybrid development mode (FastAPI backend inside Docker, UI running locally).
  - `make dev-docker`: Starts all application tiers within Docker Compose.
  - `make stop`: Stops running compose containers.
  - `make test` / `make test-be` / `make test-fe`: Runs full, backend (Pytest via `python/tests/`), or frontend test suites.
  - `make lint` / `make lint-be` / `make lint-fe`: Runs project linters across Python and UI stacks.
  - `make install`: Resolves UI node modules (`npm install`) and Python dependencies (`uv sync --group all --group dev`).
  - `make check`: Verifies Node.js 18+, runs `node check-env.js`, and verifies Docker availability.
- **Docker Compose Commands**:
  - `docker compose up -d`: Starts default profile (`archon-server`, `archon-mcp`, `archon-frontend`).
  - `docker compose --profile agents up -d`: Boots the core stack along with `archon-agents`.
  - `docker compose -f docker-compose.docs.yml up -d`: Launches Docusaurus documentation site.
- **Direct Application Execution**:
  - Backend: `uvicorn src.server.main:app --host 0.0.0.0 --port 8181` (inside `python/`).
  - Frontend: `npm run dev` (inside `archon-ui-main/`).
  - Test Server: `python3 test_backend.py`.
  - Solution Server: `python3 serve-solution.py`.
