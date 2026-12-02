---
name: claude-code
description: 'Connecting a FastMCP 4 server to Claude Code and other MCP clients: fastmcp install claude-code, manual claude mcp add, the standard MCP JSON configuration (mcpServers, command, args, env) generated with fastmcp install mcp-json, uv-managed project dependencies, environment variables, and using the server''s tools from Claude Code. Use when registering a FastMCP server with Claude Code, writing a .mcp.json, or passing environment variables such as API keys to a stdio server.'
---

# Connect to Claude Code (and other MCP clients)

Register a local FastMCP server with [Claude Code](https://docs.anthropic.com/en/docs/claude-code) so Claude can call its tools, and generate the standard MCP JSON configuration for any other client. This covers local **stdio** servers launched with `uv`. For a server already running over HTTP, configure it with the client's own remote-server commands.

Example server used below (`server.py`):

```python
import random
from fastmcp import FastMCP

mcp = FastMCP(name="Dice Roller")

@mcp.tool
def roll_dice(n_dice: int) -> list[int]:
    """Roll `n_dice` 6-sided dice and return the results."""
    return [random.randint(1, 6) for _ in range(n_dice)]

if __name__ == "__main__":
    mcp.run()
```

## Install with the FastMCP CLI (easiest)

```bash
fastmcp install claude-code server.py
```

It builds the `uv` launch command and registers it through Claude Code's `claude mcp add`. Claude Code must be installed: FastMCP looks for `claude` on `PATH`, then in common locations such as `~/.claude/local/claude`.

- **Server object:** `server.py` auto-detects an object named `mcp`, `server` or `app`. Otherwise use `server.py:my_custom_server`.
- **Name:** `--name "Weather Server"`.

| Need | Flag |
| --- | --- |
| Extra packages | `--with pandas --with requests` (repeatable) |
| Requirements file | `--with-requirements requirements.txt` |
| Local package in editable mode | `--with-editable ./my-local-package` |
| Python version | `--python 3.11` |
| Use a uv project's `pyproject.toml` and environment | `--project /path/to/mcp-server` |
| Environment variables (API keys) | `--env API_KEY=your-api-key --env DEBUG=true` |
| Env vars from a file | `--env-file .env` |

`--project` passes through to `uv run --project`. It selects the Python environment but **does not change the working directory**, so a server that reads local files should use absolute paths or resolve them relative to the server file.

If your server needs environment variables (like API keys), you **must** include them with `--env` or `--env-file`.

Recommended: declare source and dependencies in `fastmcp.json` and install that instead of the `.py` file:

```json
{
  "$schema": "https://gofastmcp.com/public/schemas/fastmcp.json/v1.json",
  "source": {
    "path": "server.py",
    "entrypoint": "mcp"
  },
  "environment": {
    "dependencies": ["pandas", "requests"]
  }
}
```

```bash
fastmcp install claude-code fastmcp.json
```

See [running-and-config](../running-and-config/SKILL.md) for the full `fastmcp.json` format.

## Register manually with `claude mcp add`

For full control over the launch command:

```bash
# Add a server with custom configuration
claude mcp add dice-roller -- uv run --with fastmcp fastmcp run server.py

# Add with environment variables
claude mcp add weather-server -e API_KEY=secret -e DEBUG=true -- uv run --with fastmcp fastmcp run server.py

# Add with specific scope (local, user, or project)
claude mcp add my-server --scope user -- uv run --with fastmcp fastmcp run server.py

# With specific Python version
claude mcp add ml-server -- uv run --python 3.11 --with fastmcp fastmcp run server.py

# Within a project directory
claude mcp add project-server -- uv run --project /path/to/project --with fastmcp fastmcp run server.py
```

## Use it from Claude Code

Ask naturally ("Roll some dice for me"); Claude finds and calls the tool. Resources are referenced with `@server:protocol://resource/path`; prompts become slash commands `/mcp__servername__promptname`.

## MCP JSON configuration (any client)

The ecosystem-wide format: a `mcpServers` object keyed by server name.

```json
{
  "mcpServers": {
    "server-name": {
      "command": "executable",
      "args": ["arg1", "arg2"],
      "env": {
        "VAR": "value"
      }
    }
  }
}
```

| Field | Notes |
| --- | --- |
| `command` | Required for local servers; absolute path or on `PATH` |
| `args` | Optional, passed in order |
| `env` | Optional; **all values must be strings** |

Remote servers use `url` instead of `command` (not every client accepts this). `transport` is optional and inferred (`/sse` → SSE, else Streamable HTTP); `headers` go with every request:

```json
{
  "mcpServers": {
    "weather": {
      "url": "https://weather.example.com/mcp",
      "transport": "http",
      "headers": {
        "X-Api-Key": "your-key"
      }
    }
  }
}
```

### Generate it: `fastmcp install mcp-json`

Prints the server entry (server name as root key) to stdout. Paste it inside your client's `mcpServers`:

```bash
fastmcp install mcp-json server.py
```

```json
{
  "My Server": {
    "command": "uv",
    "args": [
      "run",
      "--with",
      "fastmcp",
      "fastmcp",
      "run",
      "/absolute/path/to/server.py"
    ]
  }
}
```

It accepts the same flags as `install claude-code` (`--name`, `--with`, `--with-editable`, `--with-requirements`, `--env`, `--env-file`, `--python`, `--project`, `file.py:object`, or a `fastmcp.json`), plus `--copy` to put it on the clipboard (Linux needs `xclip`, `xsel` or `wl-clipboard`).

For a server inside a uv-managed project:

```bash
fastmcp install mcp-json server.py --project .
```

```json
{
  "My Server": {
    "command": "uv",
    "args": [
      "run",
      "--project",
      "/absolute/path/to/project",
      "--with",
      "fastmcp",
      "fastmcp",
      "run",
      "/absolute/path/to/project/server.py"
    ]
  }
}
```

Facts to rely on:

- All generated file paths are **absolute**, so the config works from any working directory.
- `command` is always `uv`; `env` appears only if you set variables. `uv` must be on `PATH`.
- With `--project`, `--python` is omitted (the project defines its Python).
- Installing from `fastmcp.json` reads only `source` and `environment.dependencies`; pass `--project` on the command line even if the file sets `environment.project`.
- For published packages, write `uvx` entries by hand, e.g. `{"command": "uvx", "args": ["my-mcp-server"]}` or `["--from", "weather-mcp", "weather-server"]`.

Client config locations from the docs: Claude Desktop `~/Library/Application Support/Claude/claude_desktop_config.json` (macOS) or `%APPDATA%\Claude\claude_desktop_config.json` (Windows); Cursor `~/.cursor/mcp.json`; VS Code `.vscode/mcp.json` under a top-level `servers` key (not `mcpServers`). The FastMCP docs do not say which file Claude Code writes for each `--scope`; check Claude Code's own docs for that.

## Source docs

Verbatim copies, for details not covered above:

- [integrations/claude-code.md](references/integrations-claude-code.md)
- [integrations/mcp-json-configuration.md](references/integrations-mcp-json-configuration.md)
