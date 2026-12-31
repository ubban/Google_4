# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is **Sky Fighter**, a single-file, browser-based vertical shoot-'em-up (Raiden-style) built on the HTML5 Canvas 2D API. There is no build step, no package manager, and no external dependencies.

| File | Purpose |
| --- | --- |
| `index.html` | The entire game: markup (`<body>`), CSS (`<style>`, ~lines 10–362), and game logic (one inline `<script>` IIFE, ~lines 422–1667). |
| `README.md` | Minimal project readme. |

## Running and testing

- Open `index.html` directly in a browser, or serve the folder with any static server (for example `python3 -m http.server`).
- There is no test suite, linter, or build. Verify changes by playing the game in a browser, ideally at both desktop and mobile viewport sizes.

## Architecture (inside `index.html`)

The script is wrapped in an IIFE with `'use strict'`. Everything lives in a single closure; nothing is exported to `window`.

1. **DOM references**: `const` lookups by element id at the top of the script. If you add a UI element, add its lookup here.
2. **Persistence**: `localStorage` keys prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`).
3. **Adaptive quality**: `trackPerf(dt)` watches a 45-frame rolling average and steps `quality` between 0 (full), 1 (medium), and 2 (low) to reduce effects when frames are slow.
4. **Tuning tables**:
   - `DIFFICULTIES` (easy / normal / hard): spawn rates, enemy speed, enemy fire chance, starting lives and bombs, boss HP multiplier.
   - `THEMES`: six sky palettes that cycle with stage number.
   - `ENEMY_TYPES`: `grunt`, `interceptor` (weaving), `tank` (4 HP, minimum stage 2).
   - `BOSSES`: six bosses (VANGUARD → TITAN), each with colors and an `hpMul`. `BOSS_PATTERNS` holds their bullet patterns.
   - `KILLS_PER_STAGE = 18`.
5. **Audio**: synthesized with the Web Audio API (`beep`, `noiseBurst`, `sfx.*`). Audio is created lazily by `ensureAudio()`, which must run after a user gesture. `muted` gates all output.
6. **Game loop**: `loop(now)` → `update(dt)` → `draw()`. `togglePause()` and `endGame()` control state. `resetGame()` reinitialises all state for a new run.
7. **Input**: keyboard (`keys[e.code]`), mouse (steer and hold-to-fire on the canvas), and touch (joystick on the left `moveZone`, FIRE and BOMB buttons). `canvasPointFromEvent` maps screen coordinates to the logical canvas.
8. **Rendering**: fixed logical resolution `BASE_W = 480`, `BASE_H = 720`, scaled to fit by `resize()`. Drawing helpers: `drawPlane`, `drawBossShip`, `drawClouds`.
9. **Weapons and power-ups**: two weapon types, `vulcan` and `laser`, each with levels 1–3 (`fireWeapon`). Power-ups (`applyPowerUp`) are `life`, `bomb`, and `weapon` (upgrades level, then toggles weapon type). `maybeSpawnPowerUp` controls drops.
10. **Accessibility**: `announce()` writes to the `#srLive` ARIA live region. A reduced-motion toggle (`reducedMotion`, also honours `prefers-reduced-motion`) suppresses screen shake and flashes.

## Controls (for reference when testing)

- Keyboard: arrows / WASD move, Space fire, X or Shift bomb, P or Esc pause.
- Mouse: move to steer, hold click to fire.
- Touch: drag left zone to fly, tap FIRE, tap BOMB.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Do not introduce a build step or frameworks without discussion.
- Keep the existing style: 2-space indentation, `const`/`let`, arrow functions for callbacks, section comments written as `// ---------- Name ----------`.
- Put new tuning values in the existing config tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coding them in logic.
- Any new `localStorage` key must use the `skyfighter.` prefix and be declared alongside the other `STORAGE_*` constants.
- Keep the game playable with keyboard, mouse, and touch. New controls need matching touch and keyboard paths.
- Respect the reduced-motion setting for any new screen shake, flash, or pulsing effect.

## Git

- Development branch for this work: `claude/gifted-tesla-pi6tju`.
- Commit messages in this repo use a short imperative subject line (for example, "Add Sky Fighter: ...").
