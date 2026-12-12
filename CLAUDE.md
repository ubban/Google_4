# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project containing **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser. The entire game lives in a single self-contained file:

- `index.html` (~1,670 lines): inline `<style>`, markup, and one inline `<script>` IIFE containing all game logic, rendering, audio, and input.
- `README.md`: placeholder (title only).

There is no build step, package manager, test suite, or bundler. Nothing is fetched from a CDN.

## Running and checking changes

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server` from the repo root) and visit it.
- There are no automated tests or linters configured. Verify gameplay changes by loading the page and playing; check the browser console for errors.
- For touch layouts, test at phone-sized viewports as well as desktop, since the canvas scales to the window.

## Architecture of `index.html`

Everything is inside one `(function () { 'use strict'; ... })()` block. Key areas, roughly in file order:

1. **DOM references**: `const xxxEl = document.getElementById(...)` for HUD, overlay, touch controls, and the boss bar. IDs in the markup must stay in sync with these lookups.
2. **Persistence**: `localStorage` keys prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Every read and write should tolerate storage being unavailable.
3. **Tuning tables**:
   - `DIFFICULTIES` (`easy` / `normal` / `hard`): spawn rates, enemy speed, enemy fire chance, starting lives and bombs, boss HP multiplier.
   - `KILLS_PER_STAGE` (18), `THEMES`, `ENEMY_TYPES`, `BOSSES`.
   - `BASE_W = 480`, `BASE_H = 720`: the logical play field. `resize()` scales the canvas to fit the window (capped at 1.6x).
4. **Adaptive quality**: `trackPerf` samples frame times and steps `quality` (0 full, 1 medium, 2 low) when frame rate drops.
5. **Audio**: a lazily created Web Audio context (`ensureAudio`) with helpers `beep`, `noiseBurst`, and a named `sfx` table. Audio is created only after a user gesture.
6. **Input**: keyboard (`keys[e.code]`), mouse/pointer on the canvas, and touch (virtual joystick in `moveZone`, `fireBtn`, `bombBtn`). Keyboard shortcuts: arrows/WASD to move, Space to fire, X or Shift to use a bomb, P or Escape to pause.
7. **Game state and loop**: `update(dt)` handles simulation (player, enemies, bullets, collisions, stage progression), `updateBoss(dt)` handles boss behavior, and `draw()` renders. The main loop is driven by `requestAnimationFrame(loop)`.
8. **Rendering helpers**: `drawPlane`, `drawBossShip`, `drawClouds`, and related canvas 2D routines.

## Conventions

- Keep the project as a single self-contained HTML file unless the user asks for a split. Do not add a build system, framework, or dependencies without an explicit request.
- Keep the code style of the existing script: 2-space indentation, single quotes, `const`/`let`, arrow functions for callbacks, and everything wrapped in the main IIFE (no new globals).
- Put new tuning values in the existing config tables rather than hard-coding magic numbers inside update logic.
- Preserve accessibility hooks: the `srLive` live region (`announce()`), the `reducedMotion` setting (which gates the hit and bomb flash effects, `flashHit` / `flashBomb`), and `aria-` attributes in the markup.
- Preserve mobile behavior: `touch-action: none`, the `viewport-fit=cover` meta, and safe-area insets in the HUD CSS.
- Time-based updates use the `dt` passed into `update`; do not tie movement to frame count.

## Git

- Development branch for this work: `claude/gifted-tesla-iojmpn`. Push there with `git push -u origin <branch>`.
- Do not open pull requests unless explicitly asked.
- Commit messages should be short, imperative, and describe the change (for example, "Add Sky Fighter: Raiden-style vertical shoot-em-up game").
