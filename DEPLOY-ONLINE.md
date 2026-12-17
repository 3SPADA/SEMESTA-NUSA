# Deploy SEMESTA NUSA Online Beta

## Current deployment layout

- `semesta-nusa-game`: static HTML5 frontend.
- `semesta-nusa-online-server`: Colyseus WebSocket server in Singapore.
- Render Blueprint: `render.yaml` at the repository root.

## Required source bundle

Upload this exact file to the repository root:

`Semesta-Nusa-Online-Deploy-v0.3.zip`

Use the ZIP attached to the project conversation. Do not rename it. The Blueprint unpacks this archive during each service build and reads:

- `index.html`
- `assets/`
- `online-core/server/`

## Deploy sequence

1. Upload the ZIP to the root of this GitHub repository and commit it to `main`.
2. In Render, open **New + → Blueprint** and select `3SPADA/SEMESTA-NUSA`.
3. Review the two planned services. The server is configured on the Free plan for beta testing.
4. Apply the Blueprint after reviewing the plan.
5. Wait for both services to finish deploying.
6. Open the static service URL. In the game's **ONLINE BETA · SERVER ROOM** box, enter the server service URL converted from `https://...` to `wss://...`, then create/join a room.

## Important

- This is an early beta: Online Beta currently covers player presence/movement, avatar look, chat and emotes only. Voice/video and other PeerJS-hosted systems remain on the legacy transport.
- The free server may sleep during inactivity and can have a cold start.
- No 100–500 concurrent-player capacity or production availability is guaranteed. Load testing and operational monitoring are still required.
