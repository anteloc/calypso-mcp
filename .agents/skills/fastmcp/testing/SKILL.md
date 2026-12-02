---
name: testing
description: 'Testing FastMCP 4 servers with pytest and the in-memory fastmcp.Client: pytest fixtures that connect a Client to the server object, list_tools, call_tool with arguments, timeouts and progress handlers, reading structured results (result.data, structured_content), and asserting on tool errors (ToolError, raise_on_error). Use when writing or running tests for a FastMCP server or calling its tools from Python.'
---

# Testing FastMCP Servers

Test a FastMCP server with pytest by wrapping the server object in an in-memory `fastmcp.Client`. You get no subprocess, no network and no MCP Inspector: just fast, real protocol calls. The same `Client` API calls tools from any Python code.

## Setup

1. Install `pytest-asyncio` as a dev dependency:

   ```bash
   pip install pytest-asyncio
   ```

2. Let pytest run async tests without `@pytest.mark.asyncio` on each one (`pyproject.toml`):

   ```toml
   [tool.pytest.ini_options]
   asyncio_mode = "auto"
   ```

## A client fixture

Pass the server object to `Client`; it connects in memory (`FastMCPTransport`):

```python
import pytest
from fastmcp.client import Client
from fastmcp.client.transports import FastMCPTransport

from my_project.main import mcp

@pytest.fixture
async def main_mcp_client():
    async with Client(transport=mcp) as mcp_client:
        yield mcp_client

async def test_list_tools(main_mcp_client: Client[FastMCPTransport]):
    list_tools = await main_mcp_client.list_tools()

    assert len(list_tools) == 5
```

`Client(mcp)` (positional) works the same as `Client(transport=mcp)`.

## Test a tool across inputs

```python
@pytest.mark.parametrize(
    "first_number, second_number, expected",
    [
        (1, 2, 3),
        (2, 3, 5),
        (3, 4, 7),
    ],
)
async def test_add(
    first_number: int,
    second_number: int,
    expected: int,
    main_mcp_client: Client[FastMCPTransport],
):
    result = await main_mcp_client.call_tool(
        name="add", arguments={"x": first_number, "y": second_number}
    )
    assert result.data is not None
    assert isinstance(result.data, int)
    assert result.data == expected
```

For complex results, the docs recommend [inline-snapshot](https://github.com/15r10nk/inline-snapshot) (`assert list_tools == snapshot()`, then `pytest --inline-snapshot=fix,create` fills it in) and [dirty-equals](https://github.com/samuelcolvin/dirty-equals) for non-deterministic values. FastMCP's own [test suite](https://github.com/PrefectHQ/fastmcp/tree/main/tests) is a good source of patterns.

For tools that run as background tasks, the client must `import fastmcp_tasks` to opt in; see [background-tasks](../background-tasks/SKILL.md).

## Calling tools with `Client`

### Discover

```python
async with client:
    tools = await client.list_tools()
    for tool in tools:
        print(tool.name, tool.description)
        print(tool.input_schema)
```

`list_tools()` follows pagination and returns the full catalog (`mcp_types.Tool` objects). `list_tools_mcp(cursor=...)` gives one raw page at a time.

### Call

```python
async with client:
    result = await client.call_tool("add", {"a": 5, "b": 3})
    print(result.data)             # 8
    print(result.content[0].text)  # "8"
```

Arguments are a dict. In multi-server clients, tool names are prefixed with the server name (`weather_get_forecast`).

| `call_tool()` option | Effect |
| --- | --- |
| `timeout=2.0` | Abort if execution takes longer (seconds) |
| `progress_handler=fn` | Receive progress for this call |
| `raise_on_error=False` | Return an error result instead of raising `ToolError` |
| `meta={...}` | Send ancillary data (trace IDs, request source) |
| `version="1.0"` | Call a specific tool version (default: highest) |

### Read results (`CallToolResult`)

| Property | Type | Holds |
| --- | --- | --- |
| `.data` | `Any` | Fully hydrated Python objects (datetimes, UUIDs, custom classes) rebuilt from the output schema |
| `.content` | `list[mcp_types.ContentBlock]` | Standard content blocks (`TextContent`, `ImageContent`, ...) |
| `.structured_content` | `dict[str, Any] \| None` | Raw structured JSON as sent |
| `.is_error` | `bool` | Whether execution failed |
| `.meta` | `dict[str, Any] \| None` | The server's `_meta` |

- Primitive results (`int`, `str`, `bool`) are wrapped by the server as `{"result": value}` and unwrapped by the client, so `.data` holds the plain value.
- Structured content without an output schema arrives as a dict in `.data`. Without structured content, or when deserialization fails, `.data` is `None`; fall back to `.content`:

```python
async with client:
    result = await client.call_tool("legacy_tool", {"param": "value"})

    if result.data is not None:
        print(f"Structured: {result.data}")
    else:
        for content in result.content:
            if hasattr(content, 'text'):
                print(f"Text result: {content.text}")
```

### Errors

`call_tool()` raises `ToolError` on failure:

```python
from fastmcp.exceptions import ToolError

async with client:
    try:
        result = await client.call_tool("potentially_failing_tool", {"param": "value"})
        print("Tool succeeded:", result.data)
    except ToolError as e:
        print(f"Tool failed: {e}")
```

Or check `is_error` yourself:

```python
async with client:
    result = await client.call_tool(
        "potentially_failing_tool",
        {"param": "value"},
        raise_on_error=False
    )

    if result.is_error:
        print(f"Tool failed: {result.content[0].text}")
    else:
        print(f"Tool succeeded: {result.data}")
```

In tests, assert on failures with `pytest.raises(ToolError)`.

### Raw protocol

`await client.call_tool_mcp("my_tool", {...})` returns the raw `mcp_types.CallToolResult`, with no automatic deserialization.

## Source docs

Verbatim copies, for details not covered above:

- [servers/testing.md](references/servers-testing.md)
- [clients/tools.md](references/clients-tools.md)
