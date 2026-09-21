# LLM-OVERVIEW — archon
> Current compressed briefing. Updated 2026-09-19. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
Archon is an AI coding assistant command center, task management system, and knowledge base serving as a Model Context Protocol (MCP) server. It combines a FastAPI backend with Socket.IO real-time event streaming and web crawling pipelines, a Vite/React frontend interface, vector RAG search backed by Supabase (PostgreSQL with pgvector) and OpenAI embeddings, and auxiliary Caddy reverse-proxy and AI Vault deployment configurations. It operates within the OneShot/OOS orchestration framework and conforms to the homelab project contract specification.

## Machine & Host Ownership
No multi-host production deployment topology is declared in local configurations; `homelab.yaml` defines the project under schema `homelab.project/v1` with `runtime.production.host: unknown`, `managed_by: unknown`, `unit: archon`, and `monitoring.state: standby`. Container configurations default to `ARCHON_HOST=${HOST:-localhost}`. Global orchestration in `AGENTS.md` references remote dispatch targets (`oci-ts`, `macmini-ts`) and homelab search via Argus (`100.112.130.100:8270`), while the live status probe is disabled (`JANITOR_RUN_STATUS_PROBE=1`).

## What is actually built
- **Backend Application (`python/`)**:
  - FastAPI application (`src/server/main.py`) providing REST endpoints, Socket.IO real-time event streaming, background task tracking, and web crawling.
  - Diagnostic and lightweight mock server (`test_backend.py`) exposing `/`, `/health`, and `/api/health` on port `8181` to verify connectivity without database dependencies.
  - Containerization via `python/Dockerfile.server` exposing default port `8181` (`ARCHON_SERVER_PORT`). Mounts `/var/run/docker.sock` for MCP container management, `./python/src` for hot reload, and `./python/tests` for test execution.
  - Python package and dependency management configured via `uv` (`pyproject.toml`, `uv.lock`), type checking with Pyright (`pyrightconfig.json`), and test execution through Pytest (`pytest.ini`, `python/tests/`).
- **MCP & Multi-Agent Execution (`python/`)**:
  - Dedicated Model Context Protocol server containerized via `python/Dockerfile.mcp` running on port `8051` (`ARCHON_MCP_PORT`).
  - Multi-agent orchestration service containerized via `python/Dockerfile.agents` running on port `8052` (`ARCHON_AGENTS_PORT`), gated under the Docker Compose `agents` profile (`AGENTS_ENABLED`).
- **RAG & Vector Knowledge Engine**:
  - Asynchronous RAG service (`src.server.services.credential_service`, `python/tests/test_rag_strategies.py`) implementing hybrid search, agentic retrieval, reranking algorithms, and OpenAI embeddings (`OPENAI_API_KEY`).
  - Database connectivity managed by `src.server.utils.get_supabase_client` requiring `SUPABASE_URL` and `SUPABASE_SERVICE_KEY`, integrating Supabase PostgreSQL with vector extensions.
  - Granular progress tracking via `src.server.utils.progress.ProgressTracker` supporting operation states (`crawling`), percentage progress metrics, and execution logs.
  - Tracing and telemetry integration configured with Logfire (`LOGFIRE_TOKEN`, `LOG_LEVEL`) and homelab observability sink (`homelab-api:/observations`).
- **Frontend UI (`archon-ui-main/`)**:
  - Single-page application built with React, Vite, and Tailwind CSS (`tailwind.config.js`, `postcss.config.js`).
  - Code analysis, linting, and formatting enforced via Biome (`biome.json`).
  - Containerized via `archon-ui-main/Dockerfile` and configured through runtime environment variables (`ARCHON_UI_PORT`, `VITE_ALLOWED_HOSTS`, `VITE_SHOW_DEVTOOLS`).
- **Documentation Portal (`docs/`)**:
  - Docusaurus documentation website (`docusaurus.config.js`, `sidebars.js`, `babel.config.js`) containerized via `docs/Dockerfile` and orchestrated with `docker-compose.docs.yml` (`ARCHON_DOCS_PORT`).
- **Database Schema & Migrations (`migration/`)**:
  - SQL setup, reset, and backup assets: `migration/0.1.0/`, `RESET_DB.sql`, `backup_database.sql`, and `complete_setup.sql`.
  - Migration runners and automation scripts: `scripts/auto-migrate.sh` and `scripts/run-all-migrations.sh`.
- **Proxy, Vault & Operational Tooling**:
  - Caddy integration and guides (`UNIVERSAL_CADDY_SOLUTION.md`, `CADDY_INSTRUCTIONS_PUBLIC.md`, `serve-solution.py` serving static solution files on port `8888`).
  - AI Vault configuration and static hosting (`vault/index.html`, `VAULT_SETUP.sh`, `VAULT_DEPLOYMENT_COMPLETE.md`, `AI_VAULT_INSTRUCTIONS.md`).
  - Environment validator (`check-env.js`) ensuring presence and security of `.env` configuration.
  - Setup, verification, and module runners: `deploy-archon.sh`, `Makefile`, and `bin/` scripts (`setup-archon.sh`, `setup-1password-service.sh`, `dev-gate.sh`, `claude-start-coding.sh`, `oos-module-runner.sh`, `oos-template-manager.sh`, `oos-update-from-github.sh`).
  - Modular extensions under `modules/` (`ai`, `git`, `python`, `security`, `testing`) and lifecycle scripts under `compositions/` (`full-dev-setup.sh`, `pre-commit.sh`).

## Canonical entry points
- **Docker Compose (Default Stack)**:
  - `docker compose up`: Starts core services (`archon-server` on `8181`, `archon-mcp` on `8051`, `archon-frontend`).
  - `docker compose --profile agents up -d`: Starts core services plus the `archon-agents` service on port `8052`.
  - `docker compose -f docker-compose.docs.yml up`: Starts the Docusaurus documentation server.
- **Makefile Commands**:
  - `make dev`: Runs backend in Docker and frontend locally.
  - `make dev-docker`: Runs entire application stack in Docker containers.
  - `make stop`: Halts all active containers.
  - `make install`: Runs `npm install` in `archon-ui-main/` and `uv sync --group all --group dev` in `python/`.
  - `make check`: Validates Node.js (18+), executes `node check-env.js`, and verifies Docker availability.
  - `make test`: Runs full test suite (`make test-fe` for frontend, `make test-be` for backend via Pytest).
  - `make lint`: Runs linters across codebase (`make lint-fe` via Biome, `make lint-be` via Pyright).
  - `make clean`: Removes containers, dangling networks, and volumes.
- **Direct Application Run**:
  - `python3 python/src/server/main.py`: Launches FastAPI and Socket.IO backend service.
  - `python3 test_backend.py`: Runs mock health check API on port `8181`.
  - `python3 serve-solution.py`: Serves Caddy solution files over HTTP on port `8888`.
  - `npm run dev` (in `archon-ui-main/`): Starts local Vite development server.
- **Database & Deployment Scripts**:
  - `./scripts/run-all-migrations.sh`: Executes all SQL database migration files.
  - `./scripts/auto-migrate.sh`: Runs automated schema updates against Supabase.
  - `./deploy-archon.sh`: Runs standalone deployment routine.
  - `node check-env.js`: Validates `.env` presence and path security.
