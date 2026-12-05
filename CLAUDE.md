# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-em-up built as a single-file HTML5 canvas game.

- `index.html` — the entire game: markup, CSS (`<style>`, roughly lines 10–360), body/canvas (~361–421), and all JavaScript (`<script>`, starting ~line 422) wrapped in one IIFE.
- `README.md` — minimal project readme.

There is no build step, no package manager, no bundler, no test suite, and no external dependencies. Do not introduce any of these without the user asking.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`) and visit it on localhost. No install is needed.

## Code layout inside `index.html`

The script is a single `(function () { ... })()` closure. Key sections, in roughly the order they appear:

- **Persistence keys** — `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED` (all prefixed `skyfighter.`).
- **Tuning tables** — `DIFFICULTIES` (spawn rates, enemy speed/shoot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (grunt / interceptor / tank), `BOSSES` (six boss designs), `BOSS_PATTERNS` (bullet patterns).
- **Audio** — `ensureAudio`, `beep`, `noiseBurst`, with per-sound `EXPLODE_SFX` mapping. Audio is lazily initialized on first user gesture.
- **HUD and UI** — `renderHearts`, `renderBombs`, `flashHit`, `showComboPop`, `showStageBanner`, `screenShake`, `announce` (screen-reader live region).
- **Input** — keyboard listeners (`keys[e.code]`), touch joystick (`joystickStart/Move/End`), and pointer mapping (`canvasPointFromEvent`).
- **Layout** — `BASE_W = 480`, `BASE_H = 720` logical resolution; `resize()` scales the canvas to fit the viewport.
- **Game state and logic** — `resetGame`, `update(dt)`, `spawnEnemy`, `spawnBoss`, `applyPowerUp`, `fireWeapon`, `useBomb`, `updateBoss`, `killBoss`, `loseLife`, `endGame`, `togglePause`.
- **Rendering** — `draw()`, `drawPlane`, `drawBossShip`, `drawClouds`, called from the `loop(now)` requestAnimationFrame loop.

When changing behavior, prefer editing the tuning tables above rather than hardcoding new numbers in the update/draw functions.

## Controls (keep these in sync with the README/UI if changed)

- Move: arrow keys / WASD, or touch joystick on mobile.
- Fire: `Space` (held), or the on-screen fire button / mouse hold. Weapons are Vulcan or Laser, with 3 power levels.
- Bomb: `X` or Shift (limited per run; clears the screen and damages bosses).
- Pause: `P` or `Escape`.

## Conventions

- Keep the game in a single self-contained `index.html` unless the user asks for a split. Do not add npm/build tooling by default.
- Keep the IIFE wrapper; do not leak new globals to `window`.
- Use `const` for tuning data and `let` for mutable game state, matching the existing style (2-space indentation, semicolons, single quotes in JS).
- Persistent values go through the `skyfighter.*` localStorage keys. Wrap new storage reads/writes in try/catch, since storage can be unavailable (private windows, blocked site data).
- Respect the reduced-motion setting: effects like `screenShake` and flashes should check `reducedMotion`.
- Frame-rate-independent logic uses the `dt` passed to `update(dt)`; do not assume a fixed 60 FPS.
- Visual and audio feedback is intentional polish, so keep existing effects working when refactoring.

## Verification

Since there are no automated tests, verify changes by:

1. Opening `index.html` in a browser (or a headless Chromium) and checking the browser console for errors.
2. Playing through at least one stage, including a boss fight, after gameplay changes.
3. Checking the mobile layout (touch joystick, resize) after touching HUD or input code.
4. Confirming difficulty, mute, reduced-motion, and best-score persistence still work after reloading the page.

## Git

- Develop on the branch assigned for the session; do not push to other branches without permission.
- Commit messages should describe the gameplay or code change concisely in the imperative mood.
