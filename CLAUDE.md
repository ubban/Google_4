# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-em-up built as a single self-contained HTML5 canvas page.

| File | Purpose |
| --- | --- |
| `index.html` | The entire game: markup, CSS (`<style>`, ~lines 10–360), and JavaScript (`<script>`, ~lines 422–end). |
| `README.md` | Minimal project readme. |
| `CLAUDE.md` | This file. |

There is no build step, package manager, test suite, or external dependency. The game uses only browser APIs (Canvas 2D, Web Audio, `localStorage`, `matchMedia`, touch/keyboard/mouse events).

## Running the project

- Open `index.html` directly in a browser, or serve the directory with any static server, e.g. `python3 -m http.server 8000` and visit `http://localhost:8000`.
- Verify changes by playing the game in a browser, not just by reading the code. Check at least: title/overlay, starting a run, firing, a bomb, a stage transition, a boss fight, pause, game over, and restart.
- Test both desktop (keyboard/mouse) and touch layouts when touching the HUD, controls, or input code. Narrow/phone viewports matter because the canvas is scaled to fit.

## Architecture of `index.html`

The JavaScript is one `(function () { 'use strict'; ... })();` block inside a single `<script>` tag, organized roughly in this order:

1. **DOM references**: `const xxxEl = document.getElementById(...)`. Keep these together at the top; add new HUD elements here.
2. **Storage keys**: `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED` (all prefixed `skyfighter.`). Persisted player settings live in `localStorage`.
3. **Accessibility/perf helpers**: `announce()` (screen-reader live region), `trackPerf()` / `quality` (0 full, 1 medium, 2 low, adjusted from frame-time averages).
4. **Tuning tables** (the main place to balance the game):
   - `DIFFICULTIES`: spawn rate, enemy speed, enemy fire chance, starting lives/bombs, boss HP multiplier.
   - `KILLS_PER_STAGE` (18): kills needed to advance a stage.
   - `THEMES`: six sky palettes cycled per stage.
   - `ENEMY_TYPES`: `grunt`, `interceptor` (weaving), `tank` (4 HP). Each has a `minStage` gate.
   - `BOSSES`: six boss designs (VANGUARD → TITAN), each with an `hpMul`.
5. **Audio**: lazily created `AudioContext` via `ensureAudio()`. Sound effects are built from oscillators and noise bursts (`beep`, `noiseBurst`) and exposed through the `sfx` object. Respect the `muted` flag.
6. **HUD helpers**: hearts/bombs rendering, combo popups, stage banner, screen shake, flash effects.
7. **Input**: keyboard (`keys` map keyed by `KeyboardEvent.code`), touch joystick + fire/bomb buttons, and mouse-follow on the canvas. Input is read per frame in `update()`.
8. **Entities and state**: module-level `let` variables (`player`, `bullets`, `enemies`, `enemyBullets`, `particles`, `powerUps`, `boss`, `score`, `lives`, `stage`, etc.). `resetGame()` reinitializes them.
9. **Rendering**: `drawPlane`, `drawBossShip`, `draw()`. Drawing is purely read-only with respect to game state.
10. **Simulation**: `update(dt)` (player, spawning, collisions, power-ups, stage progression) and `updateBoss(dt)`.
11. **Lifecycle**: `endGame()`, `togglePause()`, and the `loop(now)` requestAnimationFrame loop. Start is wired to `startBtn`.

Frame timing uses a delta-time `dt` passed to `update`; keep new movement and timers dt-based rather than frame-count based.

### Controls (for reference when changing input)

- Move: arrow keys or WASD. Fire: Space (hold) or the fire button. Bomb: `X` or Shift. Pause: `P` or Escape.
- Touch: left-side joystick zone, fire and bomb buttons.
- Mouse: the ship follows the pointer over the canvas; holding `mousedown` on the canvas or the on-screen fire button fires.

### Game systems

- **Weapons**: Vulcan and Laser, each with 3 power levels. A `weapon` power-up raises the level; once at level 3 it switches to the other weapon and resets to level 1.
- **Bombs**: limited per run (`bombs` in difficulty). Clear the screen and damage bosses. Bomb pickups add one.
- **Power-ups** (`powerUps`, types `life`, `bomb`, `weapon`): dropped by enemies, drift down, applied by `applyPowerUp()`.
- **Score**: enemy points × a kill-chain multiplier (`chain`, `chainTimer`, `multiplier`). Best score persists.
- **Stages**: each stage plays a wave of enemies, then a boss fight with a health bar (`bossBarWrap`). Stage number selects the theme and unlocks enemy types.

## Conventions

- **Keep it a single file** unless the user asks for a restructure. The project deliberately has no build tooling; do not introduce a bundler, framework, or package.json without explicit approval.
- **Preserve existing style**: 2-space indentation, `const`/`let`, arrow functions for callbacks, single quotes in JS, semicolons at line ends. Match the surrounding block.
- **Tune in tables, not in logic**: prefer changing values in `DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, and `THEMES` over hard-coding numbers in `update()`/`draw()`.
- **Accessibility**: changes that add motion or flashing should honor `reducedMotion` (which also defaults from `prefers-reduced-motion`). Announce important state changes through `announce()`.
- **Mobile-first scaling**: the canvas is fixed at `BASE_W = 480`, `BASE_H = 720` and scaled by `resize()`. Coordinates are in base units; do not hard-code pixel sizes for the screen.
- **Persistence**: any new player setting should get a `skyfighter.*` storage key and must tolerate `localStorage` being unavailable or holding invalid values.
- **Don't break pause/game-over flow**: new timers or effects must stop while `paused` or when `gameOver` is set.

## Git workflow

- Develop on the branch designated for this session (currently `claude/gifted-tesla-tsulw0`). Do not push to other branches without explicit permission.
- Do not open pull requests unless the user asks for one.
- Commit messages in this repo are descriptive, present-tense summaries of the feature (see `git log`), with a short body listing the notable changes.

## Things to avoid

- Do not add external CDN scripts, fonts, or analytics to `index.html` without the user's approval; the game is intentionally self-contained.
- Do not commit generated or local-only files (editor configs, `node_modules`, screenshots from testing) unless asked.
- Do not change `localStorage` keys casually: renaming a `skyfighter.*` key resets players' saved best score and settings.
