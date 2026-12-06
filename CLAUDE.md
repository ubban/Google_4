# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is a small, dependency-free static web project. Its only app is **Sky Fighter**, a Raiden-style vertical shoot-em-up built as a single HTML5 canvas page.

- `index.html` (~58 KB): the entire game. CSS is in a `<style>` block (starts ~line 10), markup in the body, and all game logic in one IIFE inside a `<script>` block (starts ~line 422).
- `README.md`: minimal project title.
- No build step, package manager, test suite, or linter is configured.

## Running it

Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`). Nothing needs to be installed.

## Architecture of the game script

All code lives in one strict-mode IIFE. Key sections, in file order:

- **DOM refs**: `document.getElementById(...)` lookups at the top of the script. IDs used by the markup (`gameCanvas`, `overlay`, `hearts`, `bombs`, `touchControls`, `bossBarWrap`, etc.) must stay in sync with these lookups.
- **Persistence**: `localStorage` keys prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Every read/write should tolerate missing or blocked storage.
- **Adaptive performance**: `trackPerf` samples frame times and steps a `quality` level down or up. Visual effects should respect it.
- **Difficulty**: `DIFFICULTIES` table (spawn rate, enemy speed, fire chance, starting lives and bombs, boss HP multiplier). Selected via `setDifficulty`.
- **Stages and bosses**: `KILLS_PER_STAGE` controls wave progression, `THEMES` controls the sky palette per stage, `BOSSES` holds boss appearance and HP multipliers, and `BOSS_PATTERNS` holds the bullet patterns (radial, aimed fan, columns, spiral, cross, homing, double ring).
- **Audio**: a lazily created `AudioContext` (`ensureAudio`) with synthesized `beep` and `noiseBurst` helpers. No audio files are loaded. Browsers require a user gesture before audio starts, so `ensureAudio` is called from input handlers.
- **Input**: keyboard (`keys` map; `Space` fires, `KeyP`/`Escape` pause), mouse and pointer on the canvas (`canvasPointFromEvent`), and touch controls (`joystickStart/Move/End`, fire and bomb buttons).
- **Game state**: `resetGame()` initializes state. `update(dt)` advances the simulation, `draw()` renders it, and `loop(now)` drives both via `requestAnimationFrame`. `dt` is clamped to 50 ms.
- **Scoring**: `addScore`, a kill-chain multiplier (`breakChain` resets it), and power-ups via `maybeSpawnPowerUp` and `applyPowerUp` (weapon level, bomb, extra life).
- **Weapons and bombs**: `fireWeapon` (Vulcan/Laser, 3 power levels) and `useBomb` (clears the screen and damages bosses; limited count per difficulty).
- **Lives and game over**: `loseLife`, `endGame`, `togglePause`.
- **Accessibility**: `prefers-reduced-motion` is honored at startup and can be toggled (`updateMotionBtn`). Live announcements go through `announce()` into the `srLive` region.

## Conventions

- Keep the game as a single self-contained `index.html` unless the user asks for a split. Do not add a bundler, framework, or external dependencies without asking.
- Stay in vanilla JavaScript and CSS. Match the existing style: 2-space indentation, `const`/`let`, arrow functions for callbacks, and named constants in UPPER_SNAKE_CASE for tuning tables.
- Gameplay tuning belongs in the constant tables (`DIFFICULTIES`, `BOSSES`, `ENEMY_TYPES`, `THEMES`, `BOSS_PATTERNS`) rather than scattered magic numbers.
- Any new persistent value should use the `skyfighter.` key prefix and handle storage failures.
- Any new interactive control needs keyboard, pointer, and touch coverage, plus an accessible label, consistent with the existing HUD and touch buttons.
- Keep the layout working on phone widths; the canvas is sized from `BASE_W` x `BASE_H` (480 x 720) in `resize()`.

## Verification

There are no automated tests. To verify a change:

1. Open `index.html` in a browser (or serve it locally) and check the console for errors.
2. Play through the start, pause and resume, bomb, power-up, stage transition, boss fight, and game over paths for the touched area.
3. Check the desktop controls and, when touch code changes, the touch controls (a mobile-sized viewport works for this).
4. Confirm that `localStorage` values persist across reloads (best score, mute, difficulty, reduced motion).

For a scripted smoke test, a headless Playwright run against the file is reasonable, but do not add test tooling to the repo without asking.

## Git

- Develop on the branch assigned for the session. Do not push to other branches without permission.
- Commit messages should describe the gameplay or code change in plain words. Do not add pull requests unless the user asks.
