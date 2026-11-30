# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up built as a single-page HTML5 canvas game.

- `index.html` — the entire game: markup, CSS (`<style>`, roughly lines 10–361), and JavaScript (`<script>`, roughly lines 422–1669), wrapped in one IIFE.
- `README.md` — minimal placeholder; not a source of truth for the game.

There is no build step, package manager, bundler, framework, or test suite. Open `index.html` in a browser to run it.

## Working in this repo

- Keep the game as a **single self-contained file** unless the user asks for a split. Do not introduce npm, a bundler, or external runtime dependencies without asking.
- Make changes directly in `index.html`. Preserve the IIFE structure and `'use strict'`.
- Verify changes by loading the page in a browser (or the Playwright/Chromium setup noted in the environment). There are no automated tests to run, so state clearly in your summary when verification was manual or not performed.
- Keep edits minimal and scoped to the request; this file is large and dense, so prefer targeted edits over rewrites.

## Code structure (inside `index.html`)

The script is organized into these areas, roughly in order:

1. **DOM references and constants** — element lookups by ID, `STORAGE_*` keys, `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES`.
2. **Persistence** — best score, mute, difficulty, and reduced-motion preference are stored in `localStorage` under the `skyfighter.*` keys. Keep these keys stable; changing them resets players' saved values.
3. **Adaptive performance** — `trackPerf` adjusts a `quality` level (0–2) from frame-time averages.
4. **Audio** — Web Audio helpers (`ensureAudio`, `beep`, `noiseBurst`, `panFor`). Audio is created lazily on the first user gesture; keep it that way for autoplay policies.
5. **HUD and effects** — hearts/bombs rendering, flashes, combo pops, stage banner, screen shake.
6. **Layout and input** — `resize()` scales a `BASE_W` × `BASE_H` (480×720) logical canvas. Keyboard handlers, touch joystick, and fire/bomb buttons all feed the same game state.
7. **Game state** — `resetGame`, `update(dt)`, spawning (`spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`), weapons (`fireWeapon`), bombs (`useBomb`), power-ups (`applyPowerUp`), and scoring with the kill-chain multiplier (`addScore`, `breakChain`).
8. **Bosses** — `BOSS_PATTERNS` define bullet patterns; `updateBoss` / `killBoss` drive them.
9. **Lifecycle** — `loseLife`, `endGame`, `togglePause`.
10. **Rendering** — `draw()` plus `drawPlane`, `drawBossShip`, `drawClouds`. `loop(now)` runs `requestAnimationFrame` with `dt` clamped to 50 ms.

When adding a new enemy, boss, theme, or power-up, extend the corresponding table (`ENEMY_TYPES`, `BOSSES`, `THEMES`, `BOSS_PATTERNS`) rather than hard-coding special cases.

## Conventions

- Game time is driven by `dt` in seconds; scale all movement and timers by it.
- Respect the reduced-motion setting (`body.reduced-motion` class and `reducedMotion` flag) when adding screen shake or flashing effects.
- Accessibility: announce important state changes through `announce()` (the `srLive` live region), and keep new buttons keyboard- and touch-accessible.
- Match the existing style: two-space indentation, single quotes in JS, semicolons, `const`/`let`.

## Git

- Development branch: `claude/gifted-tesla-uuyy2r`. Commit and push there; do not push to other branches without explicit permission.
- Do not open pull requests unless the user asks.
