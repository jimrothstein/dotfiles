# deepwiki-mcp

## GOAL
Learn MCP by connecting to a remote MCP server (DeepWiki) and evolving a small Python client; long-term in service of broader MCP/Gmail goals in `mcp_project`.

## PROJECT SUMMARY
- **Path**: `/home/jim/code/mcp_project/deepwiki-mcp` (symlink `project.md` -> `~/dotfiles/opencode/projects/deepwiki-mcp.md`).
- **Files**: `deepwiki-mcp.py` (v1), `deepwiki-mcp-v2-notes.md`; `.venv` Python 3.13.5, `mcp==2.3.0`; no `pyproject.toml`/`requirements.txt`.
- **v1 behavior**: async MCP client using `streamable_http_client` + `ClientSession` to `https://mcp.deepwiki.com/mcp`; initializes, `list_tools()`, calls `ask_wiki_question` for hardcoded `REPO="modelcontextprotocol/python-sdk"`, `QUESTION="What transports does this SDK support?"`; prints answer text blocks. Run: `.venv/bin/python deepwiki-mcp.py`.
- **2026-12-03**: Tutored walkthrough of `deepwiki-mcp.py` (async/coroutines, event loop/await, context managers, MCP session init/list_tools/call_tool). User ran script successfully; commented out tool-detail prints (25-27) and added `pass` in for-loop. Created project memory.

## NEXT STEPS
- Decide v2 scope from `deepwiki-mcp-v2-notes.md`: argparse/env config, `--interactive` loop, error/timeout handling, `result.isError`, schema-driven args, 3-tuple `streamable_http_client` check, logging, cleaner output/`--json`, typing/exit codes, pin deps.

## TODO
- [ ] Add `requirements.txt` or `pyproject.toml` pinning `mcp` version.
- [ ] Implement selected v2 improvements from notes.
- [ ] Consider renaming/packaging entry point if it grows.

## PLAN
- Keep as a small learning client for remote MCP servers; incrementally harden into a reusable CLI.
