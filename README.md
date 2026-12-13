# Pixel Playroom 🕹️

**Live:** <https://d1egs.github.io/pixel-playroom/>

Eight games in **one self-contained HTML file**. No build step, no accounts, no ads.

| Game | What it is |
| --- | --- |
| 🟩 **Wordle Infinite** | Endless five-letter puzzles with hints, hard mode, stats and a share grid |
| ❌ **Tic Tac Toe** | Vs bot (Easy / Normal / Impossible), pass & play, or online |
| ♟ **Chess** | Full rules (castling, en passant, promotion, checkmate) vs a searching bot, pass & play, or online |
| 🧩 **Tetris** | 7-bag, hold, ghost piece, levels, combos, touch controls |
| 🐔 **Cross Road** | A 3D hopping game built with three.js — dodge traffic, ride logs, collect coins |
| 🐍 **Snake** | Grid snake with rounded segments, swipe and a d-pad |
| 🔢 **2048** | Sliding merge tiles with a live best score |
| 🃏 **Memory** | Flip icon pairs — Easy, Classic and Big boards |

## Smooth UI

A single design system (near-black midnight by default, six themes, hairline borders, soft
gradients, one radius scale, spring transitions), a sticky glass top bar, a bento game grid, and a
bottom dock on phones. All artwork is inline SVG: there are **no emoji and no image files** in the
interface. Every button, game emblem, avatar and shop item is drawn from the in-file icon set.

## Coins and the shop

You earn coins by playing (Wordle solves, bot wins, lines cleared, lanes crossed, apples, merges,
matched pairs). Coins are shown in the top bar and spent in the **Shop**:

- **Themes** — Midnight, Daylight, Candy (free); Ocean, Forest, Sunset (unlockable)
- **Avatars** — Fox, Frog, Cat (free); Robot, Rocket (unlockable) — used in online lobbies
- **Wordle skins** — Classic, Soft rounded, Paper
- **Chess boards** — Classic, Mono, Wooden
- **Tetris palettes** — Classic, Candy, Neon
- **Cross Road chickens** — Classic, Golden, Ninja, Mint
- **Tic Tac Toe marks** — Classic, Neon, Chalk

Purchases and equipped items are saved in `localStorage`, so a skin stays yours and applies the next
time you open that game.

## Statistics that stay

Every game writes its numbers through one helper (`App.record`) into `localStorage` the moment a
round ends. The Stats screen reads the same keys it writes, shows a per-game card for all eight
games plus a Wordle guess distribution, and marks the data as saved. A two-pass browser test in the
repo reloads the page and asserts the numbers and the equipped theme are still there.

## Play with a friend

Tic Tac Toe and Chess have a **Play with a friend** button:

- **Pass & play** — take turns on one device.
- **Online** — one player presses *Create an invite* and shares the 5-letter code or the invite link.
  The other player opens the link (or enters the code) and the board syncs peer-to-peer over WebRTC.
  No sign-up and no game server; rooms use the free PeerJS broker for the handshake, so both players
  need an internet connection.

## Controls

- **Wordle** — type, `Enter` to guess, `Backspace` to delete; on-screen keyboard on mobile.
- **Chess** — tap a piece, then tap a dot. `Undo` takes back your move (and the bot's reply).
- **Tetris** — arrows move/rotate, `Space` hard drop, `C` hold, `P` pause. Swipe on touch screens.
- **Cross Road** — arrows / WASD / swipe, or the on-screen pad.
- **Snake** — arrows / WASD / swipe; `Space` pauses.
- **2048** — arrows / WASD, or swipe.
- **Memory** — tap two cards.

## Hosting

Any static host works because it is a single file:

- **GitHub Pages** — this repo, deployed from `main` / root.
- **Netlify Drop** — drag this folder onto <https://app.netlify.com/drop>.
- **Cloudflare Pages** / **Vercel** — upload the folder, no build command.

Online play works on any **HTTPS** static host (WebRTC requires a secure context; localhost counts).

## Notes

- Progress (coins, unlocks, stats, settings, current Wordle round) is stored in `localStorage` per device.
- Source lives in `../arcade-src`; `node build.js` there produces `arcade.html` and `arcade/index.html`.
- Online rooms are peer-to-peer. If the connection cannot be established, the lobby falls back to pass & play.
- No tracking, no external requests at runtime apart from the PeerJS handshake when you host/join a room.
