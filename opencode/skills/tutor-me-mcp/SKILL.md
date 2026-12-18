---
name: tutor-me-mcp
description: Tutor the user on the architecture and data flow of Model Context Protocol (MCP) applications whenever the user says "tutor me" and the topic involves MCP, an MCP server, an MCP client, or an MCP project. Follows the tutor_me skill's chunking and step-by-step rules with an MCP-specific architecture checklist.
---

# Tutor Me: MCP

Apply the `tutor_me` skill (`~/dotfiles/opencode/skills/tutor_me/SKILL.md`) for teaching style: short chunks (~10 lines), commands `p`, `b`, `n`, `e`, terse answers, and quizzes only on request. This skill adds MCP-specific content to cover.

## Reference

- Code, definitions, and links must match the official MCP Python SDK v2 docs: https://py.sdk.modelcontextprotocol.io/get-started/
- Before stating API details, versions, or defaults, check current docs (Context7 or the page above); do not guess.

## For each project, map the architecture

Ask/answer these clearly, one chunk at a time:

1. **MCP server** — who implemented the server framework: user code, an imported module/library, or third-party (e.g. Google)? User code usually only invokes/configures the framework and registers handlers. Name the framework/library and where its source lives.
2. **MCP client** — who wrote it: user code, opencode, MCP Inspector, or another host/client?
3. **LLM** — which model is in use?
4. **Agent** — if an agent runs the loop, who wrote that code and where does the loop live? Or is the prompt hard-coded in user code?
5. **Transport / protocol** — how they connect (e.g. stdio, Streamable HTTP, in-memory `Client` for tests) and protocol version.
6. **Registration / startup** — where the server is configured (e.g. `opencode.jsonc` MCP entry, command/args/env) and who starts the process.
7. **Surfaces** — which MCP primitives are exposed and used: tools, resources, prompts.

## Framework attribution

- Identify which library/framework supplies the server framework for this project (it varies by project) and where its installed source lives.
- State that the framework is implemented in library/SDK code, not project code; the project only invokes/configures/instantiates it and registers handlers.
- Point to the exact line that instantiates the server framework.

## Flow

Trace one user query end-to-end:

`user -> client/agent -> LLM -> tool/resource/prompt call -> MCP server -> result -> LLM -> user`

Show where each step lives in the user's code. If the project is not MCP-related, say so and defer to the plain `tutor_me` skill.
