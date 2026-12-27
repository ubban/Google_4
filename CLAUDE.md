# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this project is

**Sky Fighter** — a Raiden-style vertical shoot-'em-up that runs as a single-page HTML5 canvas game. The whole game (markup, CSS, and JavaScript) lives in `index.html`. `README.md` is a placeholder.

There is no build step, no bundler, no `package.json`, no dependencies, and no automated test suite. Do not add a framework or toolchain unless the user asks for one.

## Repository layout

| Path         | Purpose                                                    |
|--------------|------------------------------------------------------------|
| `index.html` | Entire game: `<style>` block (~L10–360), canvas + HUD/overlay/touch markup (~L363–420), one `<script>` IIFE (~L422–end) |
| `README.md`  | Placeholder; keep it short                                 |

Inside the script, everything sits in a single `(function () { 'use strict'; ... })()` closure. Nothing is exported to `window`. Keep new code inside that closure.

## Code map (`index.html` script)

- **Config tables** (near the top of the script): `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes, cycled with `(stage - 1) % THEMES.length`), `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`), `BOSSES` (six bosses, cycled per stage).
- **Persistence keys** (`localStorage`, all prefixed `skyfighter.`): `bestScore`, `muted`, `difficulty`, `reducedMotion`. Changing a key's name or format loses players' saved data, so treat them as a public contract.
- **Adaptive quality**: `trackPerf` reads a rolling window of 45 frame times and steps `quality` between 0 (full), 1 (medium), and 2 (low). Check it before adding expensive effects.
- **Audio**: `ensureAudio()` creates the `AudioContext` lazily. It must run from a user gesture. `beep()` and `noiseBurst()` are the primitives. `sfx.*` holds the named sounds. Respect `muted`.
- **Game state**: `resetGame()` initializes the state, including `score`, `lives`, `bombCount`, `stage`, `stageKills`, `player`, and the entity arrays.
- **Main loop**: `update(dt)` advances the simulation, `draw()` renders, and `loop(now)` ties them together with a delta-time step. Update and draw stay separate. Do not put drawing side effects in `update`.
- **Bosses**: `spawnBoss()`, `updateBoss(dt)`, `killBoss()`, and `BOSS_PATTERNS` (radial, aimed spread, columns, spiral, cross, homing, double ring). Boss HP is scaled by the difficulty's `bossHpMul` times the boss's `hpMul`.
- **Power-ups** (`maybeSpawnPowerUp` / `applyPowerUp`): `life`, `bomb`, and `weapon`. Weapon upgrades go through three levels and then toggle between `vulcan` and `laser`.

## Controls (keep the in-game hint in sync)

- Desktop: mouse moves and steers; click fires. Arrow keys or WASD move. `Space` fires. `X` or `Shift` detonates a bomb. `P` or `Esc` pauses.
- Mobile: drag the left zone to fly (joystick); tap FIRE; tap BOMB.

The hint text is in `#controlsHint` (~L417). If you change a binding, update that text too.

## Conventions

- **Plain JavaScript and CSS only.** Match the existing style: `const`/`let`, arrow functions for callbacks, 2-space indentation, single quotes in JS.
- **Accessibility**: announce important game events through `announce()` (the `#srLive` live region). Respect `reducedMotion`, which defaults to `prefers-reduced-motion` until the user changes it. Screen shake, flashes, and pulses should check it.
- **Touch-safe**: the page uses `touch-action: none` and `user-select: none`. Keep new controls compatible with pointer and touch events, and keep `preventDefault` where the existing code uses it.
- **Responsive canvas**: the logical resolution is `BASE_W × BASE_H` (480 × 720). `resize()` scales it to fit. Build gameplay coordinates against the base size, not the CSS size.
- **Balance numbers are tuning, not magic.** When you change difficulty, spawn rates, or drop chances, change the table entry and say so in the commit message.

## Verifying changes

There is no test runner, so verification is manual:

1. Open `index.html` in a browser (double-click, or serve the directory with any static server).
2. Check the affected flow: start a run, play through a stage, trigger a boss, use a bomb, pause and resume, and check game over and the best-score update.
3. Check mobile layout and touch controls with the browser device emulator when the change touches input or layout.
4. Confirm there are no console errors.

If you have a headless browser available, a Playwright script that loads the page and checks for console errors is a reasonable substitute for a test suite. Do not commit such a script unless the user asks for one.

## Git

- Develop on the branch named by the session (currently `claude/gifted-tesla-voxvc5`). Do not push to other branches without explicit permission.
- Keep commits focused. Describe gameplay or balance changes in the commit body.
- Do not open a pull request unless the user asks for one.
