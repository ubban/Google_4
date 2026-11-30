# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its only real content is **Sky Fighter**, a
Raiden-style vertical shoot-'em-up written as a single-page HTML5 canvas game.

Files:

- `index.html` — the entire game: markup, CSS (inline `<style>`), and JavaScript
  (inline `<script>`, wrapped in one IIFE with `'use strict'`). About 1,700 lines.
- `README.md` — a one-line title. Nothing else is documented there yet.

There is no build step, no package manager, no test suite, and no linter configuration.
Nothing needs to be installed to run the game.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server
(for example `python3 -m http.server` and then visit `http://localhost:8000`).

Verify changes by playing them in a browser. A syntax check of the inline script is a
useful minimum, for example by extracting the `<script>` block and running `node --check`.

## Code structure of `index.html`

- **Markup and CSS** (lines ~1–420): HUD pills, glassmorphic overlay card, touch joystick
  and buttons, and the vignette/flash/boss-bar elements. Styles use a dark color scheme
  (`color-scheme: dark`). A `.reduced-motion` body class disables animations.
- **Config constants** (top of the script): `DIFFICULTIES` (lives, bombs, spawn rate,
  enemy speed, boss HP multiplier), `ENEMY_TYPES`, `BOSSES`, `THEMES` (one sky palette
  per stage), and `KILLS_PER_STAGE`.
- **Persistence**: `localStorage` keys prefixed `skyfighter.` — `bestScore`, `muted`,
  `difficulty`, `reducedMotion`. Every access is a plain call with no try/catch; if you
  add more storage use, wrap it, because private browsing or blocked storage can throw.
- **Audio**: a lazily created `AudioContext` (`ensureAudio`) that synthesizes all sound
  with oscillators and noise bursts. No audio files.
- **Game state and loop**: `resetGame()` initializes state, `update(dt)` advances
  simulation, `draw()` renders, and `loop(now)` drives both via `requestAnimationFrame`.
  `trackPerf` adapts a `quality` level (0–2) when frame times are slow.
- **Weapons and power-ups**: `fireWeapon()` (Vulcan/Laser with 3 power levels),
  `applyPowerUp()`, `useBomb()` (screen-clearing smart bomb).
- **Bosses**: `BOSSES` appearance data, `BOSS_PATTERNS` bullet patterns (radial, spread,
  columns, spiral, cross, homing, double ring), `updateBoss`, `killBoss`.
- **Input**: keyboard (arrows/WASD to move, Space or hold to fire, X/Shift for bomb,
  P/Escape to pause), pointer position on the canvas, and touch joystick + buttons shown
  only on touch devices.

## Conventions

- Keep the game in the single `index.html` file unless there is a clear reason to split
  it. Do not introduce a build system, bundler, or framework for small changes.
- Stay with vanilla JavaScript and the Canvas 2D API. Do not add external
  dependencies or CDN links without asking.
- Keep the existing style: `const`/`let`, two-space indentation, short helper functions,
  and `SCREAMING_SNAKE_CASE` for config tables.
- Game logic uses a fixed logical resolution (`BASE_W = 480`, `BASE_H = 720`) that is
  scaled by `resize()`. Coordinates in update/draw code are in those logical units.
- Preserve accessibility hooks: the `srLive` live region (via `announce()`) and the
  reduced-motion setting. New on-screen announcements should go through `announce()`.
- Preserve mobile support: the page sets `touch-action: none`, and the touch controls
  must keep working at phone width.

## Making changes

- Read the relevant section of `index.html` before editing. Most features touch several
  places (config table, state in `resetGame`, `update`, `draw`, and sometimes HUD markup).
- After changing gameplay values, check that the difficulty tables still make sense for
  all three difficulty levels.
- Test in a browser at both desktop and phone-sized viewports, and make sure the game
  still starts, pauses, plays a stage, reaches a boss, and ends with a game-over overlay.

## Git

- Development happens on the branch named in the session instructions (currently
  `claude/gifted-tesla-jmh2pj`). Do not push to other branches without permission.
- Do not open pull requests unless explicitly asked.
- Commit messages should describe the gameplay or code change in plain words.
