# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a small static web project containing one game: **Sky Fighter**, a Raiden-style vertical shoot-'em-up played in the browser. The entire game (markup, CSS, and JavaScript) lives in `index.html`.

Files:

- `index.html` (~1,670 lines): the complete game. `<style>` at about lines 10–359, HTML body at about lines 360–421, and one inline `<script>` IIFE at about lines 422–1667.
- `README.md`: a one-line placeholder. Keep it short unless the user asks for more.
- `CLAUDE.md`: this file.

There is no `package.json`, build step, bundler, framework, test suite, linter, or CI config. Do not add these unless the user asks.

## Running it

Open `index.html` directly in a browser, or serve the directory with any static server, for example `python3 -m http.server`. No install step is needed.

To verify a change, load the page in a browser and play it. Tests and type checks do not exist here. The Playwright browser documented for this environment can be used for a headless smoke test.

## Architecture of `index.html`

Everything runs inside one IIFE with `'use strict'`. Top-level names are not exposed on `window`, so keep new code inside the IIFE.

1. **DOM references**: `const x = document.getElementById(...)` at the top of the script. Element IDs are the contract between the HTML and the JS. Renaming an ID requires updating both sides.
2. **Config tables**:
   - `DIFFICULTIES` (`easy` / `normal` / `hard`): spawn rate, enemy speed, enemy shoot chance, lives, bombs, boss HP multiplier.
   - `KILLS_PER_STAGE` (18): kills needed to advance a stage.
   - `THEMES`: one sky palette per stage, cycled by stage number.
   - `ENEMY_TYPES`: `grunt`, `interceptor` (weaves), `tank` (4 HP). Each has a `minStage` gate.
   - `BOSSES`: six bosses (VANGUARD through TITAN) with colors and an `hpMul`.
   - `BOSS_PATTERNS` (around line 1372): bullet patterns such as radial, aimed spread, columns, spiral, cross, homing, and double ring.
3. **Persistence**: `localStorage` keys are prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Reuse these key names and the prefix when adding settings.
4. **Audio**: a Web Audio synth (`ensureAudio`, `beep`, `noiseBurst`, and an `sfx` object). No audio files. Audio starts only after a user gesture, so call `ensureAudio()` from input handlers.
5. **Input**: keyboard (`keys` map, arrows/WASD, Space fire, X or Shift bomb, P or Esc pause), mouse on the canvas, and touch via a joystick zone plus FIRE and BOMB buttons.
6. **Game state and loop**:
   - `resetGame()` sets up a new run.
   - `update(dt)` advances the simulation. `draw()` renders to the canvas. `loop(now)` drives both through `requestAnimationFrame`.
   - `dt` is clamped to 50 ms, so the game slows instead of jumping after a tab switch.
   - `update` runs only when `running && !paused`. Those flags, plus `score`, `lives`, and `gameOver`, are declared together near line 865.
7. **Rendering**: a 2D canvas (`BASE_W` 480 × `BASE_H` 720) scaled by `resize()`. Sprites are drawn with path code, not image assets (`drawPlane`, `drawBossShip`, `drawClouds`).
8. **End of game**: `loseLife()` and `endGame()` update `bestScore` and the overlay stats.
9. **Accessibility**: `reducedMotion` (which can follow `prefers-reduced-motion`) disables screen shake and flashes. `#srLive` is an `aria-live` region used by `announce()`. Keep both working when adding effects.

## Conventions

- **Single file.** Keep the game in `index.html` unless the user asks for a split. If you split it, update this file.
- **Plain JS, no dependencies.** Use ES2015+ features already in the file: `const`/`let`, arrow functions, template literals. Do not add libraries or CDN scripts without asking.
- **Match the existing style.** Two-space indentation, single quotes in JS, semicolons, `function name() {}` declarations for game functions, and config as object literals.
- **Tune with config tables.** Prefer adjusting `DIFFICULTIES`, `ENEMY_TYPES`, or `BOSSES` over hard-coding numbers in the update loop.
- **Respect reduced motion.** New screen shake, flashes, or pulses should go through `screenShake()`, `flashHit()`, or `flashBomb()`, or check `reducedMotion`.
- **Keep touch working.** Any new control needs a touch path as well as keyboard and mouse. The `touchControls` layer is shown on touch devices.
- **No user-supplied markup.** The HUD builds `innerHTML` (`renderHearts`, `renderBombs`) only from numeric counts, and there is no user text input. If user-supplied text is ever shown, use `textContent`, not `innerHTML`.

## Git and workflow

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-cdyb8m`). Do not push to other branches without permission.
- Commit only when asked. Do not open a pull request unless the user asks for one.
- The repo has two commits: `Initial commit` and `Add Sky Fighter: Raiden-style vertical shoot-em-up game`.

## Things to keep in mind

- The `README.md` timestamp line is an accidental leftover. Replace it only if the user asks.
- Because everything is in one file, large edits are easy to get wrong. Read the relevant section first, and prefer small, targeted edits.
