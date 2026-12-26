---
name: streamkit-migrate-from-livekit
description: Migrate an app from LiveKit (Cloud or self-hosted) to Pubfuse Stream Kit. Use when a codebase uses livekit-server-sdk, livekit-client, LiveKit Swift/Android SDKs, ingress or egress and the user wants Stream Kit instead.
---

# Migrate from LiveKit to Pubfuse Stream Kit

Read the integrate skill first: https://streamkit.pubfuse.com/streamkit/skills/streamkit-integrate/SKILL.md

## Concept map

| LiveKit | Stream Kit |
|---|---|
| API key + secret, `AccessToken` (server SDK) | Project key `skp_…` + secret `sks_…`; one `POST /api/sk/v1/token` call (no JWT code) |
| `VideoGrant { room, roomJoin, canPublish, canSubscribe, canPublishData, roomAdmin, hidden }` | Token body `room`, `canPublish`, `canSubscribe`, `roomAdmin`, (data always allowed) |
| `wsUrl` (`wss://…livekit.cloud`) | `url` returned by the token call |
| `Room.connect(url, token)` (JS) | `new StreamKitRoom().connect(url, token)` |
| `localParticipant.setCameraEnabled/setMicrophoneEnabled` | `enableCameraAndMicrophone()` |
| `setScreenShareEnabled(true)` | `startScreenShare()` |
| `RoomEvent.TrackSubscribed` | event `trackSubscribed` (`e.track.stream`, `e.track.info`) |
| `RoomEvent.ParticipantConnected/Disconnected` | event `participants` (full list) |
| `RoomEvent.ActiveSpeakersChanged` / `ConnectionQualityChanged` | events `speakers` / `quality` |
| `RoomServiceClient.listRooms/deleteRoom/removeParticipant` | `GET /rooms`, `DELETE /rooms/{room}`, `POST /rooms/{room}/participants/{id}/remove` |
| Ingress (RTMP/WHIP) | `whipUrl` from the token call (WHIP, OBS 30+) |
| Egress (room composite) | `POST /rooms/{room}/recording {"action":"start"}` / `stop` |
| iOS `Room` (LiveKit Swift) | `PFStreamKitRoom` (`PubfuseStreamKit`) |
| Android `LiveKit.create(context)` | `PFStreamKitRoom(context)` |

## Steps

1. Inventory every LiveKit import (server SDK, client SDKs, webhooks, ingress, egress). List them for the user.
2. Replace server token creation with the Stream Kit token call. Keep the same room naming and identity scheme; add `platform`.
3. Replace client connect/publish/subscribe code using the map above. Keep UI code unchanged where possible.
4. Replace RoomServiceClient calls with the REST endpoints (HTTP Basic auth).
5. Replace ingress with `whipUrl`; replace egress with the recording endpoint.
6. Remove LiveKit dependencies only after the app builds and a two-person call works.
7. Leave a short MIGRATION.md listing what changed and anything not yet mapped (e.g. simulcast layers, SIP) so the user can decide.
