---
name: streamkit-integrate
description: Add Pubfuse Stream Kit live video/audio to an app. Use when asked to add live streaming, video calls, broadcasts, rooms or WebRTC with Stream Kit to a web, iOS, Android or server codebase.
---

# Integrate Pubfuse Stream Kit

Pubfuse Stream Kit is a hosted WebRTC platform (SFU rooms, WHIP ingest, WHEP playback, recording).

Tip: if the Stream Kit MCP connector is installed (https://streamkit.pubfuse.com/api/sk/mcp, see https://streamkit.pubfuse.com/mcp), use `sk_search_docs` for API details and `sk_create_room` to make a test room with host and viewer links while you build.
Site: https://streamkit.pubfuse.com · Docs: https://streamkit.pubfuse.com/docs · Map: https://streamkit.pubfuse.com/streamkit/llms.txt

## Facts to rely on

- Credentials: a project key `skp_…` and secret `sks_…` from the console (https://streamkit.pubfuse.com/console). The secret is **server-only**. Read them from env vars `SK_KEY` / `SK_SECRET`; never commit them or ship them in a client.
- Token call (server side, one HTTPS request, HTTP Basic auth):
  `POST https://streamkit.pubfuse.com/api/sk/v1/token`
  body `{"room":"<name>","identity":"<unique user/device id>","name":"<display>","platform":"web|ios|android|obs","canPublish":true,"canSubscribe":true,"roomAdmin":false,"ttlSeconds":21600}`
  → `{ token, url, room, whipUrl, whepUrl, expiresAt }`. `url` is the WebSocket signaling URL clients connect to.
- Room names: 1–96 chars of `A-Z a-z 0-9 _ - .`. Rooms are private to the project; they open on first join.
- Identity must be unique per connection; reusing it replaces the older connection.
- Viewers: `canPublish:false`.
- Always pass `platform` so usage by iOS/Android/web shows correctly in the console.

## Steps

1. **Server endpoint.** Add an authenticated route in the app's existing backend, e.g. `POST /streamkit-token`, that checks the signed-in user, decides room + grants, calls the token API with Basic auth, and returns `{token,url}` to the client. Example (Node):
   ```js
   const r = await fetch("https://streamkit.pubfuse.com/api/sk/v1/token", {
     method: "POST",
     headers: { "Content-Type": "application/json",
       Authorization: "Basic " + Buffer.from(`${process.env.SK_KEY}:${process.env.SK_SECRET}`).toString("base64") },
     body: JSON.stringify({ room, identity: user.id, name: user.name, platform }),
   });
   if (!r.ok) throw new Error((await r.json()).code); // see error codes below
   const { token, url } = await r.json();
   ```
2. **Web client.**
   ```js
   import { StreamKitRoom } from "https://streamkit.pubfuse.com/api/sk/sdk/streamkit.js";
   const room = new StreamKitRoom();
   room.on((e) => {
     if (e.type === "trackSubscribed") attachMedia(e.track.stream, e.track.info); // e.track.info.source: camera|microphone|screen_share
     if (e.type === "trackUnsubscribed") detachMedia(e.sid);
     if (e.type === "participants") renderParticipants(e.participants);
   });
   await room.connect(url, token);
   await room.enableCameraAndMicrophone(); // only for publishers
   ```
   Other methods: `startScreenShare()`, `stopScreenShare()`, `publishTrack(track, source)`, `unpublishTrack(track)`, `diagnostics()`, `disconnect()`.
3. **iOS (Swift).** SPM package `https://github.com/andretodman/streamkit-ios`, product `PubfuseStreamKit`, iOS 15+.
   ```swift
   import PubfuseStreamKit
   let room = PFStreamKitRoom()
   try await room.join(serverUrl: url, token: token, publish: true) // also turns on camera and microphone; viewers: publish: false
   // room.switchCamera(), room.setMicMuted(_:), room.setCameraMuted(_:), room.diagnostics(), room.disconnect()
   ```
   Add `NSCameraUsageDescription` and `NSMicrophoneUsageDescription`.
4. **Android (Kotlin).** Add the repository `https://jitpack.io` and the dependency `com.github.andretodman:streamkit-android:1.0.0` ([source](https://github.com/andretodman/streamkit-android)), minSdk 24.
   ```kotlin
   import com.pubfuse.streamkit.PFStreamKitRoom
   import kotlinx.coroutines.flow.first
   // inside a coroutine on the main thread
   val room = PFStreamKitRoom(context)
   room.connect(serverUrl = url, token = token)
   if (room.state.first { it != "connecting" } == "connected") room.enableCameraAndMicrophone(frontCamera = true)
   // switchCamera(), setMicMuted(), setCameraMuted(), sendData(payload, topic), diagnostics(), disconnect()
   ```
   Request `CAMERA` and `RECORD_AUDIO` at runtime.
5. **OBS / encoders.** Token with `"platform":"obs"`; OBS 30+ → Service WHIP, Server = `whipUrl`, Bearer = `token`. Playback with any WHEP player at `whepUrl` + viewer token.
6. **Moderation and recording (server).** Same Basic auth, base `https://streamkit.pubfuse.com/api/sk/v1`:
   `GET /rooms`, `GET /rooms/{room}`, `DELETE /rooms/{room}`, `POST /rooms/{room}/participants/{identity}/remove`,
   `POST /rooms/{room}/recording {"action":"start"|"stop"}`, `GET /recordings`, `GET /usage`.
   Server-side controls: `POST /rooms {name, metadata}`, `PUT /rooms/{room}/metadata`, `PATCH /rooms/{room}/participants/{identity}`
   (name, metadata, canPublish, canSubscribe, canPublishData; in place), `POST /rooms/{room}/participants/{identity}/mute {muted, source}`,
   `POST /rooms/{room}/data {topic, payload, destinationIdentities}`, `POST /rooms/{room}/ingest {url}`.
   Project admin with the same key: `/project`, `/keys`, `/members`, `/webhook`, `/recording-bucket`, `/usage/series`, `/sessions`, `/billing`, `/audit`.
   Full list: https://streamkit.pubfuse.com/streamkit/openapi-streamkit.yaml

## Error codes to handle

401 `UNAUTHORIZED` (bad/revoked key) · 402 `FREE_TIER_EXHAUSTED`, `MINUTE_CAP`, `PROJECT_LIMITED` · 403 `PROJECT_SUSPENDED` · 429 `CONCURRENCY_LIMIT`. Surface a friendly message; do not retry 4xx in a loop.

## Done when

- A signed-in user can join a room from the app and see/hear another participant.
- The room shows in the console Live tab with the right platform.
- No secret is present in client code or the repo.
