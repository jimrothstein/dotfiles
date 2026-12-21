# mcp_project

## Project Summary
- 2026-12-20: Added `example01/` and `example02/` (copies of `client.py`, `server.py`); no per-folder project/venv — both reuse root uv env via `uv run`.
- Simple MCP server demo (`server.py`) using the `mcp` SDK's `MCPServer` class: one tool (`add`), one resource (`greeting://{name}`), one prompt (`summarize`).

## NEXT STEPS
- Next session: review the concepts with the user — what is the client, the tool, the server, the host/how the LLM gets tools.
- Decide whether to register `simple_mcp` in `~/dotfiles/opencode/opencode.jsonc` so opencode itself can call `add`.
- User reviewing candidate directions offline; pick one next session:
  1. Study examples at https://github.com/modelcontextprotocol/servers
  2. Build my own MCP server
  3. Connect to a remote MCP server
  4. Understand the MCP protocol itself
- All are in service of the Gmail goal above.
- Consider adding a git remote so commits can be pushed (currently no remote configured).

## TODO
- Decide how to fold existing `gmail-mcp` (in python_project) into this folder/memory, or start fresh.

## PLAN
- Keep this as a minimal learning/demo project for MCP servers; possibly extend with more tools/resources later.
- Long term: extend into a Gmail organizing MCP server (sort/label emails) used via opencode.
