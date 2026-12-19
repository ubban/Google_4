# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs as a single-page HTML5 canvas app.

- `index.html` — the entire game: markup, CSS (`<style>`), and JavaScript (`<script>`), all inline. There is no build step, no bundler, and no package manager.
- `README.md` — minimal placeholder.

There are no tests, no linter config, and no dependencies to install.

## Running the game

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`) and visit it.
- For a quick headless check, load the page with Playwright (Chromium is pre-installed in the cloud environment) and take a screenshot.

## Code layout (`index.html`)

The inline script is one IIFE (`(function () { 'use strict'; ... })()`). Major sections, roughly in file order:

- **DOM refs and storage keys** — element lookups at the top; `localStorage` keys are prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`).
- **Config tables** — `DIFFICULTIES` (easy/normal/hard: spawn rate, enemy speed and fire chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses, cycled by stage), `BOSS_PATTERNS`.
- **Audio** — a small WebAudio synth (`beep`, `noiseBurst`); audio is initialized lazily via `ensureAudio()` on the first user gesture.
- **HUD / UI helpers** — `renderHearts`, `renderBombs`, combo popups, stage banner, screen shake, flash effects, `announce()` for screen readers.
- **Input** — keyboard listeners on `window`, a virtual joystick and fire/bomb buttons for touch, and mouse-drag on the canvas.
- **Game state** — `resetGame()` initializes state; `update(dt)` advances the simulation; `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `fireWeapon`, `useBomb`, `applyPowerUp`, `updateBoss`, `killBoss`, `loseLife`, `endGame`, `togglePause`.
- **Boss attack patterns** — `fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`.
- **Rendering** — `draw()` and helpers (`drawPlane`, `drawBossShip`, `drawClouds`), called from `loop(now)`, which is the `requestAnimationFrame` driver.

## Controls

- **Keyboard:** arrows or WASD to move; Space to fire (hold); X, Shift to drop a smart bomb; P or Escape to pause.
- **Touch:** left-side joystick to move, right-side fire and bomb buttons.
- **Mouse:** move the cursor over the canvas to steer.

## Conventions

- Keep the game as a single self-contained `index.html` unless the user asks for a restructure. Do not introduce a build tool or framework without being asked.
- Keep the code inside the existing IIFE and `'use strict'` style. Use `const`/`let`, not `var`.
- Tune gameplay through the config tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coding magic numbers in update/draw logic.
- Preserve the mobile-first layout: the `<meta name="viewport">` settings, `touch-action: none`, and the safe-area insets in the CSS should stay intact. Check that layout still works at phone width when changing HUD or overlay markup.
- Any `localStorage` access should stay wrapped so the game still runs if storage is blocked or unavailable (private windows, disabled site data).
- Respect the `reducedMotion` setting when adding new screen-shake, flash, or particle effects.

## Verifying changes

There is no automated test suite. After a change:

1. Open the game in a browser (or load it via Playwright) and confirm there are no console errors.
2. Start a run, check movement, firing, a bomb, a power-up pickup, and a pause/resume.
3. For boss or stage changes, confirm the stage banner and boss health bar still render.
4. For layout or CSS changes, check at a phone-sized viewport as well as desktop.

## Git

- Development branch for this work: `claude/gifted-tesla-u7qsc7`. Push there with `git push -u origin <branch>`.
- Do not open a pull request unless explicitly asked.
- Commit messages should describe the gameplay or code change in the imperative mood.
