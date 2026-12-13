# Pixel Playroom 🕹️

**Live:** <https://d1egs.github.io/pixel-playroom/>

Five classic games in **one self-contained HTML file**. No build step, no accounts, no ads.

| Game | What it is |
| --- | --- |
| 🟩 **Wordle Infinite** | Endless 5-letter puzzles with hints, hard mode, stats and a share grid |
| ❌ **Tic Tac Toe** | Vs bot (Easy / Normal / Impossible), pass & play, or online |
| ♞ **Chess** | Full rules (castling, en passant, promotion, checkmate) vs a searching bot, pass & play, or online |
| 🧩 **Tetris** | 7-bag, hold, ghost piece, levels, combos, touch controls |
| 🐔 **Cross Road** | A 3D hopping game built with three.js — dodge traffic, ride logs, collect coins |

Also included: 3 themes (dark / light / candy), sound effects, optional music, animations toggle,
high-contrast and colorblind options, per-game statistics, and a star reward system.

## Play

Open `index.html` in any modern browser — that's it. The file contains the games, styles,
word lists, three.js and PeerJS, so it works offline too.

For the nicest experience (and for online play) serve it over HTTP:

```bash
node ../arcade-src/serve.js
# http://127.0.0.1:8099/
```

## Play with a friend

Tic Tac Toe and Chess have a **🎮 Play with a friend** button:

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

## Hosting

Any static host works because it is a single file:

- **Netlify Drop** — drag this folder onto <https://app.netlify.com/drop> (free subdomain, instant).
- **GitHub Pages** — push this folder to a repo, then Settings → Pages → deploy from `main` / root.
- **Cloudflare Pages** — create a project, upload the folder, no build command.
- **Vercel** — `vercel` in this folder and accept the defaults.

Online play works on any **HTTPS** static host (WebRTC requires a secure context; localhost counts).

## Notes

- Progress (stars, stats, settings, current Wordle round) is stored in `localStorage` per device.
- Online rooms are peer-to-peer. If the connection cannot be established, the lobby falls back to
  pass & play.
- No tracking, no external requests at runtime apart from the PeerJS handshake when you host/join a room.
