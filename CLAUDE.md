# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

MCP Chat is a CLI application for interactive AI chat via the Anthropic API. It uses the MCP (Model Control Protocol) to expose documents, tools, and prompts through a local server that the client communicates with over stdio.

## Environment Setup

Requires a `.env` file in the project root:

```
ANTHROPIC_API_KEY=""   # Required
CLAUDE_MODEL=""        # Required (e.g. claude-opus-4-7)
USE_UV=1               # Optional: use uv to spawn the MCP server subprocess
```

## Commands

```bash
# Install dependencies (recommended)
uv venv && source .venv/bin/activate
uv pip install -e .

# Run the app
uv run main.py

# Run with additional MCP servers as CLI args
uv run main.py extra_server.py

# Test the MCP client standalone
uv run mcp_client.py
```

No lint, type checks, or test suite are configured.

## Architecture

The app has three layers that communicate at startup and run time:

```
main.py
  └── spawns mcp_server.py as a subprocess (stdio transport)
  └── instantiates MCPClient (wraps MCP ClientSession over stdio)
  └── instantiates core.Claude (Anthropic API wrapper)
  └── wires both into core.CliChat → core.CliApp (prompt-toolkit REPL)
```

**`mcp_server.py`** — MCP server built with `FastMCP`. Defines a `docs` dict (document ID → content) and exposes tools, resources, and prompts to clients. All MCP features are TODO stubs.

**`mcp_client.py`** — Async context manager wrapping `mcp.ClientSession` over stdio. All higher-level methods (`list_tools`, `call_tool`, `list_prompts`, `get_prompt`, `read_resource`) are TODO stubs that must be implemented against the live session.

**`core/`** — Not yet created. `main.py` expects three modules:
- `core.claude.Claude(model)` — Anthropic API wrapper
- `core.cli_chat.CliChat(doc_client, clients, claude_service)` — chat logic bridging MCP clients and Claude
- `core.cli.CliApp(chat)` — `prompt-toolkit`-based REPL with tab-completion for `/commands` and `@document` references

**Multi-server support** — `main.py` always spawns one `doc_client` from `mcp_server.py`. Additional MCP servers passed as positional CLI args are each spawned as separate `MCPClient` instances and registered in a `clients` dict, keyed as `client_{i}_{script}`.

**Subprocess launch** — The `mcp_server.py` subprocess is spawned via `uv run mcp_server.py` when `USE_UV=1`, otherwise `python mcp_server.py`. Extra CLI-arg servers always use `uv run`.
