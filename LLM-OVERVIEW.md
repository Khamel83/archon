# LLM-OVERVIEW — archon
> Current compressed briefing. Updated 2026-10-04. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is

Archon is an **MCP (Model Context Protocol) server and command center for AI coding assistants**. It provides knowledge management, context management, and task management through a FastAPI backend, a React frontend, and an MCP server interface. The repo also embeds the **ONE_SHOT v14 orchestration framework** (`AGENTS.md`) — a multi-model dispatch system that routes tasks to AI workers (claude_code, codex, gemini_cli, glm_claude) via a routing table and dispatch protocol.

The project is in **beta** per README. It is registered in a homelab fleet (`homelab.yaml`) as a service with `lifecycle: development` and `monitoring: standby`.

## Machine & Host Ownership

No specific production host is declared. `homelab.yaml` lists `runtime.production.host: unknown` and `managed_by: unknown`. The status probe is disabled (`JANITOR_RUN_STATUS_PROBE` not set). AGENTS.md references SSH dispatch examples (`oci-ts`, `macmini-ts`) but these are generic illustrations, not repo-defined targets. No multi-host information is available in local evidence.

## What is actually built

### Backend — Python/FastAPI (`python/`)

- **Server** (`python/src/server/`): FastAPI app with Socket.IO for real-time communication, web crawling, RAG (Retrieval-Augmented Generation) services, credential management, and progress tracking. Entry: `src/server/main.py` (imported by tests as `from src.server.main import app`).
- **MCP Server** (`python/Dockerfile.mcp`): Exposes Archon as an MCP server on port 8051.
- **Agents** (`python/Dockerfile.agents`): Opt-in agent service on port 8052, started only with `--profile agents`.
- **RAG subsystem**: `RAGService` with hybrid search, agentic RAG, reranking (tested in `python/tests/test_rag_strategies.py`). Async-only architecture.
- **Credential service** (`src/server/services/credential_service.py`): Manages API keys and settings, cached, with database-backed storage via Supabase.
- **Progress tracking** (`src/server/utils/progress.py`): `ProgressTracker` class with in-memory `_progress_states` dict, exposed via Progress API endpoints.
- **Service discovery**: Docker Compose mode with port-based inter-service communication (server 8181, MCP 8051, agents 8052).
- **Database**: Supabase (PostgreSQL). Migrations in `migration/` (0.1.0, RESET_DB.sql, backup_database.sql, complete_setup.sql). Tests mock Supabase client creation (`src.server.utils.get_supabase_client`).
- **Dependencies**: `pyproject.toml` + `uv.lock` (uv package manager). Test config: `pytest.ini`, `pyrightconfig.json`.

### Frontend — React/Vite (`archon-ui-main/`)

- Vite + React + Tailwind CSS + Biome (linter/formatter).
- `package.json`, `biome.json`, `tailwind.config.js`, `postcss.config.js`.
- Served on `ARCHON_UI_PORT` (default 3000 per env vars).
- Dockerfile for containerized deployment.

### Documentation (`docs/`)

- Docusaurus site (`docusaurus.config.js`, `babel.config.js`, `sidebars.js`).
- Own Dockerfile for containerized docs serving on `ARCHON_DOCS_PORT`.

### Modules (`modules/`)

- Five module directories: `ai/`, `git/`, `python/`, `security/`, `testing/`. These are OOS (One Shot) integration modules, not Archon core services.

### Vault (`vault/`)

- `index.html` — web interface for the AI vault (referenced in commit `535fbba` as "vault web interface and security configuration").

### Deployment & Operations

- **Docker Compose** (`docker-compose.yml`): Four services — `archon-server` (FastAPI + Socket.IO + crawling), `archon-mcp`, `archon-frontend`, `archon-agents` (opt-in). Default profile starts server + MCP + frontend. Agents require `--profile agents`. Docker socket mounted for MCP container control. Source code mounted for hot reload.
- **Docker Compose Docs** (`docker-compose.docs.yml`): Separate compose for documentation site.
- **Makefile**: Targets `dev`, `dev-docker`, `stop`, `test`, `test-fe`, `test-be`, `lint`, `lint-fe`, `lint-be`, `clean`, `install`, `check`. Uses `docker compose` plugin with fallback to `docker-compose`.
- **Shell scripts**: `deploy-archon.sh`, `LOGIN.sh`, `SIMPLE_WORKING_BACKUP.sh`, `create-public-repo.sh`, `serve-solution.py` (port 8888), `test_backend.py` (health check server on 8181).
- **Compositions** (`compositions/`): `full-dev-setup.sh`, `pre-commit.sh`.
- **Scripts** (`scripts/`): `auto-migrate.sh`, `run-all-migrations.sh`, `setup-web-access.sh`.
- **Bin** (`bin/`): `claude-start-coding.sh`, `dev-gate.sh`, `oos-module-runner.sh`, `oos-template-manager.sh`, `oos-update-from-github.sh`, `setup-1password-service.sh`, `setup-archon.sh`.

### Environment Variables

Required: `SUPABASE_URL`, `SUPABASE_SERVICE_KEY`, `ARCHON_SERVER_PORT` (8181), `ARCHON_MCP_PORT` (8051), `ARCHON_AGENTS_PORT` (8052), `ARCHON_UI_PORT`, `ARCHON_DOCS_PORT`, `HOST`, `LOG_LEVEL`, `PROD`, `VITE_ALLOWED_HOSTS`, `VITE_SHOW_DEVTOOLS`. Optional: `OPENAI_API_KEY`, `LOGFIRE_TOKEN`, `AGENTS_ENABLED` (default false).

### Tests (`python/tests/`)

- `conftest.py`: Sets `TEST_MODE`/`TESTING` env vars, mocks Supabase client and credential service globally.
- `test_rag_strategies.py`: Tests RAGService, hybrid search, agentic RAG, reranking.
- `test_progress_api.py`: Integration tests for Progress API endpoints using FastAPI TestClient.
- Tests run via `make test-be` or `pytest`.

### Orchestration Framework (AGENTS.md)

- **Operators**: `/short` (quick iteration), `/full` (structured work), `/conduct` (multi-model orchestration).
- **Routing table**: Tasks classified by class + category, routed to workers (claude_code, codex, gemini_cli, glm_claude, free/OpenRouter).
- **Dispatch protocol**: classify → pick worker → build self-contained prompt → dispatch → capture → validate → commit.
- **Argus search**: HTTP API at `http://100.112.130.100:8270/api/search` or MCP tool `mcp__argus__search_web`.
- **Python resolver**: `python3 -m core.router.resolve --class <class> --category <category>`.

## Canonical entry points

| Entry | Purpose |
|---|---|
| `AGENTS.md` | Orchestration operating contract — read first for agent behavior |
| `README.md` | Project overview, quick start, architecture summary |
| `docker-compose.yml` | Primary deployment — all services |
| `Makefile` | Development workflow commands |
| `python/src/server/main.py` | FastAPI application entry point |
| `archon-ui-main/` | Frontend application root |
| `docs/` | Docusaurus documentation site |
| `homelab.yaml` | Homelab fleet registration and metadata |
| `python/tests/` | Backend test suite |
| `migration/` | Database migration scripts |
| `CLAUDE.md` | Claude-specific instructions |
| `CONTEXT.md` | Project context document |
| `DEVELOPER_REFERENCE.md` | Comprehensive development reference |
| `OOS_INTEGRATION_REFERENCE.md` | OOS integration dependency system |
| `QUICK_START.md` | Quick start guide |
| `DOMAIN_PORT_REGISTRY.md` | Port assignments |
| `FORK_MAINTENANCE.md` | Fork maintenance procedures |

<!-- janitor:brief-provenance
{"body_sha256": "1da32b7b143d73aa6321676a552a80defb3d513e2ea4bd99ea4a7416837ac449", "default_branch": "main", "generated_at": "2026-10-04T11:54:43+00:00", "input_dirty": false, "input_hashes": {"AGENTS.md": "3d235d7db36a071b95bc466fcb89d81a6a144856186de8dc90b1165ad72b32ce", "LLM-OVERVIEW.md": "f6612e7f9ee38f7854d002485fa25c4d1f4f13feee4e2679b124af1bcd08cb5b", "Makefile": "133e3d425d4d15f73e1bf380b26805c7de4ba67fd4fe55309f715c840d431c5f", "README.md": "b256772ab82fb445f00e84c8caca470fc0e2ded0b8b3f7b64e73628ad66f95e4", "check-env.js": "39efeb9c27ac4eede31ce63e290e6095ba7334aa95ccecdd11a834d9b76b3584", "docker-compose.yml": "f5d3d21aab820f3cc80966fd8ccc4e0e21c9b0dfe4805582ba183f99d7edf00d", "homelab.yaml": "1a4675872302cacddf202aecb32d3d762bfdd82f78396b31a13101a14e5d6b7c", "python/tests/conftest.py": "b0d954cd728988ee41283411edd9980587eef0abb0b02a9af195a359d58955f1", "python/tests/test_progress_api.py": "eb7820590b8b339098769123ef11a8969aa6e9acd17c0cec2641a1fe7ce3137c", "python/tests/test_rag_strategies.py": "fb526a37d4e6f41eeee113dfeacbb02ad6b949721a0f5bc4a4e95558c1a06782", "serve-solution.py": "b811d1cd86536373ec17ecfeef1fa93f5dd2895448d21f6defffb79efb91a579", "test_backend.py": "c9a6c9f36a298e20a7f728b3e9ad1a1483c22c8f80c0cfedcfe498e154ffb6c0"}, "lifecycle": "archived", "observed_default_branch_sha": "d472bc5b803bdcfc45247be17a81dfb842592b1b", "origin_repository": "Khamel83/archon", "prompt_sha256": "c33ed93c7cfcb02c0fd4c278c563213766f255c90f346afd141b8979fabafc29", "repository": "Khamel83/archon", "repository_id": "R_kgDOQJNmTA", "schema": "janitor.brief/v1", "source_observed_at": "2026-10-04T11:53:44+00:00", "source_sha": "501301193085d581fe1254b3e80a0d68a0fb26a2", "source_status": "local_commit", "visibility": "public"}
-->
