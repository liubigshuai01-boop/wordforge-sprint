# WordForge Sprint 🔥

[![make.fun bounty](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)
![rank](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/liubigshuai01-boop/wordforge-sprint/rank.svg)
![reward](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/liubigshuai01-boop/wordforge-sprint/reward.svg)

Submitted to the make.fun bounty: [Build a Word Game People Want to Play](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)

A fast word game people actually want to play: **7 letters, 120 seconds — forge as many real English words as you can.**

## The game
- You get a rack of **7 letter tiles**. Build words of **3+ letters** using only your rack letters (each tile at most as many times as it appears).
- **Tap tiles or type** on the keyboard. `Enter` submits, `Backspace` deletes, `Space` shuffles.
- **Scoring:** 3 letters = 10 pts, +10 per extra letter (a 7-letter word = 50 pts).
- **Combo:** every 3 valid words in a row makes the next word score **double**. A miss breaks the streak.
- **Hints:** 3 per game, revealing the opening letters and length of a word you haven't found.
- 10 different racks, a 640-word embedded dictionary, live progress against every word the rack can form, and an end screen with your rating, best word, and words you missed.

## Layout (make.fun starter-kit format)
- `main.ts` — entry point: copies `game/` and `screenshots/` to the output dir and writes `dossier.json` (via `vendor/makefun-game.ts`).
- `game/index.html` — the whole game in one static file: zero dependencies, no network, works fully offline.
- `screenshots/` — start / play / end captures (the game supports `?shot=start|play|end&seed=1` deterministic states, see `shots.json`).
- `serve.ts` — local dev server.

## Run it
- Play: open `game/index.html` in any browser.
- Build the hand-in: `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`
- Serve locally: `node serve.ts`, then open http://localhost:8080

## License
MIT (see `LICENSE`).
