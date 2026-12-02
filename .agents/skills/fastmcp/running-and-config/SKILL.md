---
name: running-and-config
description: 'Running and configuring FastMCP 4 servers: mcp.run() and transports (stdio default, streamable HTTP, legacy SSE), the fastmcp run CLI with entrypoints, options, uv dependency management, --reload and the MCP Inspector (fastmcp dev), the fastmcp.json project configuration (source, environment, deployment), and FASTMCP_* environment settings including logging and the Docket task backend. Use when starting a server locally, choosing a transport, writing fastmcp.json, or configuring FastMCP through environment variables.'
---

# Running and Configuring Servers

Start a FastMCP server locally, pick its transport, run it with the `fastmcp` CLI (dependencies, auto-reload, Inspector), describe it declaratively in `fastmcp.json`, and tune FastMCP through `FASTMCP_*` environment variables.

## `mcp.run()`

```python
from fastmcp import FastMCP

mcp = FastMCP(name="MyServer")

@mcp.tool
def hello(name: str) -> str:
    return f"Hello, {name}!"

if __name__ == "__main__":
    mcp.run()
```

Run it with `python my_server.py`. `run()` blocks until stopped.

- Inside an already-running event loop, use `await mcp.run_async(transport="http", port=8000)`. Calling `run()` from an async function fails ("event loop already running").
- `mcp.run(log_level="DEBUG")` turns on debug logging for any transport (e.g. behind your own `--debug` flag).

## Transports

| Transport | Call | Use for |
| --- | --- | --- |
| **stdio** (default) | `mcp.run()` | Local tools, desktop clients, Claude Code. The client spawns **a new server process per session** and manages its lifecycle; the server reads stdin and writes stdout, so it does not stay running |
| **Streamable HTTP** | `mcp.run(transport="http", host="127.0.0.1", port=8000)` | Network access, many concurrent clients, remote deployment. Endpoint: `http://localhost:8000/mcp` |
| SSE (legacy) | `mcp.run(transport="sse", host="127.0.0.1", port=8000)` | Old clients only; do not use in new projects |

With HTTP you can add routes such as `@mcp.custom_route("/health", methods=["GET"])` (served at the root; MCP stays at `/mcp`). For ASGI servers (Uvicorn), return `mcp.http_app()`.

## `fastmcp run`

```bash
fastmcp run server.py                        # stdio
fastmcp run server.py --transport http       # or: --host 0.0.0.0 --port 9000
```

**`fastmcp run` ignores the `if __name__ == "__main__":` block** (so does `fastmcp dev inspector`). Put setup that must run before startup in a factory function.

| Entrypoint | Example | Meaning |
| --- | --- | --- |
| Inferred | `fastmcp run server.py` | Finds a variable named `mcp`, `server` or `app` |
| Explicit | `fastmcp run server.py:my_server` | That variable |
| Factory | `fastmcp run server.py:create_server` | Calls the function (async setup allowed) and runs the returned server |
| Remote URL | `fastmcp run https://example.com/mcp` | Local proxy to a remote server (e.g. bridge HTTP to stdio) |
| FastMCP config | `fastmcp run` / `fastmcp run my-config.fastmcp.json` | No argument auto-detects `fastmcp.json` in the current dir |
| MCP config | `fastmcp run mcp.json` | Any `.json` with an `mcpServers` key |

| Option | Flag | Default / notes |
| --- | --- | --- |
| Transport | `--transport`, `-t` | `stdio`; also `http` / `streamable-http`, `sse` |
| Host / Port / Path | `--host`, `--port` `-p`, `--path` | `127.0.0.1`, `8000`, `/mcp` (`/sse` for SSE) |
| Log level | `--log-level`, `-l` | `DEBUG` … `CRITICAL` |
| No banner | `--no-banner` | |
| Stateless | `--stateless` | No sessions (serverless, multi-worker) |
| Module mode | `--module`, `-m` | `python -m` instead of a file path |
| Auto-reload | `--reload` / `--no-reload`, `--reload-dir` (repeatable) | Watches the current dir by default |
| Environment | `--python 3.11`, `--with pkg` (repeatable), `--project DIR`, `--with-requirements FILE` | Any of these switches to a `uv run` subprocess |
| Skip env / source | `--skip-env`, `--skip-source` | `--skip-env` when already in a venv, container or uv project |

Pass arguments to the server's own parser after `--`: `fastmcp run config_server.py -- --config config.json`.

Auto-reload notes: it restarts on changes to `.py` and common asset files and uses stateless mode. On stdio it is fully featured; on HTTP, handshake-era `ctx.elicit()` is unavailable while reloading. SSE cannot auto-reload.

### Develop with the MCP Inspector

```bash
fastmcp dev inspector server.py
fastmcp dev inspector server.py:create_server
fastmcp dev inspector server.py --with-editable . --with pandas
```

Opens the browser-based [MCP Inspector](https://github.com/modelcontextprotocol/inspector) with auto-reload on. It connects over **stdio only** (select "STDIO" and connect if asked). To test HTTP, start the server with `fastmcp run server.py --transport http` and point the Inspector at the URL. Options include `--with-editable`, `--with`, `--inspector-version`, `--ui-port`, `--server-port`, `--reload`/`--no-reload`, `--reload-dir`, `--python`, `--project`, `--with-requirements`, `-m`.

(`fastmcp dev apps server.py` previews Prefab app tools; needs `fastmcp[apps]`.)

## `fastmcp.json`

The canonical, declarative project config: `source` is **where** the code lives, `environment` **what** it needs, `deployment` **how** it runs. Only `source` is required. Strict JSON: no comments or trailing commas.

```json
{
  "$schema": "https://gofastmcp.com/public/schemas/fastmcp.json/v1.json",
  "source": {
    "type": "filesystem",
    "path": "server.py",
    "entrypoint": "mcp"
  },
  "environment": {
    "type": "uv",
    "python": ">=3.11",
    "dependencies": ["pandas", "numpy"]
  },
  "deployment": {
    "transport": "stdio",
    "log_level": "INFO"
  }
}
```

| Field | Meaning |
| --- | --- |
| `source.path` | Server file, **relative to the config file** |
| `source.entrypoint` | Instance or no-arg factory; default search `mcp`, `server`, `app` |
| `source.type` | `"filesystem"` (default; only type today) |
| `environment.python` | `"3.12"`, `">=3.11"`, `">=3.11,<3.14"` |
| `environment.dependencies` | PEP 508 list, e.g. `["pandas>=2.0", "requests"]` |
| `environment.requirements` | requirements file, relative to the config |
| `environment.project` | Directory with a `pyproject.toml` (uv project) |
| `environment.editable` | Paths installed editable, e.g. `["."]` |
| `deployment.transport` | `stdio` (default), `http` / `streamable-http`, `sse` |
| `deployment.host` / `port` / `path` | `127.0.0.1` / `8000` / `/mcp` |
| `deployment.log_level` | `INFO` default |
| `deployment.env` | Env vars for the server; `${VAR}` is interpolated from the system env (left as-is if unset) |
| `deployment.cwd` | Working directory (relative to the config) |
| `deployment.args` | Passed after `--` to the server's argument parser |

Any `environment` field makes FastMCP build an isolated `uv` environment before running.

```json
"deployment": {
  "env": {
    "API_URL": "https://api.${ENVIRONMENT}.example.com",
    "DATABASE_URL": "postgres://${DB_USER}:${DB_PASS}@${DB_HOST}/myapp"
  }
}
```

Usage:

- `fastmcp run`, `fastmcp dev inspector` and `fastmcp inspect` auto-detect a file named **exactly** `fastmcp.json` in the current directory. `fastmcp install` always needs an explicit path.
- Other names (`dev.fastmcp.json`, `prod.fastmcp.json`) must be passed explicitly.
- CLI flags override the file: `fastmcp run fastmcp.json --port 8080`, `--transport http`, `--with requests`.
- Pre-build once, run fast: `fastmcp project prepare fastmcp.json --output-dir ./env`, then `fastmcp run fastmcp.json --project ./env`. The output dir has `pyproject.toml`, `.venv` and `uv.lock`.
- Schemas: `.../fastmcp.json/v1.json` (versioned) or `.../fastmcp.json/latest.json`.

## Settings (`FASTMCP_*` env vars)

Every setting is an env var with the `FASTMCP_` prefix, also loaded from `.env` (change the file with `FASTMCP_ENV_FILE`, which must be a real env var). Implemented with [pydantic-settings](https://docs.pydantic.dev/latest/concepts/pydantic_settings/).

| Variable | Default | Purpose |
| --- | --- | --- |
| `FASTMCP_LOG_LEVEL` | `INFO` | FastMCP's own log level |
| `FASTMCP_LOG_ENABLED` | `true` | Turn FastMCP logging off entirely |
| `FASTMCP_CLIENT_LOG_LEVEL` | none | Minimum level for `ctx.log()` messages sent to clients |
| `FASTMCP_ENABLE_RICH_LOGGING` / `_RICH_TRACEBACKS` | `true` | Rich formatting |
| `FASTMCP_DEPRECATION_WARNINGS` | `true` | Show deprecation warnings |
| `FASTMCP_MCP_CAMELCASE_COMPAT` | `true` | Bridge old camelCase field reads |
| `FASTMCP_TRANSPORT` / `_HOST` / `_PORT` | `stdio` / `127.0.0.1` / `8000` | Defaults for `run()` |
| `FASTMCP_STREAMABLE_HTTP_PATH` | `/mcp` | HTTP endpoint path |
| `FASTMCP_STATELESS_HTTP` | `false` | New transport per request (multi-worker) |
| `FASTMCP_JSON_RESPONSE` | `false` | JSON instead of SSE responses for Streamable HTTP |
| `FASTMCP_HTTP_HOST_ORIGIN_PROTECTION` | `false` | `true` / `auto`: validate `Host` and `Origin` (DNS-rebinding guard); allowlists via `FASTMCP_HTTP_ALLOWED_HOSTS` / `_ORIGINS` (JSON arrays) |
| `FASTMCP_HTTP_SESSION_IDLE_TIMEOUT` | `"auto"` | Idle timeout for stateful HTTP sessions (seconds, `auto` or `none`) |
| `FASTMCP_DEBUG` | `false` | Starlette tracebacks in HTTP responses (never in production) |
| `FASTMCP_MASK_ERROR_DETAILS` | `false` | Only explicitly raised `ToolError` / `ResourceError` / `PromptError` messages reach clients |
| `FASTMCP_STRICT_INPUT_VALIDATION` | `false` | Reject instead of coerce mismatched inputs |
| `FASTMCP_ENABLE_SUBSCRIPTIONS_LISTEN` | `true` | Serve `subscriptions/listen` and deliver `notify_*` on `2026-07-28` |
| `FASTMCP_CLIENT_INIT_TIMEOUT` | none | Client init handshake timeout |
| `FASTMCP_CLIENT_DISCONNECT_TIMEOUT` | `5` | Clean disconnect wait |
| `FASTMCP_TASKS_CLIENT_POLL_INTERVAL` | `0.5` | Client poll backoff ceiling for background tasks when the server advertises no `pollIntervalMs` |
| `FASTMCP_SHOW_SERVER_BANNER` | `true` | Startup banner (`--no-banner`, `run(show_banner=False)`) |
| `FASTMCP_CHECK_FOR_UPDATES` | `stable` | `stable`, `prerelease`, `off` |
| `FASTMCP_TELEMETRY_MODE` | `native` | OpenTelemetry: `native`, `propagation_only`, `off` |
| `FASTMCP_HOME` | platform | FastMCP data directory |
| `FASTMCP_TEST_MODE` | `false` | Faster key derivation in tests; never in production |

Task backend settings (`FASTMCP_DOCKET_*`, `FASTMCP_TASKS_ENCRYPTION_KEY`) are in [background-tasks](../background-tasks/SKILL.md). To register the server with a client, see [claude-code](../claude-code/SKILL.md).

## Source docs

Verbatim copies, for details not covered above:

- [deployment/running-server.md](references/deployment-running-server.md)
- [cli/running.md](references/cli-running.md)
- [deployment/server-configuration.md](references/deployment-server-configuration.md)
- [more/settings.md](references/more-settings.md)
