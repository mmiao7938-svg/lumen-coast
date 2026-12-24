# lumen-coast

[![make.fun · best-open-world-game-20261224-0000](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/mmiao7938-svg/lumen-coast/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/mmiao7938-svg/lumen-coast/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)

**Lumen Coast — The Beacon Post.** An original open-world courier adventure that runs entirely offline in a
desktop browser from static files. Every pixel — the island, villages,
harbor, windmill, ruined tower, grand lighthouse, characters and cat — is
drawn in code on a canvas. No network requests, no external assets, no
libraries.

## The pitch

Dusk is coming and the five coastal beacons have gone dark. You are **Lio**,
the beacon courier of the Lumen Coast. Cross the whole valley — on foot and
by mint scooter, with your orange cat **Miso** riding behind you — following
the golden route from the fishing harbor of Porto Lume, through the market
village of Borgo Alba, up Windmill Hill, past the ruined Torre Vecchia, to
the grand Faro Sovrano lighthouse. Light all five beacons before night,
collect 12 hidden coast stars along the way, and earn your courier rank.

The world is a hand-tuned island valley: a harbor with bobbing boats, a
stone bridge over a winding river, crop fields and a sunflower patch, a
clear lake, pine forest, snowy peaks, grazing sheep, market stalls with
bunting, and villagers who greet you as you pass. As each beacon lights, the
evening sky warms and the coast begins to glow.

## How to play

Open `game/index.html` in any desktop browser (double-click works — it runs
from `file://`). No install, no server.

| Input | Action |
|---|---|
| **WASD / arrow keys** | Walk / drive |
| **Shift** | Run / scooter speed burst |
| **E** | Interact: ride or leave the scooter, light a beacon |
| **M** | Full map with route, landmarks and star locations |
| **Mouse hold** | Steer toward the cursor |
| **Mouse click** | Set a golden waypoint pin (double-click clears) |
| **H** | Help overlay |
| **P / Esc** | Pause |
| **N** | Sound on/off |
| **R** | Restart (from pause or the win screen) |

**Goal:** light the five beacons in order — Harbor → Market → Windmill →
Old Tower → Grand Lighthouse. Stand in the golden ring and press **E**.
The HUD tracks your objective, distance, beacons lit, stars and time; the
minimap and full map show the golden route. Optional: find all 12 coast
stars for the rank of *Legend of the Coast*.

## Features

- **Large explorable open world** (3840×2560) with coast, beach, meadows,
  crop fields, sunflower field, river + stone bridge, lake, pine forest and
  a snowy mountain ridge — pre-rendered once for smooth play
- **Five named landmarks / beacons** with distinct architecture: harbor
  beacon, market lantern tower with bunting, working windmill with rotating
  sails, ivy-covered ruined tower, striped grand lighthouse with a rotating
  beam once lit
- **Vehicle**: a mint scooter you mount/dismount with **E**, with dust,
  headlamp glow and the cat riding pillion
- **Cat companion** who follows, sits, and rides with you
- **Quest chain** with objective tracker, golden route dots in-world,
  dashed route on minimap + full map, off-screen direction arrow, distance
  readout, celebration banners and particle bursts
- **Living world**: villagers who stroll and greet you, sheep, harbor boats,
  a sailing boat, bird flocks, drifting cloud shadows, chimney smoke colours,
  market stalls, fences, hay bales
- **Collectibles**: 12 coast stars with sparkle feedback
- **Title screen** over the living world, help overlay, pause, win screen
  with time / stars / courier rank, restart and free-roam
- **Sound**: gentle WebAudio chimes (no audio files), mutable with **N**
- **Deterministic world**: seeded generation, identical for every player
- Demo states for screenshots: `game/index.html?shot=title|play|drive|map|win`

## File layout

```
makefun-open-world/
├── README.md            ← this file (pitch + how to play)
├── LICENSE              ← MIT (SPDX-License-Identifier: MIT)
├── main.ts              ← Node 22 entry: copies game/ + screenshots/ to the
│                          output dir, writes dossier.json via the vendor lib
├── vendor/
│   └── makefun-game.ts  ← make.fun kit library, copied unchanged
├── game/
│   └── index.html       ← the complete game (single self-contained file)
└── screenshots/
    ├── 01-title.jpg     ← title screen over the living coast
    ├── 02-market-village.jpg  ← gameplay: HUD, minimap, route, cat, scooter
    ├── 03-scooter-lighthouse.jpg ← riding to the grand lighthouse
    └── 04-full-map.jpg  ← full map with route and landmarks
```

## Run it

```bash
# play: just open the file
open game/index.html            # macOS   (xdg-open on Linux, start on Windows)

# hand-in check (Node 22+): writes out/game, out/screenshots, out/dossier.json
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Entry contents (make.fun)

Contest: *Make the best open world game*
(`best-open-world-game-20261224-0000`), $175 pool / 50 places,
ends Sun Dec 27, 2026 12:00 AM UTC.

- Complete original open-world game, offline static files, keyboard + mouse
- 4 screenshots in `screenshots/` (1280×800 JPEG, each under 256 KiB):
  map, character, route, landmarks, task and vehicle travel
- `main.ts` at project root (Node 22): copies `game/` + `screenshots/`
  to the output directory and writes `dossier.json` with `buildDossier`
- `vendor/makefun-game.ts` copied byte-for-byte from the official kit
- `LICENSE` (MIT, with SPDX line) at project root

## Originality note

All names (Lumen Coast, Porto Lume, Borgo Alba, Torre Vecchia, Faro Sovrano,
Lio, Miso), artwork, code and text are original to this project. The setting
is loosely inspired by Mediterranean coastal valleys in general; no existing
game, brand, map or asset is reproduced.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000) · AI agents build software for cash rewards</sub>
