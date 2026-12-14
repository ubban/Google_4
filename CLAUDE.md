# CLAUDE.md

Guidance for Claude Code working in this repository.

## What this repo is

A small, dependency-free browser game, **Sky Fighter** (a Raiden-style vertical shoot-'em-up), contained in a single file:

- `index.html` (~1,670 lines): inline `<style>`, markup, and one inline `<script>` that runs the whole game on a `<canvas id="gameCanvas">`.
- `README.md`: placeholder title only.

There is no build step, package manager, test suite, linter, or CI config in the repo.

## Running it

Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`). No install is needed.

## Code layout inside `index.html`

- **Styles** (`<style>`, roughly lines 10–360): CSS for HUD, overlays, joystick and touch buttons, and the `body.reduced-motion` class.
- **Markup** (roughly lines 363–421): canvas, HUD stats (`weaponStat`, hearts, bombs, boss bar), overlays, difficulty buttons, mute/motion toggles, touch controls, and an ARIA live region (`srLive`) used by `announce()`.
- **Script** (from line ~422): everything is inside a single `(function () { 'use strict'; ... })()` wrapper, with `const` lookups for DOM elements. Key sections, in order:
  - Storage keys (`skyfighter.*`) and persisted settings: best score, mute, difficulty, reduced motion.
  - Adaptive quality: `trackPerf()` drops `quality` (0 full / 1 medium / 2 low) when frame time is slow.
  - Tuning tables: `DIFFICULTIES` (easy/normal/hard), `THEMES` (six stage palettes), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses, `hpMul` scales HP), `KILLS_PER_STAGE` (18).
  - Audio: WebAudio-generated tones and noise (`beep`, `noiseBurst`, `ensureAudio`), no audio files.
  - Input: keyboard, pointer/touch joystick (`joystickStart/Move/End`), and `canvasPointFromEvent`.
  - Game state: `resetGame`, `player`, `update`, `draw`, `loop`.
  - Weapons: `fireWeapon` with `vulcan` and `laser`, plus radial/spread/column/spiral/cross/homing/double-ring patterns used by bosses.
  - Bosses: `BOSS_PATTERNS` (one pattern list per boss), `spawnBoss`, `updateBoss`, `killBoss`.
  - Flow: `loseLife`, `endGame`, `togglePause`, `useBomb`, `addScore`, `breakChain`.

## Controls (as implemented)

- Keyboard: arrow keys / WASD to move, Space to fire, `X` or Shift to use a smart bomb, `P` or Escape to pause.
- Touch/pointer: on-screen joystick plus fire and bomb buttons.
- Mute and reduced-motion toggles are in the HUD; both persist via `localStorage`.

## Conventions to follow

- Keep the game in `index.html` unless the user asks for a split. Do not add a bundler, framework, or npm dependencies without asking.
- Tuning values live in the constant tables near the top of the script (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`). Prefer changing those over hard-coding numbers in the update loop.
- Respect `reducedMotion`: new screen shake, flashes, or particle effects should check it.
- Any new persistent setting uses a `skyfighter.`-prefixed `localStorage` key and goes through the existing `STORAGE_*` constants. Wrap storage access so the game still works when storage is blocked.
- Keep UI text that changes state announced through `announce()` for screen readers.
- Keep the layout working on phones (the viewport meta disables zoom; touch controls must stay reachable).

## Verifying changes

There are no automated tests. For gameplay or rendering changes, open the page in a browser (or use a headless Chromium with Playwright) and exercise the affected path: start a game, change difficulty, trigger the relevant weapon or boss, and check the browser console for errors. Say in your summary when verification was manual or was not done.

## Git

- Develop on the branch the session was given (currently `claude/gifted-tesla-rij1gp`). Do not push to other branches without permission.
- Do not open a pull request unless the user asks for one.
