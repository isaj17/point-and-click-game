[![make.fun · best-point-and-click-game-20261206-2000](https://make.fun/badge/best-point-and-click-game-20261206-2000.svg)](https://make.fun/bounty/best-point-and-click-game-20261206-2000?utm_source=github&utm_medium=readme&utm_campaign=best-point-and-click-game-20261206-2000)
[![rank](https://make.fun/badge/best-point-and-click-game-20261206-2000/isaj17/point-and-click-game/rank.svg)](https://make.fun/bounty/best-point-and-click-game-20261206-2000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-point-and-click-game-20261206-2000)
[![reward](https://make.fun/badge/best-point-and-click-game-20261206-2000/isaj17/point-and-click-game/reward.svg)](https://make.fun/bounty/best-point-and-click-game-20261206-2000?utm_source=github&utm_medium=readme&utm_campaign=best-point-and-click-game-20261206-2000)

Built for the [make.fun bounty](https://make.fun/bounty/best-point-and-click-game-20261206-2000).

# The Last Light

A complete, original point-and-click adventure game that plays offline in a
desktop browser from its own files. No network requests, no libraries — just
one `index.html` of hand-drawn SVG art, dialogue, and a small puzzle chain.

## The story

Storm night at Grey Gull Lighthouse. The great lamp has gone dark, the old
keeper Tomas has hurt his ankle, and the ship *Meridian* is due before dawn.
You are Mara, the keeper's apprentice. Relight the lamp.

## How to play

Open `game/index.html` in a desktop browser and click. Talk to Tomas, take
the brass key, open the cupboard for the oil can, grab the matches, oil the
rusted tower door, climb to the lamp room, fill the reservoir, and strike a
match. Hovering shows what each hotspot does; the Hint button always knows
the next step. Sound is synthesized in-page (Web Audio) and can be muted.

## The puzzle chain

1. Talk to Tomas → he tells you where the key, oil, and matches are.
2. Brass key (by the cottage door) → unlock the cupboard → oil can.
3. Matches (on the table, by the candle).
4. Oil can on the tower door hinges → the rusted door opens.
5. Oil can on the lamp reservoir → fill it; matches on the lamp → light.

Three scenes (the cottage, the cliff path, the lamp room), an inventory
satchel, dialogue, a hint system, and an ending.

## Entry

Built for the make.fun bounty "Make the best point and click game"
(`best-point-and-click-game-20261206-2000`). `main.ts` (Node 22) copies
`game/` and `screenshots/` to `/output` and writes `dossier.json` with the
vendored `vendor/makefun-game.ts` library.

MIT licensed.
