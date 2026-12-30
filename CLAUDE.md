# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is a small, dependency-free browser game called **Sky Fighter**, a Raiden-style vertical shoot-em-up.

- `index.html` — the entire game: markup, CSS (`<style>` block), and JavaScript (one IIFE in a `<script>` block). There is no build step, no package manager, and no test suite.
- `README.md` — minimal project readme.

To run it, open `index.html` in a browser. There is nothing to install.

## Repository layout

- `index.html` (~1,670 lines)
  - `<style>` (around lines 10–362): layout, HUD, touch controls, responsive sizing, reduced-motion styles.
  - Markup (from about line 363): `<canvas id="gameCanvas">`, HUD, menu/overlay panels, difficulty buttons, touch controls (`fireBtn`, `bombBtn`, `moveZone`), and icon buttons (`muteBtn`, `motionBtn`, `pauseBtn`).
  - `<script>` (from about line 422): a single IIFE containing all game logic.
- `.git/` — git metadata. The project's default development branch is not `main`; see Git workflow below.

## Architecture of the game script

Within the IIFE, the code is organized roughly as follows:

- **Config constants**: `DIFFICULTIES` (spawn rates, enemy speed and shooting chance, starting lives and bombs, boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES` (six sky palettes that cycle by stage), `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`), and `BOSSES` (six bosses: VANGUARD, BEHEMOTH, SPECTER, DREADNOUGHT, WRAITH, TITAN).
- **Persistence** (`localStorage`): keys are `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, and `skyfighter.reducedMotion`. Reduced motion defaults to the `prefers-reduced-motion` media query when no saved value exists.
- **Audio**: a lazily created `AudioContext` (`ensureAudio`), with synthesized sound via `beep()` and `noiseBurst()`. Stereo panning uses `panFor()`. All sound is generated in code; there are no audio files.
- **Input**: keyboard (`keys[e.code]`), a touch joystick (`joystickStart/Move/End`), fire and bomb buttons, and mouse aiming on the canvas (`canvasPointFromEvent`).
- **Responsive scaling**: `resize()` fits a fixed `BASE_W × BASE_H` (480 × 720) logical canvas to the window.
- **Game state and loop**: `resetGame()` initializes state. `update(dt)` advances the simulation each frame. Drawing uses helpers such as `drawPlane`, `drawBossShip`, and the theme/cloud/sun background.
- **Entities and combat**: `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp` (types: `life`, `bomb`, `weapon`), `fireWeapon`, `useBomb`, combo handling (`addScore`, `breakChain`), and explosions and screen shake.
- **Boss attacks**: `BOSS_PATTERNS` is an array of per-boss attack sequences built from helpers such as `fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, and `fireDoubleRing`.
- **Accessibility**: `announce()` writes to a live region. The reduced-motion toggle disables screen shake, flashes, and pulses via a `reduced-motion` body class. `trackPerf()` monitors frame timing.

## Conventions

- Keep the game as a single self-contained `index.html` unless the user asks for a restructure. Do not introduce a build system, bundler, framework, or external runtime dependencies without an explicit request.
- Match the existing code style: 2-space indentation, `const`/`let`, arrow functions for callbacks, and small named helper functions.
- Game tuning lives in the config constants at the top of the script (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`). Prefer changing those over hardcoding numbers in logic.
- Preserve the `localStorage` key names; changing them would reset players' saved best score, mute, difficulty, and motion settings.
- Keep touch and keyboard controls working together. Any new control needs both paths, and touch buttons call `preventDefault()` on `touchstart`/`touchend`.
- Do not add user-identifying data, analytics, or network calls.

## Verifying changes

There is no automated test suite or linter configured. To verify a change:

1. Open `index.html` in a browser (or serve the directory with any static server) and play through a few stages on each difficulty.
2. Check the console for errors, especially during boss fights and when toggling mute, reduced motion, and difficulty.
3. Test touch controls with browser device emulation if the change touches input or layout.
4. For headless checks, Playwright with the pre-installed Chromium works well. Take screenshots at `deviceScaleFactor: 2` when reviewing visuals.

## Git workflow

- Development branch for Claude Code work in this environment: `claude/gifted-tesla-25gm1x`.
- Commit with clear messages describing the gameplay or code change. Push with `git push -u origin <branch>`.
- Do not open a pull request unless the user explicitly asks for one.
- Do not force-push shared branches.
