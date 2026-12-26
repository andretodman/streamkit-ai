<p align="center">
  <a href="https://streamkit.pubfuse.com/mcp?utm_source=github&utm_medium=referral&utm_campaign=ai-referral">
    <img src="assets/banner.svg" alt="Pubfuse Stream Kit: go live from your AI. Claude, ChatGPT, Cursor, VS Code." width="100%">
  </a>
</p>

<h1 align="center">Stream Kit AI connector</h1>

<p align="center">
  <b>Prompt your way into live video.</b><br>
  Create live rooms, hand out host, viewer and OBS links, record, run the show and check the bill, all from Claude, ChatGPT, Cursor or VS Code.
</p>

<p align="center">
  <a href="https://streamkit.pubfuse.com/mcp?utm_source=github&utm_medium=referral&utm_campaign=ai-referral"><img alt="Connect" src="https://img.shields.io/badge/connect-streamkit.pubfuse.com%2Fmcp-7cf2c4?style=for-the-badge&labelColor=0b0c10"></a>
  <a href="https://registry.modelcontextprotocol.io/v0/servers?search=com.pubfuse"><img alt="MCP Registry" src="https://img.shields.io/badge/MCP%20Registry-com.pubfuse%2Fstreamkit-7cf2c4?style=for-the-badge&labelColor=0b0c10"></a>
  <a href="https://streamkit.pubfuse.com/pricing?utm_source=github&utm_medium=referral&utm_campaign=ai-referral"><img alt="Free tier" src="https://img.shields.io/badge/free-10k%20min%2Fmonth-7cf2c4?style=for-the-badge&labelColor=0b0c10"></a>
</p>

<p align="center">
  <img alt="Tools" src="https://img.shields.io/badge/tools-22-eef0f4?labelColor=14161c">
  <img alt="Auth" src="https://img.shields.io/badge/auth-OAuth%202.1%20%2B%20PKCE-eef0f4?labelColor=14161c">
  <img alt="Transport" src="https://img.shields.io/badge/transport-Streamable%20HTTP-eef0f4?labelColor=14161c">
  <img alt="Protocols" src="https://img.shields.io/badge/media-WebRTC%20%C2%B7%20WHIP%20%C2%B7%20WHEP-eef0f4?labelColor=14161c">
  <img alt="License" src="https://img.shields.io/badge/license-MIT-eef0f4?labelColor=14161c">
</p>

<p align="center">
  <a href="#connect-in-30-seconds">Connect</a> ·
  <a href="#what-you-can-say">Prompts</a> ·
  <a href="#the-22-tools">Tools</a> ·
  <a href="#claude-code-plugin">Claude Code plugin</a> ·
  <a href="#pricing">Pricing</a> ·
  <a href="#why-stream-kit">Why Stream Kit</a> ·
  <a href="#docs-and-links">Docs</a>
</p>

---

## Connect in 30 seconds

**Server URL (sign in with your Pubfuse account):**

```
https://streamkit.pubfuse.com/api/sk/mcp/connect
```

No account yet? The sign-in page creates a free project for you. Docs and pricing questions work before you sign in.

<table>
<tr>
<td width="50%" valign="top">

### Claude (claude.ai, Desktop, mobile)
1. **Settings → Connectors → Add custom connector**
2. Name: `Stream Kit` · URL: the server URL above
3. Click **Connect** and approve on streamkit.pubfuse.com

</td>
<td width="50%" valign="top">

### ChatGPT
1. **Settings → Apps & Connectors → Advanced → Developer mode**
2. **Create** → name `Stream Kit`, URL above, auth **OAuth**
3. Approve on streamkit.pubfuse.com, then enable it in a chat

</td>
</tr>
<tr>
<td valign="top">

### Claude Code
```bash
claude mcp add --transport http streamkit \
  https://streamkit.pubfuse.com/api/sk/mcp/connect
```
Or install the [plugin](#claude-code-plugin) to get the skills too.

</td>
<td valign="top">

### Cursor / VS Code
One click: the **Add to Cursor** and **Add to VS Code** buttons on [streamkit.pubfuse.com/mcp](https://streamkit.pubfuse.com/mcp).

Or copy [`examples/cursor/mcp.json`](examples/cursor/mcp.json) / [`examples/vscode/mcp.json`](examples/vscode/mcp.json).

</td>
</tr>
</table>

Prefer a project key over OAuth (CI, agents, scripts)? Use `https://streamkit.pubfuse.com/api/sk/mcp` with `Authorization: Bearer <keyId>:<secret>` from the [console](https://streamkit.pubfuse.com/console). See [`examples/rest`](examples/rest).

<p align="center"><img src="assets/how-it-works.svg" alt="Your AI app talks MCP to the Stream Kit connector, which drives the Stream Kit WebRTC network and returns links for hosts, viewers and OBS." width="100%"></p>

## What you can say

| You type | What happens |
|---|---|
| *"Go live as **friday-show** and give me an OBS link and a watch link."* | Creates the room, returns a host link, a shareable viewer link and OBS WHIP settings |
| *"Make a guest link for Sam that expires in 30 minutes."* | `sk_create_join_link` with role `guest`, TTL 30 min |
| *"Who's in friday-show? Mute everyone except the host."* | Lists participants, then mutes each one |
| *"Promote viewer alex to speaker."* | Updates permissions in place, no rejoin |
| *"Start recording friday-show."* … *"Stop and list my recordings."* | Records to your bucket |
| *"Why is my stream failing?"* | Pulls diagnostics and walks you through the fix |
| *"What did Stream Kit cost me this month? What would 50k viewer-minutes cost?"* | Usage plus a price estimate |
| *"Add live video to my React app."* | Uses the docs tools and skills to write the integration |
| *"Move my app off LiveKit."* | Runs the migration prompt: same SDKs, swap the URL and keys |

Built-in prompts: `go_live`, `add_live_video_to_my_app`, `migrate_from_livekit`, `why_is_my_stream_failing`.

## The 22 tools

Every tool carries MCP annotations (`readOnlyHint`, `destructiveHint`, `idempotentHint`), so your AI app asks before anything destructive.

| Group | Tools | Sign-in |
|---|---|---|
| 📚 **Docs and pricing** | `sk_search_docs` · `sk_get_doc` · `sk_get_pricing` · `sk_estimate_cost` | not needed |
| 🎬 **Go live** | `sk_create_room` · `sk_create_join_link` (host, guest, viewer, OBS) | ✓ |
| 👀 **Live state** | `sk_list_rooms` · `sk_get_room` · `sk_list_participants` | ✓ |
| 🎛 **Run the show** | `sk_mute_participant` · `sk_set_permissions` · `sk_set_room_metadata` · `sk_send_data` | ✓ |
| ⛔ **End things** | `sk_remove_participant` · `sk_end_room` *(destructive, confirmed)* | ✓ |
| ⏺ **Recording** | `sk_start_recording` · `sk_stop_recording` · `sk_list_recordings` | ✓ |
| 📊 **Account** | `sk_get_usage` · `sk_list_sessions` · `sk_get_project` · `sk_get_diagnostics` | ✓ |

**Never exposed to an AI:** API keys, team members, billing and plan changes, webhooks, bucket and S3 credentials, ingest. Those stay in the console.

Resources: every doc page is readable as `streamkit://docs/<id>`.

## Claude Code plugin

This repo is a Claude Code plugin marketplace. One plugin, `streamkit`, adds the connector and three skills:

```text
/plugin marketplace add andretodman/streamkit-ai
/plugin install streamkit@pubfuse
```

| Skill | Use it to |
|---|---|
| [`streamkit-integrate`](plugins/streamkit/skills/streamkit-integrate/SKILL.md) | Add live video, broadcasts or OBS ingest to a web, iOS, Android or React Native app |
| [`streamkit-migrate-from-livekit`](plugins/streamkit/skills/streamkit-migrate-from-livekit/SKILL.md) | Move a LiveKit app to Stream Kit (same client SDKs, new URL and keys) |
| [`streamkit-troubleshoot`](plugins/streamkit/skills/streamkit-troubleshoot/SKILL.md) | Fix black video, no audio, failed joins, TURN and OBS problems |

The skills also work in Cursor, Codex and other agents that read `SKILL.md`. The latest copies are always at [streamkit.pubfuse.com/skills](https://streamkit.pubfuse.com/skills).

## Pricing

The connector is **included on every plan**. Docs and pricing tools are free and unmetered; room tools count as normal API requests.

| Plan | Monthly | Included | Then |
|---|---|---|---|
| **Free** | $0 | 10,000 min, 25k API requests, 60 recording min | hard cap, never a surprise bill |
| **Pay as you go** | $0 | same as Free | **$0.00025/video min** · $0.00005/audio min · $0.20 per 10k requests |
| **Scale** | $249 | 1.2M min, 2M requests | $0.0002/min |
| **Enterprise** | $599 | 2M min, 99.9% SLA, DPA | self-serve, no sales call |

Full details and a calculator: **[streamkit.pubfuse.com/pricing](https://streamkit.pubfuse.com/pricing?utm_source=github&utm_medium=referral&utm_campaign=ai-referral)**. Or just ask your AI: *"What would 100 viewers for an hour cost?"*

## Why Stream Kit

| | **Stream Kit** | LiveKit Cloud | Agora | Daily |
|---|---|---|---|---|
| Video minute (pay as you go) | **$0.00025** | $0.0005 | ~$0.004 | ~$0.004 |
| Free every month | 10k min | Build plan | 10k min | some |
| Run it from Claude / ChatGPT with OAuth sign-in | **✓ 22 tools** | – | – | – |
| LiveKit client SDK compatible | ✓ | ✓ | – | – |
| OBS via WHIP, no extra service | ✓ | ingress add-on | – | – |
| Enterprise without a sales call | ✓ $599 | contact sales | contact sales | contact sales |

Competitor prices checked December 2026 from their public pricing pages. Side-by-side pages: [vs LiveKit](https://streamkit.pubfuse.com/compare/livekit) · [vs Agora](https://streamkit.pubfuse.com/compare/agora) · [vs Daily](https://streamkit.pubfuse.com/compare/daily).

## Docs and links

| | |
|---|---|
| 🏠 Product site | [streamkit.pubfuse.com](https://streamkit.pubfuse.com/?utm_source=github&utm_medium=referral&utm_campaign=ai-referral) |
| 🤖 AI connector page | [streamkit.pubfuse.com/mcp](https://streamkit.pubfuse.com/mcp) |
| 📖 Developer docs | [streamkit.pubfuse.com/docs](https://streamkit.pubfuse.com/docs) |
| 🧩 API reference | [docs/api](https://streamkit.pubfuse.com/docs/api) · [OpenAPI YAML](https://streamkit.pubfuse.com/streamkit/openapi-streamkit.yaml) |
| 🧠 For LLMs | [llms.txt](https://streamkit.pubfuse.com/streamkit/llms.txt) · [llms-full.txt](https://streamkit.pubfuse.com/streamkit/llms-full.txt) |
| 🛠 Skills | [streamkit.pubfuse.com/skills](https://streamkit.pubfuse.com/skills) |
| 💸 Pricing | [streamkit.pubfuse.com/pricing](https://streamkit.pubfuse.com/pricing) |
| 🟢 Status | [streamkit.pubfuse.com/status](https://streamkit.pubfuse.com/status) |
| 🔐 Privacy · Terms | [privacy](https://streamkit.pubfuse.com/privacy) · [terms](https://streamkit.pubfuse.com/terms) |
| 🗂 MCP Registry entry | [`registry/server.json`](registry/server.json) (`com.pubfuse/streamkit`) |
| 🏢 Pubfuse | [pubfuse.com](https://pubfuse.com) |

**Client SDKs:** [iOS](https://github.com/andretodman/streamkit-ios) · [Android](https://github.com/andretodman/streamkit-android) · [Web](https://streamkit.pubfuse.com/docs#web)

## Security

- OAuth 2.1 with PKCE, dynamic client registration, 1-hour access tokens, rotating refresh tokens, and replay detection that revokes the grant.
- Only developers and owners of a project can approve a connection. See and revoke connections any time at **[streamkit.pubfuse.com/mcp](https://streamkit.pubfuse.com/mcp)**.
- Join tokens travel in the URL fragment, so they never reach server logs.
- 120 calls a minute per connection.

Report a security issue to **support@pubfuse.com**.

## Repository layout

```text
.claude-plugin/marketplace.json   Claude Code marketplace (pubfuse)
plugins/streamkit/                the streamkit plugin: .mcp.json + skills
registry/server.json              official MCP Registry entry
examples/                         Claude, ChatGPT, Cursor, VS Code and REST setups
assets/                           banner and diagram
```

## Contributing

Issues and pull requests for the skills, examples and docs are welcome. The connector itself runs on Pubfuse's servers; report bugs in it as issues here.

<p align="center"><sub>Made by <a href="https://pubfuse.com">Pubfuse</a> · MIT licensed · Stream Kit is LiveKit-client-compatible and is not affiliated with LiveKit, Agora or Daily.</sub></p>
