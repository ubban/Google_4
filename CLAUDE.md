# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small static web project. Its only real content is **Sky Fighter**, a
Raiden-style vertical shoot-em-up built as a single self-contained HTML5 canvas page.

| File        | Purpose                                                        |
|-------------|----------------------------------------------------------------|
| `index.html`| The entire game: markup, CSS (`<style>`, ~lines 10–362), and JavaScript (`<script>`, ~lines 422–1669) |
| `README.md` | Minimal project readme (title only)                            |

There is no build system, no package manager, no bundler, no test suite, and no
server-side code. Do not introduce any of these unless the user asks for them.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server
(for example `python3 -m http.server` from the repo root) and visit `http://localhost:8000/`.

## Code layout inside `index.html`

The script is one IIFE (`(function () { 'use strict'; ... })();`). Within it, the major
sections are, in order:

1. **DOM references** – `document.getElementById(...)` lookups for the HUD, overlay, and touch controls.
2. **Storage keys** – `skyfighter.*` keys in `localStorage` (best score, mute, difficulty, reduced motion).
3. **Adaptive performance** – `trackPerf()` samples frame times and steps a `quality` level (0–2) to shed visual work on slow devices.
4. **Tunable data tables** – `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES`.
5. **Audio** – a Web Audio synth (`ensureAudio`, `beep`, `noiseBurst`, named SFX). No audio files.
6. **UI helpers** – hearts/bombs rendering, flashes, combo pop, stage banner, screen shake, `announce()` for screen readers.
7. **Input** – keyboard (`keys[e.code]`), mouse/pointer (`canvasPointFromEvent`), and touch joystick + fire/bomb buttons.
8. **Game state and logic** – `resetGame`, `spawnEnemy`, `spawnBoss`, `update(dt)`, power-ups, `useBomb`, `fireWeapon`.
9. **Boss patterns** – `BOSS_PATTERNS` and the `fire*` helpers they call; `updateBoss`, `killBoss`.
10. **Rendering** – `draw()` and the `draw*` helpers (`drawPlane`, `drawBossShip`, `drawClouds`).
11. **Main loop** – `loop(now)` uses `requestAnimationFrame`; `dt` is clamped to 50 ms.

### Controls (for reference when changing input code)

- Move: arrow keys or `WASD`; `Space` (held) fires.
- Bomb: `X` or either `Shift`.
- Pause: `P` or `Escape`.
- Touch: on-screen joystick (`moveZone`), `fireBtn`, `bombBtn`.

## Conventions

- **Keep it a single file.** New game code goes into the existing `<script>` IIFE unless the
  user asks to split it out. Don't add external dependencies or CDN links.
- **Match the existing style:** 2-space indentation, single quotes in JS, `const`/`let`
  (no `var`), arrow functions for callbacks, and `'use strict'` stays on.
- **Tuning values live in the data tables** (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`,
  `THEMES`). Prefer changing those over hard-coding numbers in logic.
- **Persist player settings only through the existing `skyfighter.*` `localStorage` keys**, and
  always keep the game working if storage is unavailable or throws.
- **Respect accessibility hooks:** reduced-motion mode (`reducedMotion`, also applied as
  `body.reduced-motion`) dampens `screenShake()` and hides flashy overlays via CSS; screen-reader
  announcements go through `announce()`.
- **Mobile must keep working:** the viewport is locked (`user-scalable=no`) and touch controls
  appear only on touch devices (`isTouchDevice`). Test layout changes at phone width.
- Canvas logical size is `BASE_W × BASE_H` (480 × 720), scaled by `resize()`. Draw in logical
  coordinates, not CSS pixels.

## Working in this repo

- The working branch for Claude-driven changes is `claude/gifted-tesla-k8butl`. Commit and push
  there; do not push to `main` without explicit permission.
- Do not open pull requests unless the user asks for one.
- Verify gameplay changes in a real browser (open the page or use a headless Chromium with
  Playwright), not only by reading the code, since the game is entirely client-side.
- Keep this file current: when the structure, controls, or conventions change, update the
  relevant section here in the same commit.
