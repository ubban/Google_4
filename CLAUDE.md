# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, dependency-free web project. Its only app is **Sky Fighter**, a Raiden-style vertical shoot-'em-up implemented as a single self-contained HTML5 canvas page.

## Repository layout

| Path | Purpose |
| --- | --- |
| `index.html` | The entire game: markup, CSS (`<style>`), and JavaScript (`<script>`) in one file (~1,700 lines). |
| `README.md` | Placeholder readme (title only). |
| `CLAUDE.md` | This file. |

There is no build system, package manager, test suite, linter, or bundler. Nothing needs to be installed.

## Running the game

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server` and visit `http://localhost:8000`).
- There are no build steps and no npm scripts to run.

## Architecture of `index.html`

- **Structure**: a single `<canvas id="gameCanvas">` plus DOM overlays for the HUD (`#hud`, score, hearts, bombs, weapon, multiplier), start/pause/game-over overlay, stage banner, combo popup, boss health bar, touch controls, and an `aria-live` region (`#srLive`) for screen readers.
- **Script**: one IIFE with `'use strict'`. Nothing is exported to `window`; keep new code inside the IIFE.
- **Fixed logical resolution**: `BASE_W = 480`, `BASE_H = 720`. `resize()` scales the canvas CSS size to fit the viewport (capped at 1.6x). Game coordinates always use the 480x720 space.
- **Main loop**: `loop(now)` computes `dt` from `requestAnimationFrame`, calls `update(dt)` and `draw()`.
- **Adaptive quality**: `trackPerf(dt)` keeps a 45-frame rolling average and steps `quality` (0 full, 1 medium, 2 low) down or up to protect frame rate.

### Key constants and data (top of the script)

- `DIFFICULTIES` (`easy`, `normal`, `hard`): spawn rate, enemy speed, enemy fire chance, starting lives, starting bombs, and boss HP multiplier.
- `KILLS_PER_STAGE = 18`: kills required to advance a stage.
- `THEMES`: six sky palettes, cycled per stage.
- `ENEMY_TYPES`: `grunt`, `interceptor` (weaving), `tank` (4 HP, appears from stage 2).
- `BOSSES`: six bosses (VANGUARD, BEHEMOTH, SPECTER, DREADNOUGHT, WRAITH, TITAN) with colors and an HP multiplier. `BOSS_PATTERNS` holds their bullet patterns (radial, aimed spread, columns, spiral, cross, homing, double ring).
- Power-ups (`applyPowerUp`): `life`, `bomb`, and `weapon` (raises weapon level 1 to 3, then toggles between `vulcan` and `laser`).

### Persistence

`localStorage` keys (all prefixed `skyfighter.`):

- `skyfighter.bestScore`
- `skyfighter.muted`
- `skyfighter.difficulty`
- `skyfighter.reducedMotion`

Reads and writes to `localStorage` should stay tolerant of failures (private mode, blocked storage).

### Controls

- **Move**: Arrow keys or WASD; mouse movement over the canvas steers; touch joystick on the left (`#moveZone`).
- **Fire**: hold Space, or hold the mouse button on the canvas; on-screen FIRE button on touch devices.
- **Smart bomb**: `X` or either Shift key; on-screen bomb button.
- **Pause**: `P` or `Escape`; pause button.

### Audio

Sound effects are synthesized with the Web Audio API (`beep`, `noiseBurst`, and the `sfx` table). `ensureAudio()` must run from a user gesture before audio starts. Mute state is persisted.

### Accessibility

- Respect `prefers-reduced-motion` (the `reducedMotion` flag and `body.reduced-motion` class) for screen shake, flashes, and similar effects.
- Announce important state changes through `announce()` into `#srLive`.
- Keep the touch controls usable on phones (`touch-action: none`, safe-area insets).

## Conventions for changes

- **Keep it a single file** unless the user asks for a restructure. Do not add a bundler, framework, or package manager without explicit request.
- **No external dependencies.** Do not add CDN scripts or fonts; the game is designed to work offline from one file.
- **Match the existing style**: 2-space indentation, `const`/`let`, arrow functions for callbacks, and named `function` declarations for game systems.
- **Tune with the data tables.** Prefer editing `DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, and `THEMES` over hard-coding numbers in logic.
- **Preserve the logical resolution.** New sprites and hitboxes should be authored in 480x720 coordinates.
- **Test by playing.** There is no automated test suite. For gameplay changes, open the page in a browser and check start, pause, weapon and bomb behavior, boss fights, game over, and restart, on both desktop and a narrow (phone-sized) viewport.

## Git

- Development branch for automated work: `claude/gifted-tesla-qvbh9m`.
- Commit messages should be short, imperative, and describe the gameplay or code change.
