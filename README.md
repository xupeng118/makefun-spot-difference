# 巴扎夜市找不同 · Bazaar Spot-the-Difference

[![make.fun bounty](https://make.fun/badge/best-spot-the-difference-game-20261216-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/xupeng118/makefun-spot-difference/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/xupeng118/makefun-spot-difference/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400)

A spot-the-difference game for the make.fun bounty
"Make the best spot the difference game"
(https://make.fun/bounty/best-spot-the-difference-game-20261216-0400).

Three hand-drawn procedural canvas scenes — Xinjiang bazaar night market,
grassland pasture with yurts and sheep, and a poplar forest at sunset.
Each level hides exactly 7 differences between the twin boards (colour
swaps, vanished objects, moved objects). Click either board to mark a
find: glowing green rings, a big found/remaining counter, a timer,
wrong clicks cost 5 seconds, 2 hints per level with a pulsing dashed
circle, WebAudio-synthesised sound effects, and a star-rated settlement
card. Zero external resources — `game/index.html` plays fully offline.

## Run

Open `game/index.html` in a desktop browser, or build the submission
dossier with Node 22:

```
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

This copies `game/` and `screenshots/` to `out/` and writes
`out/dossier.json` via the vendored make.fun library.

## Screenshots

`shot1.jpg` level 1 start · `shot2.jpg` 3 of 7 found, rings + counter ·
`shot3.jpg` hint state · `shot4.jpg` settlement card. All real renders
from headless Chromium (`?shot=1..4` staging in the game).

MIT licensed.
