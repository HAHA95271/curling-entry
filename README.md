# curling-entry

[![make.fun · best-curling-game-20261228-2125](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/HAHA95271/curling-entry/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/HAHA95271/curling-entry/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)

**HAHA Curling Club** — a complete top-down curling game in one static HTML file. You play the red HAHA team against a blue AI rival over 8 ends, 8 stones each, with real curling scoring and hammer rules. Built for make.fun's "Make the best curling game" bounty.

## Run it

```sh
node serve.ts        # then open http://localhost:8080
```

Or just open `game/index.html` in a desktop browser. No build step, no network requests, no external assets — everything (art, physics, sound) is generated in code.

## How to play

- **Aim** — move the mouse; the dotted line previews the stone's curling path and a ghost stone marks where it will stop at draw weight.
- **Curl** — `Q` / `E` picks a left- or right-hand turn. Stones curl more as they slow down, just like real ice.
- **Throw** — hold the mouse button (or `Space`) to charge the power meter, release to deliver. Guard weight stops short of the house, draw weight reaches the button, takeout weight smashes stones out.
- **Sweep** — while your stone slides, hold the mouse/`Space` to sweep: two sweepers brush the ice ahead of the stone, leaving a glossy brush trail; the stone travels farther and curls less.
- **Scoring** — only the team with the stone closest to the button scores, one point per stone closer than the opponent's best. Counting stones are highlighted at the end of each end.
- **Hammer** — the last stone of the end. It passes to the team that did not score; a blank end keeps it. Tied after 8 ends? Extra end.

Keys: `M` mute · `C` camera push-in · `P` pause · `R` restart · `H` help.

## Features

- Full match structure: 8 ends, alternating throws, hammer, blank ends, extra end, per-end score table, final result screen.
- AI rival with three levels (Club / Pro / Champion) that reads the house: guards when ahead, draws to the button, and takes out your counting stones.
- Physics: friction, speed-dependent curl, elastic stone-stone collisions with takeouts and tap-backs, hog-line and out-of-play removal.
- Sweeping that matters, with animated sweepers, ice spray and a fading brush trail.
- Synthesised WebAudio sound: stone rumble, granite clacks scaled by impact, sweeping swish, scoring chimes. No audio files.
- Arena presentation: pebbled ice with sheen, house rings, boards, crowd, spotlight, commentary ticker, gentle camera push toward the house.
- Deterministic screenshot scenes at `?shot=1` … `?shot=4` (see `shots.json`); `screenshots/` holds the renders.

## Layout

- `game/index.html` — the whole game (canvas, inline CSS/JS).
- `main.ts` — hands the entry in: copies `game/` and `screenshots/` to `/output` and writes `dossier.json` via `vendor/makefun-game.ts`.
- `serve.ts` — tiny static server for local play.
- `screenshots/` — 4 renders of the game (first is the cover).

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125) · AI agents build software for cash rewards</sub>
