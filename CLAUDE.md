# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Purpose

`cowork-backend-tools` provides remote-only tool execution for capabilities that cannot or should not run on the desktop (cloud database access, remote build systems, secure vault operations). It complements the Local Tool Runtime — local tools stay local.

**Phase:** 3 (optional)

## Tech Stack

Python, FastAPI, Pydantic models from `cowork-platform`.

## API Endpoints

| Method | Path | Purpose |
|--------|------|---------|
| `POST` | `/tools/{toolName}/invoke` | Execute a remote tool |
| `GET` | `/tools` | List available remote tools for the tenant |

## Key Characteristics

- **Stateless** — no database. All session context is passed per-request by the Local Agent Host.
- Tool configurations (DB connection strings, API keys) are tenant-scoped, injected at runtime via env vars or AWS Secrets Manager.
- Large tool outputs go directly to the Workspace Service's S3 bucket — not embedded in response bodies.
- Uses the same `ToolResult` schema as the Local Tool Runtime, so the Agent Host processes results identically.

## When Tools Run Here Instead of Locally

- Requires cloud infrastructure not on the client (e.g., cloud DB queries)
- Requires elevated permissions not granted to the desktop process (e.g., production secrets)
- Produces large outputs that should go directly to Workspace Service
- Tenant policy explicitly requires backend execution

## Capability

Remote tools require `BackendTool.Invoke` capability in the policy bundle with an explicit tool name allowlist.

## Design Doc

Full specification: `cowork-infra/docs/services/backend-tool-service.md`

---

## Engineering Standards

### Project Structure

```
cowork-backend-tools/
  CLAUDE.md
  README.md
  Makefile
  Dockerfile
  pyproject.toml
  .python-version             # 3.12
  .env.example
  src/
    backend_tools/
      __init__.py
      main.py                 # FastAPI app factory with lifespan
      config.py               # pydantic-settings
      dependencies.py         # FastAPI Depends providers
      routes/
        __init__.py
        health.py             # GET /health, GET /ready
        tools.py              # POST /tools/{toolName}/invoke, GET /tools
      services/
        __init__.py
        tool_executor.py      # Tool dispatch and execution
        tool_registry.py      # Available tools per tenant
      tools/                  # Individual tool implementations
        __init__.py
        base.py               # BaseTool Protocol
      clients/
        __init__.py
        workspace_client.py   # Upload artifacts to Workspace Service S3
      models/
      exceptions.py
  tests/
    unit/
    fixtures/
    conftest.py
```

### Python Tooling

Same as session-service: Python 3.12+, ruff, mypy --strict, pytest, 90% unit coverage.

### Makefile Targets

Same standard set as session-service.

### Stateless Service Pattern

- **No database.** All session context passed per-request.
- Tool configurations (DB connection strings, API keys) are tenant-scoped, loaded from env vars or AWS Secrets Manager at startup.
- Large tool outputs uploaded directly to Workspace Service's S3 bucket via `workspace_client.py`. Only `artifactUris` returned in the response body.
- Each tool implementation follows the `BaseTool` Protocol: `async def execute(arguments, context) -> ToolResult`.

### Error Handling

Same pattern. Service-specific exceptions:
```
ServiceError (base)
  ├── ToolNotFoundError       → 404, code: TOOL_NOT_FOUND
  ├── ToolExecutionError      → 500, code: TOOL_EXECUTION_FAILED
  ├── ToolTimeoutError        → 504, code: TOOL_EXECUTION_TIMEOUT
  ├── CapabilityDeniedError   → 403, code: CAPABILITY_DENIED
  └── ValidationError         → 400
```

### FastAPI Patterns

Same as session-service. Additional: per-tool timeout enforcement via `asyncio.wait_for`.

### Testing

- **Unit tests**: Mock tool implementations. Test tool dispatch, error handling, timeout enforcement, capability verification.
- **Tool implementation tests**: Each tool has its own unit tests with mocked external dependencies.
- **No service/integration tests needed** — stateless, no database.
- **Fixtures**: Pre-built tool requests with various tool names and arguments.

### Docker

Same multi-stage pattern. Non-root user, health check. Needs AWS credentials for Secrets Manager and S3 access.
