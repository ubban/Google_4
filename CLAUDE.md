# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this project is

**Sky Fighter** is a Raiden-style vertical shoot-'em-up that runs entirely in the browser. The whole game is a single self-contained file, `index.html` (inline CSS, inline JavaScript, HTML5 `<canvas>`, Web Audio API). There is no build step, no bundler, no package manager, and no external dependencies.

Other files:

- `README.md` — a one-line placeholder. Keep it short unless the user asks for more.
- `.git/` — the only history. Work happens on the `claude/gifted-tesla-itp1qq` branch.

## Running and testing

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- There is no test suite, linter, or CI configured. Verify changes by playing the game in a browser (desktop and a mobile-sized viewport, since touch controls are part of the game).
- When checking visual or gameplay changes, use a headless browser and actually exercise the code path (start a game, fire, use a bomb, pause, reach a boss) rather than relying on reading the code alone.

## Code layout inside `index.html`

- `<style>` (approx. lines 10–420): all CSS. The HUD is a pill-style flex row (`#hud`, `.stat`); the overlay is a glassmorphic card; `#vignette` and `#flash` are full-screen effect layers; `#touchControls` holds the on-screen joystick and fire/bomb buttons.
- `<body>` markup: canvas (`#gameCanvas`), HUD elements, overlay (title, controls hint, start button, difficulty buttons, final-stats row), and touch controls. Element IDs are referenced by name from the script — renaming one requires updating the `getElementById` call in the script.
- `<script>` (approx. lines 422–end): a single IIFE wrapping everything. Nothing is exported to `window`. Key sections, in order:
  - **DOM references** and **storage keys** (`skyfighter.*` in `localStorage`: best score, mute, difficulty, reduced motion).
  - **Config tables**: `DIFFICULTIES` (easy/normal/hard — spawn rates, enemy speed, shot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES` (six sky palettes cycled per stage), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses, cycled by stage).
  - **Adaptive quality**: `trackPerf` drops `quality` (0 full / 1 medium / 2 low) when frame times are slow.
  - **Audio**: `ensureAudio`, `beep`, `noiseBurst`, and an `sfx` object. Audio is lazily created on first user gesture (browser autoplay policy) — keep it that way.
  - **Input**: keyboard (`keys` map), mouse steering and click-to-fire on the canvas, touch joystick (`joystick*`), fire and bomb buttons.
  - **Game state and loop**: `resetGame`, `update(dt)`, `draw()`, `loop(now)`. `dt` is clamped to 50 ms. `update` and `draw` run only when `running && !paused`.
  - **Weapons and bombs**: `fireWeapon` (Vulcan/Laser, 3 power levels), `useBomb` (clears the screen and damages bosses), `applyPowerUp`.
  - **Bosses**: `spawnBoss`, `updateBoss` and the `fire*` pattern helpers (radial, aimed spread, columns, spiral, cross, homing, double ring), `drawBossShip`, `killBoss`.
  - **Scoring**: `addScore` with a kill-chain multiplier; `breakChain` resets it.
  - **Death and end**: `loseLife`, `endGame`, `togglePause`.

## Controls (keep in sync with the overlay hint in `#controlsHint`)

- Mouse: move to steer, click to fire. Touch: left-side joystick to move, on-screen fire and bomb buttons.
- Keyboard: arrows / WASD to move, Space to fire, X or Shift for a bomb, P or Esc to pause.

If you change a binding, update the code and the `#controlsHint` text together.

## Conventions

- **Single file.** Keep everything in `index.html` unless the user explicitly asks for a split. Don't introduce a build tool, framework, or CDN dependency without asking.
- **Vanilla JS, ES2015+ style** matching the existing code: `const`/`let`, arrow functions, template literals, `'use strict'` inside the IIFE.
- **Frame-rate independence.** Movement and timers use `dt` (seconds). New timed behaviour should scale with `dt`, not frame count.
- **Respect the quality and reduced-motion settings.** Visual effects (glow, shake, flashes, particles) should check `quality` and `reducedMotion` before adding cost or motion.
- **Persist settings through the existing `STORAGE_*` keys** and keep the `skyfighter.` prefix.
- **Accessibility.** Live announcements go through `announce()` (`#srLive`). Keep buttons as real `<button>` elements with labels.
- **Mobile.** `touch-action: none` and `user-select: none` are set on the body on purpose; don't remove them. Preserve the `passive: false` + `preventDefault()` pattern on touch handlers that must block scrolling.
- Don't leave `console.log` debugging in committed code.

## Git and workflow

- Develop on `claude/gifted-tesla-itp1qq`. Push with `git push -u origin <branch>`.
- Commit messages are short imperative summaries; the existing history uses a one-line subject followed by a bulleted body for larger changes.
- Don't open a pull request unless the user asks for one.
- Don't commit anything that looks like a secret.
