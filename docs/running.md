# Running Kartaz

Companion to the [README](../README.en.md). [Português](como-rodar.md)

## Prerequisites

- [Node.js](https://nodejs.org/en/) 20 or later
- [Docker](https://www.docker.com/) (for PostgreSQL)
- [Xcode](https://developer.apple.com/xcode/) (iOS, macOS only) or [Android Studio](https://developer.android.com/studio)
- A [Google Maps Platform](https://developers.google.com/maps) key

## 1. Backend

The backend is Rocketseat's [go-rocket-league-backend](https://github.com/rocketseat-education/go-rocket-league-backend) and is not part of this repository. It needs PostgreSQL and a `.env` with at least `DATABASE_URL`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, `JWT_SECRET` and `ADMIN_API_TOKEN`.

```bash
node --env-file=.env src/server.js
```

Colyseus owns port 3000 and forwards HTTP requests to Fastify.

## 2. Player database

**This repository doesn't include any player database or photos.** The app expects the file `mobile/Kartazapp/assets/data/players-initial.json.gz`, which is in `.gitignore`. To generate it:

1. Import the players into the backend through the admin route `POST /admin/players/import-csv`, using a CSV you have the right to use.
2. Generate the exported version: `POST /admin/players/generate-version`.
3. Copy it to the app, from `mobile/Kartazapp`: `npm run seed:copy`.

More details in [`mobile/Kartazapp/assets/data/README.md`](../mobile/Kartazapp/assets/data/README.md).

## 3. App

```bash
cd mobile/Kartazapp
npm install
cp .env.example .env.local   # fill in the variables
npx expo run:ios --device    # or: npx expo run:android
```

| Variable | What it's for |
|---|---|
| `GOOGLE_MAPS_API_KEY` | Google Maps key |
| `EXPO_PUBLIC_API_BASE_URL` | Backend address. In development, `localhost` is automatically replaced with the computer's IP, so it works on a phone |
| `EXPO_PUBLIC_ADMIN_API_KEY` | Same as the backend's `ADMIN_API_TOKEN`. **Development only**: `EXPO_PUBLIC_*` variables are bundled into the app |
| `EXPO_PUBLIC_PLAYER_IMAGE_BASE_URL` | Optional. Photo server (`<base>/p<id>.webp`). Without it, cards show the default background. **Only use images you have the right to use** |
| `EXPO_PUBLIC_H3_RES_USER_CELL` / `EXPO_PUBLIC_H3_RES_ROOM_CELL` | H3 resolutions (default 9 and 8), same as the backend |

The project uses a native build (`expo run:*`), not Expo Go. The `ios/` and `android/` folders are generated: to apply `app.config.ts` changes, delete the folder and build again. The app was tested on an iPhone with a **free Apple account**, which is why it uses local notifications only (no remote push).
