---
name: tools
description: 'Defining MCP tools in FastMCP 4 with the @mcp.tool decorator: decorator arguments, sync and async functions, typed arguments and validation, parameter metadata with Annotated and Field, return values (content blocks, structured output, output schemas, ToolResult), errors with ToolError, timeouts and when to use a background task instead, MCP annotations, and adding or removing tools at runtime. Use when exposing a Python function as a tool, shaping a tool''s arguments or result, handling tool errors, or setting a timeout.'
---

# Tools

Expose Python functions as MCP tools the LLM can call. FastMCP turns the function name, docstring and type annotations into the tool's name, description and input schema, validates arguments, runs the function and returns the result as content blocks and, when possible, structured output.

## Define a tool

```python
from fastmcp import FastMCP

mcp = FastMCP(name="CalculatorServer")

@mcp.tool
def add(a: int, b: int) -> int:
    """Adds two integer numbers together."""
    return a + b
```

- Name = function name; description = docstring (Google, NumPy or Sphinx style; `Args:` entries become parameter descriptions).
- `*args` / `**kwargs` are **not supported**.
- Sync and async both work. Sync tools run in a thread pool so they don't block the loop. Prefer `async def` for I/O such as network calls.
- Methods: decorate with the standalone `@tool()` from `fastmcp.tools`, then register the bound method with `mcp.add_tool(calc.multiply)` (otherwise `self` would show up as a parameter).

### Decorator arguments

```python
@mcp.tool(
    name="find_products",           # Custom tool name for the LLM
    description="Search the product catalog with optional category filtering.", # Custom description
    tags={"catalog", "search"},      # Optional tags for organization/filtering
    meta={"version": "1.2", "author": "product-team"}  # Custom metadata
)
def search_products_implementation(query: str, category: str | None = None) -> list[dict]:
    """Internal function description (ignored if description is provided above)."""
    return [{"id": 2, "name": "Another Product"}]
```

| Argument | Type | Purpose |
| --- | --- | --- |
| `name` | `str \| None` | Tool name (default: function name) |
| `description` | `str \| None` | Overrides the docstring description (docstring parameter descriptions still apply) |
| `title` | `str \| None` | Display title; falls back to `annotations.title`, then a title derived from the name |
| `tags` | `set[str] \| None` | Grouping and filtering |
| `icons` | `list[Icon] \| None` | Icons |
| `annotations` | `ToolAnnotations \| dict \| None` | Behavior hints (below) |
| `meta` | `dict[str, Any] \| None` | Static metadata passed to the client |
| `timeout` | `float \| None` | Seconds before the client gets an MCP error |
| `version` | `str \| int \| None` | Tool version; clients get the highest by default |
| `output_schema` | `dict[str, Any] \| None` | Override the generated output schema |
| `run_in_thread` | `bool` (`True`) | Sync tools only; `False` runs inline on the event loop (thread-affine libs such as COM, tkinter) |
| `task` | `bool \| TaskConfig \| None` | Background execution; see [background-tasks](../background-tasks/SKILL.md) |
| `auth` | `AuthCheck \| list[AuthCheck] \| None` | Authorization checks |
| `app` | `AppConfig \| dict \| bool \| None` | Render the result as an interactive UI |

## Arguments

Standard annotations become the input schema. Parameters without defaults are required:

```python
@mcp.tool
def search_products(
    query: str,                   # Required - no default value
    max_results: int = 10,        # Optional - has default value
    sort_by: str = "relevance",   # Optional - has default value
    category: str | None = None   # Optional - can be None
) -> list[dict]:
    """Search the product catalog."""
```

Supported: scalars, `bytes`, `datetime`/`date`/`timedelta` (ISO strings), collections, `X | None`, unions, `Literal` / `Enum`, `Path`, `UUID`, Pydantic models (anything Pydantic supports as a field). Watch for these:

- `bytes` takes raw strings with **no** base64 decoding; for base64, take `str` and call `base64.b64decode()`.
- Enums: clients send the **value** (`"red"`); the function receives the member (`Color.RED`).
- Pydantic model arguments must arrive as JSON **objects**, not stringified JSON.
- Default validation coerces compatible input (`"10"` → `10`). `FastMCP(..., strict_input_validation=True)` rejects coercions but still accepts the JSON forms the schema describes (ISO dates, enum values, UUID strings).
- `$ref`s in schemas are inlined when served (some clients need flat schemas); opt out with `FastMCP(..., dereference_schemas=False)`.

### Describe parameters

```python
from typing import Annotated, Literal
from pydantic import Field

@mcp.tool
def process_image(
    image_url: Annotated[str, Field(description="URL of the image to process")],
    resize: Annotated[bool, Field(description="Whether to resize the image")] = False,
    width: Annotated[int, Field(description="Target width in pixels", ge=1, le=2000)] = 800,
    format: Annotated[
        Literal["jpeg", "png", "webp"],
        Field(description="Output image format")
    ] = "jpeg"
) -> dict:
    """Process an image with optional resizing."""
```

- Shorthand: `Annotated[str, "URL of the image to process"]` (single string only).
- `Field` adds `description`, `title`, `ge`/`gt`/`le`/`lt`, `min_length`/`max_length`, `pattern`, `default`.
- Explicit `Annotated`/`Field` descriptions win over docstring `Args:` entries.

### Hide parameters from the LLM

Inject values (user ids, credentials, clients) with `Depends()`. Injected parameters are excluded from the schema:

```python
from fastmcp.dependencies import Depends

def get_user_id() -> str:
    return "user_123"  # Injected at runtime

@mcp.tool
def get_user_details(user_id: str = Depends(get_user_id)) -> str:
    return f"Details for {user_id}"
```

More in [context-and-dependencies](../context-and-dependencies/SKILL.md).

## Return values

Every result becomes traditional **content blocks**. Results that have an object form also become **structured content**.

| Returned value | Content block |
| --- | --- |
| `str` | `TextContent` |
| `bytes` | `TextContent` (UTF-8 if possible, else base64); use `File` for binary with a MIME type |
| `fastmcp.utilities.types.Image` / `Audio` / `File` | `ImageContent` / `AudioContent` / base64 `EmbeddedResource` |
| MCP SDK content blocks | As-is |
| A list of the above | Each item converted |
| `None` | Empty response |

`Image(path="chart.png")` or `Image(data=..., format="png")` (`path`/`data` are mutually exclusive). Helpers convert only when returned directly or in a list; inside a dict use `.to_image_content()`.

Structured content rules:

- `dict`, Pydantic models and dataclasses → **always** structured content.
- `int`, `str`, `list`, ... → structured only with a return annotation that describes them (`-> int`, `list[dict]`; a bare `list` or `Any` gives no schema). Primitives are wrapped as `{"result": value}` (schema flag `x-fastmcp-wrap-result`); FastMCP clients unwrap it.
- A return annotation generates the **output schema** (dataclass/Pydantic fields become properties). Override with `@mcp.tool(output_schema={...})`. Output schemas must be `"type": "object"`, and a tool with one **must** return matching structured output.

```python
from dataclasses import dataclass

@dataclass
class Person:
    name: str
    age: int
    email: str

@mcp.tool
def get_user_profile(user_id: str) -> Person:
    """Get a user's profile information."""
    return Person(name="Alice", age=30, email="alice@example.com")
```

### Full control: `ToolResult`

```python
from fastmcp.tools import ToolResult
from mcp.types import TextContent

@mcp.tool
def advanced_tool() -> ToolResult:
    """Tool with full control over output."""
    return ToolResult(
        content=[TextContent(type="text", text="Human-readable summary")],
        structured_content={"data": "value", "count": 42},
        meta={"execution_time_ms": 145}
    )
```

| Field | Notes |
| --- | --- |
| `content` | String, list of content blocks, or any serializable value. At least one of `content` / `structured_content` is required |
| `structured_content` | `dict` or `None`; used as content too if `content` is omitted |
| `meta` | Runtime metadata (different from the decorator's static `meta`) |
| `is_error` | `True` returns an error result (`isError: true`) without raising |

FastMCP does not transform a `ToolResult`. Use it for custom serialization (e.g. YAML in `content`, the dict in `structured_content`).

## Errors

Raise `ToolError` (from `fastmcp.exceptions`) with an actionable, safe message, including for expected business errors (bad date range, unknown id):

```python
import logging
from datetime import date

from fastmcp import FastMCP
from fastmcp.exceptions import ToolError

mcp = FastMCP("DateTools", mask_error_details=True)


@mcp.tool
def count_days(start_date: date, end_date: date) -> int:
    """Count the days in a date range."""
    if start_date >= end_date:
        raise ToolError(
            "start_date must be before end_date. Please correct the date range.",
            log_level=logging.WARNING,
        )
    return (end_date - start_date).days
```

| Exception | Use |
| --- | --- |
| `ToolError` | The tool cannot complete; tell the caller how to fix the call |
| `ValidationError` (FastMCP's, not Pydantic's) | Argument or return validation failed |
| `AuthorizationError` | Access denied by an authorization check |
| `NotFoundError` | A FastMCP component (tool/resource/prompt) is missing, **not** a missing business entity |

- `ToolError`, `ValidationError` and `AuthorizationError` in `tools/call` become a **result** with `isError: true`, not a JSON-RPC error.
- `mask_error_details=True` hides messages of ordinary exceptions; explicit `ToolError`/`ValidationError` messages still go out, so keep them safe.
- `log_level=` on `ToolError` sets its server log level (default `logging.ERROR`).

## Timeouts

```python
@mcp.tool(timeout=30.0)
async def fetch_data(url: str) -> dict:
    """Fetch data with a 30-second timeout."""
    ...
```

- On timeout the client gets MCP error `-32000`. Async tools are cancelled at the next checkpoint; sync worker threads cannot be interrupted (FastMCP waits for them). Side effects are not undone.
- Opt-in per tool; there is **no** server-level default.
- `timeout` + `run_in_thread=False` on a sync tool is rejected at registration.
- **`timeout` does not apply to background tasks** (`task=True`). Use Docket's `Timeout` dependency instead:

```python
from datetime import timedelta
from docket import Timeout

@mcp.tool(task=True)
async def long_running_task(
    data: str,
    timeout: Timeout = Timeout(timedelta(minutes=10))
) -> str:
    """Task with a 10-minute timeout enforced by Docket."""
    ...
```

For operations you know are long, use `task=True` rather than a timeout; see [background-tasks](../background-tasks/SKILL.md).

## Annotations (behavior hints)

```python
from mcp.types import ToolAnnotations

@mcp.tool(annotations=ToolAnnotations(readOnlyHint=True, idempotentHint=True, openWorldHint=False))
def search_products(query: str) -> list[dict]:
    """Search the product catalog."""
    return [{"id": 1, "name": "Widget", "price": 29.99}]
```

| Hint | Default | Meaning |
| --- | --- | --- |
| `title` | none | Display name |
| `readOnlyHint` | false | Only reads; clients may skip confirmation |
| `destructiveHint` | true | For non-read-only tools: changes cannot be undone |
| `idempotentHint` | false | Repeated identical calls have no extra effect |
| `openWorldHint` | true | Talks to external systems |

Hints are advisory and do not enforce security.

## Managing tools at runtime

- **Visibility:** `mcp.disable(names={"admin_action"})`, `mcp.disable(tags={"admin"})`, `mcp.enable(tags={"public"}, only=True)`. Disabled tools are not listed and cannot be called.
- **Duplicates:** `FastMCP(on_duplicate="warn" | "error" | "replace" | "ignore")`. Identity is type + name + version; `"error"` raises `ValueError`.
- **Remove:** `mcp.local_provider.remove_tool("calculate_sum")`.
- **Tell clients the list changed:** server-level changes send no notifications. `await mcp.notify_tools_changed()` reaches modern (`2026-07-28`) clients with an open listen stream, from anywhere (even with no request in flight). For handshake-era clients, a tool can send `await ctx.send_notification(ToolListChangedNotification())` to the calling session.
- **Context in tools:** add `ctx: Context` for logging, progress and resources; see [context-and-dependencies](../context-and-dependencies/SKILL.md).

## Source docs

Verbatim copies, for details not covered above:

- [servers/tools.md](references/servers-tools.md)
