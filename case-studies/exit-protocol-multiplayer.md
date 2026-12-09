# Exit_ProtocoL Multiplayer Audit and Portfolio Page Check

- **Game repo:** `C:\Users\shcop\projects\exit-protocol`
- **Snapshot audited (NOW):** `origin/base44-setup` at `20b868b158c5eda9fc18437c177212df7eb17368` (2026-12-07 14:03:47 -0600, 71 commits ahead of `origin/main` and 0 behind)
- **Portfolio page audited:** `C:\Users\shcop\projects\portfolio\game-balance.html`
- **Prior report referenced:** `C:\Users\shcop\projects\portfolio\case-studies\exit-protocol-report.md` (commit `7e681a9`)
- **Report date:** 2026-12-08
- **Line counting method:** Newline byte (`0x0A`) count in file bytes, plus 1 if the file is non-empty and does not end with a newline.

---

# 1. Multiplayer architecture

## Plain-words summary

Exit_ProtocoL runs online multiplayer as a server-authoritative WebSocket game on Base44 Actors (`base44/actors/game/entry.ts`, `server.js`, added in `eccf8c4`). Each room URL (`?room=CODE`) connects to one Base44 Actor instance. The actor runs the exact same `rules/` bundle used in solo mode (`rules/rules.bundle.js` copied to `base44/actors/game/rules.bundle.js`) and saves full game state to Base44 actor storage after changes. Every browser client signs in through Base44 Google OAuth (`net-client.js`, updated in `7474fc7`), keeps a read-only local mirror of `Game` built with `EP.Game.fromJSON(...)`, and sends player actions to the actor through a JavaScript `Proxy` (`net-client.js`, added in `3e3f7a7`). Existing screen files keep calling `G` and `ME` with minimal changes.

## How players connect

- **Transport:** Real-time WebSocket push via **Base44 Actors** (`import { Actor } from "base44:runtime/actors"` in `base44/actors/game/entry.ts:2`, commit `eccf8c4`). It is not HTTP polling, not turn-based polling, and not a shared database table.
- **SDK loading:** When `?room=CODE` (or `sessionStorage["ep.net.pendingRoom"]`) is present, `index.html:36-53` dynamically imports `@base44/sdk` from `esm.sh` (fallback `cdn.jsdelivr.net`) and exposes `window.BASE44_SDK_READY`. Without `?room=CODE`, `NetClient.isOnline()` returns `false` and the page runs in local solo mode (`net-client.js:1-4`, `game.js:16`).
- **Authentication:** `net-client.js:465-491` initializes `createClient({ appId: "6b0e8ae15d3bc477bc5a26f4" })` from `net-config.js`, checks `base44.auth.isAuthenticated()`, and redirects unauthenticated users via `base44.auth.loginWithProvider("google", buildReturnUrl())` (`7474fc7`). The room code is stored in `sessionStorage["ep.net.pendingRoom"]` so it survives the OAuth redirect (`net-client.js:190-219`). On the server, `GameServer.handleConnect(conn)` rejects any socket without `conn.identity.type === "authenticated"` and a non-empty `userId` with `conn.reject(401, "Login required")` (`base44/actors/game/server.js:582-586`).
- **Room socket:** `net-client.js:502-505` opens one actor connection per room via `base44.actors.game(room).connect({ id: "ep-..." })` and registers `conn.subscribe(handleMessage)`.

## Where game state lives and authority

- **Authority:** The Base44 Actor (`GameActor` in `base44/actors/game/entry.ts:6-53`, wrapping `GameServer` in `base44/actors/game/server.js:179-1010`) is the sole authority for game rules, timers, attendance, bots, and `Rng`.
- **Server storage:** `GameServer` persists two keys in Base44 actor storage (`this.storage`):
  - `"game"` (`STORAGE_GAME_KEY`, `server.js:12`): the plain JSON returned by `this.game.toJSON()`.
  - `"meta"` (`STORAGE_META_KEY`, `server.js:13`): `{ seq, nextPlayerId, userToPlayer, lobby, scheduledWakeAt, scheduledWakeReason, dirtyBroadcast, lastBroadcastAt }` (`server.js:244-255`).
- **Client mirror and Proxy:** `net-client.js:332-401` rebuilds a local read-only `EP.Game` on every `{ t: "state" }` or `{ t: "welcome" }` snapshot using `EP.Game.fromJSON(stateJson, { clock: serverClock, hooks: {}, tick: false })` (`net-client.js:391-395`). `serverClock()` adds the estimated offset `serverNow - Date.now()` to the local clock (`net-client.js:235-238`). The proxy intercepts calls on `G`:
  - **52 `READ_METHODS`** run locally against the mirror (`net-client.js:8-61, 353-354`).
  - **34 `DROPPED_METHODS`** return `{ ok: false, reason: "Handled by server." }` without sending anything (`net-client.js:63-98, 355`).
  - `tick` returns `[]` locally; `pollAttendance` reads local state without mutating; `activity` routes through a 5,000 ms client throttle (`ACTIVITY_THROTTLE_MS = 5000`); `typeSubmission` forwards `{ t: "act", m: "typeSubmission", a: [id, text] }`; `results` reads local `mirror.results()` only after `mirror.over` (`net-client.js:343-352`).
  - All other methods on `EP.Game.prototype` are sent as `{ t: "act", m, a }` after converting `Player` and `Team` objects in `a` to integer IDs, and return a pending stub `{ ok: true, pending: true }` locally while waiting for the server snapshot (`net-client.js:360-375`).
- **Server method guard:** `GameServer._isAllowedActMethod(m)` (`server.js:763-768`) refuses 9 explicit methods in `REFUSED_METHODS` (`tick`, `advance`, `start`, `startNextRound`, `toJSON`, `fromJSON`, `jumpToLevel`, `setTrialForTest`, `constructor`), any method starting with `_`, any method ending with `ForTest`, and any method not on `EP.Game.prototype`.
- **DOM redraw suppression:** `online-state-sig.js` (52 lines, added in `696c514`, updated in `d42608c`) computes a compact signature string for the current step so `game.js:711-715` skips full `#stage` innerHTML rebuilds when incoming state updates do not change the visible step data (preventing input focus loss while updating HUD, timers, board, and Ready popup).

## Action synchronization and concurrency

- **Single serialized queue:** Every lifecycle entry point on `GameServer` (`handleStart`, `handleConnect`, `handleClose`, `handleMessage`, `handleTick`, `handleWake`) runs through `_enqueue(fn)` onto a single FIFO promise chain `this._opChain` (`base44/actors/game/server.js:207-214`, hardened in `5bbb410`). When two players send actions at the same time, the server processes them strictly one after the other in arrival order.
- **I/O timeout protection:** Storage reads/writes and schedule calls are wrapped in `_withTimeout(promise, 5000, label)` (`DEFAULT_OP_TIMEOUT_MS = 5000`, `server.js:9, 220-232`, commit `5bbb410`) so a hung Base44 storage call rejects cleanly instead of deadlocking `_opChain`.
- **Clock and attendance order per action:**
  - For non-activity actions: `_advanceGame(now)` runs `game.tick(now)` and `game.checkAttendance(now)` before applying the action (`server.js:843-850`).
  - For `activity` actions: `game.tick(now)` runs first, then `game.activity(player, now)` runs before `game.checkAttendance(now)` so a late click arriving milliseconds after the 15 s attendance popup deadline saves the answering player while still catching other idle players (`server.js:820-842`, fixed in `d3aa341`).
- **Sequence numbers and broadcast throttling:**
  - Every `{ t: "state" }` broadcast increments `this._seq` by 1 (`server.js:416`). Clients ignore any state message with `msg.seq <= lastSeq` (`net-client.js:427`).
  - Activity messages and `handleTick` updates throttle broadcasts to `BROADCAST_THROTTLE_MS = 500` ms (`server.js:7, 425-431`).
  - Accepted non-activity player actions broadcast immediately (`cd39a9d`), subject to an immediate-broadcast floor `IMMEDIATE_MIN_GAP_MS = 100` ms (`b5a95e3`, `server.js:8, 888`). If a second non-activity action arrives within 100 ms of the prior broadcast, it is marked `_dirtyBroadcast = true` and flushed on the next tick or scheduled `flushBroadcast` wake (`server.js:428-431`).
  - Refused actions send `{ t: "error", m, msg }` only to the sender and do not increment `seq` (`server.js:808, 812, 855, 872`).
- **Actor tick loop and sleep/wake:** `GameActor.tickIntervalMs = 100` (`entry.ts:7`). `shouldTick()` returns `true` only when `this.game` exists, `!this.game.over`, and at least one socket is connected (`server.js:235-238`). When idle with 0 connections (Base44 actors sleep after about 10 s idle per `docs/net-protocol.md:45`), `GameServer._syncSchedule(now)` schedules a single actor alarm (`WAKE_GAME_KEY = "game-next-wake"`) using `this.game.nextWakeAt(now)` (`rules/Game.js:193-242`, added in `10b30f1`).

## Seeded `Rng`, save/load, and shared view

- **Seeded `Rng`:** At lobby end (`_startGameFromLobby`, `server.js:988-1009`), the server creates one `Rng` via `this._seed != null ? Rng.seeded(this._seed) : Rng.seeded(Rng.randomSeed())`. That single `Rng` auto-finishes incomplete human characters, runs `Game.dealTeams(humans, rng)` (shuffling humans and bots into teams and generating bot types/looks), and is passed into `new Game({ teams, rng, clock, hooks: Bots.hooks })`.
- **Save and load across actor sleep:** Because Base44 actors can sleep and restart between messages, `GameServer` saves `this.game.toJSON()` (which includes `Rng` internal state and all rule deadlines) to `this.storage.put("game", ...)` after every state change. On cold start (`handleStart`) or lazy restore (`_ensureLoaded`), `GameServer` calls `EP.Game.fromJSON(savedGame, { clock: () => this._now(), hooks: this._EP.Bots.hooks, tick: true })` (`server.js:285-290`), catching up any deadlines that passed while asleep.
- **Do all players see the same game?** Yes, with a client-side view perspective. Under v1 (Design A with view privacy parked per `94d854a`, `docs/net-protocol.md:35-38`, `CLAUDE.md:244`), the server broadcasts the exact same full `Game.toJSON()` snapshot to every connected client. Every client therefore holds the same authoritative game state in its mirror and renders from its own seat (`ME = mirror.playerById(myPlayerId)`, `net-client.js:397`). Because `Game.toJSON()` contains all players' types, attributes, and bot flags, view privacy is not enforced on the wire in v1.

## Player limits, lobby, session, join, leave, and reconnect

- **Min and max players:**
  - **Minimum before bot fill:** `Team.MIN_PLAYERS = 16` (`rules/Team.js:13`, `49936e0`). If fewer than 16 humans join before the lobby ends, hidden bots fill the remaining seats to 16 using 24 names from `Team.BOT_NAMES` (`rules/Team.js:8-12, 67-90`).
  - **Maximum players:** `server.js` has no explicit cap check in `_onHello`. The effective hard limit is enforced by `Team.deal` (`rules/Team.js:69-75`): `teamCount = Math.round(total / 4)` (halves round up) must not exceed `Team.DEFAULT_NAMES.length` (8 bird names). That allows up to **33** human players (8 teams: `Math.round(33 / 4) = 8`). At 34 players (`Math.round(34 / 4) = 9`), `Team.deal` throws `"Need 9 teams, but only 8 team names exist."` (tested in `Tests/check_team_count.js:79-80`).
- **Lobby and session start:** The first `{ t: "hello" }` in a room starts a 120-second lobby countdown (`LOBBY_DURATION_MS = 120000`, `server.js:6, 703-708`) and schedules `WAKE_LOBBY_KEY = "lobby-start"`. There is no host start button (`CLAUDE.md:71, 196`). Each join broadcasts `{ t: "lobby", names, startsAt }`. Players configure name, style, points, and avatar and send `{ t: "character", choices }` (`game.js:214`, `net-client.js:512`). When the 120 s timer expires (checked on `handleWake`, `handleTick`, or incoming messages), `_startGameFromLobby` auto-finishes any incomplete characters, deals teams, starts `Game`, saves storage, and broadcasts `{ t: "state", seq: 1 }`.
- **Late join:** Any new `userId` sending `hello` after `this.game` has started is refused with `{ t: "error", m: "hello", msg: "Game already started." }` (`server.js:685-688`).
- **Leave / disconnect:** `handleClose(conn)` removes the connection from `_conns`, `_connUser`, and `_connIdUser` and calls `_syncSchedule(now)` if the game is running (`server.js:613-625`). The player is not deleted from `Game`; they remain on their team and are handled by the Attendance rule (60 s quiet opens a 15 s check-in popup; missing it marks them Idle so Ready Check and trials do not stall on them).
- **Reconnect:** `_userToPlayer` (persisted in `"meta"`) maps Base44 `conn.identity.userId` to integer `playerId` (`server.js:249, 691-698, 728-738`). Reconnecting with the same `userId` returns the existing `playerId` and live `state` in `{ t: "welcome" }`. However, `CLAUDE.md:246` records `"reconnect and reload may be broken"` as an open unfixed online bug (see Section 7).

## New classes, files, and lines added for multiplayer

| File | Lines (NOW) | Classes declared | First commit | Date | Author |
|---|---:|---|---|---|---|
| `base44/config.jsonc` | 7 | None | `7e0b5ef` | 2026-12-01 | Ben Coppage |
| `base44/actors/game/entry.ts` | 53 | `GameActor` (`extends Actor`) | `eccf8c4` | 2026-12-02 | Ben Coppage |
| `base44/actors/game/server.js` | 1,010 | `GameServer` | `eccf8c4` | 2026-12-02 | Ben Coppage |
| `base44/actors/game/rules.bundle.js` | 12,039 | Built copy of `rules/rules.bundle.js` (42 rule classes) | `eccf8c4` | 2026-12-02 | Ben Coppage |
| `net-client.js` | 555 | None (IIFE exposing `NetClient`) | `3e3f7a7` | 2026-12-02 | Ben Coppage |
| `net-config.js` | 6 | None | `3e3f7a7` | 2026-12-02 | Ben Coppage |
| `online-state-sig.js` | 52 | None | `696c514` | 2026-12-06 | Kimi |
| `rules/ReadyCheck.js` | 25 | `ReadyCheck` | `d2104be` (ported `cf4554a`) | 2026-11-25 (ported 2026-11-30) | Kimi (ported by Ben Coppage) |
| `tools/build-actor.js` | 15 | None | `eccf8c4` | 2026-12-02 | Ben Coppage |
| `tools/build-site.js` | 107 | None | `fe72bb0` | 2026-12-02 | Ben Coppage |
| `docs/net-protocol.md` | 51 | None | `94d854a` | 2026-12-02 | Ben Coppage |
| `Tests/check_next_wake.js` | 219 | None | `10b30f1` | 2026-12-02 | Ben Coppage |
| `Tests/check_actor.js` | 921 | None | `eccf8c4` | 2026-12-02 | Ben Coppage |
| `Tests/check_rules_class_guard.js` | 260 | None | `f08ef18` | 2026-12-06 | Ben Coppage |
| `Tests/check_bundle_scramble.js` | 1,318 | None | `0c029e6` | 2026-12-06 | Ben Coppage |
| `Tests/check_team_count.js` | 181 | None | `49936e0` | 2026-11-30 | Ben Coppage |
| `Tests/check_team_switch.js` | 208 | None | `d1e96cc` | 2026-11-30 | Ben Coppage |

- **New multiplayer classes (excluding `rules.bundle.js` duplicate):** 3 classes (`GameActor`, `GameServer`, `ReadyCheck`).
- **Total authored multiplayer source/build/doc/test lines (excluding generated `base44/actors/game/rules.bundle.js`):** 4,988 lines across 16 files (1,881 lines of runtime/config/build/doc code + 3,107 lines of tests). Including the copied `base44/actors/game/rules.bundle.js` (12,039 lines), 17,027 lines across 17 files.

## Tests covering multiplayer

All tests run locally in Node or jsdom against mocked Base44 host/SDK shims. No test connects to live Base44 cloud servers.

- **`Tests/check_actor.js`** (21 passed, 0 failed; in `npm test`): Tests `GameServer` with an in-memory fake Base44 host covering `entry.ts` wiring, `hello`/120 s lobby/auto-finish/bot fill to 16, `act` + `seq`, immediate non-activity broadcast (`cd39a9d`), 100 ms immediate floor (`b5a95e3`), 500 ms activity/tick throttle, `REFUSED_METHODS`, reconnect by `userId`, `handleStart` reload from storage, `handleWake` when 0 players connected, actor bundle match with `rules/rules.bundle.js`, VM simulation of Base44 bundler-renamed trial classes (`52c7bcc`), 2-human-team Level 1 Fallout Shelter with mid-trial actor reload, and late/same-millisecond attendance check-in order (`d3aa341`).
- **`Tests/check_next_wake.js`** (3 passed, 0 failed; in `npm test`): Verifies `Game.nextWakeAt(now)` returns the earliest pending rule deadline across all levels, returns `now` for `readyCheckMet` (including all-idle), and never mutates `Game` or `Rng`.
- **`Tests/check_bundle_scramble.js`** (8 passed, 0 failed; `npm run test:bundle`): Scrambles class names in `rules/rules.bundle.js` to mimic Base44's actor bundler and plays a 4-human (one per team) plus 12-bot full game through Levels 1 to 7 with mid-trial save/load at every level, proving byte-identical outputs against the unscrambled bundle.
- **`Tests/check_rules_class_guard.js`** (100 passed, 0 failed; in `npm test`): Static guard blocking new unguarded `instanceof` or `.name` checks in `rules/` that would break under Base44 class renaming.
- **`Tests/check_team_count.js`** (18 passed, 0 failed; in `npm test`) and **`Tests/check_team_switch.js`** (14 passed, 0 failed; in `npm test`): Verify `Game.dealTeams` bot fill, 1 to 33 player scaling, 34-player throw, and team-switching 3-to-5 bounds with gift auto-decline.
- **`Tests/check_screens.js`** (18 explicitly online-path assertions across 4 runs out of 431 total assertions; `npm run test:screens`): Runs a real `index.html` window in jsdom with `?room=` and a fake Base44 SDK across:
  - Run 35 (`onlineFixesNetCases`): 6 online assertions (`onlineStateSig` team switch, `S.type` sync, activity throttle, `#restart` hidden L1-6 and shown L7, 0 console errors).
  - Run 36 (`displayFixesCases`): 3 online assertions (online sabotage real drain from server state, online Stats Update expired gift notice, 0 console errors).
  - Run 38 (`attendanceCheckinBugFixesCases`): 8 online assertions across 3 online windows (Briefing idle-only miss text, popup dismiss without flash-back, 2nd miss wording, reload `lastReportedMissAt` suppression, missed notice shown while paused in Glitch Report, 0 console errors).
  - Run 41 (`netErrorPositionCases`): 1 online assertion (`#netErr` fixed above HUD and below attendance).

## Balance and rule changes during multiplayer

- **Core economy untouched:** `rules/Economy.js` was not modified after 2026-11-23 (`1eba203`). No character-type bonuses or core point/heart values were changed specifically for multiplayer.
- **Multiplayer pacing and rule changes on `base44-setup`:**
  - `9f0e9d5` (2026-12-01, Ben Coppage): Attendance misses on Briefing and Intermission became idle-only (no glitch penalty while waiting on Ready Check), and attendance timers pause once a player clicks Ready.
  - `e1eb6b2` (2026-12-02, Ben Coppage): Level 1 SOP submission/timeout was changed to per-team (later replaced by Level 1 Fallout Shelter with one floor per team in `696c514` and online actor wiring in `e50caaa`, 2026-12-06, Kimi).
  - `f43a1ba` (2026-12-07, Kimi): Level 3 Mirror Setup changed so all Setup teammates run all 5 steps in parallel instead of waiting sequentially.
  - `60f8565` (2026-12-07, Ben Coppage): Level 7 Gauntlet timer extended from 8:30 (510 s) to 10:00 (600 s); graduation total lowered from 26 (set Dec 1 in `35bc5fe`) to 24.
  - `20b868b` (2026-12-07, Ben Coppage): Graduation total lowered from 24 to **23** (`const GRAD_TOTAL = 23` in `rules/PathTracker.js:4`, matching `CLAUDE.md:169, 197, 256`). `CLAUDE.md:256` states: `"Graduation total 23: type gap not re-measured."` The last committed `Tests/baseline/check_balance.txt` dates from 2026-11-20 (`fe80f93`).

## Known bugs and parked items for multiplayer

From `CLAUDE.md:237-256` and `docs/net-protocol.md:35-38`:

- **Open online bugs (not fixed yet per `CLAUDE.md:246`):**
  1. An idle human player allows a bots-only Ready Check to pass (fix touches idle and Ready rules and awaits Ben's approval).
  2. Reconnect and page reload may be broken in live play.
  3. Joining a shared game from the plain site link (without `?room=CODE`) is not built.
- **Decided, not built yet (`CLAUDE.md:238-241`):**
  - Base44 "invited users only" login restriction.
  - Unique display names (case-insensitive).
  - Post-event cleanup (delete old rooms from Base44 dashboard after play).
- **Parked (`CLAUDE.md:244-247`):**
  - View privacy (per-player filtered snapshots instead of broadcasting full `Game.toJSON()`).
  - Shared walking on Open Floor (seeing other players move on the map on a separate channel outside `Game` rules and save).
- **Server sender-ID validation note:** In `base44/actors/game/server.js:770-803` (`_resolveActArgs`), `ONE_PLAYER_ARG_METHODS` (49 methods) and `TWO_PLAYER_ARG_METHODS` (3 methods) resolve `args[0]` directly via `resolvePlayer(this.game, args[0])` without enforcing `args[0] === senderId`. Only `activity` falls back to `senderId` when `args` is empty (`server.js:775`).

## Deploy

- **Hosting:** Base44 platform, app `"Exit_ProtocoL"` in personal workspace `"Workspace"` (`base44/config.jsonc:3`, `CLAUDE.md:27`), app ID `"6b0e8ae15d3bc477bc5a26f4"` (`net-config.js:5`). Static site deploys from `./dist` (`base44/config.jsonc:4-6`).
- **Build and deploy commands (`package.json:6-8`, `CLAUDE.md:75-76, 121-122`):**
  - Actor: `npm run build` (if `rules/` changed) -> `npm run build:actor` (copies `rules/rules.bundle.js` to `base44/actors/game/rules.bundle.js`) -> tests including `npm run test:bundle` -> commit -> `base44 actors deploy`.
  - Site: `npm run build:site` (`npm run build && node tools/build-site.js`, copies `index.html`, all `<script>`/`<link>`/`<img>` refs, `assets/` excluding `assets/ref/`, and `audio/` into `dist/`) -> `base44 site deploy --yes`.
- **First deploy commit and date:**
  - Base44 project config added: `7e0b5ef` (2026-12-01, Ben Coppage).
  - Actor + `build:actor` added: `eccf8c4` (2026-12-02 02:34:25 -0600, Ben Coppage).
  - Site build (`build:site`) + deploy instructions added: `fe72bb0` (2026-12-02 03:16:00 -0600, Ben Coppage).
  - Exact CLI deploy timestamp is **UNCONFIRMED** (CLI deploys do not write git commits). Live actor deploys are proven to have occurred on 2026-12-02 by runtime bug fixes immediately following `fe72bb0` (`a0a689c`, `da1f87c`, `5bbb410`, and the Base44 bundler crash fix `52c7bcc` on 2026-12-02 08:32:55 -0600), and on 2026-12-07 by `754e2cf` (`"Actor: build stamp to force redeploy"`).
- **Live URL:** **UNCONFIRMED**. No deployed Base44 URL is committed anywhere in the repo, docs, or `net-config.js`. `base44/.app.jsonc` is in `.gitignore` (`7e0b5ef`).

---

# 2. Network messages table

Source: `docs/net-protocol.md:1-51`, `base44/actors/game/server.js:416-421, 577-957`, `net-client.js:250-516`.

| Direction | `t` | Fields | Trigger and behavior | Source |
|---|---|---|---|---|
| Client -> Server | `hello` | `t: "hello"`, `name: string` | Sent once after WebSocket open (`net-client.js:506`). Before game start: assigns `playerId`, adds player to lobby, starts 120 s timer on first join, sends `welcome` (`state: null`) and broadcasts `lobby`. After game start: reconnects known `userId` with live `state`, or returns `error` for unknown `userId`. | `server.js:657-660, 682-742`, `net-client.js:506` |
| Client -> Server | `character` | `t: "character"`, `choices: { type, spend, look, name? }` | Sent when player finishes Step 3 (Attributes & Look) before game starts. Saved into lobby entry; unfinished choices auto-finish when the 120 s lobby timer ends. Refused with `error` if game already started. | `server.js:661-664, 744-761`, `net-client.js:512`, `game.js:214` |
| Client -> Server | `act` | `t: "act"`, `m: string`, `a: array` | Sent by `gameProxy` for allowed `Game.prototype` mutations (Player/Team args serialized to integer IDs), including `m: "activity"` (client-throttled to 5,000 ms). Server checks `_isAllowedActMethod`, advances clock, runs method on `Game`, saves storage, and broadcasts `state` (or sends `error` to sender on refusal). | `server.js:670-673, 763-916`, `net-client.js:257, 367` |
| Client -> Server | `activity` | `t: "activity"` | Accepted defensively by `server.js:665-669` and normalized to `{ t: "act", m: "activity", a: [senderId] }`. Not emitted by `net-client.js` (which sends `{ t: "act", m: "activity", a: [myPlayerId] }`). | `server.js:665-669` |
| Server -> Client | `welcome` | `t: "welcome"`, `playerId: number`, `serverNow: number`, `seq: number`, `state: object \| null` | Unicast reply to `hello`. `state` is `null` during lobby, or full `Game.toJSON()` on reconnect after game start. Client sets `myPlayerId`, syncs clock offset, and rebuilds mirror if `state` is present. | `server.js:711-717, 732-738`, `net-client.js:403-417` |
| Server -> Client | `lobby` | `t: "lobby"`, `names: string[]`, `startsAt: number \| null` | Broadcast to room on each `hello` before game start. Updates lobby roster and 120 s countdown display. | `server.js:718-722`, `net-client.js:419-424` |
| Server -> Client | `state` | `t: "state"`, `serverNow: number`, `seq: number`, `state: object` | Broadcast full `Game.toJSON()` snapshot after game start and after accepted mutations/ticks/wakes. `seq` increments strictly by 1 per broadcast; clients drop stale messages with `seq <= lastSeq`. | `server.js:416-421`, `net-client.js:426-435` |
| Server -> Client | `error` | `t: "error"`, `m: string`, `msg: string` | Unicast error reply to the sender for unknown message type, missing `hello`, late join, refused `act` method, rule refusal (`ok: false`), or server exception. Displayed in `#netErr` above HUD (`8b870d2`). | `server.js:577, 639-688, 747-957`, `net-client.js:437-440` |

---

# 3. Multiplayer timeline

All commits verified on `origin/base44-setup` (tip `20b868b`) and `origin/main`.

| Hash | Date | Author | Milestone |
|---|---|---|---|
| `d2104be` | 2026-11-25 | Kimi | Added `rules/ReadyCheck.js` so untimed one-click steps wait for all active players (bots answer via `onReadyCheck`). |
| `cf4554a` | 2026-11-30 | Ben Coppage | Ported Ready Check rules, bundle, and docs onto `levels-4-6` (wired into `game.js` in `777e938`, merged via PR #4 `264f2d3`). |
| `49936e0` | 2026-11-30 | Ben Coppage | Step 2a: added `Team.deal` (`Game.dealTeams`), 16-player bot fill, bird team names (max 8 teams), player `look`, and `Tests/check_team_count.js`. |
| `d1e96cc` | 2026-11-30 | Ben Coppage | Step 2b: added live team switch popup (`3` to `5` bounds), gift auto-decline on switch, and `Tests/check_team_switch.js`. |
| `7e0b5ef` | 2026-12-01 | Ben Coppage | Created `base44/config.jsonc` and added `base44/.app.jsonc` to `.gitignore` (start of `base44-setup`). |
| `a224cc4` | 2026-12-01 | Ben Coppage | Recorded Dec 1 Base44 app link, multiplayer design decisions, and `base44-setup` track in `CLAUDE.md`. |
| `9f0e9d5` | 2026-12-01 | Ben Coppage | Updated Attendance and Ready Check: idle-only misses on Briefing/Intermission, pause timer on Ready, fresh timer per step. |
| `10b30f1` | 2026-12-02 | Ben Coppage | M2 step 3: added pure-read `Game.nextWakeAt(now)` and `Tests/check_next_wake.js` for actor sleep/wake scheduling. |
| `94d854a` | 2026-12-02 | Ben Coppage | Added `docs/net-protocol.md` (Design A, view privacy parked for v1). |
| `2c00709` | 2026-12-02 | Ben Coppage | Added `{ t: "character" }` message to `docs/net-protocol.md`. |
| `eccf8c4` | 2026-12-02 | Ben Coppage | M4: added `base44/actors/game/entry.ts`, `server.js`, `rules.bundle.js`, `tools/build-actor.js`, and `Tests/check_actor.js`. |
| `3e3f7a7` | 2026-12-02 | Ben Coppage | M5: added `net-client.js` (Base44 client proxy and read-only `Game` mirror) and `net-config.js` (merged in `9b2fbe5`). |
| `fe72bb0` | 2026-12-02 | Ben Coppage | Added `tools/build-site.js` (`npm run build:site`), `site.outputDirectory` in `base44/config.jsonc`, and Base44 redeploy docs. |
| `a0a689c` | 2026-12-02 | Ben Coppage | Fixed actor timer wake/broadcast and tick recovery on Level 1 SOP close. |
| `da1f87c` | 2026-12-02 | Ben Coppage | Fixed Ready Check broadcast drop on activity race and actor sleep. |
| `5bbb410` | 2026-12-02 | Ben Coppage | Hardened actor `_opChain` queue with 5,000 ms I/O timeouts, lazy storage restore, and error visibility. |
| `52c7bcc` | 2026-12-02 | Ben Coppage | Fixed Base44 actor bundler class-renaming `instanceof` crash in `Trial.register` and actor message queue. |
| `e1eb6b2` | 2026-12-02 | Ben Coppage | Made Level 1 SOP submit/timeout per-team and removed `S.sop` screen state. |
| `f08ef18` | 2026-12-06 | Ben Coppage | Added `Tests/check_rules_class_guard.js` blocking new unguarded `instanceof`/class-name checks in `rules/`. |
| `0c029e6` | 2026-12-06 | Ben Coppage | Added `Tests/check_bundle_scramble.js` (`npm run test:bundle`) testing 4-human + 12-bot full game with scrambled class names. |
| `7474fc7` | 2026-12-06 | Ben Coppage | Switched online auth to Base44 Google OAuth (`loginWithProvider("google")`) and preserved room code across redirect. |
| `696c514` | 2026-12-06 | Kimi | Wired Level 1 Fallout Shelter replacing SOP; added `online-state-sig.js`. |
| `e50caaa` | 2026-12-06 | Kimi | Added `shelterPlace` and `shelterPickUp` to online actor and `net-client.js` method lists. |
| `d42608c` | 2026-12-06 | Ben Coppage | Fixed 5 online audit bugs (activity throttle, L0 attendance, Open Floor team sig, `#restart` L1-6 online, server `S.type` sync). |
| `cd39a9d` | 2026-12-06 | Ben Coppage | Changed actor to broadcast accepted non-activity player actions immediately instead of waiting for 500 ms throttle. |
| `b5a95e3` | 2026-12-06 | Ben Coppage | Added 100 ms floor (`IMMEDIATE_MIN_GAP_MS`) to immediate state broadcasts. |
| `b1d8fe3` | 2026-12-06 | Ben Coppage | Fixed 4 display bugs including online sabotage real drain and online expired-gift notice. |
| `cdff5e2` | 2026-12-06 | Kimi | Fixed online Geek Week and Bug Bash screens to wait for real server state instead of treating pending stubs as wrong answers. |
| `d3aa341` | 2026-12-06 | Ben Coppage | Fixed 7 attendance check-in bugs across rules, actor (`activity` before `checkAttendance`), `net-client.js`, and `attendance-view.js`. |
| `f43a1ba` | 2026-12-07 | Kimi | Mirror Part A: every Setup player runs all 5 steps in parallel for multi-human teams. |
| `754e2cf` | 2026-12-07 | Ben Coppage | Added build stamp comment in `base44/actors/game/entry.ts` to force Base44 actor redeploy. |
| `8b870d2` | 2026-12-07 | Ben Coppage | Fixed `#netErr` online error notice positioning above HUD bar. |
| `60f8565` | 2026-12-07 | Ben Coppage | Extended Level 7 Gauntlet timer to 10:00 (600 s) and lowered graduation total to 24. |
| `20b868b` | 2026-12-07 | Ben Coppage | Lowered graduation total to 23 (NOW tip of `origin/base44-setup`). |

---

# 4. Multiplayer metrics bank

| Metric | Value | Source command or file |
|---|---|---|
| Commits on `origin/base44-setup` ahead of `origin/main` | 71 (0 behind) | `git rev-list --left-right --count origin/main...origin/base44-setup` |
| New multiplayer classes (excl. bundle copy) | 3 (`GameActor`, `GameServer`, `ReadyCheck`) | Node inspection of `git show 20b868b:<file>` across multiplayer files |
| `base44/actors/game/entry.ts` lines | 53 | Newline count of `git show 20b868b:base44/actors/game/entry.ts` |
| `base44/actors/game/server.js` lines | 1,010 | Newline count of `git show 20b868b:base44/actors/game/server.js` |
| `base44/actors/game/rules.bundle.js` lines | 12,039 | Newline count of `git show 20b868b:base44/actors/game/rules.bundle.js` |
| `base44/config.jsonc` lines | 7 | Newline count of `git show 20b868b:base44/config.jsonc` |
| `net-client.js` lines | 555 | Newline count of `git show 20b868b:net-client.js` |
| `net-config.js` lines | 6 | Newline count of `git show 20b868b:net-config.js` |
| `online-state-sig.js` lines | 52 | Newline count of `git show 20b868b:online-state-sig.js` |
| `rules/ReadyCheck.js` lines | 25 | Newline count of `git show 20b868b:rules/ReadyCheck.js` |
| `tools/build-actor.js` lines | 15 | Newline count of `git show 20b868b:tools/build-actor.js` |
| `tools/build-site.js` lines | 107 | Newline count of `git show 20b868b:tools/build-site.js` |
| `docs/net-protocol.md` lines | 51 | Newline count of `git show 20b868b:docs/net-protocol.md` |
| Authored multiplayer runtime/config/build/doc lines (10 files, excl. bundle) | 1,881 | Sum of newline counts: `config.jsonc` (7) + `entry.ts` (53) + `server.js` (1,010) + `net-client.js` (555) + `net-config.js` (6) + `online-state-sig.js` (52) + `ReadyCheck.js` (25) + `build-actor.js` (15) + `build-site.js` (107) + `net-protocol.md` (51) |
| Multiplayer test files total lines (6 files) | 3,107 | Sum of newline counts: `check_actor.js` (921) + `check_next_wake.js` (219) + `check_bundle_scramble.js` (1,318) + `check_rules_class_guard.js` (260) + `check_team_count.js` (181) + `check_team_switch.js` (208) |
| Actor tick interval (`tickIntervalMs`) | 100 ms | `base44/actors/game/entry.ts:7` |
| Lobby countdown (`LOBBY_DURATION_MS`) | 120,000 ms (120 s) | `base44/actors/game/server.js:6` |
| Activity/tick broadcast throttle (`BROADCAST_THROTTLE_MS`) | 500 ms | `base44/actors/game/server.js:7` |
| Immediate broadcast floor (`IMMEDIATE_MIN_GAP_MS`) | 100 ms | `base44/actors/game/server.js:8` |
| Actor storage/schedule timeout (`DEFAULT_OP_TIMEOUT_MS`) | 5,000 ms | `base44/actors/game/server.js:9` |
| Client activity send throttle (`ACTIVITY_THROTTLE_MS`) | 5,000 ms | `net-client.js:6` |
| Client proxy `READ_METHODS` count | 52 | Node regex count on `git show 20b868b:net-client.js` |
| Client proxy `DROPPED_METHODS` count | 34 | Node regex count on `git show 20b868b:net-client.js` |
| Server `REFUSED_METHODS` count | 9 | Node regex count on `git show 20b868b:base44/actors/game/server.js` |
| Server arg-resolver sets (`ONE_PLAYER` / `TWO_PLAYER` / `TEAM_ARG0`) | 49 / 3 / 7 | Node regex count on `git show 20b868b:base44/actors/game/server.js` |
| Minimum players before bot fill (`Team.MIN_PLAYERS`) | 16 (bot name pool: 24) | `rules/Team.js:8-13` |
| Implicit max human players (default 8 bird team names) | 33 (34 throws) | `rules/Team.js:5-7, 69-75`, `Tests/check_team_count.js:79-80` |
| `Tests/check_actor.js` assertions | 21 passed, 0 failed | `node Tests/check_actor.js` |
| `Tests/check_next_wake.js` assertions | 3 passed, 0 failed | `node Tests/check_next_wake.js` |
| `Tests/check_bundle_scramble.js` assertions | 8 passed, 0 failed | `npm run test:bundle` (verified in `exit-protocol-report.md`) |
| `Tests/check_rules_class_guard.js` assertions | 100 passed, 0 failed | `node Tests/check_rules_class_guard.js` |
| `Tests/check_team_count.js` assertions | 18 passed, 0 failed | `node Tests/check_team_count.js` |
| `Tests/check_team_switch.js` assertions | 14 passed, 0 failed | `node Tests/check_team_switch.js` |
| Online-path jsdom checks in `Tests/check_screens.js` | 18 checks across 4 runs (runs 35, 36, 38, 41) out of 431 total | Node AST/regex count on `git show 20b868b:Tests/check_screens.js` |
| NOW Graduation Total (`GRAD_TOTAL`) | 23 (`GRAD_MIN = 2`) | `rules/PathTracker.js:4, 76`, `rules/Player.js:19, 298`, commit `20b868b`, `CLAUDE.md:169, 197, 256` |

---

# 5. Page check table

Audit of `C:\Users\shcop\projects\portfolio\game-balance.html` (115 lines) against NOW (`origin/base44-setup` at `20b868b`) and historical snapshots (`BEFORE = e77504b`, `AFTER REFACTOR = 862d9fa`). No specific class names or diagrams appear anywhere on `game-balance.html`.

| # | Line | Claim on `game-balance.html` | Status | Correct fact | Source |
|---|---:|---|---|---|---|
| 1 | 7 | `meta description`: "How Ben Coppage balanced a team-built multiplayer game with bot simulations and refactored its rules into tested, object-oriented classes." | CURRENT | Matches the project history and NOW codebase. | `Tests/v2_balance/sim_v2.py`, `rules/`, `base44/actors/game/` |
| 2 | 8, 45 | `og:title` / `h2`: "Balancing a Multiplayer Game with Simulation and OOAD" | CURRENT | Matches the project scope. | `exit-protocol-report.md` |
| 3 | 9 | `og:description`: "Bot simulations, a search of 1,800 level orders, and a 14-step OOAD refactor with 8 test suites." | OUTDATED | 1,800 level orders and 14-step refactor are historically true, but test count was 9 checks in `tools/baseline.js` at `862d9fa` and is now 32 baseline checks (37 JS test files) plus `test:balance`, `test:bundle`, and `test:screens`. | `git show 862d9fa:tools/baseline.js`, `tools/baseline.js` at `20b868b`, `exit-protocol-report.md` |
| 4 | 44 | `eyebrow`: "Team Project · i.c.stars Cycle 60 · 2026" | CURRENT | Matches project metadata. | `docs/research/Cycle_60_Timeline_Research.md` |
| 5 | 46 | `byline` (credits): "Concept and art by Myia Mack. Rules, economy, balance testing, and architecture by Ben Coppage." | OUTDATED | Omits teammates who later built major parts of the game: Hannah Ziegler (Levels 4 to 7 design/rules/screens) and Kamouyon Vinson (`sound.js` and `audio/` files), plus `Kimi <kimi@moonshot.ai>` commits on team branches. | `README.md`, `git log` author audit in `exit-protocol-report.md` |
| 6 | 46 | `byline` (reveal date): "The game is revealed on November 27, so this page covers my methods and results, not the game itself." | OUTDATED | November 27, 2026 has passed (audit date 2026-12-08); all 7 levels and Base44 multiplayer are now built. | `docs/research/Cycle_60_Timeline_Research.md`, `git log origin/base44-setup` |
| 7 | 49 | Stat tile 1: "69% success rate in bot testing" | OUTDATED | Accurate at `862d9fa` (`68.9%` typical graduation across all headcounts). Last committed `Tests/baseline/check_balance.txt` (`fe80f93`, Nov 20) is `68.3%`, and graduation total was lowered to 23 on Dec 7 (`20b868b`) without re-measuring balance. | `git show 862d9fa:Tests/baseline/check_balance.txt`, `git show 20b868b:Tests/baseline/check_balance.txt`, `CLAUDE.md:256` |
| 8 | 50 | Stat tile 2: "2.2 point gap between player types (goal: 1 to 3)" | OUTDATED | Accurate at `862d9fa` (`2.2` points for `typical all`). Last committed `Tests/baseline/check_balance.txt` (`fe80f93`) is `2.3` points, and `CLAUDE.md:256` states: `"Graduation total 23: type gap not re-measured."` | `git show 862d9fa:Tests/baseline/check_balance.txt`, `git show 20b868b:Tests/baseline/check_balance.txt`, `CLAUDE.md:256` |
| 9 | 51 | Stat tile 3: "~25 rule classes after the refactor" | OUTDATED | Exact count at `862d9fa` was 25 classes in `rules/`. At NOW (`20b868b`), `rules/` has 42 classes across 28 files, plus `GameActor` and `GameServer` in `base44/actors/game/`. | `exit-protocol-report.md` Section 3, `count.js` |
| 10 | 52 | Stat tile 4: "8 test suites run after every step" | OUTDATED | At `862d9fa`, `tools/baseline.js` ran 9 checks (not 8). At NOW (`20b868b`), `npm test` runs 32 baseline checks, with 37 JS test files plus `test:balance`, `test:bundle`, and `test:screens`. | `git show 862d9fa:tools/baseline.js`, `tools/baseline.js`, `package.json` |
| 11 | 56 | `Problem`: "One of the three player types was winning more often than the others. The rules were also stuck inside one large file mixed with screen code, so they were hard to change or test." | CURRENT | Confirmed by `Tests/v2_balance/diag.py` and BEFORE snapshot `e77504b` (`game.js` 844 lines, 0 files in `rules/`). | `e77504b:game.js`, `e77504b:Tests/v2_balance/README.md` |
| 12 | 60 | `What I did` 1: "Designed the rules and points economy." | CURRENT | Confirmed by Nov 5-8 `performance_review/sim/` commits, `Tests/v2_balance/`, and `rules/Economy.js`. | `performance_review` git log, `rules/Economy.js` |
| 13 | 61 | `What I did` 2: "Built a Python simulation that plays thousands of bot games." | CURRENT | Confirmed by `Tests/v2_balance/sim_v2.py` and `performance_review/sim/exit_protocol_sim.py`. | `e77504b:Tests/v2_balance/sim_v2.py` |
| 14 | 62 | `What I did` 3: "Searched 1,800 level orders and 96 rule combinations to find the fairest setup." | CURRENT | Confirmed: `search.py` screens `5 * (6!/2!) = 1,800` orders (`s_0.json..s_1350.json`); `grid.py` tests `3 * 2^5 = 96` combinations (`g_0.json`, `g_48.json`). | `e77504b:Tests/v2_balance/search.py`, `grid.py`, `README.md` |
| 15 | 63 | `What I did` 4: "Refactored the rules into about 25 classes using OOAD: one job per class, inheritance for player types, and private data." | OUTDATED | Accurate for the Nov 17 refactor snapshot (`862d9fa`, 25 classes); NOW (`20b868b`) has 42 rule classes across 28 files including `Trial` inheritance (9 subclasses) in addition to `CharacterType`. | `exit-protocol-report.md` Section 3 |
| 16 | 64 | `What I did` 5: "Followed a 14-step refactor plan, running 8 test suites after every step." | OUTDATED | 14-step plan is confirmed (`docs/refactor-progress.md`), but `tools/baseline.js` ran 9 checks at step 14 (not 8), and NOW runs 32 checks. | `docs/refactor-progress.md`, `git show 862d9fa:tools/baseline.js` |
| 17 | 74 | `Before and after` row 1 (`Rule code`): "Before: Mixed into one file; After: 19 rule files, about 25 classes" | OUTDATED | BEFORE confirmed (0 files in `rules/`). AFTER REFACTOR (`862d9fa`) had 19 files in `rules/` (excl. `rules.bundle.js`) and 25 classes. NOW (`20b868b`) has 28 rule files (excl. `rules.bundle.js`) and 42 classes. | `exit-protocol-report.md` Sections 3-4 |
| 18 | 75 | `Before and after` row 2 (`Main file`): "Before: 844 lines, rules and screens together; After: 568 lines, screens only" | OUTDATED | BEFORE confirmed (844 lines). At `862d9fa`, `game.js` was 568 lines, but `docs/screen-state-audit.md` later proved it still held rule state/timers/bot calls until Nov 22-25 cleanup. NOW (`20b868b`): `game.js` is 718 lines alongside 20 other screen/view files (9,336 lines total), enforced by `Tests/check_screen_rules.js`. | `exit-protocol-report.md` Sections 3-4, `docs/screen-state-audit.md` |
| 19 | 76 | `Before and after` row 3 (`Tests`): "Before: None; After: 8 test suites plus a baseline check" | OUTDATED | BEFORE had Python balance simulation in `Tests/v2_balance/` (0 JS rule tests). AFTER REFACTOR (`862d9fa`) had 9 JS test files and 9 checks in `tools/baseline.js` (not 8). NOW (`20b868b`): 37 JS test files, 32 baseline checks, plus `test:balance`, `test:bundle`, and `test:screens` (431 assertions). | `exit-protocol-report.md` Sections 3-4, `tools/baseline.js` |
| 20 | 77 | `Before and after` row 4 (`Save and load`): "Before: None; After: Full game state, at any step" | CURRENT | Confirmed at `862d9fa` and NOW (`20b868b`): `Game.toJSON()` / `fromJSON()`, verified by `Tests/check_save.js`, `Tests/check_bundle_scramble.js`, and Base44 actor storage. | `rules/Game.js`, `Tests/check_save.js`, `base44/actors/game/server.js` |
| 21 | 78 | `Before and after` row 5 (`Repeat a test run`): "Before: Not possible; After: Exact, using a fixed random seed" | CURRENT | Confirmed: BEFORE had 5 `Math.random()` calls in `game.js`; AFTER and NOW use seeded `Rng` with 0 `Math.random()` calls in `rules/`, verified by `tools/baseline.js` and `Tests/check_rules_guard.js`. | `rules/Rng.js`, `Tests/check_rules_guard.js`, `exit-protocol-report.md` |
| 22 | 84 | `How it was built`: "AI-assisted. I designed the rules, the class structure, and the test plan, and wrote the specs. AI coding tools (Claude Code, Antigravity) wrote the code from those specs. I checked every step with tests." | UNCONFIRMED | Spec files (`CLAUDE.md`) and test verification are confirmed, and `Kimi <kimi@moonshot.ai>` appears as git author on feature branches. However, 0 commits in `exit-protocol` carry `Co-Authored-By` trailers naming Claude Code or Antigravity, and `"Antigravity"` does not appear anywhere in git history or repo docs. Tool attribution to Claude Code and Antigravity cannot be confirmed from repo evidence alone. | `git log origin/base44-setup --format="%b"`, `git log --all --grep="Antigravity" -i` |
| 23 | 88 | `Results` 1: "About 69% success rate. In typical play, the three player types are within 2.2 points of each other, inside the 1 to 3 point goal." | OUTDATED | Accurate at `862d9fa` (`68.9%`, `2.2` points). Last committed baseline (`fe80f93`) is `68.3%` and `2.3` points; graduation total changed to 23 in `20b868b` with type gap not re-measured. | `git show 862d9fa:Tests/baseline/check_balance.txt`, `git show 20b868b:Tests/baseline/check_balance.txt`, `CLAUDE.md:256` |
| 24 | 89 | `Results` 2: "One 844-line file became 19 rule files with no screen code mixed in." | OUTDATED | Accurate at `862d9fa` (19 rule files). NOW (`20b868b`) has 28 rule files (excl. `rules.bundle.js`, 15,786 lines) and 21 screen/view files. | `exit-protocol-report.md` Section 3 |
| 25 | 90 | `Results` 3: "The game can be saved, reloaded, and replayed exactly." | CURRENT | Confirmed by `Game.toJSON()`/`fromJSON()`, `Tests/check_save.js`, `Tests/check_bundle_scramble.js`, and `tools/baseline.js`. | `Tests/check_save.js`, `Tests/check_bundle_scramble.js` |
| 26 | 95 | `Known gaps` 1: "When players spend points strategically, the gap between types grows to about 9 points." | OUTDATED | Accurate at `862d9fa` (`aware all` gap = `8.8` points). Last committed baseline (`fe80f93`) is `8.2` points, and after graduation total 23 (`20b868b`) it has not been re-measured. | `git show 862d9fa:Tests/baseline/check_balance.txt`, `git show 20b868b:Tests/baseline/check_balance.txt`, `CLAUDE.md:256` |
| 27 | 96 | `Known gaps` 2: "The screen code still assumes one local player. Multiplayer is the next phase." | OUTDATED | Multiplayer is built and deployed on Base44 (`base44-setup`): `GameActor`, `GameServer`, `net-client.js` proxy, `online-state-sig.js`, Google OAuth, and `ReadyCheck`. | `eccf8c4`, `3e3f7a7`, `fe72bb0`, `7474fc7`, `20b868b` |
| 28 | 100 | `Status`: "Under team review, not yet merged into the main game." | OUTDATED | PR #1 merged `ben-ooad` into `main` on 2026-11-17 (`a12fb3c`). All 7 playable levels merged into `main` by 2026-12-01, and Base44 multiplayer is built on `base44-setup` (71 commits ahead of `origin/main`). | `git log origin/main`, `git rev-list --left-right --count origin/main...origin/base44-setup` |
| 29 | 104 | `Tools`: "Python, JavaScript, Node.js, Git, Claude Code, Antigravity" | OUTDATED | Omits Base44 (Actors, CLI, SDK), TypeScript (`base44/actors/game/entry.ts`), jsdom (`Tests/check_screens.js`), HTML/CSS/SVG, and Kimi (`Kimi <kimi@moonshot.ai>`). (Also note Claude Code and Antigravity are unconfirmed in git metadata.) | `package.json`, `base44/actors/game/entry.ts`, `index.html`, `git log` |

**Summary of `game-balance.html` audit:** 29 claims checked: **10 CURRENT**, **18 OUTDATED**, **1 UNCONFIRMED**.

---

# 6. Missing from the page

Major engineering work verified in `exit-protocol-report.md` and Section 1 that does not appear on `game-balance.html`:

1. **Base44 WebSocket multiplayer architecture:** Server-authoritative `GameActor` (`entry.ts`) and `GameServer` (`server.js`, 1,010 lines) running the shared `rules.bundle.js` over WebSockets, Base44 Google OAuth (`7474fc7`), actor storage persistence across sleep/wake (`Game.nextWakeAt`), serialized `_opChain` queue with 5,000 ms timeouts, immediate vs 500 ms throttled broadcasts with a 100 ms floor, and the client `Proxy` mirror (`net-client.js`, 555 lines) allowing screens to stay unchanged (`eccf8c4`, `3e3f7a7`, `fe72bb0`).
2. **All 7 playable levels built and wired:** The page was written when only Level 1 existed as a prototype. NOW includes 7 distinct trials via `Trial` subclasses: Level 1 Fallout Shelter (`FalloutShelterTrial`), Level 2 Split Brief (`SplitBriefTrial`), Level 3 Mirror (`MirrorTrial`), Level 4 Geek Week (`GeekWeekTrial`), Level 5 Blind Build (`BlindBuildTrial`), Level 6 Bug Bash (`BugBashTrial`), and Level 7 Graduation Gauntlet (`GauntletTrial` with 6 puzzle rooms and win/lose cutscenes).
3. **Screen-state cleanup and static boundary guards:** A formal 12-step audit (`docs/screen-state-audit.md`, `docs/screen-state-plan.md`) moved remaining rule state, timers, and bot calls out of `game.js` and view files into `rules/`, then locked that boundary with 3 automated guards (`check_screen_rules`, `check_rules_guard`, `check_rules_class_guard`).
4. **Base44 bundler class-renaming incident and scrambled-bundle regression test:** Base44's bundler renamed minified classes, breaking `instanceof` checks and crashing the actor queue (`52c7bcc`). Fixed via explicit string registration names and guarded checks, then permanently tested by `Tests/check_bundle_scramble.js` (`npm run test:bundle`, 8/8 passing across a 4-human + 12-bot full game with mid-trial save/load at every level) and `Tests/check_rules_class_guard.js` (100/100 passing).
5. **Headless browser screen test suite (`Tests/check_screens.js`):** 8,517 lines of jsdom integration tests covering 431 assertions across solo and online screens, originally created after a stale-timer freeze bug (`292b2bd`), plus 21 actor checks in `Tests/check_actor.js`.
6. **Scale growth from Nov 17 to Dec 7:** Rule codebase grew from 19 files / 25 classes (`862d9fa`) to 28 files / 42 classes (`20b868b`), test files grew from 9 to 37, baseline checks grew from 9 to 32, and total commits on `origin/base44-setup` reached 216 across 5 git authors.
7. **Dynamic team dealing, bot fill, Ready Check, and team switching:** `Game.dealTeams` (`Team.deal`) scales teams dynamically (`Math.round(total / 4)`, up to 8 teams / 33 humans) with hidden bots filling to 16, `ReadyCheck` synchronizes untimed steps across online players, and live team switching enforces 3-to-5 member bounds (`49936e0`, `d1e96cc`, `cf4554a`).
8. **Full team attribution and actual release status:** Credits for Hannah Ziegler (Levels 4-7) and Kamouyon Vinson (audio/sound), merge of PR #1 and all 7 levels into `main`, and current status of `base44-setup` (71 commits ahead of `main`, deployed on Base44).

---

# 7. Limits

- **No live Base44 cloud verification:** All tests (`check_actor.js`, `check_next_wake.js`, `check_bundle_scramble.js`, `check_screens.js`) run locally in Node or jsdom with mocked Base44 host and SDK interfaces. Live WebSocket behavior, Base44 actor cold-start latency, and Base44 Google OAuth redirects were not executed during this read-only audit.
- **Unconfirmed deploy details:** No live Base44 URL is stored in the repository (`base44/.app.jsonc` is gitignored), and exact timestamps of `base44 actors deploy` / `base44 site deploy --yes` runs are outside git history (**UNCONFIRMED**).
- **Unconfirmed AI tool names on `game-balance.html`:** Git commit metadata in `exit-protocol` contains 0 `Co-Authored-By` trailers for Claude Code or Antigravity, and `"Antigravity"` does not appear anywhere in the repository or docs (**UNCONFIRMED** from repo evidence alone).
- **Stale balance baseline:** `Tests/baseline/check_balance.txt` was last saved on 2026-11-20 (`fe80f93`, after Level 3 Mirror). It predates Levels 4-7, Level 1 Fallout Shelter, and the Dec 7 graduation threshold reduction to 23 (`20b868b`). Per `CLAUDE.md:256`, type balance at graduation total 23 has not been re-measured.
- **Known open online defects and security boundary:** Per `CLAUDE.md:246`, three online bugs remain open (idle human letting bots-only Ready Check pass, possible reconnect/reload breakage, no join from plain URL without `?room=`). In addition, `GameServer` broadcasts full `Game.toJSON()` to all clients (view privacy parked) and `_resolveActArgs` does not enforce `args[0] === senderId` on player-targeted `act` calls (`base44/actors/game/server.js:770-803`).
- **Read-only audit constraint:** No files in `exit-protocol` were edited, no branches were switched, no builds or deploys were run, and `game-balance.html` was not modified.
