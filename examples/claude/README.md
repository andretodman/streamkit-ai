# Claude (claude.ai, Desktop, mobile, Claude Code)

## claude.ai and Claude Desktop
1. Settings → Connectors → **Add custom connector**.
2. Name `Stream Kit`, URL `https://streamkit.pubfuse.com/api/sk/mcp/connect`.
3. Click **Connect**. Sign in on streamkit.pubfuse.com, pick a project (or let it create a free one) and approve.
4. In a chat, turn on Stream Kit from the tools menu and try: *"Go live as friday-show and give me an OBS link and a watch link."*

Connectors added on claude.ai also show up in the Claude mobile apps.

## Claude Code
```bash
claude mcp add --transport http streamkit https://streamkit.pubfuse.com/api/sk/mcp/connect
```
Run `/mcp` and choose **Authenticate**. Or install the plugin, which also adds the skills:
```text
/plugin marketplace add andretodman/streamkit-ai
/plugin install streamkit@pubfuse
```

## Disconnect
See and revoke every connection at https://streamkit.pubfuse.com/mcp.
