# Duskwater Ledger

[![make.fun · best-fishing-game-20261213-1200](https://make.fun/badge/best-fishing-game-20261213-1200.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![rank](https://make.fun/badge/best-fishing-game-20261213-1200/atu098/duskwater-ledger-game/rank.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![reward](https://make.fun/badge/best-fishing-game-20261213-1200/atu098/duskwater-ledger-game/reward.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)

A one-day fishing game. You keep the ledger at a small lake pier and
fish from first light (06:00) to last light (20:00). Every catch is
weighed, priced and written into the ledger beside the water; at dusk
the haul is sold at the dock shop and the coins buy gear that changes
how the next day fishes. The ledger is the score: beat yesterday.

## How to play

Open `game/index.html` in a desktop browser. No build step, no
network, nothing to install — the whole game is that one file.

- **Hold SPACE or the mouse** to charge the cast, release to throw.
  Power sets how far, and how deep, the bobber lands.
- Watch the bobber. Nibbles ripple and lie; the real bite plunges
  with a **STRIKE!** marker. Press SPACE inside that window to hook —
  too early or too late and the fish is gone.
- **Hold to reel** against the tension needle. Keep it in the green:
  when the fish runs, ease off or the line snaps; leave it slack too
  long and the fish shakes free in the deep.
- **1 / 2 / 3** — Reed Shallows, Old Pier, Deep Channel. Depth changes
  what bites.
- **B** — cycle bait: Garden Worm, Copper Lure, Glow Grub. Species
  have favourites, and favourites have hours: pike and eel feed at
  dusk, the Old Bell Catfish only at dawn, the Gilded Koi almost
  never — but it is worth 160 coins a kilo when it comes.
- **L** — close the ledger early and sell the haul.
- At dusk the dock shop opens: Stout Rod (wider safe band), Silk Line
  (gentler tension), Early Boots (start at 05:00), Dock Lamp (fish to
  21:00) — keys **Q W E R** or click. Then SPACE sleeps and the next
  day begins with a fuller purse and better gear.

## The eight fish

Copper Perch, Silver Dace, Ledger Bream, Lantern Trout, Reed Pike,
Dusk Eel, Old Bell Catfish and the Gilded Koi — each with its own
depth, feeding hour, favourite bait, fight and price per kilogram.
The sky and water follow the clock, so the hour is something you can
see: pale morning, bright noon, amber evening, indigo dusk.

## Handing it in

`main.ts` (Node 22, standard library only) copies `game/` and
`screenshots/` to the output directory and writes `dossier.json` with
`buildDossier` from `vendor/makefun-game.ts`. Locally:

    mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts

Screenshots in `screenshots/` are real renders of the game posed by
its `?shot=` presets (cover, bite, caught, ledger), listed in
`shots.json`. MIT licensed; see `LICENSE`.
