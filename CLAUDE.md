# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-em-up built as a single self-contained HTML5 canvas page.

- `index.html` (~1670 lines): the entire game — markup, CSS (inline `<style>`), and JavaScript (one IIFE inside an inline `<script>`).
- `README.md`: placeholder text; not documentation of the game.

There is no build step, no package manager, no bundler, no test suite, and no server-side code. Do not add one unless asked.

## Running it

Open `index.html` directly in a browser, or serve the folder with any static server (e.g. `python3 -m http.server`). Nothing needs to be installed.

## Architecture of `index.html`

Everything lives in one IIFE (`(function () { 'use strict'; ... })();`). Keep new code inside it so globals stay clean.

Rough order inside the script:

1. **DOM references** — `document.getElementById` lookups for every HUD, overlay, and touch element. If you add a UI element, add its id in the markup and fetch it here.
2. **Storage keys** — `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED`, all prefixed `skyfighter.`.
3. **Adaptive performance** — `trackPerf()` samples frame time and steps a `quality` level (0 full, 1 medium, 2 low) to shed visual cost on slow devices.
4. **Tuning tables** — the main levers for balance:
   - `DIFFICULTIES` (spawn rate, enemy speed, enemy fire chance, starting lives/bombs, boss HP multiplier)
   - `KILLS_PER_STAGE` (kills needed to advance a stage)
   - `THEMES` (per-stage sky palette and name)
   - `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`; `minStage` gates when each appears)
   - `BOSSES` (name, colors, HP multiplier; picked by `(stage - 1) % BOSSES.length` in `spawnBoss()`)
5. **Persistence** — best score, mute, difficulty, and reduced-motion are read from `localStorage` at startup and written on change. Every access should tolerate storage being unavailable.
6. **Audio** — a Web Audio synth (`ensureAudio`, `beep`, `noiseBurst`, and an `sfx` object). No audio files. Audio starts only after a user gesture (`ensureAudio()` is called from input handlers).
7. **Input** — keyboard (`keys[e.code]`), mouse (steer and fire), and touch (virtual joystick on the left, FIRE and BOMB buttons). `touchControls` is shown only on touch devices.
8. **Game state** — `resetGame()` initializes `player`, `bullets`, `enemies`, boss state, power-ups, and counters. `update(dt)` advances the simulation; `draw()` renders it. `loop(now)` is the `requestAnimationFrame` driver; `dt` is clamped to 50 ms.
9. **Weapons** — `fireWeapon()` implements two weapon types: `vulcan` (spread shot, up to 3 bullets) and `laser` (piercing, 1–3 lanes). Weapon level is `player.level` (1–3).
10. **Bosses** — `BOSS_PATTERNS` holds the bullet-pattern functions (radial, aimed spread, columns, spiral, cross, homing, double ring). `updateBoss()` picks patterns; `killBoss()` advances the stage.
11. **Power-ups** — `maybeSpawnPowerUp()` drops `life`, `bomb`, or `weapon` pickups; `applyPowerUp()` applies them.

## Conventions

- **Single file.** Keep the game in `index.html`. Do not split out JS/CSS files or add a build step unless the user asks for it.
- **Plain JavaScript and CSS.** No frameworks, no npm dependencies, no transpilation. Use `const`/`let`, arrow functions, and template literals in the same style as the existing code.
- **Frame-rate independence.** Movement and timers should use `dt` (seconds), not per-frame counts.
- **Respect the existing comment banners** (`// ---------- Section ----------`) and add new sections in the same style.
- **Accessibility is part of the feature set.** Keep `announce()` / the `srLive` region in use for status changes, keep keyboard controls working, and honor `reducedMotion` for shake, flashes, and similar effects.
- **Mobile must keep working.** Any new control needs a touch path, and layouts are scaled to a `480×720` logical canvas (`BASE_W`, `BASE_H`) via `resize()`.
- **Keep the HUD and overlay ids in sync** between markup and script. A missing id fails silently at the first `.textContent` or `.classList` call.

## Making changes

- Read the relevant section before editing; the file is large, so search for the function or table name rather than reading end to end.
- Balance changes belong in the tuning tables above, not scattered through the update logic.
- Verify by opening the page in a browser (or the `run` skill / Playwright) and playing through: start, fire, bomb, pause/resume, a stage transition, a boss fight, and game over. Check the browser console for errors. There are no automated tests.
- After a game-over, `localStorage` should hold the best score; confirm it persists across reload.

## Git

- Develop on the branch assigned for this session (currently `claude/gifted-tesla-yniozn`). Do not push to other branches without explicit permission.
- Do not create pull requests unless the user explicitly asks for one.
- Commit messages should describe the gameplay or code change in the imperative mood, in the style of the existing history (e.g. "Add Sky Fighter: ...").
