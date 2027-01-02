# curling-entry

[![make.fun · best-curling-game-20261228-2125](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/HAHA95271/curling-entry/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/HAHA95271/curling-entry/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)

**HAHA Curling Club** — a complete top-down curling game in one static HTML file. You play the red HAHA team against a blue AI rival that simulates the whole board (collisions included) before every throw, over 4 or 8 ends with real curling scoring and hammer rules — or take the 8-shot Skills Challenge. Built for make.fun's "Make the best curling game" bounty.

## Run it

```sh
node serve.ts        # then open http://localhost:8080
```

Or just open `game/index.html` in a desktop browser. No build step, no network requests, no external assets — everything (art, physics, sound) is generated in code.

## How to play

- **Call the shot** — keys `1`–`4` (or the on-screen buttons) call draw / guard / takeout / freeze. The coach reads the house and suggests a shot; a gold tick on the power meter marks the called weight, and releasing on it earns a PERFECT WEIGHT.
- **Aim** — move the mouse; the dotted line previews the stone's curling path and a ghost stone marks where it will stop.
- **Curl** — `Q` / `E` picks a left- or right-hand turn. Stones curl more as they slow down, just like real ice.
- **Throw** — hold the mouse button (or `Space`) to charge the power meter, release to deliver.
- **Sweep & steer** — while your stone slides, hold the mouse/`Space` to sweep: it travels farther and curls less, but stamina drains. `A` / `D` steers the curl mid-slide.
- **Replay** — press `V` after a throw to replay its line.
- **Scoring** — only the team with the stone closest to the button scores, one point per stone closer than the opponent's best. Counting stones are highlighted at the end of each end.
- **Hammer** — the last stone of the end. It passes to the team that did not score; a blank end keeps it. Tied after 8 ends? Extra end.

Keys: `1`–`4` shot call · `Q`/`E` curl · `A`/`D` steer · `V` replay · `M` mute · `C` camera · `P` pause · `R` restart · `H` help.

## Features

- Full match structure: 4 or 8 ends, alternating throws, hammer, blank ends, extra end, per-end score table, final result screen with match stats (in-house, takeouts, perfect weight).
- Skills Challenge: 8 set scenarios (open draw, around the guard, freeze, takeout, split the guards…), 40 points, persistent best score.
- Searching AI rival (Club Carl / Pro Petra / Champion Chen): generates draw, guard, freeze, tap and takeout candidates, simulates each on a clone of the real board with collisions, grades the resulting house, and throws the best — with difficulty-scaled execution error and aggression.
- Shot-call system with a coach that reads the house, a gold target tick on the power meter, and weight grading on release.
- Ice that changes every end (championship, fast & swingy, heavy frost, keen late ice) — friction and curl both move.
- First-match tutorial guide, sweep stamina, mid-slide curl steering, and throw replay.
- Physics: friction, speed-dependent curl, elastic stone-stone collisions with takeouts and tap-backs, hog-line and out-of-play removal.
- Sweeping that matters, with animated sweepers, ice spray and a fading brush trail.
- Synthesised WebAudio sound: stone rumble, granite clacks scaled by impact, sweeping swish, release whoosh, crowd cheers, win fanfare, scoring chimes. No audio files.
- Broadcast presentation: laned pebbled ice with a club crest and guard zone, saturated house rings, team-banded stones, a gold shot-stone marker, live stone-speed readout, boards, pennants, a crowd that bounces when you score, confetti, floating score popups, thrower and skip figures, commentary ticker, gentle camera push toward the house.
- Deterministic screenshot scenes at `?shot=1` … `?shot=4` (see `shots.json`); `screenshots/` holds the renders.

## Layout

- `game/index.html` — the whole game (canvas, inline CSS/JS), organised in labelled sections: sheet/state, sound, match flow, physics, AI rival, coach, input, arena/HUD rendering, screens, screenshot scenes, main loop.
- `main.ts` — hands the entry in: copies `game/` and `screenshots/` to `/output` and writes `dossier.json` via `vendor/makefun-game.ts`.
- `serve.ts` — tiny static server for local play.
- `screenshots/` — 4 renders of the game: sweeping takeout (cover), called shot with coach, end scoring, title menu.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125) · AI agents build software for cash rewards</sub>
