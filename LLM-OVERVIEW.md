<!-- janitor:begin:overview -->
<!-- janitor:fingerprint:overview sha256=b3356d5d463dac85617e7908c24f3b67610e85eb6710e87132ef9c8013a148c9 managed=206c6138205c7e382be6723041d3a2ebeb74bf8ea826673ce2122a86085bbcc3 -->
# LLM-OVERVIEW — archon
> Current compressed briefing. Updated 2026-09-25. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
Archon is a centralized knowledge base and task management platform that serves as a Model Context Protocol (MCP) server for AI coding assistants (such as Claude Code, Cursor, and Windsurf). It enables AI agents to query crawled web documentation, process uploaded documents (PDFs, markdown, text), execute advanced RAG search strategies (hybrid search, contextual embeddings, and reranking), and coordinate hierarchical project tasks. The system is designed as a set of independent microservices that communicate strictly over HTTP and Socket.IO without shared code.

## Machine & Host Ownership
- **Repository Checkout**: `/Volumes/2TB_SSD/GitHub/archon`
- **Infrastructure & Remote Hosts** (per `AGENTS.md` ONE_SHOT v14 contract):
  - **Homelab**: Hosts the Argus search API (`http://100.112.130.100:8270/api/search`) and acts as a Docker Compose service deployment host via `hl remote-recreate-SERVICE`.
  - **Remote SSH Worker Hosts**: `oci-ts` and `macmini-ts` used for remote execution of CLI workers (`codex`, `gemini`).
  - **Centralized Secrets Vault**: Managed via `~/github/oneshot/secrets/` and accessed with the `secrets` CLI utility.
  - **Database Host**: Cloud or local Supabase instance hosting PostgreSQL with `pgvector`.

## What is actually built
- **Frontend UI (`archon-ui-main/`)**: React 18.3 + TypeScript + Vite + Tailwind CSS web dashboard operating on port 3737. Features MCP server monitoring, RAG configuration, web crawling controls, knowledge item management, interactive RAG chat, and project task management views. Tested with Vitest.
- **Backend API Server (`python/src/server/`)**: FastAPI and Socket.IO service running on port 8181. Houses business logic for web crawling (`crawling_service.py`), code extraction, document chunking and storage, vector search with `pgvector`, project and task tracking (`task_service.py`), and OpenAI embedding generation. Uses root namespace (`/`) Socket.IO for real-time room broadcasts.
- **MCP Server (`python/src/mcp/`)**: FastAPI-based MCP protocol server on port 8051 supporting SSE and stdio transport. Exposes tool definitions for RAG (`rag_module.py`) and project management (`project_module.py`), interfacing with the backend server via HTTP rather than direct code imports.
- **Agents Service (`python/src/agents/`)**: FastAPI service running on port 8052 built with PydanticAI. Implements base streaming agents, document agents, RAG reranking agents (`rag_agent.py`), and MCP client connectors.
- **Database Migrations (`migration/`)**: SQL setup and teardown scripts (`complete_setup.sql`, `RESET_DB.sql`) configured for Supabase with `pgvector`.
- **Documentation (`docs/`)**: Docusaurus 2 documentation site containing architecture references, REST API endpoints, MCP tool references, and Socket.IO event documentation.
- **Agent Workflows & Slash Commands (`.claude/`)**: ONE_SHOT agent templates (`.claude/agents/`), custom Archon slash commands (`/archon-task-start`, `/archon-complete`, `/archon-status`, `/archon-research`, `/archon/archon-alpha-review`, `/archon/archon-rca`), and Product Requirements Prompt (PRP) generation and execution workflows.

## Canonical entry points
- **Docker Orchestration**:
  - `docker compose up --build -d`: Builds and launches the core microservices: `archon-ui` (port 3737), `archon-server` (port 8181), `archon-mcp` (port 8051), and `archon-agents` (port 8052).
- **Make Targets**:
  - `make dev`: Hybrid development (backend services in Docker, frontend run locally).
  - `make dev-docker`: Starts all services inside Docker containers.
  - `make test`, `make lint`, `make check`, `make stop`, `make clean`.
- **Service Entry Points**:
  - Backend API: `python/src/server/main.py`
  - MCP Server: `python/src/mcp/mcp_server.py`
  - Agents Service: `python/src/agents/server.py`
  - Frontend Web UI: `archon-ui-main/src/App.tsx` (Dev: `npm run dev`, Build: `npm run build`)
  - Documentation Site: `docs/` (`yarn start`, `yarn build`)
- **Testing & Quality Commands**:
  - Backend validation: `cd python && uv run pytest`
  - Backend lint & type checks: `cd python && ruff check --fix && mypy src/`
  - Frontend validation: `cd archon-ui-main && npm test && npm run lint`
<!-- janitor:end:overview -->
