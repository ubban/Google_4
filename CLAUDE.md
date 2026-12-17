# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, dependency-free web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser as a single HTML5 canvas page.

## Repository layout

| Path        | Purpose                                                              |
|-------------|----------------------------------------------------------------------|
| `index.html`| The entire game: inline CSS (`<style>`), markup, and JavaScript (`<script>`). |
| `README.md` | Placeholder readme (currently just the project name and a timestamp). |

There is no build step, package manager, test suite, linter, or CI configuration.

## Running and testing

- **Run:** open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server` and visit `http://localhost:8000`).
- **Test:** there is no automated test suite. Verify changes by playing the game in a browser, covering at least: start, firing, bombs, pause, a life lost, a stage clear, a boss fight, and game over.
- **Dependencies:** none. Do not add npm/pip/bundler tooling unless the user asks for it.

## Architecture of `index.html`

The game script is one IIFE (`(function () { 'use strict'; ... })()`). Key sections, in file order:

- **DOM references and storage keys.** Element lookups at the top. `localStorage` keys are namespaced `skyfighter.*`: `bestScore`, `muted`, `difficulty`, `reducedMotion`.
- **Adaptive quality.** `trackPerf` samples frame times and steps `quality` (0 full, 1 medium, 2 low) to keep the frame rate up.
- **Tuning tables.**
  - `DIFFICULTIES` (`easy` / `normal` / `hard`): spawn rates, enemy speed and fire chance, starting lives and bombs, and boss HP multiplier.
  - `KILLS_PER_STAGE` (18): kills needed to advance a stage and trigger a boss.
  - `THEMES`: six sky palettes that cycle with stage.
  - `ENEMY_TYPES`: `grunt`, `interceptor` (weaving), `tank` (4 HP, unlocks at stage 2).
  - `BOSSES`: six bosses in order (VANGUARD → TITAN), each with its own colours and HP multiplier.
- **Audio.** Web Audio synthesis only (`beep`, `noiseBurst`, and the `sfx` object). No audio files. Respects the mute setting.
- **Input.** Keyboard (`keys` map on `keydown`/`keyup`), mouse (steer and click to fire), and touch (`joystick*` helpers plus on-screen FIRE and BOMB buttons).
- **Game state and loop.** `resetGame`, `update(dt)`, `draw()`, and `loop(now)`. `update` handles movement, firing, spawning, collisions, and power-up pickup. `draw` renders everything to the canvas.
- **Weapons.** `fireWeapon` has two weapons, Vulcan and Laser, each at levels 1–3. Power-ups in `applyPowerUp` raise the level and, past level 3, swap weapons.
- **Bosses.** `BOSS_PATTERNS` holds the bullet patterns (radial, aimed spread, columns, spiral, cross, homing, double ring). `spawnBoss`, `updateBoss`, and `killBoss` manage the fight.
- **Lifecycle.** `loseLife`, `endGame`, `togglePause`. Best score is saved to `localStorage` on game over.

## Controls (for reference when testing)

- Move: arrows or WASD. Mouse or touch also steer.
- Fire: Space (or hold the mouse button / FIRE button).
- Bomb: X or Shift (or BOMB button). Bombs clear the screen and damage bosses.
- Pause: P or Esc.

## Conventions

- Keep the game in a single self-contained `index.html` unless the user asks for a restructure. Do not split files or add a bundler without a request.
- Keep the IIFE wrapper and `'use strict'`. Avoid leaking globals.
- Put new tuning values in the existing config tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coding them in logic.
- Persist user settings only through the existing `skyfighter.*` `localStorage` keys, and keep reads and writes working when storage is unavailable.
- Preserve the mobile layout and touch controls, and the `prefers-reduced-motion` handling, when changing UI or effects.
- Accessibility: announcements go through the `srLive` live region via `announce()`.

## Git

- Development branch for this work: `claude/gifted-tesla-6rr3l4`. Push there with `git push -u origin <branch>`.
- Commit messages use the imperative mood and describe the gameplay or code change.
