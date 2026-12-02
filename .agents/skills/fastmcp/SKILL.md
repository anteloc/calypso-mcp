---
name: fastmcp
description: 'FastMCP 4, the Python framework for building MCP servers (and clients): the FastMCP server class and its components, the two MCP protocol eras (handshake-era sessions vs the sessionless 2026-07-28 protocol), installation with uv or pip (fastmcp, fastmcp[tasks]), and the quickstart path of creating a server, adding a tool, running it and calling it. Use when writing or changing Python code that imports fastmcp, creating or structuring an MCP server, or deciding which FastMCP 4 feature fits a task; then open the subskill for tools, context and dependencies, background tasks, testing, running and configuration, Claude Code setup, or upgrading FastMCP 2/3 code.'
---

# FastMCP 4

FastMCP is the standard Python framework for building [Model Context Protocol](https://modelcontextprotocol.io/) (MCP) servers, clients and apps. You write ordinary Python functions; FastMCP derives their schemas, validates inputs and outputs, and handles transport and protocol negotiation. This skill gives the mental model, installation, the canonical server pattern and the FastMCP 4 facts every subskill relies on.

## Install

Use [uv](https://docs.astral.sh/uv/getting-started/installation/):

```bash
uv add fastmcp
```

Or pip: `pip install fastmcp`. Optional features come as extras, e.g. background tasks:

```bash
pip install "fastmcp[tasks]"
```

Verify with `fastmcp version` (prints FastMCP, MCP SDK and Python versions).

- FastMCP 4.2 requires **Python 3.11+**.
- Breaking changes may land in minor versions (4.1.x → 4.2.0). Pin an exact version or use a lockfile: `fastmcp==4.0.5` is good, `fastmcp>=4.0.0` is bad.

## The canonical server

A server is a `FastMCP` instance holding components. Decorate functions to register them:

```python
from fastmcp import FastMCP

mcp = FastMCP("My MCP Server")

@mcp.tool
def greet(name: str) -> str:
    return f"Hello, {name}!"

if __name__ == "__main__":
    mcp.run()
```

- `mcp.run()` defaults to the **stdio** transport (local clients that launch the server as a subprocess). `mcp.run(transport="http", port=8000)` serves Streamable HTTP at `/mcp`.
- Keep the `if __name__ == "__main__":` block: clients that execute the file as a script need it. `fastmcp run my_server.py:mcp` imports the server object instead and **ignores** that block.

### Components

| Component | Decorator | Role |
| --- | --- | --- |
| Tool | `@mcp.tool` | A function the client invokes to act or reach external systems |
| Resource | `@mcp.resource("data://config")` | Passive data the client reads |
| Prompt | `@mcp.prompt` | A reusable message template |

```python
@mcp.resource("data://config")
def get_config() -> dict:
    return {"theme": "dark", "version": "1.0"}

@mcp.prompt
def analyze_data(data_points: list[float]) -> str:
    formatted_data = ", ".join(str(point) for point in data_points)
    return f"Please analyze these data points: {formatted_data}"
```

### Server constructor: the parameters that matter most

```python
mcp = FastMCP(
    "DataAnalysis",
    instructions="Provides tools for analyzing numerical datasets. Start with get_summary() for an overview.",
)
```

| Parameter | Type (default) | Use |
| --- | --- | --- |
| `name` | `str \| None` | Shown in clients and logs; random if omitted |
| `instructions` | `str \| None` | How to use the server; clients surface it to the LLM |
| `version` | `str \| int \| float \| None` | Defaults to the FastMCP version |
| `tools` | `Sequence[Tool \| Callable] \| None` | Register tools without decorators |
| `lifespan` | `Lifespan \| LifespanCallable \| None` | Startup/teardown logic, see [context-and-dependencies](context-and-dependencies/SKILL.md) |
| `middleware`, `providers`, `transforms` | sequences | Cross-cutting behavior, dynamic components, presentation changes |
| `on_duplicate` | `"warn" \| "error" \| "replace" \| "ignore"` (`warn`) | Duplicate registrations |
| `strict_input_validation` | `bool` (`False`) | `True` rejects type mismatches instead of coercing `"10"` → `10` |
| `mask_error_details` | `bool \| None` | Hide internal error details; defaults to `FASTMCP_MASK_ERROR_DETAILS` |
| `tasks` | `bool \| None` (`False`) | Server-wide default for `@mcp.tool(task=...)`; needs `fastmcp-tasks` |
| `client_log_level` | `LoggingLevel \| None` | Minimum level for `context.log()` messages sent to clients |
| `cache_ttl`, `cache_scope` | `int`, `"public" \| "private"` | Freshness hints for list/read responses (SEP-2549) |
| `session_state_store` | `AsyncKeyValue \| None` | Persistent session state; in-memory by default |

Other server features: `@mcp.custom_route("/health", methods=["GET"])` adds HTTP routes; `mcp.enable(tags=..., only=True)` / `mcp.disable(tags=...)` filter components by tag (`@mcp.tool(tags={"public"})`).

## Calling a server

The FastMCP `Client` is async. `async with client:` opens the connection, which stays open for every call inside the block:

```python
import asyncio
from fastmcp import Client

client = Client("http://localhost:8000/mcp")

async def call_tool(name: str):
    async with client:
        result = await client.call_tool("greet", {"name": name})
        print(result)

asyncio.run(call_tool("Ford"))
```

Pass a server object for in-memory tests (see [testing](testing/SKILL.md)). To launch local code over stdio, pass a `Path`: `Client("server.py")` (a bare string) is deprecated and will be removed in FastMCP 5.

## FastMCP 4 mental model: two protocol eras

FastMCP 4 serves **both** MCP protocol eras from one server and negotiates per connection:

- **Modern, sessionless (`2026-07-28`)**: each request carries everything needed to answer it. There is no live session, so **the server cannot push a request to the client while a tool runs**.
- **Handshake era**: the older session-based protocol; still works unchanged.

`Client(url)` probes for the modern protocol and falls back to the handshake. Pin `Client(url, mode="legacy")` only when you need the session back-channel.

Consequences for code you write:

| Need | FastMCP 4 way |
| --- | --- |
| Generate text with an LLM in a tool | Call the provider SDK directly from the server. `ctx.sample()`, `ctx.sample_step()` and `ctx.list_roots()` are **removed** in every era. |
| Long-running work | Background tasks: `@mcp.tool(task=True)` + `mcp.add_extension(TasksExtension())` (package `fastmcp-tasks`). The call returns a handle at once; the client polls. See [background-tasks](background-tasks/SKILL.md). |
| Ask the user mid-tool | On modern connections, return an `InputRequiredResult`; the client calls the tool again with answers in `ctx.input_responses`. `ctx.elicit()` works only on handshake-era connections. |
| Per-user state | `UserSession` parameter (requires authentication) or `SessionId`. |
| Shared deps | `Annotated[T, Depends(fn)]` aliases, see [context-and-dependencies](context-and-dependencies/SKILL.md). |

Minimal background-task server (the in-memory backend is the default; single process):

```python
import asyncio

from fastmcp import FastMCP
from fastmcp_tasks import TasksExtension

mcp = FastMCP("MyServer")
mcp.add_extension(TasksExtension())


@mcp.tool(task=True)
async def slow_computation(duration: int) -> str:
    """Run a long computation."""
    await asyncio.sleep(duration)
    return f"Completed in {duration} seconds"
```

Other FastMCP 4 additions you may meet: server extensions (`FastMCP.add_extension()`), argument completion (`@mcp.completion`), skills over MCP (4.2: `Skill`, `SkillCatalogProvider`), identity assertion for enterprise auth, and response caching. Code that builds MCP protocol models directly must use **snake_case** field names (MCP SDK v2).

If you know FastMCP from v2/v3 or from older examples, check [upgrading-from-v3](upgrading-from-v3/SKILL.md) before writing code: imports and methods moved or were removed.

## Coding Golden Rules (MANDATORY)

Always honour these when writing code:

- **KISS:** do **NOT** write **overcomplicated** code!
- **Principle of Least Surprise:** do **NOT** surprise other code readers!
- Make code **intuitive:**
    - So **familiar** it's easy to **learn**.
    - So **simple** it's easy to **understand**.
    - So **idiomatic** it's easy to **read and write**.
    - So **self-explanatory** that **code documentation** is mostly **code itself**.
    - So **lean** there is **just what's needed**, no more no less.
- **Add code comments** for other agents to follow:
    - **ONLY** when strictly required, i.e. when code itself would't be enough.
    - **Helpful** for **understanding the codebase.**
    - **Useful** to resume work by other agents.
    - **Same intuitiveness principles** as for code.

## Which subskill for which task

| Task | Subskill |
| --- | --- |
| Write a tool, shape its arguments or result, raise errors, set a timeout | [tools](tools/SKILL.md) |
| Use `Context`, logging to the client, `Depends`, a client created once at startup (lifespan) | [context-and-dependencies](context-and-dependencies/SKILL.md) |
| A tool that runs for seconds or minutes, progress, polling a task from a client | [background-tasks](background-tasks/SKILL.md) |
| pytest tests, calling tools from Python with `Client` | [testing](testing/SKILL.md) |
| `mcp.run()`, transports, `fastmcp run`, `fastmcp.json`, `FASTMCP_*` env vars | [running-and-config](running-and-config/SKILL.md) |
| Register the server with Claude Code, `.mcp.json`, env vars for API keys | [claude-code](claude-code/SKILL.md) |
| Code or memory from FastMCP 2/3 | [upgrading-from-v3](upgrading-from-v3/SKILL.md) |

Full docs index: https://gofastmcp.com/docs/llms.txt (append `.md` to any docs URL for Markdown). The docs also run as an MCP server at `https://gofastmcp.com/mcp`.

## Subskills

Read the one that matches your task:

- [tools](tools/SKILL.md): Defining MCP tools in FastMCP 4 with the @mcp.tool decorator: decorator arguments, sync and async functions, typed arguments and validation, parameter metadata with Annotated and Field, return values (content blocks, structured output, output schemas, ToolResult), errors with ToolError, timeouts and when to use a background task instead, MCP annotations, and adding or removing tools at runtime. Use when exposing a Python function as a tool, shaping a tool's arguments or result, handling tool errors, or setting a timeout.
- [context-and-dependencies](context-and-dependencies/SKILL.md): Accessing request and server state inside FastMCP 4 tools: the Context object (CurrentContext, get_context()) and its capabilities (logging, progress, resources, request state, transport), dependency injection with Depends() and Annotated dependencies, built-in dependencies, lifespans (@lifespan, lifespan context) for startup and shutdown of shared clients, and sending log messages to the client (ctx.info, ctx.warning, ctx.error). Use when a tool needs the MCP context, a shared client or config created once at startup, injected dependencies, or client-visible logging.
- [background-tasks](background-tasks/SKILL.md): Running long tools asynchronously with MCP background tasks in FastMCP 4 (tasks extension, SEP-2663): installing fastmcp[tasks], registering TasksExtension with mcp.add_extension, @mcp.tool(task=True) and TaskConfig execution modes (forbidden, optional, required) and poll intervals, Docket backends (in-memory memory:// or Redis), workers, progress and status messages (ctx.report_progress), and on the client side call_tool vs call_tool_task, ToolTask status, result and cancellation, and progress handlers. Use when a tool takes seconds to minutes, must return immediately and report its result later, or when calling, polling or testing a tasked tool.
- [testing](testing/SKILL.md): Testing FastMCP 4 servers with pytest and the in-memory fastmcp.Client: pytest fixtures that connect a Client to the server object, list_tools, call_tool with arguments, timeouts and progress handlers, reading structured results (result.data, structured_content), and asserting on tool errors (ToolError, raise_on_error). Use when writing or running tests for a FastMCP server or calling its tools from Python.
- [running-and-config](running-and-config/SKILL.md): Running and configuring FastMCP 4 servers: mcp.run() and transports (stdio default, streamable HTTP, legacy SSE), the fastmcp run CLI with entrypoints, options, uv dependency management, --reload and the MCP Inspector (fastmcp dev), the fastmcp.json project configuration (source, environment, deployment), and FASTMCP_* environment settings including logging and the Docket task backend. Use when starting a server locally, choosing a transport, writing fastmcp.json, or configuring FastMCP through environment variables.
- [claude-code](claude-code/SKILL.md): Connecting a FastMCP 4 server to Claude Code and other MCP clients: fastmcp install claude-code, manual claude mcp add, the standard MCP JSON configuration (mcpServers, command, args, env) generated with fastmcp install mcp-json, uv-managed project dependencies, environment variables, and using the server's tools from Claude Code. Use when registering a FastMCP server with Claude Code, writing a .mcp.json, or passing environment variables such as API keys to a stdio server.
- [upgrading-from-v3](upgrading-from-v3/SKILL.md): What changed from FastMCP 3 (and 2) to FastMCP 4, built on MCP Python SDK v2: moved imports, removed server methods and parameters (such as ctx.sample), the new background tasks package, behavior changes, deprecations, protocol version support, and an upgrade checklist. Use when code, examples or memory use FastMCP 2/3 APIs, when an import or method from older FastMCP fails, or before writing FastMCP code from prior knowledge.

## Source docs

Verbatim copies, for details not covered above:

- [index.md](references/index.md)
- [getting-started/installation.md](references/getting-started-installation.md)
- [getting-started/quickstart.md](references/getting-started-quickstart.md)
- [getting-started/whats-new.md](references/getting-started-whats-new.md)
- [servers/server.md](references/servers-server.md)
