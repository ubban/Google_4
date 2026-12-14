# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Overview

This repo is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser on a `<canvas>`.

- `index.html` — the whole game: markup, CSS (`<style>`, ~lines 10–359), and JavaScript (`<script>`, ~lines 422–1667). There are no external dependencies, assets, or build steps.
- `README.md` — a placeholder stub. Keep it minimal unless the user asks for more.

## Running and testing

- No build, bundler, package manager, linter, or test suite exists. Do not add one unless asked.
- To run: open `index.html` directly in a browser, or serve the folder with any static server (e.g. `python3 -m http.server`).
- Verify changes by playing the game in a browser. Check at least: the start overlay, a full run, pause/resume, and game over with the best score updating.
- Mobile layout: check the touch controls (joystick, FIRE, BOMB) when touching layout or input code.

## Code structure (`index.html`)

The script is one IIFE (`'use strict'`). Everything lives inside it; nothing is exported or attached to `window`.

- **DOM references** (top of script): every element is looked up once by id. If you add HUD or overlay elements, add the lookup next to the others and keep the matching markup in the HTML section.
- **Persistence** (`STORAGE_*` keys, prefixed `skyfighter.`): best score, mute, difficulty, and reduced-motion. All use `localStorage`. Reduced motion defaults to the `prefers-reduced-motion` media query until the user sets it.
- **Tuning data**: `DIFFICULTIES` (spawn rates, enemy speed and fire chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (sky gradient per stage, cycled), `ENEMY_TYPES` (grunt, interceptor, tank; `minStage` gates them), and `BOSSES` (six bosses, cycled; `hpMul` scales HP). Change balance here before touching logic.
- **Adaptive quality**: `trackPerf` watches the last 45 frame times and steps a `quality` level (0–2) up when average frame time is slow and back down when it is fast.
- **Audio**: `ensureAudio` creates the `AudioContext` on the first user gesture (the Start button). `beep` and `noiseBurst` synthesize all sound effects. There are no audio files. `muted` silences output.
- **Input**: keyboard (arrows/WASD move, Space fire, X or Shift bomb, P/Esc pause), mouse (move to steer, click to fire), and touch (`joystickStart`/`joystickMove`/`joystickEnd`, FIRE and BOMB buttons). Input state is held in `keys`, `mouseActive`/`mouseTarget`, `joyActive`/`joyVec`, and `firing`.
- **Game state**: `resetGame()` builds the initial `player`, score, stage, lives, and bombs. `update(dt)` runs the simulation each frame: movement, firing, enemy and boss spawning, collisions, power-ups, and stage progression. `draw()` renders the frame. `loop(now)` is the `requestAnimationFrame` driver. `dt` is clamped to 0.05 s.
- **Weapons and power-ups**: `fireWeapon()` and `applyPowerUp()` handle weapon types and levels. The HUD shows the current weapon name and level.
- **Boss patterns**: `BOSS_PATTERNS` is an array of bullet-pattern functions (radial, aimed spread, columns, spiral, cross, homing, double ring). `updateBoss` chooses and times them. `killBoss` and `endGame` handle the outcomes.
- **Overlay and flow**: `endGame`, `togglePause`, and the Start button handler control the overlay card, the stats row, and the "New Best" banner.
- **Accessibility**: `announce()` writes to the `#srLive` live region. Keep it in sync when adding important state changes.

## Conventions

- Keep the project as one self-contained `index.html` unless the user asks for a split. Do not add dependencies, CDNs, or a build step without asking.
- Follow the existing style: `const`/`let`, arrow functions for callbacks, two-space indentation, section comments like `// ---------- Name ----------`.
- Keep game balance in the data tables near the top of the script, not hard-coded in logic.
- Use `dt`-scaled movement and timers, not per-frame counts, so the game runs at the same speed at any frame rate.
- `localStorage` calls (around lines 517–522, 537, 737, 743, 1477) are not currently wrapped in try/catch, so the game throws if storage is blocked. Wrap new and existing accesses in try/catch so the game still runs without storage.
- Do not leave debug output or `console.log` calls in committed code.

## Git

- Develop on `claude/gifted-tesla-tzy7vq`. Commit and push there. Do not push to other branches without explicit permission.
- Do not open a pull request unless the user asks for one.
