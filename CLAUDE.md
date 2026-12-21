# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small static web project. Its only game is **Sky Fighter**, a Raiden-style vertical shoot-'em-up written as a single-page HTML5 canvas app.

- Entry point: `index.html` (all HTML, CSS, and JavaScript live in this one file).
- `README.md`: minimal placeholder.
- There is no build step, no package manager, no dependencies, and no test suite.

## Running the project

No install is needed. Either:

- open `index.html` directly in a browser, or
- serve the directory with any static server (for example `python3 -m http.server`) and open the page.

Controls (also shown in the in-game hint):

- Mouse: move to steer, click to fire.
- Arrows / WASD: move. Space: fire. X or Shift: bomb. P or Esc: pause.
- Mobile: drag left to fly, tap FIRE, tap BOMB.

## Code layout inside `index.html`

- `<style>` (approximately lines 10–362): CSS for the canvas, HUD pills, hearts and bombs indicators, vignette, and overlay card. Colors and layout are inline here.
- `<body>` markup (approximately lines 363–421): the `#gameCanvas` element, HUD, overlays, and mobile controls.
- `<script>` (starts approximately line 422): one IIFE containing the whole game. Key sections, in order:
  - Storage keys (`skyfighter.*`) and persisted settings: best score, mute, difficulty, reduced motion.
  - Tuning tables: `DIFFICULTIES` (spawn rates, enemy speed and fire chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six boss designs), `BOSS_PATTERNS` (bullet-pattern functions).
  - Audio: lazily created `AudioContext` with `beep` and `noiseBurst` helpers and a `sfx` table.
  - Input: keyboard handlers, touch joystick, and canvas pointer mapping. The logical play area is `BASE_W` × `BASE_H` (480 × 720), scaled by `resize()`.
  - Game state and flow: `resetGame`, `update(dt)`, `applyPowerUp`, `useBomb`, `fireWeapon`, `loseLife`, `killBoss`, `endGame`, `togglePause`.
  - Rendering: `draw()`, `drawPlane`, `drawBossShip`, `drawClouds`, plus HUD helpers (`renderHearts`, `renderBombs`, `showComboPop`, `showStageBanner`, `screenShake`).
  - Main loop: `loop(now)` driven by `requestAnimationFrame`.

## Gameplay model (for reference when changing rules)

- Difficulty affects lives, bombs, spawn density, enemy speed, enemy fire chance, and boss HP.
- Weapons: Vulcan and Laser, each with three power levels, raised by weapon power-ups.
- Power-up types: `life`, `bomb`, `weapon`.
- Smart bombs clear the screen and damage bosses.
- Stages advance after `KILLS_PER_STAGE` kills; each stage ends in a boss fight with a health bar. Stage themes cycle through `THEMES`.
- Score uses a kill-chain multiplier (`addScore`, `breakChain`).
- Best score is saved to `localStorage` under `skyfighter.bestScore`.

## Conventions

- Keep the project dependency-free: vanilla HTML, CSS, and JavaScript only. Do not add a bundler, framework, or package manager unless the user asks for it.
- Keep the game in the single `index.html` file unless the user asks for a split. If you do split it, update this file.
- Tune gameplay through the existing constant tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coding new magic numbers in the update loop.
- Preserve mobile support (touch joystick and buttons) and the `viewport` / safe-area handling when changing layout.
- Respect the reduced-motion setting (`skyfighter.reducedMotion`) for any new screen shake, flashes, or large animations.
- Keep sound optional: new sounds should go through the existing `sfx` helpers and respect the mute setting.
- Avoid changing `localStorage` key names; they are player data.

## Verification

There are no automated tests or linters. To verify a change:

1. Open `index.html` in a browser (or serve it locally) and check the changed behavior by playing.
2. Check both desktop (keyboard and mouse) and a narrow/mobile viewport for layout and touch controls.
3. Check pause (P / Esc), a bomb (X / Shift), a game over, and a stage transition if the change touches them.
4. Check the browser console for errors.

Describe in your summary what you actually tested and what you could not test.

## Git

- Development branch for this work: `claude/gifted-tesla-ui4q77`. Push there; do not push to `main` without explicit permission.
- Write clear commit messages that describe the gameplay or code change.
- Do not open a pull request unless the user asks for one.
