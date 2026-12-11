# Ludo

A browser Ludo game built with React, TypeScript, Vite and Zustand. Play on one device against bots and friends, or online with an invite link.

- **No login, no accounts, no scores.** Open it and play. Online games need only a name.
- **2 or 4 players.** Each seat is a human, a bot or (online) a friend on another device, with at least one human. In a 2-player game you pick the two colours.
- **Online play by invite link.** Browser to browser over WebRTC, with no game server to host or pay for. Links stop admitting new players after 5 minutes.
- **Bots with personalities.** Each bot gets a random playing style every game (hunter, guardian, racer or balanced), so no two games play out the same.
- **Move trail.** After every move, a faint line in the mover's colour traces the squares it passed, with a ring on the square it left, so you can follow what bots and friends just did. It stays until the next move.
- **Roll all your sixes first** (a house rule, part of every game). After a 6 you keep rolling, bank the dice, then use them in the order you choose. Bots plan the order too.
- **Settings in one sheet:** Auto roll, Auto move, Undo, sound on/off, volume, five **sound styles** (Tabla, Classic, Bansuri, Sitar, Santoor) and the theme. On phones it is a bottom sheet you can swipe down.
- **Game menu** for **Restart** (same players and rules) and **Set up a new game**, each asking before it discards a game. A **Rules** sheet explains the game in plain words.
- **Refresh keeps your game.** A local game is saved in the browser and comes back paused.
- **Light and dark themes.** Follows your device by default; pick **System**, **Light** or **Dark** in Settings.
- **Auto move** (on by default) plays forced moves for you, and **Auto roll** (off by default) rolls your dice by itself. You always step in when there is a real choice of piece.
- **Fair dice, with comeback help** for a player stuck in base for a long time.
- **Celebrations** when any player gets all pieces home, not just at the end.
- **Pause and resume**, automatic pause when you switch away from a local game, and optional **undo and redo** (off by default, one step at a time).
- **Sound effects** synthesised in the browser (no audio files).
- **Tested.** 225 tests cover the rules engine, the bots, the stores, the hook timing, the network protocol and the UI, including simulated full games.
- **Free software** under the GNU GPL v3 (see [Licence](#licence)).
- **A learning guide** in [`docs/`](docs/README.md) that uses this codebase to teach React, state management, TypeScript, game loops, system design and testing, aimed at senior and principal frontend interviews.

## Play now (free)
https://ludo-game-flame.vercel.app/

## Contents

- [Quick start](#quick-start)
- [How to play](#how-to-play)
- [Online play](#online-play)
- [Rules](#rules)
- [Choices we made](#choices-we-made) (read this if something surprises you)
- [Dice](#dice)
- [Bots](#bots)
- [Architecture](#architecture)
- [Testing](#testing)
- [Analytics and bug reports](#analytics-and-bug-reports)
- [Deploying](#deploying)
- [Known limitations](#known-limitations)
- [Learning guide](#learning-guide)
- [Licence](#licence)

## Quick start

```bash
npm install
npm run dev        # http://localhost:5173
```

| Command | What it does |
| --- | --- |
| `npm run dev` | Development server with hot reload |
| `npm run build` | Type-check and produce a production build in `dist/` |
| `npm run preview` | Serve the production build locally |
| `npm test` | Run the test suite once |
| `npm run test:watch` | Run tests in watch mode |
| `npm run lint` | Lint with oxlint |

## How to play

1. Choose **On this device** or **Online (invite link)**.
2. Choose **2 players** or **4 players**. For 2 players, pick two colours. Opposite corners (red and yellow, or green and blue) are the classic layout, but any two work. Picking a third colour replaces the older pick.
3. Each seat is a card in its colour with a menu for who plays it: **Human** (on this device) or **Bot**, plus **Online** (a friend who joins by link) in online play. At least one seat must be a human on this device.
4. Optionally name each human seat (up to 12 characters, not blank, all different). Online friends choose their own names.
5. Press **Start game** (or **Create invite link**). Every game plays with **Comeback dice** (see [Dice](#dice)) and **Roll all your sixes first** (see [House rules](#house-rules)); there are no switches for them.
6. Each seat has a corner panel with its own dice, and the **arrow** shows whose turn it is. With **Auto roll** on, your dice roll by themselves. With it off, **tap your dice** or press **Space**.
7. When there is no real choice, your piece moves by itself: only one piece can move, or every piece that can move sits on the same spot. Turn **Auto move** off to make every move yourself. Otherwise, click a highlighted piece or press its number (pieces are numbered 1 to 4 during your turn).
8. With several dice banked, they show next to the prompt ("Use: ⚅ ⚂"). The highlighted die is the one your next move uses: tap another die (or press **D**) to switch, then pick a piece.

The **Rules** and **Settings** buttons are on the setup and join screens as well as in the game.

### Toolbar

| Button | What it does |
| --- | --- |
| **Undo** / **Redo** | Shown only when turned on in Settings, local games only. Each undo goes back one step: your move first (same roll, choose again), then your roll |
| **Pause** / **Resume** | Freeze the game. A local game also pauses itself when its tab goes to the background, the window loses focus, or a sheet (Rules, Settings, Game) is open. Online, only the host can pause, and it pauses for everyone |
| **Rules** | How to play, house rules included |
| **Settings** | Preferences that never end a game (below) |
| **Game** | **Restart** (same players and seats) or **Set up a new game** (back to setup, prefilled). Online: the host can restart for everyone or **End the online game**; a guest can **Leave**. Each asks before discarding a game in progress |

The **clock** next to the title shows game time and stops while paused. The **game log** (collapsed by default) lists events newest first.

### Settings

- **Playing:** Auto roll (off by default), Auto move (on by default), Undo and redo (off by default).
- **Sound:** on or off, volume, and a **sound style**: Tabla (the default), Classic, Bansuri (flute), Sitar or Santoor. Each style has a play button for a sample, and "Try each sound" plays every game sound in the chosen style.
- **Look:** System, Light or Dark theme.
- **Reset all settings to defaults** puts everything back.

Settings holds only preferences that cannot lose a game; restarting and leaving live in the Game menu. Everything is remembered in the browser between visits.

### Keyboard

| Key | Action |
| --- | --- |
| `Space` | Roll the dice |
| `1` to `4` | Move that piece |
| `D` | Switch to the next banked die |
| `Ctrl+Z` / `Ctrl+Y` (or `Ctrl+Shift+Z`) | Undo / redo, when turned on |
| `P` | Pause / resume |
| `L` | Show / hide the game log |
| `?` | Rules |
| `S` | Settings |
| `G` | Game menu |
| `N` | Restart (asks first) |

On phones the toolbar shows icons only, panels shrink to one row, sheets slide up from the bottom, and keyboard help is hidden.

## Online play

### Hosting

1. On setup, choose **Online (invite link)** and set one or more seats to **Online friend**.
2. Press **Create invite link**. The lobby shows the link with **Copy** (and **Share** on phones), a countdown, and who has joined.
3. Send the link. Each friend who opens it types a name and takes the next open online seat.
4. Press **Start game**. Online seats nobody claimed become bots.
5. **Keep your tab open.** The host's browser runs the game for everyone.
6. **New game** restarts for everyone. **End online game** closes the session, and guests see "The host ended the game".

If a friend's connection drops mid-game, a banner offers **Let a bot play** for that seat. The seat is renamed to the next bot number (for example "Bot 2"), everyone at the table sees a short notice ("Asha left the game. Bot 2 is playing for them now."), and the game log records it. They can also come back: opening the same link in the same browser tab returns them to their seat, even after the link has expired.

### Joining

Open the link, type a name, press **Join game**, and wait for the host to start. No account, email or phone number. Auto roll and Auto move work for you too, set on your own device. Pause, undo and new game belong to the host.

### How it works

```
  Guest browser                      Host browser (authority)                 Guest browser
 ┌──────────────┐  intent: "roll"   ┌──────────────────────────┐   action     ┌──────────────┐
 │ same engine, │ ───────────────▶  │ validates the intent,    │ ───────────▶ │ same engine, │
 │ replays host │                   │ rolls the dice, records  │  broadcast   │ replays host │
 │ actions      │ ◀───────────────  │ the action, broadcasts   │              │ actions      │
 └──────────────┘   action (seq n)  └──────────────────────────┘              └──────────────┘
          ▲                                     ▲
          └──── WebRTC data channels (direct, encrypted with DTLS) ───┘
                signalling only via the free PeerJS server
```

- **The host is the server.** Guests send only intents ("roll", "move piece 2"). The host checks it is that guest's turn and position, decides the outcome (including the dice, so guests cannot cheat them), and broadcasts the resulting action. Every browser runs the same deterministic engine, so applying the same actions gives the same game.
- **The action log is the protocol.** The game was already stored as an initial state plus a list of actions (that is how undo works), so online play sends exactly those actions. A guest that misses one notices the gap in the sequence numbers and asks for a full copy.
- **Free infrastructure, no backend.** [PeerJS](https://peerjs.com) introduces the two browsers through its free public signalling server, then the game runs over a direct, encrypted WebRTC data channel. Google's public STUN server helps browsers find each other. A TURN relay carries traffic when no direct path exists, which is normal on mobile data. A small serverless function supplies its credentials from a free provider, keeping the provider key private (see [Connecting across networks](#connecting-across-networks)). The site is a static Vercel deploy plus that one optional function.
- **Privacy.** The invite (host id, one-time token, expiry) lives in the URL fragment after `#`, which browsers never send to web servers. Nothing is stored on any server. Names exist only in the players' browsers.
- **Invite expiry.** Links admit new players for 5 minutes. The host enforces the expiry and the token, so editing the link does not help. **Reset link** issues a new token and invalidates the old link.
- **Reconnecting.** On joining, a guest receives a private seat secret, kept in that tab's `sessionStorage`. It lets the same tab reclaim the seat after a refresh or a dropped connection.

### Connecting across networks

Two browsers on the same machine or the same Wi-Fi usually connect directly. A phone on **mobile data** and a laptop on Wi-Fi usually cannot, because mobile carriers put phones behind carrier-grade NAT. Those players need a **TURN relay** that forwards the (tiny) game messages.

PeerJS used to provide a free relay, but it has shut down. Without one, the game still works on the same network and on many home networks, but not on mobile data. To add a relay at no cost:

1. Create a free account with a TURN provider. [Metered](https://www.metered.ca/stun-turn) has a free plan with no card, and its monthly allowance is far more than a turn-based game uses. Create an app and copy its **credentials API URL**.
2. In Vercel, go to **Project → Settings → Environment Variables**. Add `TURN_CREDENTIALS_URL` with that URL, mark it **Sensitive**, and redeploy. For local development, put the same line in `.env.local` (see [.env.example](.env.example)). `npm run dev` serves the endpoint too.
3. Alternatively, set static credentials with `TURN_URLS`, `TURN_USERNAME` and `TURN_CREDENTIAL`.

**How the key stays private.** The browser asks the site's own `/api/turn`, a free Vercel serverless function ([api/turn.ts](api/turn.ts)). It reads the private variable, calls the provider and returns only the relay details. The variables have no `VITE_` prefix, so Vite never puts them in the JavaScript bundle. The relay username and password still reach the browser, because WebRTC runs there and needs them. Anyone who can open the site can also call `/api/turn`, so the function hides the provider key but does not stop someone from using your relay allowance. Set a usage limit in the provider's dashboard. On a static host without serverless functions, `/api/turn` does not exist and play falls back to STUN only. The browser console warns when no relay is available.

This account is only for you, the person deploying the game. Players still join with a link and a name.

The full design, alternatives considered and trade-offs are in [docs/08-multiplayer-system-design.md](docs/08-multiplayer-system-design.md).

## Rules

- Each player has four pieces, which start in their base.
- A piece leaves the base only on a **six**, onto its colour's start square (two squares past the arrow where its home lane begins).
- Pieces move clockwise. Each colour walks **51 squares** around the loop, turns into its own five-square **home lane**, and finishes in the centre. A piece must land **exactly** on the centre.
- Landing on an opponent on an **unsafe** square sends it back to base. Landing on a **stack** of opponents captures all of them.
- Start squares and the four **star** squares are safe: pieces share them without capturing.
- A **six**, a **capture**, or getting a piece **into the centre** earns an extra roll. The centre bonus does not apply to a player's last piece.
- **Three sixes in a row** forfeit the turn.
- If no piece can move, the turn passes.
- When all four pieces reach the centre, that player finishes and is ranked, with a fanfare and a banner. The game ends when one player is left.
- When every human has finished but two or more bots are still playing, the game offers to **end now**, ranking the remaining bots by how far their pieces have travelled.

### House rules

Part of every game (along with Comeback dice), played by bots too, and explained in the Rules sheet as the rules of the game. There is no switch to turn them off. A game saved by an older version keeps the rules it started with, and the Rules sheet notes any it lacks.

**Roll all your sixes first:**

- After a 6, roll again **straight away**, before anything moves. Keep going until a roll isn't a 6. The dice are **banked**.
- Then use the dice **one at a time, in any order, on any pieces**. One die is one move. If any remaining die can move something, you must use one. A die the chosen order leaves unusable is **lost**, so the order is part of the skill.
- **Three sixes in a row** still forfeit the turn, and every banked die goes with them.
- Using a 6 earns no extra roll: the bonus rolls already happened.
- A **capture** or a piece **reaching the centre** earns a roll **straight away**, and that die joins the dice still banked.
- Getting your **last piece** home ends your turn; leftover dice are lost.

## Choices we made

Ludo has many house rules and online versions differ. These are the choices this game makes, and why.

| Area | Choice | Why |
| --- | --- | --- |
| Track | 51 loop squares, then a 5-square lane | The common modern board. Start squares sit two past the arrow, so a piece ends its loop on the arrow square |
| Safe squares | Start squares and stars only | Matches most online versions. The arrow squares are not safe |
| Stacks | No blocks. Landing on a stack captures all of it | Blocks add complexity many players find confusing. Capturing the whole stack keeps the rule "only safe squares hold mixed colours" true |
| Extra rolls | Six, capture, and a piece reaching the centre (not your last) | Common online rules. No bonus after your last piece, because your game is over |
| Three sixes | Forfeit the turn | Classic rule that limits runaway streaks |
| Roll all your sixes first | House rule, always on. Three sixes still forfeit (all banked dice are lost). Capture and centre bonuses roll straight away and join the banked dice | How the game was played growing up. Planning the order of several dice adds skill. Keeping the three-sixes limit and the usual bonuses keeps it recognisably Ludo |
| Exact finish | Required | Classic rule. Overshooting moves are simply not legal |
| Theme | Follow the system by default; the board and player colours stay the same in dark mode, only the surroundings darken and the board's white squares dim slightly | Keeps the board recognisable and pieces easy to tell apart |
| Automatic moves | Played for you when every option gives the same result, unless you turn **Auto move** off. Online, each player's own device decides for their seat | Saves clicks without taking away a real decision. Some players like to make every move themselves |
| Dice | Cryptographic randomness, each roll independent | Removes any doubt about the random source. See [Dice](#dice) |
| Comeback dice | Always on, same help for humans and bots | Long dry spells are normal with fair dice and frustrating. The help is small, capped and disclosed in the Rules sheet |
| Bots | Random style each game, small random nudges | Varied, human-feeling opponents without being dumb. See [Bots](#bots) |
| Ending early | Offered when every human is done; remaining bots ranked by total progress | Nobody wants to watch bots finish |
| Undo | Off by default (a setting). One step at a time: your move, then your roll, removing bot turns after it. Local only | Undo changes how the game plays (you could fish for a better roll), so it is opt-in. Online, rewriting shared history would surprise the other players |
| Settings vs Game menu | Preferences in Settings; restart and leave in the Game menu | Sorted by what a mis-tap costs: nothing in Settings can lose a game |
| Saved games | Local games are saved after every move and resume paused. Online games are never saved | A refresh should never cost a game. Online, the host's tab owns the game and a refresh cannot bring guests back |
| Auto pause | Local games only | Online, one player switching tabs would freeze everyone |
| Online authority | Host browser decides everything, including dice | Prevents cheating without a server. The cost: the host must keep the tab open |
| Invite links | 5 minutes, host-enforced, no accounts | Enough time to share a link, short enough that old links cannot be reused |

## Dice

Dice use the browser's cryptographic random generator (`crypto.getRandomValues`), and every roll is independent. Long droughts without a six are a normal part of fair dice. The chance of missing a six is 5/6 per roll, so 10 misses in a row happens about 16% of the time, and with four players someone hits a long dry spell most games.

**Comeback dice** (a house rule, always on) softens this. After a player has been stuck in base (no piece on the board) for 3 rolls without a six, their chance of a six rises by 6 percentage points per further roll, from 1 in 6 up to at most 1 in 2. It resets as soon as they roll a six or have a piece out, and it applies to bots and humans alike.

Settings are saved in the browser's `localStorage`.

## Bots

Each bot gets one of four styles at random when a game starts. Its weights then drift by up to ±15%, and every decision gets a small random nudge, so near-equal moves are not always resolved the same way. The style shows under the bot's name.

| Style | Leans towards |
| --- | --- |
| **Balanced** | A bit of everything |
| **Hunter** | Captures (especially of far-travelled pieces) and sitting just behind opponents. Takes more risks |
| **Guardian** | Avoiding squares opponents can reach, running from threats, safe squares and the home lane |
| **Racer** | Pushing its lead pieces home as fast as possible |

Every style scores each legal move on the same features: finishing a piece, captures, leaving the base, entering the home lane, progress, safe squares, how exposed the landing square is (opponents 1 to 6 squares behind it), escaping a threatened square, and opponents within reach next turn. All styles still take an obvious capture or finish. In simulated two-player games against the earlier fixed-priority bot, each style wins 55 to 60% of the time.

## Architecture

```
src/
├── game/                  Pure TypeScript rules. No React, no DOM, no network.
│   ├── types.ts           Domain types: Color, Token, Player, GameState, GameAction, GameEvent
│   ├── board.ts           Loop length, start squares, safe squares
│   ├── layout.ts          Grid coordinates for drawing
│   ├── rules.ts           Destinations, captures, legal moves, path steps
│   ├── engine.ts          State machine: createGame, rollWithValue, performMove, endGame, takeover
│   ├── history.ts         Replay of the action list, and where undo rewinds to
│   ├── bot.ts             Bot styles, move scoring, and planning the order of banked dice
│   ├── names.ts           Seat name validation
│   └── describe.ts        Log text for each event
├── net/                   Online play. No React.
│   ├── protocol.ts        Message types and strict validation of guest input
│   ├── transport.ts       The Network/Channel interfaces (the seam for tests)
│   ├── peerNetwork.ts     WebRTC via PeerJS, loaded on demand
│   ├── iceServers.ts      STUN defaults plus TURN details from /api/turn
│   ├── memoryNetwork.ts   In-memory network for tests
│   ├── hostSession.ts     Seats, invites, expiry, reconnects, broadcasting (authority)
│   ├── guestSession.ts    Connecting, intents, receiving actions
│   └── invite.ts          Invite links and tokens
├── store/
│   ├── gameStore.ts       Zustand: configs, action history, redo stack, pause, settings, saved game
│   └── onlineStore.ts     Zustand: role, live session, inbox; wires sessions to the game store
├── hooks/
│   ├── useLudoGame.ts     Timing and turn flow for local, host and guest
│   ├── useOnline.ts       Session views via useSyncExternalStore
│   ├── useShortcuts.ts    Keyboard shortcuts as a key → handler map
│   ├── useGameClock.ts    The game clock
│   └── useNow.ts          A ticking clock for countdowns
├── components/            Screens and UI: Setup, HostLobby, JoinScreen, GameScreen, Board,
│                          PlayerPanel, Dice, DicePool, WinOverlay, ConfirmDialog, SeatList, Icons,
│                          Sheet (native <dialog> bottom sheet), SettingsSheet, RulesSheet, GameMenu
├── audio/                 Web Audio sound: sfx.ts (master volume and limiter), themes.ts (five
│                          sound styles), synth.ts (plucked strings, tabla strokes, flute)
├── App.tsx                Chooses setup, lobby, join or game from the stores
└── main.tsx               Entry point

api/
└── turn.ts                Vercel function: private TURN_* variables → relay details
```

### Design principles

- **Pure rules, impure shell.** Everything in `game/` takes a state and returns a new one. Nothing mutates its input or touches the DOM. React, timers, audio and networking live outside it.
- **The history is the state.** The store keeps the starting state and the list of actions. The current state, the log and the highlighted moves are derived by replaying them. That one decision gives exact undo/redo, a game log, deterministic tests and, later, online play almost for free.
- **Replays are exact.** Each roll stores its value, and bot styles are fixed at creation (a bot takeover carries its style in the action), so replaying always reproduces the same game.
- **One action path.** Every action is decided, then announced (when hosting), then animated, then recorded. Bots, auto moves, humans and online guests all go through it.
- **Animation is separate from rules.** The engine applies a move at once. The hook walks the piece square by square while the true state is already settled.
- **Injected effects.** Randomness, the network and storage are passed in, so tests use fixed dice, seeded simulations and an in-memory network.
- **Code splitting.** PeerJS loads only when someone goes online, so local players never download it.

The [learning guide](docs/README.md) explains each of these in depth.

## Testing

```bash
npm test
```

225 tests across:

- **Engine:** dice mapping, comeback odds, creation and names, lane entry and exact finish, captures (including stacks) and safe squares, extra rolls, automatic moves, the three-sixes forfeit, passes, finishing, ending early and bot takeover.
- **Bots:** every style still captures and finishes, guardians run from threats, racers push leaders, and close calls vary.
- **Full games:** seeded bot-only games for two and four players, with invariants checked after every action.
- **Network:** protocol validation, invite links, joining, expiry, wrong tokens, full games, leaving, reconnecting with a seat secret, ordered actions, pause, new games, takeover and ending, all over an in-memory network.
- **House rules:** banking sixes, three sixes losing every banked die, any-order dice, lost leftovers, bonus rolls joining the bank, finishing mid-pool, replays, and a brute-force check that bots start an optimal two-dice plan.
- **Stores and hooks:** one-step undo and redo, settings (defaults, saving, bad values), saved games (resume paused, rejected saves, online games never saved), forced moves, auto roll, choosing a die, holding auto-play after undo, celebrations, the end-early offer, auto pause, and the hook in host and guest roles.
- **Sound:** every theme's sounds scheduled against a strict fake audio context.
- **UI:** setup choices (colours, online rules, no house rule switches), the app flow, the Game menu and its confirmations, Settings pausing the game, the bottom sheet, the rules text, 2-player games, the log and the win overlay.

The network tests use an in-memory transport. Real WebRTC between two browsers has to be tested by hand: open the invite on a second device, or in a second browser.

## Analytics and bug reports

The live game sends anonymous usage data to [game-telemetry](https://github.com/sachinksha/game-telemetry), a small collector shared by my games (Cloudflare Workers + D1, free tier). It answers questions like: how many people play, from which countries and devices; which setups they choose (bots, pass-and-play or online, how many seats, which bot styles); whether games get finished and how long they take; who wins, by bot style; and where unfinished games stop.

- **What is sent:** `game_start`, `game_end` and `game_leave` events with seats, bot styles, finishing order and timings, plus visits, the tab being hidden, and errors (each kind once, at most five a visit). One in five finished bot games also sends its record (the start position and every action), so it can be replayed. Every event carries the app version and the git commit it was built from, and the bot version (`BOT_VERSION` in `src/game/bot.ts`).
- **What is not:** names typed for seats (they are replaced with P1, P2, …), cookies, accounts or IP addresses. The country comes from the request and the address is dropped.
- **Off switch:** the footer's **Privacy** link. Nothing is sent in development, tests or automated browsers, or by browsers that send Do Not Track or Global Privacy Control.
- **Bug reports:** the footer's **Report a problem** link sends a message, optionally with the current game attached, or falls back to a GitHub issue.
- **Code:** `src/telemetry/`. `telemetry.ts` is copied from game-telemetry's `client/`; `gameEvents.ts` watches the game store and builds the events. Set `VITE_TELEMETRY_URL` to send elsewhere, or to an empty string to turn it off in a build.

## Deploying

This is a static Vite app plus one optional serverless function. On Vercel: import the repository, keep the defaults (framework **Vite**, build `npm run build`, output `dist`) and deploy. Vercel picks up [api/turn.ts](api/turn.ts) automatically. Online play uses the free public PeerJS signalling server. For players on mobile data, also set `TURN_CREDENTIALS_URL` (see [Connecting across networks](#connecting-across-networks)). Any static host works too, but without the function online play is limited to networks that connect directly.

## Browser support

Any modern browser. Online play needs WebRTC data channels, which every current browser supports. Sound uses the Web Audio API and is silent where unavailable. Animations switch off when the system asks for reduced motion.

## Known limitations

- **The host's tab is the server.** If the host closes it, the online game ends. Guests can reconnect only while the host is still there.
- **Free public servers, no guarantees.** The PeerJS signalling server is a free community service with no uptime promise. If it is down, local play still works, but online games cannot start.
- **Mobile data needs a TURN relay.** Without one configured, players on different networks (especially mobile data) often cannot connect. See [Connecting across networks](#connecting-across-networks).
- **Some networks block WebRTC.** Strict corporate or school firewalls may stop connections even with a relay. A relay on port 443 over TLS (`turns:`) gets through most of them.
- **No spectators and no late joining.** Once a game starts, only players reclaiming their own seat can connect.
- **Bots look one move ahead** (two or three with banked dice) rather than searching, so they are reasonable rather than strong.
- **Pausing takes effect after the current animation.**
- **One saved game.** The browser keeps one local game; starting another replaces it.

## Learning guide

[`docs/`](docs/README.md) is a study guide built on this codebase: architecture and folder structure, TypeScript, React, state management, the game loop and timing, the rules engine and AI, testing, multiplayer system design, accessibility and performance, and a set of interview questions answered with references to the code.

[LEARNINGS.md](LEARNINGS.md) is a reusable playbook for building the next game from this one: what to copy, adapt or rewrite, the engine contract, the feature checklist players now expect, the online deployment recipe, and the pitfalls hit along the way.

## Licence

Copyright (C) 2026 Sachin Kiran Shah.

This program is free software: you can redistribute it and/or modify it under the terms of the **GNU General Public License** as published by the Free Software Foundation, either **version 3** of the License, or (at your option) any later version. See [LICENSE](LICENSE) for the full text.

In short: anyone may use, study, copy, modify and share it, including commercially. If you distribute it or a modified version, you must share the source under the same licence.

Third-party libraries keep their own licences (React, Zustand and PeerJS are MIT, all compatible with the GPL).
