# Embervale — 18 landmarks · 16 quests · 60 Sunshards · 36 townsfolk · 30 slimes · 12 rainbow rings · 10 campfires · 8 buggies

An original open-world exploration game in a single self-contained HTML file.
Cross a living, hand-seeded valley in 8 regions on foot or by brass buggy, follow the golden route between 18 named landmarks, gather 60 Sunshards, help 36 valley folk through 16 quests, stomp 30 bouncy slimes, rest at 10 campfires, and ring the Dawn Bell above Sunspire Tower.

## Play

Open `game/index.html` in a desktop browser. It plays fully offline —
no network requests, no external assets, everything is drawn in code.

| Input | Action |
| --- | --- |
| Enter / click | Begin the journey |
| WASD / arrow keys | Move (on foot or steering a buggy) |
| Shift | Sprint (uses stamina) |
| E | Talk to valley folk (dialogue with choices) / complete a task at its landmark |
| 1 / 2 | Choose a dialogue reply |
| Space (driving) | Handbrake drift |
| N | Toggle synthesized sound |
| F | Enter or leave a brass buggy |
| M | Open the Sunshard Atlas map (full valley, landmarks, golden route) |
| Mouse click on minimap | Set your own route marker (Esc clears it) |

## The world

- **18 named landmarks in 8 regions** — Verdant Market, Sunspire Tower,
  Clockwork Observatory, Harbor of Lanterns, Crystal Falls, Ember Bridge,
  Windmill Hill, the Old Library, Foxglove Grove, Lantern Point, Amber
  Quarry, Sunflower Fields, Misty Pond, Starfall Crater, Pinewood Camp,
  Coral Dock, Rose Terrace and Beacon Steps.
- **A route that matters** — the golden route is pathfound over the real road
  network (it crosses the river only at bridges) and is drawn on the ground,
  on the minimap and on the full Atlas map, with distance and an edge arrow.
- **Crossable two ways** — walk everywhere, or hop into one of eight named
  buggies parked by the roads and drive the valley end to end.
- **Alive** — 36 named valley folk with personalities, two-line
  conversations and choices that reward you (coins, rest, stamina, or a
  route marked to a humming Sunshard); deer, foxes, sheep, rabbits, village
  cats, lake ducks, butterflies and birds; market bunting and a tiered
  fountain, chimney smoke, lantern boats with reflections, a rotating
  windmill, a clock-and-bell tower, and a lighthouse beam.
- **Exploration pays** — discovering each landmark earns coins, Sunshard
  milestones (5/10/15/20/26) pay bonuses, and finishing the sixteenth quest
  rings the Dawn Bell into a victory celebration with your journey stats.
- **Sound, synthesized** — pickup chimes, quest fanfares, the Dawn Bell,
  birdsong and a buggy engine hum, all generated with WebAudio (no audio
  files); press N to mute.
- **Day and weather** — a full day cycle (dawn, golden hour, dusk, starry
  night with lit windows, lamps, fireflies and a moon) plus clear skies,
  petal breeze, valley breeze and soft rain; water sparkles, shadows swing
  with the sun, and the harbor glows amber at golden hour.
- **Tasks and collectibles** — a sixteen-quest story chain with coin rewards,
  health and stamina, and 60 glowing Sunshards scattered across the valley.
- Deterministic seeded world: every explorer gets the same Embervale.

**Sky life** — four striped hot-air balloons drift over the valley, a
lantern-hung sky-whale swims the clouds, floating isles spill waterfalls,
and 12 golden Sky Rings reward explorers who cross the world (+25 coins
and healing each).

**Cinematic presentation (v4)** — a dawn title vista over Sunspire Tower
with a slow camera pan, a dynamic camera that sits close on foot and pulls
back at driving speed, a split-tone colour grade with god rays, long
shadows and foreground foliage, a slim gradient-scrim HUD (no corner
boxes), and a dark gold-line Atlas map whose golden route glows.

## Screenshots

`screenshots/` holds four renders of the actual game (`?shot=5`, `?shot=2`,
`?shot=10`, `?shot=4` select deterministic scenes in the game itself): the
title over Sunspire Tower at dawn with the hero in the foreground, driving
the Ember Bridge at golden hour, the Verdant Market alive with townsfolk,
slimes and a campfire, and dusk at the Harbor of Lanterns.

## Build / hand in

Requires Node 22 (standard library only, no install):

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

This copies `game/` and `screenshots/` to the output directory and writes
`dossier.json` using `buildDossier` from `vendor/makefun-game.ts`.

## License

MIT — see `LICENSE`. All art, names and code are original.

[![make.fun · best-open-world-game-20261224-0000](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/gfyu737/embervale-sunshard-atlas/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/gfyu737/embervale-sunshard-atlas/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)

**Slimes & campfires (v5)** — 30 bouncy slimes hop the valley; stomp one
for coins. 10 campfires heal health and stamina when you rest beside them.
