# Ekamula

Say it once. Every AI remembers.

Ekamula is one long-term memory for you and your organization. ChatGPT saves what matters as you work and recalls it in later chats, so you stop explaining the same thing twice.

- Personal memory: your preferences, decisions and rules. Only you can see it.
- Organization memory: your team's work, filed by product, team and project, so everyone's AI works from the same notes.
- Locked to the right people: every note is for everyone on it, admins only, or only you. The check runs on every request.
- It updates, it doesn't pile up: when a decision changes, the new one replaces the old.
- Forget on request: say "forget this" and the note is removed.
- Ask, then approve: need more access? Your AI asks, and an admin approves it.

Passwords, keys, tokens and card numbers are never saved.

## MCP server

- URL: `https://mcp.ekamula.com/mcp` (Streamable HTTP)
- Auth: OAuth (protected-resource metadata published at `https://mcp.ekamula.com/.well-known/oauth-protected-resource/mcp`). Sign-in is needed before any call, including initialize and tools/list.

Complete the browser sign-in that Gemini CLI opens. To sign in again, run `/mcp auth ekamula`.

## Tools

The tool list is available after sign-in. Use only the tools the server lists. Do not assume other capabilities.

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

## Links

- Website: https://ekamula.com/
- Product MCP repo: https://github.com/walkover-mcp/ekamula
- Privacy: https://ekamula.com/privacy
- Terms: https://ekamula.com/terms
- Support: https://ekamula.com/support
