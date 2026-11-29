# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

A single-page browser game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up rendered on a `<canvas>`. The whole game lives in one file, `index.html` (~1,670 lines: inline `<style>`, markup, and one inline `<script>` IIFE). `README.md` is a stub.

There is no build step, no package manifest, no bundler, no framework, and no test suite. Nothing needs to be installed.

## Running it

Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server` and visit `http://localhost:8000`). Verify changes by playing them in a browser; there are no automated checks to run.

## Layout of `index.html`

- **Markup and CSS (lines ~1–420):** HUD (score, best, multiplier, weapon, hearts, bombs, boss bar), start/pause/game-over overlay, touch controls (joystick + fire/bomb buttons), mute/motion/pause buttons, a hidden `aria-live` region for screen readers.
- **Script (starts ~line 422):** everything is inside `(function () { 'use strict'; ... })()`, so nothing is global. Main sections, in file order:
  - DOM lookups and `STORAGE_*` keys (`localStorage` keys are prefixed `skyfighter.`).
  - Tuning tables: `DIFFICULTIES` (easy/normal/hard), `KILLS_PER_STAGE`, `THEMES` (background palettes per stage), `ENEMY_TYPES` (grunt/interceptor/tank), `BOSSES` (six bosses), `BOSS_PATTERNS` (bullet-pattern generators).
  - Audio: a WebAudio synth (`ensureAudio`, `beep`, `noiseBurst`, `sfx.*`). No audio files.
  - Input: keyboard (`keys[e.code]`), virtual joystick, touch and mouse handlers.
  - Game state and logic: `resetGame`, `update(dt)`, `spawnEnemy`, `spawnBoss`, `updateBoss`, `killBoss`, `applyPowerUp`, `useBomb`, `fireWeapon`, `loseLife`, `endGame`, `togglePause`.
  - Rendering: `draw()` plus `drawPlane`, `drawBossShip`, `drawClouds`, and HUD helpers (`renderHearts`, `renderBombs`, `showStageBanner`, `screenShake`).
  - Main loop: `loop(now)` runs `trackPerf`, then `update(dt)` and `draw()` while running and not paused. `dt` is clamped to 50 ms.

## Conventions

- **Keep it a single file.** Add CSS to the `<style>` block and JS to the existing IIFE. Don't split out modules, add a bundler, or add dependencies unless the user asks.
- **Use vanilla JS and the Canvas 2D API.** Match the existing style: `const`/`let`, arrow functions, 2-space indent, single quotes, and `function` declarations for game helpers.
- **Tune through the constant tables** (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coding magic numbers in logic.
- **Fixed logical resolution.** The canvas is `BASE_W × BASE_H` = 480 × 720, scaled by `resize()`. Coordinates in game logic use this space, and pointer input is converted with `canvasPointFromEvent`.
- **Performance is adaptive.** `trackPerf` drops a `quality` level (0 full, 1 medium, 2 low) when frames are slow. Keep new per-frame effects cheap, and check that they respect `quality` and `reducedMotion`.
- **Accessibility:** respect `prefers-reduced-motion` (the `reducedMotion` flag and `body.reduced-motion` class). Announce important state changes through `announce()`, and keep touch targets usable.
- **Persistence:** only `localStorage`, under the `skyfighter.*` keys. Wrap reads and writes so the game still works if storage is unavailable (private browsing, blocked storage).

## Gotchas

- The `<script>` is at the end of `<body>` and attaches listeners to elements that must exist, so keep the script after the markup it references. Element IDs are load-bearing; renaming one breaks `getElementById` lookups at the top of the script.
- Audio must start from a user gesture. Call `ensureAudio()` from the start/fire/bomb handlers, not on load.
- `update` and `draw` are called only while `running && !paused`. Pause and game-over states rely on those flags, so set them deliberately when adding new states.
- `README.md` contains a stray timestamp line instead of a description. Leave it alone unless the user asks to fix it.

## Git

- Development branch: `claude/gifted-tesla-msfl2j`. Commit and push there.
- Don't open a pull request unless the user asks for one.
