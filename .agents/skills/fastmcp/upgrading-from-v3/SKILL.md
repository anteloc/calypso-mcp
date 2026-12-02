---
name: upgrading-from-v3
description: 'What changed from FastMCP 3 (and 2) to FastMCP 4, built on MCP Python SDK v2: moved imports, removed server methods and parameters (such as ctx.sample), the new background tasks package, behavior changes, deprecations, protocol version support, and an upgrade checklist. Use when code, examples or memory use FastMCP 2/3 APIs, when an import or method from older FastMCP fails, or before writing FastMCP code from prior knowledge.'
---

# Upgrading FastMCP 2/3 Code to FastMCP 4

Spot and fix FastMCP 3-era code, examples or habits before they break on FastMCP 4. Most FastMCP 3 servers run unchanged. The breaks come from two sources: the MCP Python SDK v2 underneath (protocol types moved to `mcp_types`, model fields renamed to snake_case), and the sessionless `2026-07-28` protocol (no server→client back-channel; background tasks became an extension).

If code imports `from mcp.server.fastmcp import FastMCP`, it is **FastMCP 1.0 from MCP SDK v1**, not FastMCP 3. Change the import to `from fastmcp import FastMCP` and move `host`/`port` from `FastMCP(...)` to `mcp.run(transport="http", ...)`. The FastMCP docs have a separate guide for that path.

## Install

```toml
[project]
dependencies = ["fastmcp>=4"]          # or "fastmcp[tasks]>=4" for background tasks
```

Environment floors: **pydantic >= 2.12**; Starlette >= 1.0.1 (so **FastAPI >= 0.133.0**); `pydantic-ai-slim` >= 2.45. `fastmcp` is a thin wrapper over `fastmcp-slim` at the same version.

## The breaks you are most likely to hit

| v3 code / habit | FastMCP 4 |
| --- | --- |
| `ctx.sample(...)`, `ctx.sample_step(...)` | **Removed** (`AttributeError`). Call an LLM directly from the server with your own key. Or return an `InputRequiredResult` (guard pattern) to borrow the caller's model. |
| `FastMCP(sampling_handler=...)`, `sampling_handler_behavior=` | **Removed** (`TypeError`). Client-side `Client(sampling_handler=...)` is unchanged. |
| `ctx.list_roots()` | **Removed.** Take paths as tool arguments or use the guard pattern. |
| `ctx.elicit(...)` | Works only on handshake-era connections; **raises** on `2026-07-28`, which a default `Client` negotiates (`ToolError: elicitation via server-initiated requests is unavailable on 2026-07-28 connections.`). Use a guard tool, branch on `ctx.request_context.protocol_version`, or keep clients on `mode="legacy"`. It also now **requires** `response_type` (e.g. `response_type=bool`). |
| `@mcp.tool(task=True)` alone | Needs `fastmcp[tasks]` and `mcp.add_extension(TasksExtension())` (from `fastmcp_tasks`); otherwise **`RuntimeError` at startup**. See [background-tasks](../background-tasks/SKILL.md). |
| `task=` on `@mcp.resource` / `@mcp.prompt` | `TypeError`. Tools only. |
| `client.call_tool(..., task=True)` | `TypeError`. Use plain `call_tool` (transparent) or `call_tool_task(client, ...)`, and `import fastmcp_tasks` to enable client task support. |
| `from fastmcp.server.tasks import TaskConfig` | `from fastmcp.utilities.tasks import TaskConfig` |
| `CurrentDocket` / `CurrentWorker` from `fastmcp.dependencies` | `from fastmcp_tasks.dependencies import ...` |
| `ctx.set_state` read in a later call | Does not persist on the modern era (each request is a fresh connection). Use session state. |
| `Middleware.on_initialize` | Never runs on the modern era (no `initialize` handshake). |
| `Client("server.py")` | Deprecated (warns; removed in FastMCP 5). Use `Client(Path("server.py"))` or `StdioTransport`. |
| `except httpx.X` around FastMCP calls | Silently dead: FastMCP raises **httpx2** exceptions. Swap to `httpx2`. Custom `httpx_client_factory` / `httpx.Auth` given to FastMCP must be httpx2 too. |
| camelCase reads (`inputSchema`, `isError`, `structuredContent`, `mimeType`, `nextCursor`, ...) | Still work but warn (`FastMCPDeprecationWarning`); will be removed. Use snake_case (`input_schema`, `is_error`, ...). |
| `raise McpError(ErrorData(code=..., message=...))` | `raise McpError(code=-32000, message="Client not supported")`. Catching and `err.error.code` are unchanged. |

## Moved imports

| Removed | Replacement |
| --- | --- |
| `fastmcp.server.proxy` | `fastmcp.server.providers.proxy` |
| `fastmcp.server.openapi`, `FastMCPOpenAPI` | `FastMCP` + `OpenAPIProvider` from `fastmcp.server.providers.openapi` |
| `fastmcp.experimental.server.openapi` | `fastmcp.server.providers.openapi` |
| `fastmcp.experimental.utilities.openapi` | `fastmcp.utilities.openapi` |
| `fastmcp.server.apps`, `fastmcp.server.app` | `fastmcp.apps` (e.g. `AppConfig`) or `fastmcp` (`FastMCPApp`) |
| `Tool` / `ToolResult` from `fastmcp.tools.tool` | `fastmcp.tools` |
| `Resource` from `fastmcp.resources.resource` | `fastmcp.resources` |
| `Prompt` / `Message` from `fastmcp.prompts.prompt` | `fastmcp.prompts` |
| `FunctionTool` / `ParsedFunction` / `tool` from `fastmcp.tools.tool` | `fastmcp.tools.function_tool` |
| `FunctionResource` / `resource`, `FunctionPrompt` / `prompt` | `fastmcp.resources.function_resource`, `fastmcp.prompts.function_prompt` |
| `OpenAISamplingHandler` from `fastmcp.experimental.sampling.handlers` | `fastmcp.client.sampling.handlers.openai` |
| `AuthCheck`, `AuthContext`, `require_scopes`, `require_roles`, `restrict_tag`, `run_auth_checks` from `fastmcp.server.auth.authorization` | `fastmcp.server.auth` |
| `run_auth_checks_with_shortfall`, `scope_requirements` | `fastmcp.utilities.authorization` |
| `SkillsProvider` | `SkillsDirectoryProvider` from `fastmcp.skills.provider` |
| `fastmcp.server.sampling`, `SamplingTool` | removed |
| `CachableToolResult`, `CachablePromptResult`, ... | `CacheableToolResult`, `CacheablePromptResult`, ... (no alias) |
| `PromptToolMiddleware`, `ResourceToolMiddleware` | `PromptsAsTools`, `ResourcesAsTools` transforms from `fastmcp.server.transforms` |

Protocol types: `from mcp.types import TextContent, Tool, ToolAnnotations` still works and is preferred (`mcp_types` is the same package). `fastmcp.types` holds only FastMCP's own types.

## Removed server methods and parameters

| Removed | Replacement |
| --- | --- |
| `FastMCP.as_proxy(sub)` | `create_proxy(sub)` from `fastmcp.server` (target is positional) |
| `mcp.import_server(sub)` | `mcp.mount(sub)`, **not equivalent**: `mount` is live and runs the child's lifespan and middleware; for a frozen copy, register the components on the parent directly |
| `mcp.mount(sub, prefix="x")` | `mcp.mount(sub, namespace="x")` |
| `mcp.mount(sub, as_proxy=True)` | `mcp.mount(create_proxy(sub))` |
| `mcp.add_tool_transformation(name, cfg)` | `mcp.add_transform(ToolTransform({name: cfg}))` |
| `mcp.remove_tool_transformation(name)` | removed; hide with `mcp.disable(keys={...})` |
| `mcp.remove_tool(name)` | `mcp.local_provider.remove_tool(name)`, which raises `KeyError` (not `NotFoundError`) |
| tool `serializer=` | return a `ToolResult` |
| tool `exclude_args=` | give the parameter a `Depends(factory)` default (injected params are hidden from the schema) |
| `FASTMCP_DECORATOR_MODE` / `settings.decorator_mode` | removed; decorators return the original function; get the component with `await mcp.get_tool("name")` |
| `StreamableHttpTransport(sse_read_timeout=...)` | `Client(transport, timeout=...)` |

## Other behavior changes

- **Client default is `mode="auto"`**: it negotiates `2026-07-28` against a FastMCP server. Pin `Client(server, mode="legacy")` only if you need `ctx.elicit`, `on_initialize`, per-session `ctx.set_state`, `client.set_logging_level()` or `client.ping()` (which raises `Method not found` on the modern era). There is **no server-side** setting to restrict protocol versions.
- **`ctx.info` warns** with an SDK `MCPDeprecationWarning` ("The logging capability is deprecated as of 2026-07-28 (SEP-2577)"). It is benign: logging works on every era.
- **Middleware** `on_message` / `on_request` / `on_notification` now see every inbound message, including notifications and requests that fail validation. Operation hooks (`on_call_tool`, ...) are unchanged.
- **Templated resources are path-screened**: `..` segments, absolute paths and null bytes are rejected before the handler runs (configure with `ResourceSecurity(exempt_params=...)`, `security=None`, or `FastMCP(resource_security=...)`).
- **Resource-not-found** error code is now `-32602` (was `-32002`).
- **httpx2** uses the OS trust store (`truststore`, honoring `SSL_CERT_FILE`/`SSL_CERT_DIR`); HTTP loggers are now `httpx2` / `httpcore2.*`.
- **OAuth** servers with `issuer_url` ≠ `base_url` force a one-time re-authorization of clients.

## Era support at a glance

| Feature | Handshake eras | `2026-07-28` |
| --- | --- | --- |
| `ctx.info` / logging | Supported | Supported |
| Tools, resources, prompts, completions | Supported | Supported |
| `ctx.elicit` | Supported | Raises: use the guard pattern |
| `ctx.sample` / `sample_step` / `list_roots` | Removed | Removed |
| `client.set_logging_level()` | Supported | Raises |
| `Middleware.on_initialize` | Runs on connect | Never runs |
| `ctx.set_state` across calls | Persists per session | Does not persist |
| Background tasks (`task=True`) | Runs synchronously | Supported via tasks extension |

## Checklist

1. Bump pins: `pydantic>=2.12`, `pydantic-ai-slim>=2.45`, FastAPI `>=0.133.0` if Starlette conflicts.
2. Fix moved imports (tables above).
3. Replace removed server methods and keywords.
4. Replace `ctx.sample` / `ctx.list_roots` (server-side LLM call; paths as arguments). A server whose whole purpose is to use the caller's model should stay on FastMCP 3.x.
5. Find every `ctx.elicit()`: guard tool, era branch, or `mode="legacy"` clients.
6. Register `TasksExtension` for `task=True` tools; move `TaskConfig`; drop `task=` from resources/prompts and from client `call_tool`.
7. Replace tool `serializer=` / `exclude_args=` and `sse_read_timeout=`.
8. Construct `McpError` with keywords.
9. Move `httpx` handlers and factories to `httpx2`.
10. Decide each client's era (`auto` vs `legacy`).
11. Verify the behavior changes above.
12. Run CI with `FASTMCP_MCP_CAMELCASE_COMPAT=false` (or `fastmcp.settings.mcp_camelcase_compat = False`) to turn leftover camelCase reads into `AttributeError`.

The executable checklist is FastMCP's [`tests/test_upgrade_from_v3.py`](https://github.com/PrefectHQ/fastmcp/blob/main/tests/test_upgrade_from_v3.py).

## Source docs

Verbatim copies, for details not covered above:

- [getting-started/upgrading/from-fastmcp-3.md](references/getting-started-upgrading-from-fastmcp-3.md)
