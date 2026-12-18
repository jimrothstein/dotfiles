---
name: tutor_me 
description: Use this skill whenever the user says "tutor me "  and indicates "mcp"  
---


## invoke the skill "tutor-me" 
- include that in this SKILL for mcp

## Main MCP Reference
- Any links, definitions, code examples should be consistent with the Official MCP Python SDK v2.0 https://py.sdk.modelcontextprotocol.io/get-started/



## For each project, the user will want to know:
- clearly identify each piece of mcp:  mcp client, mcp server, the LLM, agent, how is it started? 
- It is important user understand this 'architecture', how queries, tools, prompts are flowing through the entire application
- Who built the mcp server?  code the user wrote?   a module used in the user's code?  or a 3rd party code (example: Google )
- Who built the client?   code from the user?  is the client from  'opencode' or another?   Is it MCP Inspector?
-  Identify the LLM in use
- Identify protocol, transport used in the project.
- If agent, who wrote the code?  Where is the loop?
- Or, this example "hard-coded" ?  The prompt is hard-coded in the user's code
