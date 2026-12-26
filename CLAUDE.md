# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up written as a single-page HTML5 canvas game.

- `index.html` — the entire game: markup, CSS (`<style>`), and JavaScript (`<script>`) in one file (~1,670 lines).
- `README.md` — minimal placeholder.

There is no build step, no package manager, no dependencies, and no test suite. The game runs by opening `index.html` in a browser.

## Running and verifying changes

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- There are no automated tests or linters configured. Verify changes by playing the game in a browser, ideally at both desktop and mobile viewport sizes, since touch controls are part of the UI.
- Keep the game loading without console errors after any change.

## Architecture (inside `index.html`)

The script is one IIFE with `'use strict'`. Everything is module-private; nothing is exposed on `window`.

Key sections, in file order:

1. **DOM references** — `const` lookups by element ID at the top of the IIFE. HUD, overlay, touch controls, and boss bar elements are all referenced here.
2. **Tuning tables** — the places to change balance:
   - `DIFFICULTIES` (`easy` / `normal` / `hard`): spawn rate, enemy speed, enemy shoot chance, starting lives, starting bombs, boss HP multiplier.
   - `KILLS_PER_STAGE` — kills needed to advance a stage.
   - `THEMES` — per-stage sky gradient, cloud and sun colors, and names. Cycles through stages.
   - `ENEMY_TYPES` — `grunt`, `interceptor` (weaves), `tank` (4 HP). Each has size, HP, speed multiplier, colors, score, and `minStage`.
   - `BOSSES` — six bosses with colors, name, and HP multiplier.
3. **Persistence** — `localStorage` keys, all prefixed `skyfighter.`:
   - `skyfighter.bestScore`
   - `skyfighter.muted`
   - `skyfighter.difficulty`
   - `skyfighter.reducedMotion`
4. **Audio** — a lazily created `AudioContext` (`ensureAudio`) plus `beep` / `noiseBurst` helpers and a `sfx` object. Audio only starts after a user gesture.
5. **Input** — keyboard (`keys` map), mouse (canvas pointer), and touch (virtual joystick plus fire and bomb buttons). Input is read in `update()`.
6. **Game state and loop** — `resetGame()` initializes state. `update(dt)` advances the simulation. `draw()` renders. `loop(now)` drives both via `requestAnimationFrame`.
7. **Weapons and bosses** — `fireWeapon()` handles the Vulcan/Laser weapon with 3 power levels. `BOSS_PATTERNS` and the `fire*` helpers define boss bullet patterns. `updateBoss` and `killBoss` handle boss phases.

### Coordinate space

The logical play field is `BASE_W × BASE_H` = **480 × 720**. The canvas is scaled to fit the window in `resize()`. Game logic should use logical coordinates, not CSS pixels.

### Timing

`loop()` clamps `dt` to 0.05 seconds. Movement and timers should be `dt`-based, not frame-based, so the game behaves the same at different frame rates. Pausing is handled by `togglePause()`, which stops `update` and `draw`.

### Controls (for reference when changing input)

- Move: arrow keys / WASD (via `keys`), mouse pointer over canvas, or touch joystick.
- Fire: hold Space, or the fire button on touch.
- Bomb: `X` or Shift, or the bomb button. Bombs are limited per difficulty.
- Pause: `P` or `Escape`.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Do not introduce a build tool, framework, or npm dependency without asking.
- Match the existing style: `const`/`let`, arrow functions for callbacks, 2-space indentation, single quotes in JS, and short section comments.
- Use `dt`-scaled movement and timers. Do not hard-code per-frame increments for anything that should be time-based.
- Use the `localStorage` helpers and `skyfighter.*` key prefix for any new persisted setting.
- Respect the reduced-motion setting: screen shake, flashes, and other heavy effects should be skipped or dampened when `reducedMotion` is on.
- Keep touch and keyboard controls working together. A change to one input path should be checked on the other.
- Do not add external network requests, analytics, or third-party assets.

## Git workflow

- Default development branch for Claude Code work: `claude/gifted-tesla-fvcklj`.
- Do not push to `main` without explicit permission.
- Do not open pull requests unless the user asks for one.
