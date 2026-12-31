# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

**Sky Fighter** is a single-file, browser-based, Raiden-style vertical shoot-'em-up.

- `index.html` — the entire game: inline `<style>`, markup, and one IIFE `<script>` (no build step, no dependencies).
- `README.md` — minimal project title only.
- No package manager, test suite, linter, or build tooling exists yet.

To run it, open `index.html` in a browser (or serve the folder with any static server).

## Layout of `index.html`

1. `<head>`: meta tags, an inline SVG favicon, and the stylesheet (HUD, overlay, touch controls, vignette/flash effects, `reduced-motion` variants).
2. `<body>` markup: `#container` holding `#gameCanvas`, the HUD (`#score`, `#best`, `#mult`, `#weaponStat`, `#hearts`, `#bombs`), boss bar (`#bossBarWrap`), banners (`#comboPop`, `#stageBanner`), top buttons (`#muteBtn`, `#motionBtn`, `#pauseBtn`), touch controls (`#touchControls`, `#bombBtn`, `#fireBtn`), and the start/game-over `#overlay`.
3. Script (one IIFE with `'use strict'` — keep new globals out of `window`):
   - **Config constants:** `DIFFICULTIES` (easy / normal / hard: spawn rates, enemy speed, shot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES` (six sky palettes, one per stage), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses, cycled per stage), `BOSS_PATTERNS` (bullet patterns). Stage *n* uses boss `BOSSES[(n - 1) % 6]`.
   - **Persistence:** `localStorage` keys prefixed `skyfighter.` — `bestScore`, `muted`, `difficulty`, `reducedMotion`. Preserve these keys; changing them loses players' saved data.
   - **Audio:** WebAudio synthesis via `beep()` and `noiseBurst()`; no audio files. `ensureAudio()` runs on first user input.
   - **Rendering:** `draw()` on a canvas sized to a fixed logical resolution (`BASE_W = 480`, `BASE_H = 720`) scaled by `resize()`.
   - **Simulation:** `update(dt)` advances enemies, bullets, power-ups, collisions, and stage progression; `updateBoss(dt)` drives boss phases; `loop(now)` is the `requestAnimationFrame` driver.
   - **Input:** keyboard (`keys` map keyed by `KeyboardEvent.code`), mouse/pointer steering and firing via `canvasPointFromEvent`, and a virtual joystick + buttons for touch.

## Controls

| Action | Input |
| --- | --- |
| Move | Mouse / pointer drag, Arrow keys or WASD |
| Fire | Hold Space or click/hold the canvas |
| Smart bomb | X or Shift (also the BOMB button on touch) |
| Pause | P or Esc (also the pause button) |
| Mute / reduced motion | Top-right buttons |

Power-ups: `life`, `bomb`, and `weapon` (toggles between VULCAN and LASER, with a weapon level).

## Working conventions

- **Keep it a single file** unless the user asks to split it. Do not add a build step, bundler, or npm dependencies without approval.
- **Preserve the IIFE scope.** New helpers go inside it; do not leak globals.
- **Respect the fixed logical resolution** (480×720). Coordinates and sizes in `ENEMY_TYPES`, `BOSSES`, and draw functions assume it.
- **Keep accessibility hooks working:** `#srLive` announcements via `announce()`, the `reduced-motion` class, and `prefers-reduced-motion` detection.
- **Touch and desktop must both work.** Any new control needs a keyboard/mouse path and a touch path, and the touch layer is only enabled on touch devices.
- **Tune gameplay through the config constants** (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coding numbers in update/draw logic.
- **Performance:** the loop tracks frame time via `trackPerf(dt)`; avoid per-frame allocations in hot paths (`update`, `draw`).

## Verifying changes

There is no automated test suite. Verify by:

1. Opening `index.html` in a browser and playing through at least one stage and one boss on each difficulty you touched.
2. Checking the console for errors.
3. Testing both keyboard and touch controls when input code changes.
4. Testing with reduced motion on when effects (shake, flash, pulse) change.

If you add tests or tooling, document the commands here.

## Git

- Develop on the branch assigned to the session; do not push to other branches without permission.
- Commit messages are imperative and descriptive (for example, `Add Sky Fighter: Raiden-style vertical shoot-em-up game`).
