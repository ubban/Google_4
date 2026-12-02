# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is **Sky Fighter**, a single-file, Raiden-style vertical shoot-'em-up built as an HTML5 canvas app. There is no build step, no package manager, and no test suite.

- `index.html` — the whole game: inline `<style>`, DOM markup, and one `<script>` IIFE (~1,670 lines).
- `README.md` — minimal placeholder.

## Running it

Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`). Nothing needs to be installed.

## Architecture (inside `index.html`)

Everything in the script lives inside one `(function () { 'use strict'; ... })()` closure, so no globals are exposed.

- **Fixed logical resolution:** `BASE_W = 480`, `BASE_H = 720`. `resize()` scales the canvas to fit the viewport while preserving this aspect ratio.
- **Game loop:** `update(dt)` advances state, `draw()` renders it, and `loop(now)` drives both via `requestAnimationFrame`. `trackPerf(dt)` is a lightweight frame-time tracker.
- **Config tables** (edit these to tune the game rather than hard-coding values):
  - `DIFFICULTIES` — `easy` / `normal` / `hard`: spawn rate, enemy speed and fire chance, starting `lives`, `bombs`, and `bossHpMul`.
  - `KILLS_PER_STAGE` — kills needed to advance a stage.
  - `THEMES` — sky gradient, cloud and sun colors per stage (cycled).
  - `ENEMY_TYPES` — `grunt`, `interceptor` (weaving), `tank` (4 HP); each has `score`, `minStage`.
  - `BOSSES` — six bosses (VANGUARD → TITAN), each with colors and `hpMul`.
  - `BOSS_PATTERNS` — boss bullet patterns (radial, aimed spread, columns, spiral, cross, homing, double ring).
- **Persistence:** `localStorage` keys are prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Every read and write should stay defensive, since storage can be unavailable (private mode, blocked site data).
- **Audio:** Web Audio API, created lazily via `ensureAudio()` on first user gesture (browsers block autoplay). Sound effects are built from `beep()` and `noiseBurst()`; `sfx` holds named effects. Respects the mute toggle.
- **Input:** keyboard (arrows/WASD move, Space fire, X/Shift bomb, P/Esc pause), mouse (move to steer, click to fire), and touch (virtual joystick in `moveZone`, FIRE and BOMB buttons).
- **Accessibility:** `reducedMotion` disables screen shake, hit flash, and low-health pulse. `#srLive` is an `aria-live` region used by `announce()` for screen readers.
- **Power-ups / weapons:** Vulcan and Laser, each with 3 power levels (`applyPowerUp`, `fireWeapon`). Smart bombs (`useBomb`) clear the screen and damage bosses.
- **Scoring:** `addScore()` applies a kill-chain multiplier; `breakChain()` resets it when the player takes damage.
- **Game state transitions:** `resetGame()` → play → `loseLife()` / `killBoss()` → `endGame()`; `togglePause()` can interrupt play.

## Conventions

- Keep the game as a single self-contained HTML file unless the user asks for a restructure. Do not add a bundler or framework.
- Match the existing style: `const` for config and DOM refs, `camelCase` identifiers, `UPPER_SNAKE_CASE` for config tables and storage keys, two-space indentation, single quotes in JS.
- Any new DOM element that the script reads must be fetched by `getElementById` at the top of the IIFE alongside the existing refs.
- Prefer editing the config tables over introducing magic numbers in logic.
- Gate new audio behind `ensureAudio()` and the `muted` flag; gate new screen-shake/flash effects behind `reducedMotion`.

## Verification

There are no automated tests or linters. To verify a change:

1. Open `index.html` in a browser (or use the Playwright setup in the environment) and confirm there are no console errors.
2. Play through at least one stage on each difficulty you touched, including a boss fight.
3. Check the mobile layout at phone width (touch controls visible, no page scroll) if you changed HUD, overlay, or touch code.
4. Confirm `skyfighter.*` localStorage values still round-trip after a page reload.

## Git

- Development branch: `claude/gifted-tesla-xruqfq`. Push there with `git push -u origin <branch>`.
- Commit messages should be short and imperative, describing the gameplay or UI change (see `c4dc8f6` for the style).
