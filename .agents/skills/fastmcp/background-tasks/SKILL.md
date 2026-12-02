---
name: background-tasks
description: 'Running long tools asynchronously with MCP background tasks in FastMCP 4 (tasks extension, SEP-2663): installing fastmcp[tasks], registering TasksExtension with mcp.add_extension, @mcp.tool(task=True) and TaskConfig execution modes (forbidden, optional, required) and poll intervals, Docket backends (in-memory memory:// or Redis), workers, progress and status messages (ctx.report_progress), and on the client side call_tool vs call_tool_task, ToolTask status, result and cancellation, and progress handlers. Use when a tool takes seconds to minutes, must return immediately and report its result later, or when calling, polling or testing a tasked tool.'
---

# Background Tasks

Run a long tool (seconds to minutes) as an MCP background task: the call returns a task ID at once, the work runs in a background worker, and the client polls for status and fetches the result. FastMCP implements the MCP tasks extension ([`io.modelcontextprotocol/tasks`](https://modelcontextprotocol.io/extensions/tasks/overview), SEP-2663) on top of [Docket](https://github.com/chrisguidry/docket). New in FastMCP `4.0.0`.

Tasks are **protocol-native**: any client that supports the tasks extension can start, poll and fetch a call through standard MCP. You can still use plain asyncio, threads or queues inside a server, but then no MCP client can see or poll that work.

## Enable tasks on a server

1. Install the extra (it provides the `fastmcp-tasks` package):

   ```bash
   pip install "fastmcp[tasks]"
   ```

2. Register `TasksExtension` and mark the tool `task=True`:

   ```python
   import asyncio
   from fastmcp import FastMCP
   from fastmcp_tasks import TasksExtension

   mcp = FastMCP("MyServer")
   mcp.add_extension(TasksExtension())

   @mcp.tool(task=True)
   async def slow_computation(duration: int) -> str:
       """A long-running operation."""
       for i in range(duration):
           await asyncio.sleep(1)
       return f"Completed in {duration} seconds"
   ```

Rules:

- `task=True` only marks the tool as *capable*; the extension runs it. A `task=True` tool on a server without the extension **raises at startup**.
- Task tools must be **async**. `task=True` on a sync function raises `ValueError` at registration.
- Only tools take `task=`; resources, templates and prompts do not.
- A server with the extension and at least one task tool starts an **embedded worker** automatically. No separate process is needed.
- Tasks need the modern protocol (`2026-07-28`). The **client opts in per request**; a client without the tasks capability, or pinned to `mode="legacy"`, gets a normal synchronous call (for `optional` tools).

## Execution modes

Use `TaskConfig` for control beyond the boolean:

| Mode | Client without tasks capability | Client with tasks capability |
| --- | --- | --- |
| `"forbidden"` | Runs synchronously | Runs synchronously (never tasked) |
| `"optional"` | Runs synchronously | Runs as a background task |
| `"required"` | Error: "missing required capability" | Runs as a background task |

`task=True` → `TaskConfig(mode="optional")`; `task=False` (or omitted) → `TaskConfig(mode="forbidden")`.

```python
from datetime import timedelta
from fastmcp.utilities.tasks import TaskConfig

@mcp.tool(task=TaskConfig(mode="required"))
async def must_be_background() -> str:
    return "Only runs as a background task"

# Suggest how often clients poll (a ceiling: the FastMCP client starts fast and backs off toward it)
@mcp.tool(task=TaskConfig(mode="optional", poll_interval=timedelta(seconds=30)))
async def slow_task() -> str:
    return "Eventually done"
```

- A tool called from another component via `ctx.fastmcp.call_tool()` always runs in the foreground: `optional` runs synchronously, `required` raises a tool error. Only the client can start a task.
- Server-wide default: `FastMCP("MyServer", tasks=True)` (still needs `add_extension(TasksExtension())`). Then every **sync** tool must say `task=False`, or it errors.

## Report progress and status

Inject the `Progress` dependency. It works the same whether the call runs in the foreground or as a task:

```python
from fastmcp.dependencies import Progress

@mcp.tool(task=True)
async def process_files(files: list[str], progress: Progress = Progress()) -> str:
    await progress.set_total(len(files))

    for file in files:
        await progress.set_message(f"Processing {file}")
        # ... do work ...
        await progress.increment()

    return f"Processed {len(files)} files"
```

| Call | Effect |
| --- | --- |
| `await progress.set_total(n)` | Set the number of steps |
| `await progress.increment(amount=1)` | Advance progress |
| `await progress.set_message(text)` | Update the status message |

`ctx.report_progress(progress=..., total=..., message=...)` also works (see [context-and-dependencies](../context-and-dependencies/SKILL.md)). In a foreground call it reaches the client only if the client sent a `progressToken` (otherwise it is a silent no-op). Inside a background task it records progress **on the task**, and the client reads it with the task's status.

Progress patterns: percentage (`progress=75, total=100`), absolute (`progress=3, total=10`), indeterminate (no `total`).

## Backends and configuration

`TasksExtension()` reads `FASTMCP_DOCKET_*` env vars as defaults; constructor arguments override them:

```python
mcp.add_extension(TasksExtension(url="redis://localhost:6379/0", concurrency=20))
```

| Env var | Default | Meaning |
| --- | --- | --- |
| `FASTMCP_DOCKET_URL` | `memory://` | Backend: `memory://` or `redis://host:port/db` |
| `FASTMCP_DOCKET_NAME` | `fastmcp` | Queue name; same name + URL = shared queue |
| `FASTMCP_DOCKET_CONCURRENCY` | `10` | Max concurrent tasks per worker |
| `FASTMCP_DOCKET_EXECUTION_TTL` | `PT15M` | How long task state and results are kept (ISO 8601 or seconds), reported as `ttlMs` |
| `FASTMCP_DOCKET_PARENT_TASK_SPANS` | `false` | Nest task traces in the submitting request's trace |
| `FASTMCP_TASKS_ENCRYPTION_KEY` | unset | Encrypt task context snapshots at rest; same key on every server and worker |

| Backend | Good for | Limits |
| --- | --- | --- |
| In-memory (`memory://`, default) | Zero config, single process | Pending tasks lost on restart; ~250 ms pickup; no extra workers |
| Redis / Valkey | Production | Needs Redis; tasks persist; ms pickup; scale with workers |

- **Extra workers** (Redis/Valkey only): `python -m fastmcp_tasks.worker_cli worker server.py`. Task tools must be defined at startup; tools added later are not available to workers.
- **Rotating Redis credentials:** pass a redis-py `CredentialProvider` as `TasksExtension(url=..., credential_provider=...)`, with a URL that has no username or password. Streaming providers are rejected.
- **Caller identity:** a task captures the caller's access token and HTTP headers at submission, so `get_access_token()` / `get_http_headers()` work in the worker. With Redis this snapshot is plaintext unless `FASTMCP_TASKS_ENCRYPTION_KEY` is set; with a key, a worker that cannot decrypt fails the task (drain the queue before rolling a key out). Tool arguments are always stored as plaintext.

## Ask for input mid-task

Do **not** `await ctx.elicit(...)` in a task tool: it raises. Use the guard pattern: return an `InputRequiredResult`, and FastMCP re-runs the tool with the answer on `ctx.input_responses`. The task reports `input_required` meanwhile and no worker blocks.

```python
from fastmcp import Context
from mcp.types import ElicitRequest, ElicitRequestFormParams, ElicitResult, InputRequiredResult

@mcp.tool(task=True)
async def plan_dinner(ctx: Context) -> str | InputRequiredResult:
    responses = ctx.input_responses
    if responses is None:
        request = ElicitRequest(
            params=ElicitRequestFormParams(
                message="What are you in the mood for?",
                requested_schema={"type": "object", "properties": {"cuisine": {"type": "string"}}},
            )
        )
        return InputRequiredResult(result_type="input_required", input_requests={"prefs": request})

    answer = responses["prefs"]
    assert isinstance(answer, ElicitResult)
    return f"Tonight: {answer.content['cuisine']}!"
```

## Docket dependencies, retries

Task tools can inject Docket objects to schedule more work:

```python
from docket import Docket, Worker
from fastmcp_tasks.dependencies import CurrentDocket, CurrentWorker

@mcp.tool(task=True)
async def my_task(
    user_id: str,
    progress: Progress = Progress(),
    docket: Docket = CurrentDocket(),
    worker: Worker = CurrentWorker(),
) -> str:
    await docket.add(send_report)(user_id)  # add() returns a scheduler; call it with the args
    return f"Report scheduled by {worker.name}"
```

`retry: Retry = Retry(attempts=2)` (from `docket`) gives a failing task tool a second attempt; if that fails too, the client gets the usual tool error. See the [Docket docs](https://docket.lol/) for retries and timeouts.

**Timeouts:** `@mcp.tool(timeout=...)` is **not** enforced for background tasks. Use Docket's `Timeout` dependency instead (example in [tools](../tools/SKILL.md)).

## Client side

Client task support is **opt-in**: install `fastmcp[tasks]` and `import fastmcp_tasks` somewhere in the process. Without the import, a `Client` never advertises the tasks capability and every call runs synchronously. Tasks also need `mode="auto"` (the default), not `mode="legacy"`.

**Transparent (default):** `call_tool` polls a tasked call to completion and returns the normal result:

```python
import fastmcp_tasks  # enables client task support
from fastmcp import Client

async with Client(server, mode="auto") as client:
    result = await client.call_tool("slow_computation", {"duration": 10})
    print(result.data)
```

**Explicit handle:** `call_tool_task` returns a `ToolTask` immediately. It raises `ToolError` if the tool is not `task=True` or the server lacks the extension.

```python
import asyncio
from fastmcp import Client
from fastmcp_tasks import call_tool_task

async with Client(server, mode="auto") as client:
    task = await call_tool_task(client, "slow_computation", {"duration": 10})
    print(f"Task started: {task.task_id}")

    while True:
        status = await task.status()
        if status.status in ("completed", "failed", "cancelled"):
            break
        print(f"Still working... ({status.status})")
        await asyncio.sleep(1)

    result = await task.result()
    print(f"Result: {result.data}")
```

| `ToolTask` call | Does |
| --- | --- |
| `await task.status()` | `.status` is `"working"`, `"input_required"`, `"completed"`, `"failed"` or `"cancelled"`; `.status_message` holds text |
| `await task.wait(timeout=30.0)` / `wait(state="input_required", timeout=30.0)` | Poll until terminal (or the named state); does **not** answer input requests |
| `await task.result()` or `await task` | Drive to completion (answering input) and return the result |
| `await task.cancel()` | Cooperative cancel; the task may still finish |

- A failed or cancelled task raises `ToolError`; pass `raise_on_error=False` to `call_tool_task` to get an error result instead.
- To answer mid-task questions, pass `elicitation_handler=` to `Client(...)`. Without one, a task asking for input raises `ToolError` instead of hanging.

**Progress handler** (foreground progress notifications): set it on the client or per call:

```python
async def progress_handler(
    progress: float,
    total: float | None,
    message: str | None
) -> None:
    if total:
        percentage = (progress / total) * 100
        print(f"Progress: {percentage:.1f}% - {message or ''}")
    else:
        print(f"Progress: {progress} - {message or ''}")

client = Client(Path("my_mcp_server.py"), progress_handler=progress_handler)
# or per call:
result = await client.call_tool("long_running_task", {"param": "value"}, progress_handler=my_progress_handler)
```

For pytest setup around these calls, see [testing](../testing/SKILL.md).

## Source docs

Verbatim copies, for details not covered above:

- [servers/tasks.md](references/servers-tasks.md)
- [servers/progress.md](references/servers-progress.md)
- [clients/tasks.md](references/clients-tasks.md)
- [clients/progress.md](references/clients-progress.md)
