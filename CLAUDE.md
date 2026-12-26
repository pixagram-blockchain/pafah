# PAFAH

PAFAH (PAF Account History) is Pixagram's fork of HAfAH: a read-only HAF app implementing the account history API. Pure SQL (PostgreSQL + PostgREST). `README.md` describes it as Pixagram runs it; Pixamind carries it as a submodule and installs it.

## Names

PAFAH is the name of the repository. Nothing inside is renamed: the schemas `hafah_backend` and `hafah_endpoints`, the roles `hafah_owner` and `hafah_user`, the REST path `/hafah-api` and the names of files and folders are HAfAH's. Pixamind's SQL calls `hafah_backend.*`, and keeping the names lets Hive's releases be merged. The database it runs in is PAF's and keeps HAF's names too (`haf_block_log`, `haf_admin`, `hive`, `hafd`). The sections below are upstream's.

## Tech Stack
- PostgreSQL 14+, PL/pgSQL, PostgREST
- Testing: Tavern, pytest, JMeter
- CI/CD: GitLab CI, Docker

## Documentation Routing

| Task | Read |
|------|------|
| Architecture/general | `scripts/claude/main.md` |
| JSON-RPC API | `scripts/claude/jsonrpc.md` |
| REST API | `scripts/claude/rest.md` |
| Utilities | `scripts/claude/utilities.md` |
| Tests | `scripts/claude/tests.md` |
| Debugging/CI | `scripts/claude/tools.md` |

## Database Schemas
- `hafah_backend` - Implementation functions and utilities
- `hafah_endpoints` - PostgREST-exposed API functions

## Key Directories
- `backend/` - SQL implementation (utilities, jsonrpc, rest)
- `endpoints/` - PostgREST-exposed wrappers
- `db/` - Schema creation and roles

## External Dependencies
**HAF**: Read-only access to HAF base tables. No replay needed.

## Specialized Agents
- **hafah-dev**: For hafah development tasks
- **hafah-reviewer**: For code review and quality verification
- **gitlab-pipeline-engineer**: For commits, MRs, pipeline issues

## Expansion Rules
When modifying this project:
- JSON-RPC functions → `scripts/claude/jsonrpc.md`
- REST functions → `scripts/claude/rest.md`
- Utilities → `scripts/claude/utilities.md`
- Tests → `scripts/claude/tests.md`
