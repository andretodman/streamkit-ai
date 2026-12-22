---
name: streamkit-troubleshoot
description: Diagnose Pubfuse Stream Kit connection, media or billing problems from diagnostics output, inspector data or API errors.
---

# Troubleshoot Pubfuse Stream Kit

With the Stream Kit MCP connector installed, call `sk_get_diagnostics`, `sk_list_rooms` and `sk_get_room` first.

Ask for (or collect): the room name, the client's `diagnostics()` output, and the API error body if a token call failed.
The console's Troubleshoot tab (https://streamkit.pubfuse.com/console) runs a connection test and shows relay status; the Live tab shows per-participant transport and track stats.

| Symptom | Likely cause | Fix |
|---|---|---|
| Token call 401 `UNAUTHORIZED` | Wrong secret, or key revoked | Create a new key in the console; update server env |
| 402 `FREE_TIER_EXHAUSTED` | Free plan minutes used | Switch the project to Pay as you go (Billing tab) |
| 402 `PROJECT_LIMITED` / `MINUTE_CAP` | Unpaid usage or admin cap | Pay outstanding usage / ask support to raise the cap |
| 403 `PROJECT_SUSPENDED` | Suspended by Pubfuse | Contact support@pubfuse.com |
| 429 `CONCURRENCY_LIMIT` | Too many live participants for the plan | Upgrade plan or lower concurrency |
| WebSocket connects, ICE `failed` | UDP blocked; no relay | Check relay status in Troubleshoot; relay (TURN) must be available |
| One user keeps disconnecting | Same `identity` used on two devices | Use a unique identity per connection |
| Video freezes, high `packetsLost`/`jitterMs` | Weak uplink | Lower publish resolution/frame rate for that participant |
| Black video on iOS/Android | Camera permission missing | Add Info.plist keys / request runtime permission |
| OBS will not connect | Wrong service or token | OBS 30+, Service WHIP, Server = `whipUrl`, Bearer = token minted with canPublish |

Explain the cause in one or two sentences and give the exact change to make.
