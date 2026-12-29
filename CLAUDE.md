# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

A small static web project. The only game is **Sky Fighter**, a Raiden-style
vertical shoot-em-up, shipped as a single self-contained page:

- `index.html` (~1,670 lines): all markup, CSS (`<style>`, starts ~line 10) and
  game logic (`<script>`, starts ~line 422). No build step, no dependencies,
  no external assets.
- `README.md`: placeholder title only.

There is no `package.json`, bundler, test suite, or linter. Do not add one unless
the user asks.

## Running it

Open `index.html` directly in a browser, or serve the folder with any static
server (e.g. `python3 -m http.server`). Nothing needs to be installed.

## Code layout inside `index.html`

The script is a single IIFE (`(function () { 'use strict'; ... })();`). Inside it,
in rough order:

1. **DOM lookups**: every element is fetched once by `id` at the top of the script.
   If you add a UI element, add its `id` in the markup and look it up there.
2. **Persistence keys**: `skyfighter.bestScore`, `skyfighter.muted`,
   `skyfighter.difficulty`, `skyfighter.reducedMotion` (all in `localStorage`).
   Keep the `skyfighter.` prefix for any new key.
3. **Adaptive quality**: `trackPerf` samples frame times and steps `quality`
   (0 full / 1 medium / 2 low) to shed effects on slow devices.
4. **Tuning tables** (edit these to balance the game):
   - `DIFFICULTIES`: spawn timing, enemy speed, enemy fire chance, starting lives,
     bombs, and boss HP multiplier for `easy` / `normal` / `hard`.
   - `KILLS_PER_STAGE` (18): kills needed to advance a stage.
   - `THEMES`: six sky palettes, cycled per stage.
   - `ENEMY_TYPES`: `grunt`, `interceptor` (weaves), `tank` (4 HP, unlocks at stage 2),
     with size, HP, speed, colour and score value.
   - `BOSSES`: six boss designs with name, colours and an `hpMul`. Stage *n* uses
     `BOSSES[(n - 1) % 6]`, so designs repeat after six stages.
   - `BOSS_PATTERNS`: bullet patterns (radial, aimed spread, columns, spiral,
     cross, seeded homing, double ring).
5. **Audio**: a Web Audio synth (`ensureAudio`, `beep`, `noiseBurst`, and the `sfx`
   object). No audio files. Audio starts only after a user gesture.
6. **Input**: keyboard, touch joystick + buttons, and mouse (see Controls below).
7. **Game state and update**: `resetGame`, `update(dt)`, `updateBoss`, `applyPowerUp`,
   `useBomb`, `fireWeapon`, `loseLife`, `endGame`, `togglePause`.
8. **Rendering**: `draw()` plus the helpers `drawPlane`, `drawBossShip`,
   `drawClouds`. Rendering is on a 2D canvas, fixed at `BASE_W` × `BASE_H`
   (480 × 720) and scaled by `resize()`.
9. **Main loop**: `loop(now)` driven by `requestAnimationFrame`; `startBtn`
   begins a run.

## Controls

- Move: arrow keys or WASD. Mouse/pointer also moves the ship over the canvas.
- Fire: hold Space (or hold the fire button / mouse button).
- Bomb: `X` or either Shift key (clears the screen, damages bosses; limited count).
- Pause: `P` or `Escape`.
- Touch: on touch devices a joystick appears on the left, with fire and bomb
  buttons on the right.

## Conventions

- Keep it a single file unless the user asks for a split. Match the existing
  style: 2-space indent, single quotes, `const`/`let`, and small named functions.
- Keep game-balance numbers in the tuning tables above rather than inlining them.
- Keep the UI accessible: announce important state changes through `announce()`
  (the `srLive` live region), and respect `reducedMotion` for shake and flash effects.
- Keep the `skyfighter.` prefix on `localStorage` keys, and guard new persistence
  reads with a fallback default.
- Preserve the `'use strict'` IIFE. Don't leak globals.

## Verifying changes

There is no automated test suite. To check a change:

1. Load `index.html` in a browser and start a run.
2. Exercise the path you changed: movement, firing, bombs, pause, stage
   transitions, boss fight, game over, and the best-score save.
3. Check at least one mobile-sized viewport if you touched layout, controls, or
   the touch overlay.
4. Check the browser console for errors.

If you add a test harness or tooling, document how to run it here.

## Git

- Develop on the branch the session specifies (currently `claude/gifted-tesla-ia6oci`).
- Commit messages: short imperative summary line, then a body explaining the why
  when it isn't obvious.
