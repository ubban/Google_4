# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser. The whole game is one self-contained file:

- `index.html` (~1,670 lines): markup, inline CSS (`<style>`, ~lines 10–362), canvas element, and one inline `<script>` (~lines 422–1668) wrapped in an IIFE with `'use strict'`.
- `README.md`: placeholder title only.

There is no build step, no package manager, no bundler, and no test suite. Nothing needs to be installed. To run the game, open `index.html` in a browser (or serve the directory with any static file server).

## Commands

None are defined. There is no `package.json`, Makefile, lint config, or test runner. Do not invent commands; if tooling is added later, update this section.

## Architecture of `index.html`

- **Rendering**: a single `<canvas id="gameCanvas">` drawn with the 2D context. The logical play field is `BASE_W = 480` × `BASE_H = 720`; `resize()` scales it to the viewport.
- **Game loop**: one `requestAnimationFrame` loop (`loop(now)`) calls `trackPerf(dt)`, then `update(dt)` and `draw()` while the game is running and not paused. `dt` is clamped to 50 ms.
- **Adaptive quality**: `trackPerf` watches a rolling 45-frame average and steps a `quality` level (0 full, 1 medium, 2 low) down when frames are slow and back up when they are fast.
- **Config tables** (near the top of the script): `DIFFICULTIES` (easy/normal/hard), `THEMES` (stage backgrounds, cycled per stage), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses), `BOSS_PATTERNS` (bullet patterns), and `KILLS_PER_STAGE`. Balance changes usually belong in these tables rather than in the logic.
- **Audio**: Web Audio synthesis only (`beep`, `noiseBurst`, the `sfx` object). No audio files. `ensureAudio()` must run from a user gesture before sound plays.
- **Input**: keyboard (`keys` map on `keydown`/`keyup`), mouse on the canvas, and touch controls (`#touchControls`, joystick, fire and bomb buttons) for mobile.
- **Persistence**: `localStorage` keys under the `skyfighter.*` prefix (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Reduced motion defaults to the `prefers-reduced-motion` media query until the user toggles it.
- **Accessibility**: a visually hidden `aria-live` region (`#srLive`) is updated through `announce()`. Keep new player-facing status messages going through `announce()`.
- **Overlay and HUD**: menu and game-over overlay (`#overlay`), HUD elements referenced by ID near the top of the script. Element IDs are looked up once with `getElementById`, so renaming an ID in the markup requires updating the script.

## Conventions

- Keep the game as a single file unless the user asks for a split. Do not add a framework or build step without being asked.
- Stay in the existing style: `const`/`let`, plain functions, 2-space indentation, single quotes in JS, and `// ---------- Section ----------` comment banners.
- Put new tunable numbers in the config tables, not scattered through the update logic.
- Keep the code inside the IIFE. Do not add new globals.
- Preserve the mobile layout and touch handling when changing HUD or controls. The viewport meta disables user scaling on purpose.
- Respect `reducedMotion` and `quality` when adding screen shake, particles, or flashes.

## Working in this repo

- Before editing, read the relevant section of `index.html` rather than guessing at line numbers, since the file changes over time.
- Verify changes by opening the game in a browser (or with the Playwright setup in the cloud environment) and playing through the affected path. There are no automated tests to run.
- Known gap: the `localStorage` reads and writes are not wrapped in `try`/`catch`. In browsers with storage blocked, the game will throw on startup. If you touch persistence, wrap these calls.
- Commit messages should be short and imperative, matching the existing history (e.g. "Add Sky Fighter: ...").
