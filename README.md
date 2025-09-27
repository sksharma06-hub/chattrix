# Chattrix — Ready-to-run (with JWT demo fallback)

## What's included
- server/ — Express + Socket.IO signaling server (port 4000)
  - Accepts a demo token `demo_jwt_token` for easy local testing. Send a username in socket auth: `{ token: "demo_jwt_token", username: "Alice" }`
- client/ — Vite + React client (dev server with `npm run dev`)
  - demo client uses the demo token by default and sets username "You"

## Quick start (local)

1. Open two terminals.

2. Start server:
   ```
   cd server
   npm install
   npm run dev
   ```
   Server runs on http://localhost:4000

3. Start client:
   ```
   cd client
   npm install
   npm run dev
   ```
   Client runs on a Vite port (usually http://localhost:5173)

4. Testing chat & video:
   - Open the client URL in two browser windows/tabs.
   - In one tab, set Callee username to "You" or "Alice" and the other tab set username by editing the `socket` auth in `src/App.jsx` (or open DevTools Console and run `socket.auth = { token: "demo_jwt_token", username: "Alice" }; socket.connect();`).
   - To make a call, enter the callee's username (the other tab's username) and click Call.
   - Use Send to send chat messages.

## Notes
- For production use real JWTs and set `JWT_SECRET` environment variable on the server.
- Use HTTPS and proper TURN servers for reliable WebRTC across NAT/firewalls.
- This is a minimal starter for local testing and demonstration.


## 🚀 One-click Deploy

- Backend (server) on Render:  
  [![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy)

- Frontend (client) on Vercel:  
  [![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new)

Just upload this repo to GitHub, then click the buttons above to deploy!
