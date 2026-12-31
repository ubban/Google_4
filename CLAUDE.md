# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is a small, dependency-free front-end project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-em-up built as a single-page HTML5 canvas game.

| File | Purpose |
| --- | --- |
| `index.html` | The entire game: markup, CSS (`<style>`), and JavaScript (`<script>`) in one file (~1,670 lines). |
| `README.md` | One-line project stub. |

There is no build step, no package manager, no test suite, and no bundler. Do not add one unless asked.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`). No install is needed.

## Architecture of `index.html`

- **Markup/CSS**: the `<head>` holds all styles. The body holds a `<canvas id="gameCanvas">` plus HUD elements (score, best, multiplier, weapon, hearts, bombs, boss bar), overlays (title/game-over card), touch controls, and an ARIA live region (`srLive`).
- **Script**: one IIFE (`(function () { 'use strict'; ... })();`). Nothing is exposed on `window`; keep it that way unless there is a reason.
- **Fixed logical resolution**: `BASE_W = 480`, `BASE_H = 720`. The canvas is scaled to fit the viewport in `resize()`. Game logic and drawing use these base coordinates.
- **Main loop**: `requestAnimationFrame(loop)` → `update(dt)` → `draw()`. `trackPerf()` adapts a `quality` level (0 full / 1 medium / 2 low) from frame times.
- **Config tables** (edit these to tune the game rather than hard-coding numbers):
  - `DIFFICULTIES`: spawn rates, enemy speed and fire chance, starting lives and bombs, boss HP multiplier (`easy`, `normal`, `hard`).
  - `KILLS_PER_STAGE`: kills needed to advance a stage and trigger a boss.
  - `THEMES`: background palettes cycled per stage.
  - `ENEMY_TYPES`: `grunt`, `interceptor`, `tank` (size, HP, speed, score, minimum stage).
  - `BOSSES`: boss names, colors, and HP multipliers.
  - `BOSS_PATTERNS`: bullet-pattern functions (radial, aimed spread, columns, spiral, cross, homing, double ring) used by `updateBoss()`.
- **Systems**: input (keyboard, mouse, touch joystick), weapons (`fireWeapon()`, 3 power levels), bombs (`useBomb()`), power-ups (`maybeSpawnPowerUp()` / `applyPowerUp()`), kill-chain multiplier (`addScore()` / `breakChain()`), lives (`loseLife()`), pause (`togglePause()`), game over (`endGame()`).
- **Audio**: Web Audio API, built lazily by `ensureAudio()` on the first user gesture. Helpers are `beep()`, `noiseBurst()`, and the `sfx` object. Respect the mute state.
- **Persistence**: `localStorage` keys, all prefixed `skyfighter.`: `bestScore`, `muted`, `difficulty`, `reducedMotion`. Keep the prefix for any new key.
- **Accessibility**: `prefers-reduced-motion` is honored by default and can be toggled in-game. When on, screen shake is dampened and hit/bomb flashes, pulses, and combo/stage banners are suppressed. Announcements go through `announce()` into the live region.

## Controls (for reference when testing)

- Keyboard: Arrows or WASD to move, Space to fire, X or Shift for bomb, P or Esc to pause.
- Mouse: move to steer, click to fire.
- Touch: drag left side to fly, FIRE and BOMB buttons on the right. Touch controls show only on touch devices.

## Conventions

- Keep the game in a **single self-contained `index.html`** unless the user asks for a split. Do not add external CDN dependencies or network requests.
- Stay in vanilla JS and the existing style: `const`/`let`, arrow functions for callbacks, two-space indentation, `camelCase` for functions and variables, `UPPER_SNAKE_CASE` for config constants.
- Game-tuning changes belong in the config tables above, not scattered through update logic.
- Preserve the mobile and keyboard paths when changing input. Changes to one input type should be checked against the others.
- Keep the code inside the IIFE and avoid new globals.

## Verifying changes

There are no automated tests. After editing:

1. Load `index.html` in a browser and check the console for errors.
2. Play through start → stage clear → boss → game over at least once on the changed path.
3. If touch behavior changed, test with touch emulation (or on a device).
4. If visuals changed, check both reduced-motion on and off.

## Git

- Development branch for this work: `claude/gifted-tesla-2vt8vw`. Commit and push there; do not push to other branches without explicit permission.
- Commit messages should be concise and describe the gameplay or UI change, in the style of the existing history (for example, `Add Sky Fighter: ...`).
