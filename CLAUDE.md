# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up written as a single self-contained HTML5 canvas page:

- `index.html` (~1,670 lines): all markup, CSS (`<style>`, ~lines 10–420) and JavaScript (`<script>`, ~lines 422 onward) in one file.
- `README.md`: a one-line placeholder title.

There is no package manager, build step, bundler, test suite, linter, or CI config. Nothing needs installing. To run the game, open `index.html` in a browser (or serve the directory with any static server).

## Repository layout and conventions

- Keep the game as a single HTML file unless the user asks for a split. Don't add a build system, framework, or npm dependencies without being asked.
- Stay with vanilla JS, the Canvas 2D API, and the Web Audio API that the file already uses.
- The whole game lives inside one IIFE (`(function () { 'use strict'; ... })();`). Keep new code inside it; don't leak globals.
- Follow the existing naming: `camelCase` for functions and variables, `UPPER_SNAKE_CASE` for constants, and `STORAGE_*` prefixed keys for `localStorage`.
- Match the existing code style (2-space indentation, single quotes, semicolons, arrow functions for callbacks).

## Game architecture (inside `index.html`)

Key sections, in the order they appear in the script:

- **DOM refs**: `const xxxEl = document.getElementById(...)` at the top. Add new element refs there.
- **Storage keys**: `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. Changing a key's name orphans saved player data, so only do it deliberately.
- **Config tables**:
  - `DIFFICULTIES` (easy / normal / hard): spawn timing, enemy speed, shoot chance, lives, starting bombs, boss HP multiplier.
  - `KILLS_PER_STAGE = 18`: kills needed before a stage boss appears.
  - `ENEMY_TYPES`: `grunt`, `interceptor`, `tank`, each gated by `minStage`.
  - `BOSSES`: six boss designs, cycled by `(stage - 1) % BOSSES.length`.
  - `THEMES`: background palettes, cycled per stage.
- **Canvas**: fixed logical size `BASE_W = 480`, `BASE_H = 720`. `resize()` scales the displayed canvas to fit the viewport, up to 1.6×. Game coordinates always use the base size.
- **Audio**: `sfx` object built on Web Audio (`beep`, `noiseBurst`, and named effects such as `stageClear`, `powerup`, `uiClick`). Audio starts lazily through `ensureAudio()`, which browsers require to follow a user gesture. Respect `muted`.
- **Input**:
  - Keyboard: arrows/WASD move, Space fires, X / Shift bomb, P / Escape pause.
  - Touch: joystick in `moveZone`, plus `fireBtn` and `bombBtn`. Touch controls appear only on touch devices.
  - Mouse: `canvas` mousemove and mousedown.
  - Input state lives in the `keys` map, `firing`, and the joystick vectors.
- **Gameplay loop**: `update(dt)` runs game logic each frame, and `draw()` renders it. Use `frame` for time-based visuals. The game is paused with `togglePause()`, which uses the `paused` and `running` flags.
- **Weapons and power-ups**: `applyPowerUp(type)` handles `life`, `bomb`, and `weapon`. Weapons are `vulcan` and `laser`, each with 3 levels. Collecting a weapon power-up raises the level, then switches weapon and resets to level 1.
- **Bosses**: `spawnBoss()`, `updateBoss(dt)`, `killBoss()`. Boss attacks are pattern functions such as `fireRadial`, `fireAimedSpread`, `fireCross`, and `fireDoubleRing`.
- **Accessibility and comfort**: a reduced-motion toggle (`reducedMotion`, defaulting to `prefers-reduced-motion`) disables screen shake, flash, and pulse effects. `announce()` writes to an `aria-live` region. Keep both working when you add visual effects.
- **Game flow**: `resetGame()`, `loseLife()`, `endGame()`, and `killBoss()` advance stages. `endGame()` saves the best score.

## Working rules for this repo

- **Verify in a browser.** There are no automated tests, so after changing gameplay, rendering, or UI, open the page in a browser (or use Playwright with the preinstalled Chromium) and check that it loads with no console errors. Check the affected paths: start, pause, bomb, a boss fight, and game over.
- **Check both input modes.** Changes to controls should work with keyboard and touch. Changes to layout should work at phone width, since the HUD and touch controls are sized with `clamp()` and `vw`.
- **Keep the feel tuned.** Numeric balance lives in the config tables above. Prefer adjusting those over changing the logic that uses them.
- **Don't break saved state.** Renaming a `STORAGE_*` key or changing how the best score is stored affects existing players.
- **Keep the diff small.** This is a single-file project, so a focused edit is easier to review than a restructure.

## Git and branches

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-zgffbg`). Don't push to other branches without explicit permission.
- Commit messages describe the change in the imperative mood, with a short summary line and a body for anything non-trivial.
- Don't create pull requests unless the user explicitly asks for one.
- Never commit secrets or local config files such as `.env` or `.claude/settings.local.json`.

## Updating this file

Update `CLAUDE.md` when the project's structure, commands, or conventions change, for example when a build step or test suite is added, when files are split out of `index.html`, or when a new game system is added. Keep it accurate and short. Don't document things that are obvious from reading the code.
