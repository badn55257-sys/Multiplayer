# Battle Arena X — Multiplayer server

This is a WebSocket backend for the multiplayer protocol already built into `Battle Arena X.html` (protocol v2). It supports:

- Quick Match matchmaking
- Create room / six-character room code / join room
- Team Deathmatch and Free For All lobbies
- Player movement snapshots, basic server-side hit detection, kills, respawns, scores and match timer
- `/health` health check

## Deploy free on Render

1. Create a GitHub repository and upload the contents of this folder (`server.mjs`, `package.json`, `README.md`).
2. In Render, create **New → Web Service**, connect that repository.
3. Use **Runtime: Node**, **Build Command: `npm install`**, **Start Command: `npm start`**.
4. Deploy. Render will provide an HTTPS address such as `https://your-service.onrender.com`.
5. In the game, open **Settings → Multiplayer server → Server address** and enter the WebSocket version of that address: `wss://your-service.onrender.com`.
6. Save/Done, reload the game, then use Quick Match or Create Room. Share the six-character room code with friends.

Free hosting may sleep when idle, so the first connection can take a little time. WebSocket support must be enabled by the host. Do not use the `https://` address in the game; use `wss://`.

## Run locally

Requires Node.js 20+.

```bash
npm install
npm start
```

Open the game from a local web server and set the address in Settings to `ws://localhost:8787`.

## Notes

This is a functional starter backend matching the game's existing client protocol. Movement/collision and weapon balancing are simplified server-side; the client still renders the existing maps and effects. For a public competitive release, add persistent accounts, stronger anti-cheat, rate limiting, production monitoring and full map collision parity.
