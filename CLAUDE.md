# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

A small static web project. It contains one game, **Sky Fighter**, a Raiden-style vertical shoot-'em-up, in a single self-contained file:

- `index.html` (~1,670 lines): all markup, CSS (`<style>`), and game logic (one inline `<script>` wrapped in an IIFE, `'use strict'`).
- `README.md`: a placeholder. It has no setup or build instructions.

There is no package manager, build step, bundler, test suite, or linter. Nothing needs to be installed.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- There are no automated tests. Verify changes by loading the page and playing it. Check the canvas, HUD, overlays, and touch controls.
- The page is not a module and has no external dependencies. Keep it that way unless the user asks otherwise.

## Code layout inside `index.html`

- **Markup/CSS:** the HUD elements, `#overlay` start/pause/game-over screens, `#touchControls` (joystick, FIRE, BOMB), and the `<canvas id="gameCanvas">`. Element IDs are referenced directly by the script through `document.getElementById`, so renaming an ID means updating the script too.
- **Config constants** near the top of the script:
  - `DIFFICULTIES`: easy / normal / hard settings for spawn rate, enemy speed and fire chance, lives, bombs, and boss HP multiplier.
  - `KILLS_PER_STAGE` (18): kills needed before a stage boss is triggered.
  - `THEMES`: six sky palettes, cycled by stage.
  - `ENEMY_TYPES`: grunt, interceptor, and tank (tank appears from stage 2).
  - `BOSSES`: six bosses, each with a name, colors, and HP multiplier.
- **Persistence:** `localStorage` keys, all prefixed `skyfighter.`: best score, mute, difficulty, and reduced motion. The reduced-motion default comes from `prefers-reduced-motion`.
- **Audio:** a lazily created `AudioContext` (`ensureAudio`) that synthesizes all sound effects with oscillators and noise bursts. No audio files are loaded.
- **Game state:** `player`, `bullets`, `enemies`, boss state, and power-ups are module-level variables inside the IIFE. `resetGame()` reinitializes them.
- **Loop:** `update(dt)` advances the simulation, `draw()` renders a frame, and `loop(now)` drives both via `requestAnimationFrame`.
- **Bosses:** `spawnBoss()` and `BOSS_PATTERNS` (radial, aimed spread, columns, spiral, cross, homing, double ring). `updateBoss`, `killBoss`.
- **Weapons:** `vulcan` (spread grows with level) and `laser` (faster fire). Power-up `weapon` toggles between them; power-up `level` goes 1 to 3.

## Controls (keep the hint text in sync)

The in-game hint (`#controlsHint`) is the source of truth for players. If you change a binding, update that text too.

- Move: Arrow keys or WASD, or mouse/pointer steering.
- Fire: Space, or hold the mouse button / FIRE on touch.
- Bomb: X or Shift.
- Pause: P or Escape.
- Touch: drag left side to fly, FIRE and BOMB buttons.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Do not add a framework or a build step.
- Use plain ES2017+ JavaScript and CSS that runs in current mobile and desktop browsers.
- Match the existing style: 2-space indent, `const`/`let`, short helper functions, and comments that mark sections (`// ---------- Input ----------`).
- Gameplay numbers live in the constants listed above. Tune them there rather than hardcoding new magic numbers in the loop.
- Respect `reducedMotion`: new screen shake, flashes, or particle effects should go through the existing helpers (`screenShake`, `flashHit`, `spawnExplosion`) so the setting applies.
- Preserve accessibility hooks: the `srLive` live region (via `announce`) and button labels.

## Git

- Develop on the branch assigned for the session. Do not push to other branches without explicit permission.
- Commit only when asked.
