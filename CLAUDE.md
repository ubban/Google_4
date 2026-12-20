# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is a single-page HTML5 canvas game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up. The entire game lives in one file, `index.html` (inline `<style>` and one inline `<script>` IIFE). `README.md` is a placeholder with no setup instructions.

There is no build system, package manager, bundler, test suite, or linter. Do not add one unless asked.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- There are no automated tests. Verify changes by playing the game in a browser, and check the console for errors. For layout changes, check both desktop and phone-sized viewports.
- The game uses no external scripts, fonts, or network requests. Keep it that way: everything stays inline in `index.html`.

## Code layout (`index.html`)

- **`<style>`**: HUD, overlay card, joystick, and control-zone styles. The canvas is sized by JS in `resize()`.
- **`<body>`**: DOM for HUD (`#hud`, `#hearts`, `#bombs`, `#score`, `#best`, `#mult`, `#bossBarWrap`), the `#overlay` title/pause/game-over card, mobile controls (`#moveZone`, `#joystickBase`, `#fireBtn`, `#bombBtn`, `#pauseBtn`, `#muteBtn`, `#motionBtn`), and `#gameCanvas`.
- **`<script>`** (single IIFE), roughly in this order:
  - Persistence keys: `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`.
  - Tuning tables: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses, picked by `(stage - 1) % BOSSES.length`).
  - Audio: lazily created `AudioContext` (`ensureAudio`), with `beep` and `noiseBurst` helpers and an `sfx` object.
  - Input: keyboard (`keys`), mouse, touch joystick, and optional device motion.
  - Game state and loop: `resetGame`, `update(dt)`, `draw()`, `loop(now)`.
  - Combat: `fireWeapon`, `useBomb`, `applyPowerUp`, boss attack patterns (`BOSS_PATTERNS`, `updateBoss`, `killBoss`), `loseLife`, `endGame`, `togglePause`.

## Game rules (current behavior)

- **Logical resolution**: 480×720 (`BASE_W`×`BASE_H`), scaled to fit the window (max scale 1.6).
- **Controls**: mouse steers and clicks to fire; Arrows/WASD move; Space fires; X or Shift drops a bomb; P or Esc pauses. Mobile uses a left drag-joystick, a FIRE button, and a BOMB button.
- **Difficulty** (`easy` / `normal` / `hard`): changes spawn rate, enemy speed, enemy fire chance, starting lives and bombs, and boss HP multiplier.
- **Weapons**: Vulcan and Laser, each with 3 power levels. A weapon power-up raises the level; past level 3 it switches weapon and resets to level 1.
- **Power-ups**: extra life (capped at max), extra bomb (capped), weapon upgrade.
- **Bombs** clear the screen and damage bosses.
- **Score**: kill chain builds a score multiplier (`addScore`, `breakChain`).
- **Stages**: each stage is `KILLS_PER_STAGE` kills, then a boss fight with a health bar. Stage index changes the sky theme.
- **Best score** is saved to `localStorage`. All `localStorage` access is in plain try-less calls, so keep it wrapped if you touch it.

## Conventions

- Keep to the existing style: vanilla JS, no frameworks, `const`/`let`, two-space indentation inside the IIFE, and tuning values in the top-level constant tables rather than scattered through logic.
- Put new tunables in `DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, or `BOSS_PATTERNS` rather than hard-coding them.
- Keep the game self-contained in `index.html`. Do not introduce external assets or CDN links without asking.
- Respect the `reducedMotion` setting when adding screen shake, flashes, or particle effects.
- Keep touch support working when changing input or HUD layout (`touch-action: none` is set on the body and canvas).

## Git

- Development branch for this work: `claude/gifted-tesla-x4rafp`. Push there; do not push to other branches without explicit permission.
- Do not open pull requests unless explicitly asked.
