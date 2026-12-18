# 👑 HEXSPIRE — 30 Floors of Fate

[![make.fun bounty](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/ywei-builds/hexspire-card-climb/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/ywei-builds/hexspire-card-climb/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000)

A complete roguelike card game that runs offline in a desktop or mobile browser
from a single static file — built for the [make.fun](https://make.fun) card game bounty.

![Battle](screenshots/2-battle.jpg)

## The climb

- **240 cards** across 8 schools (Ember, Frost, Storm, Venom, Blood, Stone, Light, Shadow),
  10 archetypes × 3 tiers each — every one a real, playable effect bundle.
- **120 foes** in 12 families, each family fighting its own way. The opponent's next
  **three moves lie face-up** as its hand: read them, block the red ones, counter the rest.
- **60 hextech augments** (20 effects × silver / gold / prismatic). Every 3rd floor,
  forge 1 of 3 — they stack for the whole run.
- **30 floors**: elites on 5/15/25, bosses on 10/20, the Crown Warden on 30.
- **4 heroes** with distinct schools, starter decks and passives.
- Draft 1 of 3 cards after every floor, spend gold in the stairwell shop
  (heal / rare card / remove a card), and browse the full in-game **codex**.

## Play

Open `game/index.html` in any browser — no build step, no network.
Click cards or press `1`–`9` to play them, `Space` ends your turn, `D` views your deck.

## Layout

- `game/index.html` — the whole game (markup, styles, engine, catalog, sound).
- `main.ts` — hands the entry in: copies `game/` + `screenshots/` to `/output`
  and writes `dossier.json` with the vendored make.fun library.
- `vendor/makefun-game.ts` — the kit's library, unchanged.
- `screenshots/` — title, battle, win and loss screens, real renders of the game.

MIT licensed.
