# Pet Shop: WebSocket Server

A small Node.js WebSocket server that keeps the Pet Shop [admin panel](https://github.com/khato21/pet-shop) and [shop](https://github.com/khato21/pet-shop-frontend) in sync in real time.

## Related repositories

- WebSocket server (this repo): https://github.com/khato21/pet-shop-websocket
- Shop: https://github.com/khato21/pet-shop-frontend
- Admin panel: https://github.com/khato21/pet-shop

## Why it exists

Changes made in the admin panel already appeared in the shop, but sales in the shop showed up in the admin panel only after a page refresh. This server connects both apps, so stock and sales are updated on both sides without refreshing.

## How it works

- **Broadcast:** when one client (the admin panel or the shop) sends a message about a change, the server forwards it to all other connected clients.
- **Welcome message:** each new client receives a `CONNECTED` message after connecting.
- **Heartbeat:** every 30 seconds the server pings all clients and closes connections that no longer respond (ping/pong).

## Tech stack

- Node.js
- TypeScript
- [ws](https://www.npmjs.com/package/ws)
- tsx

## Getting started

```bash
npm install
npm run dev
```

The server runs on `ws://localhost:3001` by default. Another port can be set with the `PORT` environment variable.
