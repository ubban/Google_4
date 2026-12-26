# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a small, dependency-free browser game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up rendered on a single `<canvas>`. The entire game (markup, CSS, and JavaScript) lives in one file, `index.html` (~1,670 lines). `README.md` is a placeholder.

There is no build step, package manager, test suite, or linter. To run the game, open `index.html` in a browser (or serve the directory with any static file server).

## Repository layout

```
index.html   # The whole game: <style> (~lines 10-362), markup (~363-421), <script> (~422-1668)
README.md    # Placeholder title only
```

## Architecture of `index.html`

The script is a single IIFE (`(function () { 'use strict'; ... })();`) with no globals. Within it, the code is organized roughly as:

- **DOM references** – cached `getElementById` lookups at the top of the script (HUD, overlay, touch controls, boss bar).
- **Persistence** – `localStorage` keys prefixed `skyfighter.`: `bestScore`, `muted`, `difficulty`, `reducedMotion`. Each is read at startup and written on change.
- **Adaptive quality** – `trackPerf(dt)` samples frame times and steps a `quality` level (0 full, 1 medium, 2 low) when the average frame time drifts out of range.
- **Config tables**
  - `DIFFICULTIES` (`easy` / `normal` / `hard`): spawn rates, enemy speed and fire chance, lives, bombs, boss HP multiplier.
  - `KILLS_PER_STAGE` (18): kills required to advance a stage.
  - `THEMES`: six sky palettes, cycled per stage.
  - `ENEMY_TYPES`: `grunt`, `interceptor` (weaving), `tank` (4 HP, unlocks at stage 2).
  - `BOSSES`: six bosses (VANGUARD, BEHEMOTH, SPECTER, DREADNOUGHT, WRAITH, TITAN), each with colors and an HP multiplier. Attack patterns are in `BOSS_PATTERNS`.
- **Audio** – a lazily created `AudioContext` (`ensureAudio`), with synthesized effects via `beep()` and `noiseBurst()`. Sound effects are collected in `sfx`. Mute is persisted.
- **Input** – keyboard (`keys` map keyed by `e.code`), mouse (move to steer, click to fire), and touch (left-side joystick in `moveZone`, FIRE and BOMB buttons). Touch and mouse input are handled separately from keyboard.
- **Game state** – `resetGame()` initializes the state variables (score, lives, bombs, weapon, enemies, bullets, power-ups, boss). `update(dt)` advances the simulation and `draw()` renders it. `loop(now)` is the `requestAnimationFrame` driver; `dt` is clamped to 50 ms.
- **Weapons** – `player.weapon` is `'vulcan'` (spread shot whose width grows with `player.level`) or `'laser'`. `fireWeapon()` implements both. Weapon pickups raise `player.level` up to 3.
- **Power-ups** – `life`, `bomb`, and `weapon` drops; `applyPowerUp()` applies them.
- **Bosses** – `spawnBoss()`, `updateBoss()`, `killBoss()`. Patterns are selected from `BOSS_PATTERNS`.
- **Rendering** – `drawPlane`, `drawBossShip`, `drawClouds`, and `draw()`. Screen shake and hit/bomb flashes are DOM overlays (`#vignette`, `#flash`).
- **Accessibility** – `announce()` writes to a live region (`#srLive`). A reduced-motion toggle is honored, and it defaults to `prefers-reduced-motion`.

## Controls (from the in-game hint)

| Action | Keyboard | Mouse / Touch |
| --- | --- | --- |
| Move | Arrow keys / WASD | Mouse: move to steer. Touch: drag left side |
| Fire | Space (hold) | Click / hold; touch: FIRE button |
| Bomb | X or Shift | Touch: BOMB button |
| Pause | P or Esc | Pause button |

## Conventions

- Keep the game self-contained in `index.html` unless the user asks for a restructure. Do not add a build step or dependencies without asking.
- Keep the IIFE and `'use strict'` wrapper. Do not introduce new globals.
- Use the existing `skyfighter.*` localStorage key prefix for any new persisted setting.
- Put tunable numbers in the config tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coding them in update/draw logic.
- Use the existing `beep`/`noiseBurst` helpers for new sound effects, and respect the `muted` flag.
- Any new HUD text change should also call `announce()` when it conveys game state to players.
- Respect `reducedMotion` for any new screen shake, flash, or large motion effect.

## Verifying changes

There are no automated tests. For changes to gameplay or rendering, open `index.html` in a browser and check:

1. The game starts from the overlay on each difficulty, and the best score persists after a reload.
2. Both weapons fire, and weapon and bomb pickups apply.
3. Reaching 18 stage kills (`KILLS_PER_STAGE`) triggers the boss. Its HP bar updates, and defeating it advances to the next stage and theme.
4. Pause (P / Esc), mute, and reduced-motion toggles work and persist.
5. Touch controls work at a narrow viewport (or with device emulation).

A headless browser (Playwright/Chromium) is an option for scripted smoke checks.

## Git

- Development branch for this work: `claude/gifted-tesla-pgt8xd`.
- Commit messages: short imperative summary; describe the gameplay or code area changed.
