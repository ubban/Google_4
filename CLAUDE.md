# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Overview

This repo is a single-file browser game, **Sky Fighter** — a Raiden-style vertical shoot-'em-up.

- `index.html` (~1,670 lines) — the entire game: inline CSS (`<style>`, ~lines 10–360), HTML markup (`<body>`, ~361–421), and one inline IIFE `<script>` (~422–1668) containing all game logic, rendering, audio, and input.
- `README.md` — a one-line placeholder. Keep it minimal unless asked to expand it.

There is **no** build step, package manager, bundler, framework, or test suite. Do not add `package.json`, a build pipeline, or test tooling unless the user asks.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- Verification is manual: play the game in a browser and check the behavior you changed. There are no automated tests to run.
- The game uses `requestAnimationFrame` and a `<canvas>` with a fixed logical size (`BASE_W = 480`, `BASE_H = 720`, scaled in `resize()`).

## Code layout (inside the `<script>` IIFE)

Sections appear roughly in this order; search for the function or comment name rather than relying on line numbers, which will drift:

- **Element refs and storage keys** — DOM lookups at the top; `STORAGE_*` constants (`skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`).
- **Adaptive performance** — `trackPerf()` steps a `quality` level (0 full / 1 medium / 2 low) based on a 45-frame average frame time.
- **Config tables** — `DIFFICULTIES` (easy/normal/hard: spawn rates, enemy speed, shoot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES` (six stage palettes, cycled per stage), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses, each with a `hpMul`), and `BOSS_PATTERNS` (bullet patterns).
- **Audio** — `ensureAudio()`, `beep()`, `noiseBurst()`, and `EXPLODE_SFX`. Audio is created lazily on the first user gesture; respect the `muted` flag.
- **HUD and feedback** — `renderHearts()`, `renderBombs()`, `flashHit()`, `flashBomb()`, `showComboPop()`, `showStageBanner()`, `screenShake()`, and `announce()` (screen-reader live region).
- **Input** — keyboard (`keydown`/`keyup` on `window`), a touch joystick (`joystickStart/Move/End`), fire and bomb touch buttons, and mouse/touch on the canvas via `canvasPointFromEvent()`.
- **Game state** — `resetGame()`, `update(dt)` (the main simulation step), `spawnEnemy()`, `spawnBoss()`, `maybeSpawnPowerUp()`, `applyPowerUp()`, `fireWeapon()`, `useBomb()`, `addScore()` and the combo chain (`breakChain()`), `loseLife()`, `endGame()`, `togglePause()`.
- **Bosses** — `updateBoss()`, `killBoss()`, and the `fire*` pattern helpers used by `BOSS_PATTERNS`.
- **Rendering** — `drawPlane()`, `drawBossShip()`, `drawClouds()`, and `draw()`.
- **Main loop** — `loop(now)` clamps `dt` to 0.05s, then calls `trackPerf`, `update`, and `draw` while running and not paused. The loop is started by a single `requestAnimationFrame(loop)` at the bottom of the IIFE.

## Controls (for reference when testing)

- Move: Arrow keys or WASD. Fire: Space (hold). Bomb: X or Shift. Pause: P or Escape.
- Touch: on-screen joystick, fire button, bomb button.

## Persistence

Settings and the best score live in `localStorage` under the `skyfighter.*` keys above. Reads and writes are not wrapped in try/catch today; if you add new storage access, guard it, since storage can be unavailable in private windows or with blocked site data.

## Conventions

- Keep the game in a single self-contained `index.html` unless the user asks for a restructure. Keep the IIFE and `'use strict'`.
- Use `const`/`let` and arrow functions, matching the surrounding style. Keep the 2-space indentation.
- Tune gameplay through the existing config tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coding magic numbers in the update loop.
- Preserve accessibility hooks when changing UI: the `srLive` announcements, `aria` attributes, and the `reduced-motion` class / `reducedMotion` flag that gates screen shake and similar effects.
- Make performance-sensitive changes with the `quality` level in mind, so the adaptive scaling keeps working.
- Keep changes focused. Do not reformat unrelated code.

## Git

- Develop on the branch designated for this session (currently `claude/gifted-tesla-0so0it`). Do not push to other branches without explicit permission.
- Do not open pull requests unless the user asks for one.
