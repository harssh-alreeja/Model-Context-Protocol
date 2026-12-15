# Document MCP

A small Python MCP server and client built while learning the Model Context Protocol (Anthropic's Claude Academy course).

## What it does

**Server (`mcp_server.py`)**
- **Tools:** `read_doc_contents`, `edit_document`
- **Resources:** `docs://documents` (list of doc ids), `docs://documents/{doc_id}` (doc content)
- **Prompts:** `format` (rewrites a doc in markdown)

**Client (`mcp_client.py`)**
Async client over STDIO that lists tools, calls them, reads resources and fetches prompts.

The documents are an in-memory dict, so edits reset when the server restarts.

## Setup

```bash
pip install "mcp[cli]<2"
```

This uses `mcp` 1.x (`FastMCP`). Version 2.x renamed it to `MCPServer`.

## Run

Client (starts the server itself):
```bash
python mcp_client.py
```

Test the server with MCP Inspector (needs Node.js):
```bash
npx @modelcontextprotocol/inspector mcp run mcp_server.py
```

## Next

- Connect the client to an LLM so it picks tools on its own
- Build an agent with LangGraph on top of GitHub's MCP server
