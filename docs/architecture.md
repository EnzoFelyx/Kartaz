# Kartaz architecture

The detail behind the [README](../README.en.md): each decision with its code.

[Português](arquitetura.md) · **English**

The `backend/` snippets come from the server, which is Rocketseat's project and is not part of this repository.

## Technical Decisions

### One room per hexagon

The world is an H3 grid at three resolutions, each with its own job:

| Resolution | Role |
|---|---|
| **8** | Colyseus room (the game's "area") |
| **9** | Player cell and card visibility |
| **12** | Collision: picking up an item means being in the same res 12 cell |

The app connects **only to the current cell's room**. Nothing from other rooms reaches the phone, so traffic doesn't grow with the size of the world. Neighboring rooms (the k1 ring) stay on standby on the server, ready for the switch.

### Gap-free handoff between rooms

Crossing a hexagon's border means switching rooms. If the app left the old room before joining the new one, there would be a moment when the player exists nowhere. The order is reversed: the server sends `changeRoom`, the app joins the new room and **only then** confirms `switchedRoom` on the old one.

```ts
// mobile/Kartazapp/src/hooks/use-cell-room/use-cell-room.ts
const changeRoom = useCallback(async (room: Room, message: ChangeRoomMessage) => {
  if (switchingRef.current) return;
  switchingRef.current = true;
  try {
    const next = await joinRef.current({ fuel: message.fuel, xp: message.xp, level: message.level });
    // Só libera a sala antiga depois de estar na nova (o servidor então remove o jogador dela).
    if (next) room.send('switchedRoom', { handoffId: message.handoffId });
  } finally {
    switchingRef.current = false;
  }
}, []);
```

During the switch, both rooms are alive for a moment. That's why each subscription checks it's still the current room, so a late patch from the old room can't overwrite the new room's state:

```ts
room.onStateChange((state) => {
  if (roomRef.current !== room) return;
  applyState(state, room.sessionId, profileRef.current?.userId ?? '');
});
```

### Deterministic draws: everyone sees the same cards

Each area's cards are drawn in 15-minute windows. Instead of storing the result, the draw is **a function of the cell and the window**: a seed made of both always produces the same number, on any server instance.

```js
// backend/src/services/cellRoomCardService.js
function roomCardCountInWindow(roomCell, nowMs = Date.now()) {
  if (!roomCell) return 0;
  const roll = createSeededRng(`cardwindow:${String(roomCell)}:${currentCardWindow(nowMs)}`)();
  const tier = getCardSpawnConfig().roomCardCountChances.find(({ chance }) => roll < chance);
  return tier ? tier.count : 0;
}
```

The chances are cumulative (≥1 card 30%, ≥2 15%, ≥3 5%, 5 cards 1%), so 70% of windows are empty, which is what makes finding a card feel valuable.

### Atomic pickup: one owner per card

Two players can walk over the same card in the same frame. Pickup doesn't read and then write: it's a single `updateMany` conditioned on the expected state. If another transaction got there first, `count` comes back 0 and the second player gets `collectCardRejected`.

```js
// backend/src/colyseus/cards/cardRoomRuntime.js
const updated = await tx.instance.updateMany({
  where: {
    id: String(cardInstanceId),
    reservedByRoomId: String(room.roomId),
    ownerId: null,
    foundWhen: null,
  },
  data: {
    ownerId: String(user.id),
    reservedByRoomId: null,
    foundWhen: new Date(),
    foundWhereLat: Number(user.lat ?? 0),
    foundWhereLng: Number(user.lng ?? 0),
  },
});
```

The room's **reservation** of a card follows the same pattern. Before, several rooms drawing at the same time grabbed the same copies from the pool, and pickup failed later. On startup, the server also returns to the pool the reservations of rooms that no longer exist; otherwise those cards would be stuck forever.

### Level is derived, never stored

Level isn't a column: it's always computed from total XP, with a power curve configurable through environment variables.

```js
// backend/src/rules/levelRules.js
function xpToNextLevel(level) {
  const l = Math.max(1, Math.floor(Number(level) || 1));
  return Math.round((LEVEL_XP_BASE * l ** LEVEL_XP_EXPONENT) / 10) * 10;
}
```

With the defaults (100 and 1.5): 1→2 = 100 XP, 5→6 = 1,120, 10→11 = 3,160. Changing the curve rebalances every player at once, with no migration. The same goes for the game's other numbers: energy, radar, chances and prices have defaults in code and can be overridden in `.env`.

### Best lineup through a pruned exhaustive search

Team overall is `sum × (1 + bonus%)`, and the bonus stacks: each national team and each club with 2 or more starters adds its own. That makes "pick the top 5" wrong, because a weaker player can be worth more for chemistry. The "Auto" button tests every combination of 5, but over a pruned set: the top 25 overall plus the best from each national team and each club, capped at 45 cards.

```ts
// mobile/Kartazapp/src/lib/team/team-scoring.ts
/** Melhores no geral que entram na busca. */
const TOP_OVERALL = 25;
/** Por seleção e por clube, os melhores que entram (para achar combinações com bônus). */
const TOP_PER_GROUP = LINEUP_SIZE;
/** Teto da busca: C(45, 5) ≈ 1,2 milhão de combinações, rápido o bastante no aparelho. */
const MAX_POOL = 45;
```

The same `computeTeamScore` function exists on the backend, which saves the official value. In the app, it powers the preview while swapping starters.

### Offline catalog, online progress

The 1,000-player catalog ships as a `.json.gz` bundled in the app and is imported into SQLite on first launch. The collection opens instantly, with search and filters, without a network. The app syncs the catalog version every 6 hours and card progress (how many copies have been found) every minute.

### An accepted trade-off

The rules the app needs to know (max energy, radar cost, bonus tables) are **duplicated** in `lib/game/rules.ts`, mirroring the backend. It works because the server always decides, so the worst case of a mismatch is a wrong preview, never a broken rule. Even so, it's a silent source of bugs. The right fix is a `/config` route the app reads on startup, and it's on the next steps list.

## Architecture in Detail

### MVVM on every screen

Routes in `src/app/` are one line each and re-export the screen:

```tsx
// src/app/(tabs)/map.tsx — the whole file
export { default } from '@/screens/map';
```

Each screen in `src/screens/<screen>/` is a trio:

- **`use-view-model.ts`:** state, queries, mutations, rules, navigation and handlers. No JSX.
- **`view.tsx`:** UI only. Gets everything through props; doesn't call the API, `router` or `toast`.
- **`index.tsx`:** `const vm = useXViewModel(); return <XView {...vm} />`.

Components with their own logic (pack modal, refuel modal, collection filters, trade proposal card, social login buttons) follow the same trio in a folder. Purely visual components stay in a single file. The map's view model, the biggest in the app, was split into smaller hooks.

### Real-time room as a hook

`hooks/use-cell-room/` holds everything Colyseus:

| File | Responsibility |
|---|---|
| `use-cell-room.ts` | Connection, room handoff, reconnection with backoff (1 s → 15 s) and leaving in the background |
| `use-room-state.ts` | The room's visible state, with subscriptions to avoid re-renders |
| `room-messages.ts` | Server messages (pack, pickup, trade accepted, move rejected) |

Pure functions live in `lib/colyseus/cell-state.ts`. Requests that expect a reply (radar, buying energy) go through `room-request.ts`: one at a time, bound to the room they were sent in, with a 10 s timeout.

### Explore Mode

Explore Mode turns on at zoom ≥ 18. Only then does the app connect to the room, and dragging the map becomes walking: the player's position is the center of the screen, and the distance walked uses energy and gives XP on the server. Zoomed out, the map is free, with no data and no energy cost. Out of energy, the server replies `moveRejected` and the map snaps back to the last accepted position.

### No loose colors or numbers

- **Colors** only from `src/theme/`. `base-colors.json` is read by the theme and by `app.config.ts` (splash and Android icon), so the background is the same from launch to every screen.
- **`game-colors.ts`:** colors by rarity, serial class, trade status and area difficulty.
- **`lib/game/rules.ts`:** rules mirrored from the backend.
- **`lib/query/config.ts`** and **`lib/storage/keys.ts`:** `staleTime`, page size, search debounce and SecureStore keys.

<details>
<summary><b>Rarity and serial class: two independent axes</b></summary>

**Rarity** comes from the player (overall): legendary ≥ 90, epic ≥ 87, rare ≥ 84, otherwise common. **Serial class** comes from the copy: #1 and the last one are **extreme** (gold), the first ones up to max(3, 1% of the print run) are **elite** (purple), and the rest are **standard** (blue).

So a common card `1 / 1000` is still special. The class is computed on the server and drives the border, badge and glow of `CardReveal`, the face-down card component with a 3D flip.

</details>

<details>
<summary><b>Atomic trades</b></summary>

A proposal is N of my cards for M of another player's cards, with no coins, and goes through the statuses `PENDING`, `ACCEPTED`, `DECLINED` and `CANCELLED`. Starters can't be offered.

Acceptance swaps every owner in a single transaction. The proposer is notified through the room (`tradeAccepted` via `sendToUser`) and, if the app was closed, it checks accepted trades when it comes back, with a "seen" marker in SecureStore so it doesn't notify twice.

</details>

<details>
<summary><b>Packs unlocked by movement</b></summary>

The welcome pack (5 cards, creates the team) and the daily pack (2 cards every 24 h) don't arrive when joining the room, but **after walking 10 meters**. That way the pack never lands on top of the map's entrance animation, and someone who just opens the app without playing gets nothing. The modal reveals the cards one by one.

</details>

<details>
<summary><b>Notifications without remote push</b></summary>

The `expo-notifications` plugin in `app.json` enables the `aps-environment` entitlement, which breaks the build on a free Apple account. `app.config.ts` has its own plugin, `withoutRemotePush`, that removes this permission when generating the iOS project. The app uses local notifications only.

</details>

<details>
<summary><b>Custom toast</b></summary>

The toast system has variants and gestures: swiping sideways or up dismisses, pulling down pins it. State lives in a minimal store in `lib/toast/`, called by view models and never by views.

</details>

## Folders

```
Kartaz/
├── mobile/Kartazapp/          # Expo app
│   └── src/
│       ├── app/               # Expo Router routes: (tabs), card/[id], trades/new...
│       ├── screens/           # MVVM screens (view model + view + index)
│       ├── components/        # By domain (cards, map, hud, team, trades...) and ui/
│       ├── hooks/             # queries/ (React Query), use-cell-room/ (Colyseus)
│       ├── lib/               # api, auth, colyseus, db (SQLite), game, h3, sync, team...
│       ├── theme/             # Colors, spacing, motion and map styles
│       └── i18n/              # pt, en, es
├── UI_REACT_para_referencia/  # UI prototype used as a visual reference
├── Como_jogar.md / How_To_Play.md
└── LICENSE
```
