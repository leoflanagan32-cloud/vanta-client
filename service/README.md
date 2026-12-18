# Vanta online service

Friends, chat, online status, and the "plays on Vanta" check behind the tab-list logo.
It is a single Node file with no dependencies.

## How sign-in works

It uses the same check Minecraft servers use:

1. The launcher asks `/v1/auth/challenge` for a one-time `serverId`.
2. The launcher calls Mojang's `session/minecraft/join` with the player's own access token and that `serverId`.
3. The launcher sends its name to `/v1/auth/verify`. The service asks Mojang's `hasJoined` to confirm it, then issues a session token that lasts 30 days.

The service never sees a Microsoft or Minecraft token or password.

## Run

```
node server.mjs            # PORT=8787, DATA_DIR=./data
```

Set the launcher's `MAIN_VITE_SERVICE_URL` in `.env` to the public URL, for example `https://vanta-online.onrender.com`. It reaches the game as `-Dvanta.service`.

## Data kept

The service stores the following in `data.json`:

- usernames and UUIDs
- friend lists and friend requests
- the last 200 messages per conversation
- unread counts
- two privacy settings: show the Vanta logo to others, and share the current server with friends

Online status is held in memory only.
