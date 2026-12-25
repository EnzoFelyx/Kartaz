# Kartaz

A multiplayer map game for phones: walk by dragging the map, find football cards, and trade with other players in real time.

[Português](README.md) · **English** · [How to play](How_To_Play.md)

![React Native](https://img.shields.io/badge/React_Native-20232A?logo=react&logoColor=61DAFB)
![Expo](https://img.shields.io/badge/Expo-000020?logo=expo&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Colyseus](https://img.shields.io/badge/Colyseus-F0503C)
![H3](https://img.shields.io/badge/H3-1F7A8C)

<a href="https://youtu.be/I-fDqdkY11U"><img src="https://img.youtube.com/vi/I-fDqdkY11U/hqdefault.jpg" alt="Kartaz video: two phones playing at the same time on the map" width="560"></a>

[Watch the video](https://youtu.be/I-fDqdkY11U): two phones playing at the same time, on the map and in trades.

> ⚠️ **Status: educational, non-profit project.** The app works, but it won't be published on app stores. The cards use names and images based on photos of **real people** (football players), so it isn't sold and has no ads or real purchases. Read the [Legal notice](#legal-notice).

## What it does

- **A live map:** the world is split into hexagons, and each area has its own real-time room, with other players and items.
- **Unique cards:** each card is a numbered copy (`669 / 1000`), with at most one owner. The catalog has 1,000 players.
- **Team chemistry:** five starters, with bonuses by national team and by club. The "Auto" button finds the best lineup.
- **Trades:** many cards for many cards, with a notice when the other person accepts.
- **Offline collection:** the catalog opens instantly, with search and filters.
- **Three languages:** Portuguese, English, and Spanish.

The full rules are in [How to play](How_To_Play.md).

## Technical decisions

A map with items is simple for a single player. It gets hard with several in the same area: everyone must see the same cards, only one can take each of them, and whoever changes areas can't be left without a room. The server decides all of that, and the app only sends intents. The server is Rocketseat's backend; what lives in this repository is the app.

### Changing rooms without falling into a gap

When you cross the edge of a hexagon, the app joins the new room and only then confirms leaving the old one.

**The trade-off:** for a moment, both rooms are alive. So each message checks that it still comes from the current room, and a late response can't erase the new state.

### The best lineup isn't the top five

The chemistry bonus can make a weaker player worth more. "Auto" tries every combination of five, in a group cut down to at most 45 cards.

**The trade-off:** trying the whole collection would be slow on the device. The cut keeps the top 25 and the best of each national team and club, with around 1.2 million combinations in the worst case.

### Catalog on the device, progress on the network

The 1,000 players ship compressed in the app and go into a SQLite database on first launch. Only card progress depends on the network.

**The trade-off:** the app has to check the catalog version from time to time. In return, the collection opens without waiting for the server.

The code for each decision, the single-owner pickup, the card draw, and the level curve are in [docs/architecture.md](docs/architecture.md).

## Getting started

The app doesn't run on its own. It needs [Rocketseat's backend](https://github.com/rocketseat-education/go-rocket-league-backend), a Google Maps key, and a player database, which **is not in this repository**. Once those are ready:

```bash
cd mobile/Kartazapp
npm install
cp .env.example .env.local   # fill in the variables
npx expo run:ios --device    # or: npx expo run:android
```

The full steps and the variables are in [docs/running.md](docs/running.md).

## Stack and structure

| Technology | Role in the project |
|---|---|
| React Native, Expo, and TypeScript | App foundation |
| Expo Router | File-based routes |
| Colyseus (SDK) | Real-time room |
| H3 | The map's hexagonal grid |
| react-native-maps | Google map, with a dark style |
| TanStack Query | API data, caching, and pagination |
| expo-sqlite | Offline catalog |
| Reanimated, Skia, and SVG | Animations, glows, and card art |
| i18next | Portuguese, English, and Spanish |

On the server, Rocketseat's backend uses Fastify, Colyseus, Prisma, and PostgreSQL.

The backend (`backend/`) is Rocketseat's project and is in this repository's `.gitignore`.

Screens follow **MVVM**: the route only re-exports the screen, the View only displays, and the view model holds state and rules.

## Known limits

- **No automated tests.** The app's pure functions are already separated for that.
- **No speed limit:** the server charges energy for distance but doesn't stop anyone from crossing rooms too fast. This has to be solved before opening the game to more people.
- **Sample numbers:** part of the profile and the Achievements tab isn't real yet.
- **Android:** there is no up-to-date build to download.
- **Bring your own data:** this repository ships no players and no photos.

## Next steps

- **Battles between players:** challenge someone in the same area and compare teams. The backend already has the groundwork; the screen is missing.
- **Daily missions:** a source of energy and coins for players with no battery nearby.
- **Team leaderboard:** the backend already has the route, and the app doesn't show it yet.

## Legal notice

- **Non-profit, educational only.** Kartaz is a study and portfolio project. Because it uses names and images derived from photos of **real people**, it isn't sold, has no ads or real purchases, makes no money and won't be published on app stores. In-game "coins" are fictional.
- **Images.** Player photos are stylized with the AnimeGANv2 model, whose license is also non-commercial. No photo, original or stylized, is in this repository.
- **No affiliation.** This project is **not affiliated with, sponsored or endorsed** by Electronic Arts (EA), EA SPORTS FC, FIFA, FIFPRO, any league, club, national team or player.
- **Trademarks and names.** Names of players, clubs, national teams and competitions belong to their respective owners and appear here only to identify game elements, without implying any partnership.
- **Data is not distributed.** This repository **does not contain** the player database (names, ratings, attributes). Anyone running the project is responsible for using only data and images they have the right to use.
- **Content removal.** If you hold any rights and want something removed or changed, open an [issue](https://github.com/EnzoFelyx/Kartaz/issues) and I'll handle it promptly.

## Credits

**[Rocketseat](https://www.rocketseat.com.br)**, for the course and the **Go Rocket League** project this work is based on:

- The [go-rocket-league-backend](https://github.com/rocketseat-education/go-rocket-league-backend) backend, used by this app.
- Ported and adapted from the course's mobile project: the local SQLite database (`src/lib/db`) and the initial import (`src/lib/sync/seedFromBundle.ts`), server sync (`src/lib/sync/players-sync.ts`), the grid-mode card, the card art with the loading shimmer, the details screen entrance animation and the country-to-emoji-flag mapping (`src/utils/flags.ts`).
- Card background images: `assets/images/bg-card.png` and `assets/images/bg-card-details.png`.

**UI prototype:** created with [Figma Make](https://www.figma.com/make/) (the `UI_REACT_para_referencia` folder) and used as a visual reference.

**Map:** [Google Maps Platform](https://developers.google.com/maps), via `react-native-maps`, subject to the [Google Maps Terms of Service](https://cloud.google.com/maps-platform/terms).

**Geographic grid:** [H3](https://h3geo.org/), by Uber (Apache-2.0).

**Flags:** Unicode standard emojis, rendered with the system font.

The libraries used (Expo, React Native, TanStack Query, Reanimated, Gesture Handler, Skia, react-native-svg, react-native-maps, i18next, pako, Colyseus, Fastify) are MIT; Prisma and h3-js are Apache-2.0. Each remains under its own license. The `create-expo-app` starter files remain under Expo's MIT license, in [`mobile/Kartazapp/LICENSE-expo-template`](mobile/Kartazapp/LICENSE-expo-template).

## License

**© 2026 Enzo Felix.** Code licensed under the [MIT license](LICENSE): you may use, copy and modify it, **as long as you keep the copyright notice and the license text**. The license covers only the author's original work. Third-party content listed in [Credits](#credits) and the names, trademarks, data and images of players, clubs and competitions are not covered by it.

## Author

**Enzo Felix**, software engineer focused on AI

[Portfolio](https://enzofelyx-dev.vercel.app) · [GitHub](https://github.com/EnzoFelyx) · [LinkedIn](https://www.linkedin.com/in/enzofelyx/) · [enzofelyx@gmail.com](mailto:enzofelyx@gmail.com)
