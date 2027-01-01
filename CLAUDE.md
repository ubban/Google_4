# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is a small static web game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up. It is a single self-contained file:

- `index.html` (~1,670 lines) — all markup, CSS (`<style>`, ~lines 10–362), and JavaScript (`<script>`, ~lines 422–1668) in one page.
- `README.md` — a one-line placeholder.

There is no build step, no package manager, no bundler, no tests, and no external dependencies. Open `index.html` in a browser to run it.

## Running and verifying

- Run: open `index.html` directly, or serve the folder with any static server (e.g. `python3 -m http.server`).
- There is no automated test suite or linter configured. Verify changes by loading the page in a browser and playing through the affected behavior (start, shoot, bomb, pause, difficulty switch, game over, stage transition, boss fight).
- Test on a narrow/touch viewport as well as desktop, since touch controls and the `resize()` logic are part of the game.

## Code layout inside `index.html`

The script is one IIFE (`'use strict'`) and is organized by section comments:

- **DOM references** — `const xEl = document.getElementById(...)` at the top of the IIFE. Add new element lookups here.
- **Storage keys** — `STORAGE_*` constants (`skyfighter.bestScore`, `.muted`, `.difficulty`, `.reducedMotion`). Persisted via `localStorage`.
- **Adaptive performance** — `trackPerf()` steps a `quality` level (0–2) based on average frame time.
- **Tuning data** — `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES`, and `BOSS_PATTERNS`. Prefer changing balance through these tables rather than hard-coded numbers in logic.
- **Audio** — a Web Audio implementation (`ensureAudio`, `beep`, `noiseBurst`, and an `sfx` object). Audio is created lazily on first user gesture; respect the `muted` flag.
- **Input** — keyboard (`keys[e.code]`), a virtual joystick and fire/bomb buttons for touch, and mouse on the canvas (`canvasPointFromEvent`).
- **Game state and flow** — `resetGame()`, `update(dt)`, `loseLife()`, `endGame()`, `togglePause()`, `useBomb()`, `fireWeapon()`, and `applyPowerUp()`.
- **Enemies and bosses** — `spawnEnemy()`, `spawnBoss()`, `updateBoss()`, `killBoss()`, and the pattern functions (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`).
- **Rendering** — `draw()` and helpers (`drawPlane`, `drawBossShip`, `drawClouds`). Rendering is plain Canvas 2D on `#gameCanvas`.
- **Main loop** — `loop(now)` clamps `dt` to 0.05s and runs `update` + `draw` only while running and not paused.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Do not introduce a build system or frameworks without being asked.
- Stay in the existing style: `const`/`let`, arrow callbacks, 2-space indentation, single quotes in JS.
- Game logic uses `dt` (seconds) for motion so speed is frame-rate independent; keep new movement consistent with that.
- Respect accessibility settings: when adding screen shake, flashes, or pulses, gate them on `reducedMotion`. Announce important state changes via `announce()` for screen readers.
- Persist new user settings under the `skyfighter.` key prefix.
- The canvas uses a fixed logical size (`BASE_W` = 480, `BASE_H` = 720) scaled by `resize()`. Coordinates in game logic should stay in that logical space.

## Git

- Develop on the branch specified by the session (currently `claude/gifted-tesla-zmj7o0`). Do not push to other branches without explicit permission.
- Do not open pull requests unless the user asks for one.
- Keep commits focused; write messages that describe the gameplay or code change.
