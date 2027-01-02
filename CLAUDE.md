# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up written as a single-page HTML5 canvas game.

- `index.html` — the entire game: markup, CSS (in `<style>`), and JavaScript (in one IIFE inside `<script>`). There is no build step, no bundler, no package manager, and no external dependencies.
- `README.md` — minimal project readme.

To run the game, open `index.html` in a browser (or serve the directory with any static server). There are no tests or linters configured.

## Architecture of `index.html`

The script is wrapped in `(function () { 'use strict'; ... })()`, so everything is module-private. Major sections, in rough file order:

- **DOM refs and storage keys** — element lookups at the top; persisted settings use `localStorage` keys prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`).
- **Adaptive performance** — `trackPerf()` averages frame times and steps a `quality` level (0 full, 1 medium, 2 low) up or down.
- **Config tables** — `DIFFICULTIES` (spawn rates, enemy speed/shot chance, starting lives and bombs, boss HP multiplier), `THEMES` (six stage sky palettes), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six stage bosses), `BOSS_PATTERNS` (bullet-pattern functions), `KILLS_PER_STAGE` (18).
- **Audio** — a Web Audio implementation (`ensureAudio`, `beep`, `noiseBurst`) with stereo panning; `EXPLODE_SFX` maps enemy types to sound effects. Audio is gated behind a user gesture via `ensureAudio()`.
- **UI helpers** — hearts/bombs rendering, hit and bomb flashes, combo popups, stage banner, screen shake, resize handling (`BASE_W = 480`, `BASE_H = 720`, scaled to the viewport).
- **Input** — keyboard, touch joystick, fire/bomb buttons, and mouse/touch pointer on the canvas (see below).
- **Game state** — `resetGame()` initializes state; `update(dt)` advances the simulation; `fireWeapon()`, `useBomb()`, `applyPowerUp()`, `spawnEnemy()`, `spawnBoss()`, `updateBoss()`, `killBoss()`, `loseLife()`, `endGame()`, `togglePause()`.
- **Rendering** — `draw()` renders everything to the canvas each frame: parallax clouds (`drawClouds`), planes (`drawPlane`), bosses (`drawBossShip`), bullets, power-ups, explosions. `loop(now)` is a `requestAnimationFrame` loop that computes delta time in seconds, clamped to 0.05 s, and feeds it to `update(dt)`.

### Game rules worth knowing

- Stages are waves of enemies; after `KILLS_PER_STAGE` kills a boss fights. Bosses and sky themes cycle by stage number: `BOSSES[(stage - 1) % BOSSES.length]` and `THEMES[(stage - 1) % THEMES.length]`.
- Weapons: Vulcan and Laser, each with 3 power levels, upgraded by power-ups.
- Smart bombs (limited per difficulty) clear the screen and damage bosses.
- A kill-chain combo multiplier raises score; it breaks when the chain is interrupted.
- Best score is saved to `localStorage` when a run ends.

### Controls

- **Move:** Arrow keys or WASD; touch joystick on mobile; mouse/touch drag on the canvas.
- **Fire:** Space (held) or the on-screen fire button.
- **Bomb:** X or Shift, or the on-screen bomb button.
- **Pause:** P or Escape.

## Conventions

- Keep the game self-contained in `index.html` unless the user asks to split it. Do not introduce a build system or dependencies without a clear reason.
- Preserve the IIFE wrapper and `'use strict'`. Prefer `const`/`let` and the existing naming style (camelCase for functions and variables, UPPER_SNAKE_CASE for config constants).
- Tune gameplay by editing the config tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coding numbers in logic.
- Keep accessibility features working: `prefers-reduced-motion` handling (`reducedMotion`), the `srLive` live region used by `announce()`, and ARIA labels on controls.
- Keep touch support working alongside keyboard and mouse. Touch handlers use `{ passive: false }` where `preventDefault()` is needed.
- Any new persisted setting should use the `skyfighter.` localStorage prefix.

## Verifying changes

There is no automated test suite. To verify a change:

1. Open `index.html` in a browser, or serve the directory locally.
2. Play through at least one stage and one boss fight, and check the HUD, pause, bomb, and game-over flow.
3. Check the mobile layout with touch controls if the change touches layout, input, or the HUD.
4. Check the browser console for errors.

## Git

- Default branch work goes on feature branches; do not push directly to the default branch without explicit permission.
- Write commit messages in the imperative mood, with a short summary line followed by a body explaining the why when useful.
