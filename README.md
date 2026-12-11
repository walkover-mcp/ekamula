<p align="center"><img src="assets/ekamula-logo.png" alt="Ekamula" width="120"></p>

# Ekamula MCP

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-walkover-mcp-ekamula-994fe819/badge.svg)](https://www.tensorblock.co/mcp/servers/github-walkover-mcp-ekamula-994fe819)

**[Ekamula](https://ekamula.com): long-term memory for your AI.**

Say it once. Every AI remembers.

Ekamula is one long-term memory for you and your organization. ChatGPT saves what matters as you work and recalls it in later chats, so you stop explaining the same thing twice.

- Personal memory: your preferences, decisions and rules. Only you can see it.
- Organization memory: your team's work, filed by product, team and project, so everyone's AI works from the same notes.
- Locked to the right people: every note is for everyone on it, admins only, or only you. The check runs on every request.
- It updates, it doesn't pile up: when a decision changes, the new one replaces the old.
- Forget on request: say "forget this" and the note is removed.
- Ask, then approve: need more access? Your AI asks, and an admin approves it.

Passwords, keys, tokens and card numbers are never saved.

It is a remote MCP server (Streamable HTTP) at `https://mcp.ekamula.com/mcp`. Nothing to install: your AI tool connects to it, and you sign in to Ekamula once in the browser (OAuth). There is no API key.

## Tools
The tool list is shown by your AI tool after you sign in.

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

## Connect from Cline
Open **MCP Servers → Configure MCP Servers** and add this to `cline_mcp_settings.json`:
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
Then use the sign-in button next to `ekamula` in the MCP Servers list and sign in to Ekamula in the browser. Agent-driven install steps are in [llms-install.md](llms-install.md).

## Connect from Claude Code
```bash
claude mcp add --transport http ekamula https://mcp.ekamula.com/mcp
```
then run `/mcp` and sign in.

## Connect from Cursor
Add this to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):
```json
{
  "mcpServers": {
    "ekamula": {
      "url": "https://mcp.ekamula.com/mcp"
    }
  }
}
```
Cursor shows a sign-in prompt for `ekamula` in its MCP settings.

## Connect from VS Code
Add this to `.vscode/mcp.json`:
```json
{
  "servers": {
    "ekamula": {
      "type": "http",
      "url": "https://mcp.ekamula.com/mcp"
    }
  }
}
```
Start the server and follow the sign-in prompt.

## Connect from GitHub Copilot CLI
```bash
copilot mcp add --transport http ekamula https://mcp.ekamula.com/mcp
```
If `/mcp` shows the `ekamula` server as `needs-auth`, run `/mcp auth ekamula`.

## Connect from Gemini CLI
```bash
gemini extensions install https://github.com/walkover-mcp/ekamula
```
Complete the browser sign-in when asked. To sign in again, run `/mcp auth ekamula`.

## MCP Registry
[server.json](server.json) is the listing for the official MCP Registry, as `com.ekamula/mcp`. The `com.ekamula` name is proven by owning the `ekamula.com` domain.

One-time setup: create a signing key and publish its public half on `ekamula.com` (Git Bash or any shell with OpenSSL):
```bash
openssl genpkey -algorithm Ed25519 -out mcp-registry-key.pem
echo "v=MCPv1; k=ed25519; p=$(openssl pkey -in mcp-registry-key.pem -pubout -outform DER | tail -c 32 | base64)"
```
Add the printed line as a TXT record on `ekamula.com`. Keep `mcp-registry-key.pem` private and out of this repo.

Publish (bump `version` first for any later change):
```bash
mcp-publisher login dns --domain ekamula.com --private-key "$(openssl pkey -in mcp-registry-key.pem -noout -text | grep -A3 'priv:' | tail -n +2 | tr -d ' :\n')"
mcp-publisher publish
```

## Links
- Website: https://ekamula.com
- Privacy: https://ekamula.com/privacy
- Terms: https://ekamula.com/terms
- Support: https://ekamula.com/support

## License
MIT, see [LICENSE](LICENSE).
