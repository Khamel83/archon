# LLM-OVERVIEW — archon
> Current compressed briefing. Updated 2026-09-13. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
Archon is an AI coding assistant command center and knowledge/task management system functioning as a Model Context Protocol (MCP) server. It integrates local/Docker python backends (FastAPI, MCP server, AI background agents) with a React/Vite web UI (`archon-ui-main/`), Docusaurus documentation (`docs/`), and secret vault management interfaces.

## Machine & Host Ownership
- **Homelab Service Configuration (`homelab.yaml`):** Id `archon`, owned by `homelab`, runtime unit `archon`. Managed state `standby`.
- **Search API Routing (`AGENTS.md`):** Dispatches web search to Argus on homelab via `http://100.112.130.100:8270/api/search` or MCP tool `mcp__argus__search_web`.
- No additional multi-host deployment runtime details are active in local configuration probes.

## What is actually built
- **Backend (`python/src`):**
  - **Server Service (`archon-server`):** FastAPI app with Socket.IO integration, web crawling, task management, progress tracking (`ProgressTracker`), and RAG search services (`RAGService`).
  - **MCP Service (`archon-mcp`):** Model Context Protocol endpoint exposed on port 8051 for AI client integration.
  - **Agents Service (`archon-agents`):** Opt-in background agent daemon running on port 8052 (`--profile agents`).
  - **Data Tier:** Supabase integration requiring `SUPABASE_URL` and `SUPABASE_SERVICE_KEY`. SQL database schemas and migration scripts located under `migration/`.
- **Frontend (`archon-ui-main/`):** React single-page application built with Vite, Tailwind CSS, and Biome.
- **Documentation (`docs/`):** Docusaurus-based site serving operational and integration documentation.
- **Utility / Auxiliaries:** `serve-solution.py` (Caddy/HTTP helper on port 8888), `test_backend.py` (FastAPI bypass health check server on port 8181), and environment checker `check-env.js`.

## Canonical entry points
- **Docker Compose:** `docker-compose.yml` (Main stack: `archon-server`:8181, `archon-mcp`:8051, frontend; opt-in profile `agents` for `archon-agents`:8052).
- **Makefile Commands:**
  - `make dev`: Run backend in Docker, frontend locally.
  - `make dev-docker`: Run full stack in Docker.
  - `make install`: Install UI (`npm install`) and Python (`uv sync`) dependencies.
  - `make test` / `make lint`: Execute test suites and linters.
- **Shell Scripts & Entry Executables:**
  - `bin/setup-archon.sh`, `bin/dev-gate.sh`, `deploy-archon.sh`.
  - `test_backend.py`: Standalone mock health backend server.
