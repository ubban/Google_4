# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is a small, dependency-free web game, **Sky Fighter** — a Raiden-style vertical shoot-'em-up.

- `index.html` — the entire game: markup, CSS (`<style>`, ~lines 10–362), canvas element, and one inline `<script>` IIFE (~lines 422–1667). No build step, no bundler, no framework, no external assets.
- `README.md` — a one-line placeholder.

There is no `package.json`, no test suite, and no linter configured.

## Running and checking changes

- Open `index.html` directly in a browser, or serve the folder with any static server (e.g. `python3 -m http.server`).
- There are no automated tests. Verify behavior by playing the game in a browser. For headless checks, Playwright is available in the environment (see the cloud environment notes); prior commits were verified with headless Playwright runs that checked for console errors.
- Always check the browser console for errors after a change.

## Architecture of the game script

All game code lives in a single IIFE with `'use strict'`. Key pieces, in the order they appear:

1. **DOM references** — every element is looked up once by id at the top of the script. If you add UI, add the id in the markup and grab it here.
2. **Storage keys** — `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`, all in `localStorage`. Changing a key's name or value format will reset players' saved settings.
3. **Adaptive performance** — `trackPerf()` keeps a 45-frame rolling average and steps `quality` between 0 (full), 1 (medium), and 2 (low), trimming particles and shadow-blur glow.
4. **Config tables** — the main tuning knobs:
   - `DIFFICULTIES` (`easy` / `normal` / `hard`): spawn rate, enemy speed, enemy shot chance, starting lives, starting bombs, boss HP multiplier.
   - `KILLS_PER_STAGE` (18) — kills needed to advance a stage.
   - `THEMES` — six background palettes, cycled by stage.
   - `ENEMY_TYPES` — `grunt`, `interceptor` (weaves), `tank` (4 HP, appears from stage 2).
   - `BOSSES` — six boss designs (VANGUARD, BEHEMOTH, SPECTER, DREADNOUGHT, WRAITH, TITAN), cycled by stage, each with a `hpMul`.
   - `BOSS_PATTERNS` — per-boss attack pattern sets, built from the `fire*` helpers (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`). Each attack has a telegraph flash before it fires.
5. **Audio** — a small Web Audio synth (`ensureAudio`, `beep`, `noiseBurst`, and the `sfx` object). Audio is created lazily on the first user gesture; keep it that way to satisfy browser autoplay rules.
6. **Input** — keyboard, touch joystick + fire/bomb buttons, and mouse steering on the canvas. Keyboard and joystick take priority over mouse steering when they have active input.
7. **Game state** — `resetGame()` initializes the state; `update(dt)` runs game logic; `draw()` renders; `loop(now)` drives both via `requestAnimationFrame`. `dt` is clamped to 50 ms.
8. **Power-ups** — `life`, `bomb`, and `weapon`. The weapon pickup raises the weapon level (max 3) or switches between `vulcan` and `laser`; see `applyPowerUp()`.

### Controls

| Action | Keyboard | Touch |
| --- | --- | --- |
| Move | Arrows or WASD | Left-side joystick |
| Fire (hold) | Space | Fire button |
| Bomb | X or Shift | Bomb button |
| Pause | P or Esc | Pause button |
| Steer | — | Mouse over canvas; hold mouse button to fire |

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Do not introduce a build step, package manager, or external CDN dependency without asking.
- Match the existing style: 2-space indentation, `const`/`let`, arrow functions for callbacks, short comment headers (`// ---------- Section ----------`) between sections.
- Keep tuning values in the config tables rather than hard-coding them inside functions.
- New user-facing state that should persist goes behind a `skyfighter.*` localStorage key, declared with the other `STORAGE_*` constants.
- Accessibility matters: respect `reducedMotion` for shake and flash effects, and route important game events through `announce()` for screen readers.
- Do not add motion, flashing, or screen shake that ignores the reduced-motion setting.

## Git and workflow

- Develop on the branch assigned by the session; do not push to `main` without explicit permission.
- Commit messages in this repo are descriptive and sectioned (summary line, then a body explaining what changed and how it was verified). Follow that style.
- Do not create pull requests unless explicitly asked.
