# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small, dependency-free browser game called **Sky Fighter**, a Raiden-style vertical shoot-'em-up. The entire game is one self-contained file:

- `index.html` (~1,670 lines): inline `<style>`, markup, and one inline `<script>` IIFE. Renders to a `<canvas id="gameCanvas">` using the 2D context.
- `README.md`: placeholder only.

There is no build step, package manager, bundler, test suite, or linter. Open `index.html` in a browser to play.

## Running and verifying

- Run: open `index.html` directly, or serve the directory with any static server (e.g. `python3 -m http.server`).
- Test: none exists. Verify changes by playing the game in a browser and checking the console for errors.
- There are no dependencies to install. Do not add a build system or external libraries unless asked.

## Architecture (inside `index.html`)

The script is wrapped in `(function () { 'use strict'; ... })()`, so nothing is exposed on `window`. Keep new code inside that wrapper.

Main sections, in source order:

1. **DOM references**: `const xxxEl = document.getElementById(...)` for the HUD, overlay, and touch controls.
2. **Persistence keys**: `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion` (all in `localStorage`).
3. **Adaptive quality**: `trackPerf(dt)` samples the last 45 frame times and steps `quality` (0 full, 1 medium, 2 low) to hold frame rate.
4. **Config tables**:
   - `DIFFICULTIES` (easy / normal / hard): spawn rates, enemy speed, shoot chance, lives, bombs, boss HP multiplier.
   - `THEMES`: six sky palettes, cycled per stage.
   - `ENEMY_TYPES`: `grunt`, `interceptor` (weaving), `tank` (4 HP, unlocks at stage 2).
   - `BOSSES`: six bosses (VANGUARD through TITAN), each with colors and an HP multiplier.
   - `KILLS_PER_STAGE = 18`.
5. **Audio**: Web Audio helpers (`ensureAudio`, `beep`, `noiseBurst`, `panFor`). Audio starts lazily on the first user gesture. `EXPLODE_SFX` maps enemy types to sound effects.
6. **UI helpers**: hearts/bombs rendering, flashes, combo pop, stage banner, screen shake, mute and motion toggles, `announce()` for screen readers via `srLive`.
7. **Layout**: `BASE_W = 480`, `BASE_H = 720`. `resize()` scales the canvas to fit the viewport.
8. **Input**:
   - Keyboard: arrows or WASD to move, Space or hold-to-fire via the fire button to shoot, `X` / Shift to bomb, `P` / Escape to pause.
   - Touch: a virtual joystick (`moveZone`), fire and bomb buttons.
   - Pointer: mouse-down on the fire button fires.
9. **Game state and loop**: `resetGame()`, `update(dt)`, `draw()`, `loop(now)`. `dt` is clamped to 50 ms. `update` runs only when `running && !paused`.
10. **Entities and combat**: `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `applyPowerUp`, `fireWeapon`, `useBomb`, `addScore`/`breakChain` (combo multiplier), `loseLife`, `endGame`, `killBoss`.
11. **Boss patterns**: `BOSS_PATTERNS` is an array of bullet-pattern functions (radial, aimed spread, columns, spiral, cross, homing, double ring). `updateBoss` picks among them.
12. **Rendering**: `drawPlane`, `drawBossShip`, `drawClouds`, `draw()`. Canvas draws only; HUD is DOM.

## Conventions

- **Single file**: keep CSS, HTML, and JS in `index.html` unless the user asks for a split.
- **Style**: 2-space indent, single quotes, `const`/`let`, arrow functions for callbacks, and section headers as `// ---------- Name ----------`.
- **Accessibility**: respect reduced motion. The `reduced-motion` body class (set from `prefers-reduced-motion` or the in-game toggle) hides the vignette, flash, combo, stage-banner and overlay animations, and `screenShake` scales magnitude down to 15% and caps duration at 0.1s. Announce important state changes through `announce()`.
- **Persistence**: read and write `localStorage` only through the `STORAGE_*` constants. Wrap new storage access so the game still works if storage is unavailable.
- **Pause**: anything that should freeze must run inside the `running && !paused` guard in `loop`.
- **Balance changes**: tune values in the config tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`) rather than hard-coding numbers in logic.
- **Performance**: the canvas is redrawn every frame. Avoid per-frame allocations in hot paths, and respect the `quality` level when adding effects.

## Git

- Development branch for this session: `claude/gifted-tesla-nhvf6w`. Push with `git push -u origin <branch>`.
- Do not open pull requests unless explicitly asked.
