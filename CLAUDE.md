# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

A small static project containing **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser as a single HTML5 canvas page.

- `index.html` (~1,670 lines): the entire game — markup, inline `<style>`, and one inline `<script>` (an IIFE with `'use strict'`). There are no external assets, modules, or build steps.
- `README.md`: a stub. Keep it accurate if you change how the project is run.

There is no `package.json`, bundler, linter, or test suite. Do not add tooling unless the user asks for it.

## Running and verifying

- Run: open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- Verification is manual: load the page, start a game, and exercise the change. For UI or gameplay changes, check desktop (keyboard/mouse) and touch layouts, since touch controls are shown only on touch-capable devices.
- Browser-based checks can use the pre-installed Playwright/Chromium described in the environment notes.

## Code layout inside `index.html`

The script is organized by `// ---------- Section ----------` comments. Keep new code in the matching section:

1. **DOM refs** — `document.getElementById(...)` lookups at the top of the IIFE.
2. **Storage keys** — `STORAGE_*` constants, all prefixed `skyfighter.`.
3. **Adaptive performance** — `quality` (0 full, 1 medium, 2 low) adjusted from a rolling frame-time average.
4. **Config tables** — `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six boss designs with HP multipliers).
5. **Audio** — lazily created via `ensureAudio()`; sound effects are built from `beep()` and `noiseBurst()`. `muted` persists to storage.
6. **HUD and feedback** — hearts, bombs, combo pops, stage banner, screen shake, hit/bomb flashes, `announce()` for screen-reader text (`#srLive`).
7. **Input** — keyboard (`keys[e.code]`), touch joystick and buttons, and mouse steering on the canvas.
8. **Game state** — `resetGame()`, `update(dt)`, spawning (`spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`), weapons (`fireWeapon`, `applyPowerUp`), bombs (`useBomb`), scoring and chain multiplier (`addScore`, `breakChain`).
9. **Bosses** — `BOSS_PATTERNS` (radial, aimed spread, columns, spiral, cross, homing, double ring), `updateBoss`, `killBoss`.
10. **Rendering** — `draw()`, `drawPlane`, `drawBossShip`, `drawClouds`. Drawing is canvas 2D only.
11. **Loop** — `loop(now)` drives `update` and `draw` via `requestAnimationFrame`. The start button and pause are wired at the bottom.

### Conventions

- Persisted values live in `localStorage` under the `skyfighter.*` prefix. Changing a key's meaning or format should be handled with care, since existing players have data stored under it.
- The canvas is a fixed logical size `BASE_W` x `BASE_H` (480 x 720), scaled by `resize()`. Coordinates in game logic use this logical space.
- Game balance lives in the config tables above; prefer changing those over hard-coding numbers in update/draw code.
- Respect `reducedMotion` (user toggle, defaults to `prefers-reduced-motion`) for any new screen shake, flashes, or animation.
- Keep the code dependency-free and in the single file unless the user asks for a split.

## Controls (keep the in-game hint in sync)

The hint text lives in `#controlsHint`. If you add or change controls, update it too.

- Keyboard: arrows/WASD move, Space fire, X or Shift bomb, P or Esc pause.
- Mouse: move to steer, click to fire.
- Touch: drag left zone to fly, FIRE and BOMB buttons on the right.

## Git and branches

- Development branch for this work: `claude/gifted-tesla-52mmbc`. Do not push to other branches without explicit permission.
- Commit only when asked, or when a task's instructions say to. Keep commit messages focused on the gameplay or UI change.
- Do not create pull requests unless the user asks for one.
