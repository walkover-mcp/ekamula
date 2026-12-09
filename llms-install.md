# Installing the Ekamula MCP server

These steps are for AI agents (such as Cline) setting up this server for a user.

Ekamula MCP is a remote server. There is nothing to clone, build or run locally: the client connects to `https://mcp.ekamula.com/mcp` over Streamable HTTP. There is no API key to ask for; the user signs in to Ekamula in their browser.

## 1. Add the server to the MCP settings
Add this entry to the `mcpServers` object in the MCP settings file (for Cline: `cline_mcp_settings.json`). Keep any servers already in the file.

```json
{
  "mcpServers": {
    "ekamula": {
      "type": "streamableHttp",
      "url": "https://mcp.ekamula.com/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

The `type` must be `streamableHttp`.

## 2. Sign in
The server needs the user to sign in before it answers any request, including the tool list: in Cline's **MCP Servers** list, use the sign-in button next to `ekamula`. A browser window opens for the Ekamula sign-in (OAuth). Ask the user to finish it; do not try to sign in for them.

## 3. Verify
After sign-in, the `ekamula` server should show as connected and list its tools.

## Using it
Use only the tools the server lists. Never save passwords, keys, tokens or card numbers to memory.

## Tools
The tool list is available after sign-in.

Read-only tools:
- `get_ekamula_api_docs`
- `quickstart-ekamula`
- `search_ekamula_docs`
- `search_memory`

Write/delete tools:
- `call_any_api_of_ekamula`
- `forget`
- `remember`
- `request_access`
- `send_feedback_to_ekamula`
- `setup_status`
