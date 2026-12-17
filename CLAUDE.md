# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up built as a
single-file HTML5 canvas game.

- `index.html` (~1,670 lines): all markup, CSS, and JavaScript. No build step, no
  dependencies, no package manager.
- `README.md`: minimal placeholder.

To run it, open `index.html` in a browser, or serve the directory with any static
file server.

## Architecture of `index.html`

The file has three parts: a `<style>` block, the DOM markup (HUD, overlay, touch
controls, `<canvas id="gameCanvas">`), and one IIFE-wrapped `<script>` (`'use strict'`).

Key sections of the script, in order:

1. **DOM refs and storage keys**: `STORAGE_*` constants under the `skyfighter.*`
   namespace in `localStorage` (best score, mute, difficulty, reduced motion).
2. **Adaptive performance**: `trackPerf` samples frame times and steps `quality`
   (0 full / 1 medium / 2 low) to reduce effects when frame rate drops.
3. **Tuning data**: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky
   palettes), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES`.
4. **Audio**: a lazily created `AudioContext` (`ensureAudio`), with `beep` and
   `noiseBurst` helpers. Audio stays silent when `muted` is set.
5. **HUD and effects**: hearts, bombs, combo pop, stage banner, screen shake, flash.
6. **Input**: keyboard (`keys[e.code]`), mouse, touch joystick, fire and bomb buttons,
   and pointer handling on the canvas.
7. **Game state and logic**: `resetGame`, `update(dt)`, weapons (`fireWeapon`,
   Vulcan and Laser at 3 levels), power-ups (`applyPowerUp`: life, bomb, weapon),
   bombs (`useBomb`, which clears the screen and damages bosses), and the kill-chain
   score multiplier (`addScore`, `breakChain`).
8. **Bosses**: `BOSS_PATTERNS` (radial, aimed spread, columns, spiral, cross,
   seeded homing, double ring), `updateBoss`, `killBoss`.
9. **Rendering**: `draw()` with `drawPlane`, `drawBossShip`, and parallax
   `drawClouds`. All drawing is done with canvas 2D primitives.
10. **Loop**: `loop(now)` runs `requestAnimationFrame`, with `dt` clamped and
    pause handled by `togglePause`.

Game flow: difficulty select, then stages made of waves of enemies (`spawnEnemy`).
Each stage ends with a boss fight after `KILLS_PER_STAGE` kills. The player has
limited lives (hearts) and bombs, which depend on the difficulty setting.

## Controls

| Action        | Keyboard                    | Touch / mouse               |
|---------------|-----------------------------|-----------------------------|
| Move          | Arrow keys / WASD (via `keys`) | Joystick (left zone) / mouse on canvas |
| Fire          | Space (held)                | Fire button (held)          |
| Bomb          | X or Shift                  | Bomb button                 |
| Pause         | P or Escape                 | Pause button                |

Space's default is prevented to avoid page scrolling.

## Conventions

- **Keep it a single file** unless there is a clear reason to split it. Edit the
  existing `<style>`, markup, and `<script>` blocks in place.
- **Preserve the IIFE and `'use strict'`.** Game state lives in closure-scoped `let`
  variables. Do not add globals.
- **Tune gameplay through the data tables** (`DIFFICULTIES`, `ENEMY_TYPES`,
  `BOSSES`, `THEMES`, `BOSS_PATTERNS`) rather than hard-coding numbers in logic.
- **Use `dt`-based movement** in `update`, so speed is frame-rate independent.
- **Respect the accessibility hooks.** Reduced motion (`reduced-motion` body class,
  `reducedMotion` flag) should suppress screen shake and similar effects. Announce
  important state changes through `announce()` into the `srLive` region.
- **Wrap `localStorage` access.** Reads and writes can fail in private windows or
  when storage is blocked. Keep the game playable without persistence.
- **Keep the UI responsive.** The layout must work at phone width, and touch
  controls must stay usable alongside the canvas.
- **Commit style:** short imperative subject line. Recent history uses descriptive
  bodies for feature commits.

## Working on this repo

- There are no tests, linters, or build commands configured. Verify changes by
  loading `index.html` in a browser and playing through the affected path (for
  example, a boss fight, a power-up, or a pause/resume cycle).
- When changing behavior, check the three difficulty levels, since they share the
  same code paths and differ only in tuning values.
- Git development branch for this work: `claude/gifted-tesla-4ogc01`. Do not push
  to other branches without explicit permission.
