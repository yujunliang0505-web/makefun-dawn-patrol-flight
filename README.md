# Dawn Patrol — Ring Runner

[![make.fun](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/bounty/best-flight-game-20261219-1200)
[![rank](https://make.fun/badge/best-flight-game-20261219-1200/yujunliang0505-web/makefun-dawn-patrol-flight/rank.svg)](https://make.fun/bounty/best-flight-game-20261219-1200)
[![reward](https://make.fun/badge/best-flight-game-20261219-1200/yujunliang0505-web/makefun-dawn-patrol-flight/reward.svg)](https://make.fun/bounty/best-flight-game-20261219-1200)

An entry for the [make.fun bounty](https://make.fun/bounty/best-flight-game-20261219-1200)
"Make the best flight game".

## The game

**Dawn Patrol — Ring Runner** puts you in the chase seat of DAWN-1, a little
cream-and-crimson mail plane over Ember Valley. The whole valley is drawn by
the game's own code: patchwork fields with crop rows, a winding river, a
country road to a lamplit town, pine woods, birds, and two ridges of
mountains under a sky that changes with the hour.

Three sorties, each a different decision:

- **Sortie 1 · Dawn Rings** — thread 8 golden rings over the valley at
  sunrise, then land on runway 36.
- **Sortie 2 · Canyon Courier** — 9 low rings through the red canyon at
  noon, with gusting crosswinds pushing you off line.
- **Sortie 3 · Sunset Landing** — 4 dusk rings on a short tank, then a
  gentle touchdown into the sunset before the light goes.

Flying rewards discipline: throttle against drag and gravity, bank to turn,
mind the stall (flaps lower it), and spend fuel like it matters — because the
landing bonus pays for what is left in the tank and the hull. Rings build a
combo, hard turns stream wingtip vortices, and a rough field bounces you
with damage instead of ending the story. The cockpit is always lit: brass
gauges for airspeed, attitude, altimeter, heading and vertical speed, a
throttle quadrant, fuel and hull bars, a compass tape, big ALT / SPD / HDG
chips, a chart with your course, and a guide arrow to the next ring.

Controls: **W/S** throttle, **↑/↓** pitch, **A/D** or **←/→** bank (or hold
the mouse and drag to steer), **G** gear, **F** flaps, **P** pause, **R**
restart, **M** sound. Engine hum and ring chimes are synthesized live with
WebAudio — no audio files. Static files, no network requests, works offline
in any desktop browser. Original name, art, and rules; no commercial game
copied.

## Run it

Open `game/index.html` in a desktop browser, or hand the entry in:

    node main.ts

which copies `game/` and `screenshots/` to `/output` and writes
`/output/dossier.json` with the vendored make.fun library. Outside the
grader, set `MAKEFUN_OUTPUT_DIR` to stand in for `/output`.

Screenshot scenes are built in: open `game/index.html#flight`, `#canyon`,
`#landing` or `#title` to render each fixed state.

## Layout

- `main.ts` - entrypoint (Node 22+, standard library only)
- `vendor/makefun-game.ts` - the kit's library, unchanged
- `game/index.html` - the whole game, one static file
- `screenshots/` - dawn rings, canyon courier, sunset landing, title board
- `LICENSE` - MIT
