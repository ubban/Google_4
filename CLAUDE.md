# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

**Google_4** is a small static web project. Its main deliverable is **Sky Fighter**, a
Raiden-style vertical shoot-em-up built as a single-file HTML5 canvas game.

| File         | Purpose                                                                 |
|--------------|-------------------------------------------------------------------------|
| `index.html` | The entire game: inline CSS (`<style>`), markup, and JavaScript (`<script>`). |
| `README.md`  | Minimal project readme.                                                 |
| `CLAUDE.md`  | This file.                                                              |

There is no build step, package manager, test suite, or server-side code. Nothing needs
to be installed. Open `index.html` directly in a browser, or serve the folder with any
static file server (e.g. `python3 -m http.server`) to run it.

## Repository layout and conventions

- **Single-file app.** Keep CSS, markup, and JS inside `index.html` unless the user asks
  for a split. Do not introduce a bundler, framework, or npm dependencies without asking.
- **Vanilla JS, no modules.** The game script is one IIFE (`(function () { 'use strict'; ... })();`)
  so nothing leaks onto `window`. Preserve that pattern.
- **Canvas rendering** is done in `draw()` each frame; state is updated in `update(dt)`.
  `dt` is clamped to 50 ms in the loop so tab switches do not cause large jumps.
- **Persistence** uses `localStorage` with keys prefixed `skyfighter.`:
  `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`,
  `skyfighter.reducedMotion`. Keep the prefix when adding keys.
- **Audio** is synthesized with the Web Audio API (`beep`, `noiseBurst`, `ensureAudio`).
  No audio files are shipped. `ensureAudio()` must run from a user gesture.
- **Accessibility:** the page has a polite live region (`#srLive`, via `announce()`), a
  `prefers-reduced-motion` check that toggles screen shake, flashes and pulses, and
  labelled icon buttons. Keep these working when changing UI.
- Commit messages in this repo are written as short imperative subjects with a descriptive body.

## Game architecture (`index.html`)

Major sections, in the order they appear in the script:

1. **DOM references and constants**: storage keys, `DIFFICULTIES`, `KILLS_PER_STAGE` (18),
   `THEMES` (six stage backdrops), `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`),
   `BOSSES` (six bosses with per-boss palette and HP multiplier).
2. **Settings**: mute, reduced motion, difficulty (`setDifficulty`), and best score.
3. **Audio**: `ensureAudio`, `beep`, `noiseBurst`, and per-sound helpers.
4. **Layout**: `resize()` scales a fixed `BASE_W × BASE_H` (480 × 720) logical canvas to the window.
5. **Input**: keyboard (`keys` map), mouse steering and click-to-fire on the canvas,
   and touch controls (left joystick zone, FIRE, BOMB).
6. **State and reset**: `resetGame()` initializes player, lists of entities, stage, and score.
7. **Drawing helpers**: `drawPlane`, `drawBossShip`, `drawClouds`, and `draw()`.
8. **Spawning and combat**: `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `spawnExplosion`,
   `fireWeapon`, `useBomb`, `addScore` and the kill-chain multiplier (`breakChain`).
9. **Update loop**: `update(dt)` (player, enemies, bullets, collisions, stages),
   `applyPowerUp`, and boss attack patterns in `BOSS_PATTERNS`, driven by `updateBoss`.
10. **Lifecycle**: `loseLife`, `killBoss`, `endGame`, `togglePause`, and the `loop(now)` rAF driver.

### Gameplay rules worth knowing

- Difficulty sets lives, starting bombs, spawn rate, enemy fire chance, and boss HP.
  Easy: 4 lives, 3 bombs. Normal and Hard: 3 lives, 2 bombs.
- Stages advance after `KILLS_PER_STAGE` kills, and each stage ends in a boss fight.
  Stage backdrops cycle through `THEMES`.
- Weapons are Vulcan or Laser, each with three power levels. The weapon power-up raises
  the level up to 3; past level 3 it switches weapon and resets to level 1 (`applyPowerUp`).
  Other power-ups grant a bomb (up to max) or an extra life (up to max).
- Smart bombs clear enemy bullets and enemies on screen and deal 24 damage to the boss.
- Score uses a kill-chain multiplier that resets via `breakChain()`.
- Best score is written to `localStorage` on game over when beaten.

### Controls (also shown on the title overlay)

- Mouse: move to steer, click/hold to fire. Keyboard: arrows or WASD move, Space fires.
- Bomb: `X` or either Shift key.
- Pause: `P` or `Esc`.
- Touch: drag in the left zone to fly, tap FIRE, tap BOMB.

## Working in this repo

- **Make small, targeted edits.** Use `Edit` on `index.html` rather than rewriting the file.
  The file is about 1,670 lines, so search with `grep -n` before reading large ranges.
- **Verify in a browser.** There are no automated tests. For gameplay or UI changes, load
  the page in a browser (Playwright/Chromium is available in the cloud environment) and
  check the change visually or by driving the game. Check the browser console for errors.
- **Keep the game playable on mobile.** Touch handlers use `passive: false` where they
  call `preventDefault()`. Do not break the touch layout when changing the HUD.
- **Don't add files** beyond what the task needs. Keep this CLAUDE.md current when the
  architecture, controls, or conventions change.

## Git

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-f7hl1s`).
  Do not push to `main` without explicit permission.
- Do not open a pull request unless the user asks for one.
