# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is **Sky Fighter**, a single-page, Raiden-style vertical shoot-'em-up built with HTML5 Canvas and vanilla JavaScript. There is no build step, no package manager, and no test suite checked in.

Files:

- `index.html` — the entire game: markup, CSS (inline `<style>`), and JavaScript (one IIFE inside an inline `<script>`).
- `README.md` — minimal project stub.

## Working on the code

- Keep the game a single self-contained `index.html`. Do not introduce a bundler, framework, or external dependencies unless the user asks for it.
- Preserve the existing code style: 2-space indentation, single quotes in JS, `const`/`let`, and small named functions inside the IIFE.
- All game state lives in module-level `let`/`const` variables inside the IIFE. Do not expose globals.
- To test changes, open `index.html` in a browser, or run it headlessly with Playwright (Chromium is preinstalled in the cloud environment; do not reinstall it). Check for console errors after exercising firing, collisions, power-ups, bombs, and boss phases.

## Key structure in `index.html`

- **Config tables** (near the top of the script):
  - `DIFFICULTIES` — `easy` / `normal` / `hard`: spawn rates, enemy speed, shoot chance, lives, bombs, boss HP multiplier.
  - `THEMES` — sky gradient and cloud/sun colors per stage; cycled by stage.
  - `ENEMY_TYPES` — `grunt`, `interceptor` (weaves), `tank` (multi-hit, `hp: 4`).
  - `BOSSES` — six boss designs cycled by stage (Vanguard, Behemoth, Specter, Dreadnought, Wraith, Titan), each with its own colors and `hpMul`.
  - `KILLS_PER_STAGE` — kills needed to advance a stage.
- **Persistence** uses `localStorage` with the keys `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, and `skyfighter.reducedMotion`. Renaming these keys will reset players' saved data, so do not change them without a migration.
- **Game loop**: `loop(now)` caps `dt` at 0.05s, runs `update(dt)` then `draw()` while running and not paused. `trackPerf` adapts a `quality` level (0–2) from frame timing.
- **Update/draw**: `update()` handles player movement, firing, spawns, collisions, and power-ups; `updateBoss()` drives boss attack patterns (`BOSS_PATTERNS`); `draw()` renders everything. Drawing helpers include `drawPlane`, `drawBossShip`, and `drawClouds`.
- **Audio** is synthesized with the Web Audio API (`beep`, `noiseBurst`); `ensureAudio()` must run from a user gesture.
- **Input**: keyboard via `keys[e.code]`; mouse/touch steering and fire via `canvasPointFromEvent` and the on-screen joystick (`joystickStart/Move/End`). Pause is `P`/`Esc`; bomb is `X` or `Shift`.
- **Accessibility**: `announce()` writes to the `srLive` live region; reduced-motion mode is respected and toggleable.

## Controls (for reference when testing)

- Move: Arrow keys or WASD; mouse/touch drag to steer.
- Fire: Space (or hold the mouse/fire button).
- Bomb: `X` or Shift; touch `BOMB` button.
- Pause: `P` or `Esc`.

## Conventions for changes

- Make focused changes. Do not reformat unrelated code.
- When you change gameplay numbers, update the relevant config table rather than hard-coding values in the logic.
- Verify gameplay changes in a real browser run, not only by reading the code.
- Commit messages should be short and imperative, and describe the gameplay or UI effect.

## Git

- Default branch: `main`. Development work for this session goes on `claude/gifted-tesla-5zqbxn`.
- Do not create pull requests unless explicitly asked.
