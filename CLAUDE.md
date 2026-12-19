# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up, implemented as a single self-contained file:

- `index.html` (~1,670 lines): all markup, CSS (inline `<style>`), and JavaScript (inline `<script>`). No build step, no bundler, no dependencies, no external assets.
- `README.md`: a one-line title. Keep it accurate if the project description changes.

There is no package manager, test suite, or CI configuration in the repo.

## Running and testing

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server` from the repo root) and visit `http://localhost:8000`.
- There are no automated tests or linters configured. Verify changes by playing the game in a browser, checking the console for errors, and exercising the affected feature on both desktop (mouse/keyboard) and touch layouts when UI or input code changes.

## Code layout inside `index.html`

The inline script is one IIFE (`'use strict'`). Major sections, in file order:

1. **DOM references**: `const xxxEl = document.getElementById(...)`. IDs used by the HTML must match these.
2. **Storage keys**: `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED`, all prefixed `skyfighter.`. Changing a key orphans players' saved data.
3. **Tuning data**: `DIFFICULTIES` (spawn rates, enemy speed, shot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES`.
4. **Audio**: lazily created via `ensureAudio()`; sound effects are synthesized with `beep()` and `noiseBurst()`.
5. **Layout and input**: `resize()` scales a `BASE_W × BASE_H` (480 × 720) logical canvas to the window. Keyboard handling is on `window` `keydown`/`keyup` (`keys[e.code]`). Touch uses a virtual joystick on the left (`joystick*`) and FIRE/BOMB buttons on the right.
6. **Game state and logic**: `resetGame()`, `update(dt)`, spawning (`spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`), scoring and multiplier chain (`addScore`, `breakChain`), weapons (`fireWeapon`, `applyPowerUp`), bombs (`useBomb`), and boss attack patterns (`BOSS_PATTERNS` and `fire*` helpers, driven by `updateBoss`).
7. **Rendering**: `draw()`, `drawPlane()`, `drawBossShip()`, `drawClouds()`, plus HUD helpers (`renderHearts`, `renderBombs`, banners, screen shake, flash).
8. **Adaptive quality**: `trackPerf()` steps a `quality` level (0–2) based on average frame time over the last 45 frames.
9. **Main loop and wiring**: `loop(now)` caps `dt` at 0.05 s, updates and draws only while `running && !paused`, and the start button and remaining event listeners are wired at the bottom.

Conventions observed in the existing code:

- Plain `const`/`let` and function declarations; no classes, no modules.
- Game entities are plain objects in arrays, updated and culled in `update()`.
- Drawing is done with the 2D canvas API directly; there is no sprite system.
- Accessibility features exist and should be preserved: an `aria-live` region (`announce()`), a reduced-motion toggle that disables shake/flash/pulse, and `title` text on icon buttons.

## Guidelines for changes

- **Keep it a single file** unless the user explicitly asks to split it. Do not introduce a build system or dependencies without a clear request.
- **Preserve the storage keys** and handle `localStorage` values defensively, as the existing code does (`Number(...) || 0`, fallback defaults).
- **Tune balance in the data tables** (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coding numbers in logic.
- **Keep the logical resolution** (480 × 720) as the coordinate space for game logic; scale only at render/input time.
- **Respect the frame-time cap and pause state** in any new per-frame logic. Time-based movement should use `dt`.
- **Test touch and keyboard/mouse paths** when changing input, and check that the layout still fits phone widths (the page uses `viewport-fit=cover` and a fixed-size touch control overlay).
- Do not add analytics, network calls, or external assets without asking.

## Git

- Development branch for this work: `claude/gifted-tesla-8eeuz5`. Push there with `git push -u origin claude/gifted-tesla-8eeuz5`.
- Do not open pull requests unless explicitly asked.
- Commit messages should be short and describe the user-visible or code-level change.
