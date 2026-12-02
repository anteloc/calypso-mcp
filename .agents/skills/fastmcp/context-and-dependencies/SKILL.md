---
name: context-and-dependencies
description: 'Accessing request and server state inside FastMCP 4 tools: the Context object (CurrentContext, get_context()) and its capabilities (logging, progress, resources, request state, transport), dependency injection with Depends() and Annotated dependencies, built-in dependencies, lifespans (@lifespan, lifespan context) for startup and shutdown of shared clients, and sending log messages to the client (ctx.info, ctx.warning, ctx.error). Use when a tool needs the MCP context, a shared client or config created once at startup, injected dependencies, or client-visible logging.'
---

# Context, Dependencies, Lifespans and Client Logging

Give tools what they need at runtime without passing it through every call: the MCP `Context` (logging, progress, request info), injected dependencies (`Depends()`), and shared objects created once at server startup (lifespans). All injected parameters are **hidden from the tool schema**; clients never see them.

## Get the Context

Preferred: the `CurrentContext()` dependency.

```python
from fastmcp import FastMCP
from fastmcp.dependencies import CurrentContext
from fastmcp.server.context import Context

mcp = FastMCP(name="Context Demo")

@mcp.tool
async def process_file(file_uri: str, ctx: Context = CurrentContext()) -> str:
    """Processes a file, using context for logging and resource access."""
    await ctx.info(f"Processing {file_uri}")
    return "Processed file"
```

Also valid:

- **Type hint only:** `async def process_file(file_uri: str, ctx: Context) -> str` (`from fastmcp import Context`). The parameter name is irrelevant; `Context | None` and `Annotated[...]` work too.
- **Deep in helpers:** `from fastmcp.server.dependencies import get_context`, then `ctx = get_context()`. Server-only, and it raises `RuntimeError` outside a request.

Rules:

- Context methods are async, so the function is usually async.
- **Each request gets a new Context.** `ctx.set_state()` is request-scoped and gone on the next call.
- Most methods fail outside a request (`ctx.list_resources()` / `ctx.list_prompts()` are exceptions).

### What Context offers

| Capability | API |
| --- | --- |
| Client logging | `await ctx.debug/info/warning/error(msg, extra={...})` |
| Progress | `await ctx.report_progress(progress=50, total=100)`; see [background-tasks](../background-tasks/SKILL.md) |
| Resources | `await ctx.list_resources()`, `await ctx.read_resource("resource://config")` → `ResourceResult` (`.contents[0].content`) |
| Prompts | `await ctx.list_prompts()`, `await ctx.get_prompt("analyze_data", {"dataset": "users"})` → `.messages` |
| Lifespan objects | `ctx.lifespan_context["key"]` |
| Request state (within one request) | `await ctx.set_state(key, value, *, serializable=True)`, `await ctx.get_state(key)` (None if unset), `await ctx.delete_state(key)` |
| Server | `ctx.fastmcp` (e.g. `ctx.fastmcp.name`) |
| Transport | `ctx.transport` → `"stdio"`, `"sse"`, `"streamable-http"` or `None` (outside a server, e.g. unit tests) |
| Request info | `ctx.request_id`, `ctx.client_id` (from request meta, may be None), `ctx.session_id` |
| Client metadata | `ctx.request_context.meta`, a plain `dict` or `None`: use `meta.get("trace_id")` |
| Elicitation | `await ctx.elicit("Enter your name:", response_type=str)`: handshake-era only; see [upgrading-from-v3](../upgrading-from-v3/SKILL.md) |
| Per-session visibility | `ctx.enable_components()`, `ctx.disable_components()`, `ctx.reset_visibility()` |
| List-change notifications | `await ctx.send_notification(ToolListChangedNotification())`; on `2026-07-28` use `ctx.fastmcp.notify_tools_changed()` and siblings |

Notes:

- There is **no** `ctx.sample()` or `ctx.list_roots()` in FastMCP 4. Generate text by calling an LLM directly from the server.
- `ctx.session_id` is new on **every request** on `2026-07-28` connections. Do not use it to share data between calls. `ctx.request_context` is `None` before the MCP session is established.
- Request state with `serializable=False` holds live objects (an HTTP client opened by middleware) for one call only:

```python
class HTTPClientMiddleware(Middleware):
    async def on_call_tool(self, context: MiddlewareContext, call_next):
        async with httpx.AsyncClient(base_url="https://api.example.com") as client:
            await context.fastmcp_context.set_state("client", client, serializable=False)
            return await call_next(context)
```

## Share objects created once: lifespans

A lifespan runs **once** at server start and tears down at stop, regardless of how many clients connect. The dict it yields is the lifespan context:

```python
from fastmcp import FastMCP, Context
from fastmcp.server.lifespan import lifespan

@lifespan
async def app_lifespan(server):
    # Initialize shared state
    data = {"users": ["alice", "bob"]}
    yield {"data": data}

mcp = FastMCP("MyServer", lifespan=app_lifespan)

@mcp.tool
def list_users(ctx: Context) -> list[str]:
    data = ctx.lifespan_context["data"]
    return data["users"]
```

- Wrap teardown in `try/finally` so it runs on cancellation:

  ```python
  @lifespan
  async def app_lifespan(server):
      print("Starting up...")
      try:
          yield {"started_at": "2024-01-01"}
      finally:
          print("Shutting down...")
  ```

- Compose with `|`: `FastMCP("MyServer", lifespan=config_lifespan | data_lifespan)`. They enter left to right, exit right to left, and merge their dicts (later keys win).
- Plain `@asynccontextmanager` lifespans still work when passed directly. To compose one with `@lifespan` functions, wrap it: `ContextManagerLifespan(legacy_lifespan) | new_lifespan`.
- Mounted into FastAPI: `FastAPI(lifespan=combine_lifespans(app_lifespan, mcp_app.lifespan))` (from `fastmcp.utilities.lifespan`), where `mcp_app = mcp.http_app()`.

## Custom dependencies: `Depends()`

`Depends()` injects the return value of a sync function, async function or async context manager:

```python
from fastmcp import FastMCP
from fastmcp.dependencies import Depends

mcp = FastMCP("Custom Deps Demo")


def get_config() -> dict:
    return {"api_url": "https://api.example.com", "timeout": 30}


async def get_user_id() -> int:
    # Could fetch from database, external service, etc.
    return 42


@mcp.tool
async def fetch_data(
    query: str,
    config: dict = Depends(get_config),
    user_id: int = Depends(get_user_id),
) -> str:
    return f"User {user_id} fetching '{query}' from {config['api_url']}"
```

**Annotated form (4.2+):** the parameter keeps its real type, and one alias serves every tool:

```python
from typing import Annotated

Config = Annotated[dict, Depends(get_config)]


@mcp.tool
async def fetch_data(query: str, config: Config) -> str:
    return f"Fetching '{query}' from {config['api_url']}"
```

Use one form per parameter: an annotated dependency **plus** a `Depends()` default raises `TypeError`.

| Feature | Behavior |
| --- | --- |
| Caching | Resolved once **per request**; shared sub-dependencies reuse the same instance |
| Cleanup | An `@asynccontextmanager` factory's `finally` runs after the tool, even on error |
| Nesting | Factories can take `Depends(...)` parameters; resolved in order |
| `CallArgument()` (4.0+) | A factory reads the tool's argument: `def get_account(user_id: str = CallArgument())`. `CallArgument("name")` names it; `optional=True` yields `None` if absent; if the tool lacks the parameter, it is added to the schema and passed only to the factory (`CallArgument(default=None)` makes it optional) |
| Bindings (4.0+) | `Depends(get_account, user_id=CallArgument("owner"))` wires a factory without changing it |

Clients cannot override a dependency by sending an argument with the same name: it is stripped. A cycle of references raises `CycleError` (from `fastmcp.dependencies`).

```python
from contextlib import asynccontextmanager

@asynccontextmanager
async def get_database():
    db = await connect_to_database()
    try:
        yield db
    finally:
        await db.close()


@mcp.tool
async def query_users(sql: str, db=Depends(get_database)) -> list:
    return await db.execute(sql)
```

## Built-in dependencies

| Value | Injection | Function | Notes |
| --- | --- | --- | --- |
| Context | `Context` hint or `CurrentContext()` | `get_context()` | |
| Server | `CurrentFastMCP()` | `get_server()` | |
| Starlette request | `CurrentRequest()` | `get_http_request()` | HTTP only; **raises** on stdio and inside background tasks |
| HTTP headers | `CurrentHeaders()` (includes `authorization`, `cookie`) | `get_http_headers()` | `{}` when no HTTP request; restored inside background tasks. The function omits `host`, `content-length`, `authorization`, `cookie` unless `include={"cookie"}` or `include_all=True` |
| Access token | `CurrentAccessToken()` (raises if unauthenticated) | `get_access_token()` (None if unauthenticated) | `AccessToken`: `client_id`, `scopes`, `expires_at`, `claims` |
| One claim | `TokenClaim("oid")` | | Raises `RuntimeError` listing available claims if missing |
| Task progress | `Progress()` | | Works anywhere; cross-process needs Docket |
| Docket / worker | `CurrentDocket()`, `CurrentWorker()` from `fastmcp_tasks.dependencies` | | Need `fastmcp[tasks]` and `TasksExtension` with at least one task component |

Import paths: `CurrentContext`, `CurrentFastMCP`, `CurrentRequest`, `CurrentHeaders`, `CurrentAccessToken`, `Depends`, `CallArgument`, `Progress` from `fastmcp.dependencies`; `get_context`, `get_server`, `get_http_request`, `get_http_headers`, `get_access_token`, `TokenClaim` from `fastmcp.server.dependencies`. DI is powered by [uncalled-for](https://github.com/chrisguidry/uncalled-for); see the [Docket dependency docs](https://docket.lol/en/latest/dependency-injection/) for advanced patterns.

## Log to the client

```python
@mcp.tool
async def analyze_data(data: list[float], ctx: Context) -> dict:
    """Analyze numerical data with comprehensive logging."""
    await ctx.debug("Starting analysis of numerical data")
    await ctx.info(f"Analyzing {len(data)} data points")

    try:
        if not data:
            await ctx.warning("Empty data list provided")
            return {"error": "Empty data list"}

        result = sum(data) / len(data)
        await ctx.info(f"Analysis complete, average: {result}")
        return {"average": result, "count": len(data)}

    except Exception as e:
        await ctx.error(f"Analysis failed: {str(e)}")
        raise
```

- Levels: `ctx.debug()`, `ctx.info()`, `ctx.warning()`, `ctx.error()`. Every method takes `extra={...}` for structured data.
- Minimum level: `FastMCP("LoggingDemo", client_log_level="warning")` or `FASTMCP_CLIENT_LOG_LEVEL`. Lower levels are dropped. Handshake-era clients may override per session (`logging/setLevel`); modern clients filter in their own handler.
- Client-bound messages are also logged server-side at `DEBUG` on the `fastmcp.server.context.to_client` logger.
- For ordinary server logs (files, console), use `fastmcp.utilities.logging.get_logger()` or Python `logging`, not `ctx`.

## Source docs

Verbatim copies, for details not covered above:

- [servers/context.md](references/servers-context.md)
- [servers/dependency-injection.md](references/servers-dependency-injection.md)
- [servers/lifespan.md](references/servers-lifespan.md)
- [servers/logging.md](references/servers-logging.md)
