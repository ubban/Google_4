# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is a small, dependency-free web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up written as a single-file HTML5 canvas game.

| File | Purpose |
| --- | --- |
| `index.html` | The entire game: markup (`<body>`), CSS (`<style>`), and JavaScript (one `<script>` IIFE). |
| `README.md` | Minimal project readme. |
| `CLAUDE.md` | This file. |

There is no build step, no package manager, no bundler, and no test suite. Do not introduce any of these without a clear reason.

## Running the game

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- There is nothing to install or compile.

## Architecture of `index.html`

The file is organized top to bottom as:

1. **`<head>`**: viewport meta (mobile-locked, `viewport-fit=cover`), theme color, and an inline SVG favicon as a data URI.
2. **`<style>`**: all CSS, including the HUD (pill-style, heart lives, bomb counters), the glassmorphic overlay card, touch controls, and the `.reduced-motion` body class.
3. **`<body>`**: the `<canvas id="gameCanvas">`, HUD elements, overlay/title/stats screens, touch controls (`#touchControls`, `#moveZone`, joystick, fire and bomb buttons), and a screen-reader live region (`#srLive`).
4. **One `<script>` block**, wrapped in an IIFE with `'use strict'`. Inside it, roughly in this order:
   - DOM lookups (`const xEl = document.getElementById(...)`).
   - Persistence keys (`STORAGE_*`) and `localStorage` reads for best score, mute, difficulty, and reduced motion.
   - Tuning data: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES`, and `BOSS_PATTERNS`.
   - Audio: `ensureAudio()`, `beep()`, `noiseBurst()`, and the `EXPLODE_SFX` map. Audio is created lazily on the first user gesture.
   - HUD and feedback helpers: `renderHearts`, `renderBombs`, `flashHit`, `showComboPop`, `showStageBanner`, `screenShake`.
   - Layout and input: `resize()` (fixed `BASE_W` × `BASE_H` = 480 × 720 logical space, scaled to the viewport), keyboard handlers, and the virtual joystick and touch buttons.
   - Game state and logic: `resetGame()`, `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `fireWeapon`, `useBomb`, `update(dt)`, `applyPowerUp`, `updateBoss(dt)`, `killBoss`, `loseLife`, `endGame`, `togglePause`.
   - Rendering: `drawPlane`, `drawBossShip`, `drawClouds`, `draw()`.
   - Main loop: `loop(now)` runs on `requestAnimationFrame`, clamps `dt` to 0.05 s, and calls `update` and `draw` only while running and not paused.

Keep new code inside this IIFE and follow the existing naming and comment style (`// ---------- Section ----------` dividers).

## Game controls and rules (for reference when changing behavior)

- **Move**: arrow keys or WASD on keyboard; virtual joystick on touch screens.
- **Fire**: hold Space, or hold the fire button on touch.
- **Bomb**: X, Shift, or the bomb button. Bombs clear the screen and damage bosses.
- **Pause**: P or Escape.
- **Difficulty** (`easy` / `normal` / `hard`) sets spawn rate, enemy speed, enemy fire chance, starting lives and bombs, and a boss HP multiplier.
- **Progression**: each stage lasts `KILLS_PER_STAGE` (18) kills, then a boss fight. Stages cycle through `THEMES`.
- **Weapons**: Vulcan and Laser, each with power levels; power-ups raise weapon level, grant bombs, or grant extra lives.
- **Scoring**: kill chains build a score multiplier (`mult`); breaking the chain resets it.
- **Persistence**: `localStorage` keys are prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Wrap any new storage access in try/catch, since storage can be unavailable (private windows, blocked site data).

## Conventions

- **Single file**: keep HTML, CSS, and JS in `index.html` unless the user asks for a split. If the file is split, update this section.
- **No external dependencies**: do not add CDN scripts, frameworks, or fonts without asking. The game must work offline when the file is opened directly.
- **Tuning lives in data objects**: prefer adjusting `DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`, and `BOSS_PATTERNS` over hardcoding numbers in logic.
- **Frame-rate independence**: all movement and timers multiply by `dt` (seconds). Do not assume a fixed frame rate.
- **Accessibility**: respect `prefers-reduced-motion` (the `reducedMotion` flag and `.reduced-motion` class). Announce important state changes through `#srLive`. Keep touch targets large enough for phones.
- **Mobile**: the layout must work at phone width with no horizontal scroll. Test touch and keyboard paths when changing input code.

## Verifying changes

There is no automated test suite. Before claiming a change works:

1. Load `index.html` in a browser (or use Playwright with the pre-installed Chromium) and check the browser console for errors.
2. Start a game, play briefly, and exercise the path you changed: firing, bombs, pause, difficulty switch, stage transition, boss fight, and game over.
3. For layout or input changes, check both a desktop viewport and a phone-sized viewport.
4. Confirm `localStorage` persistence still round-trips (best score, mute, difficulty, reduced motion).

If you cannot run the game in a browser, say so explicitly and limit claims to what you verified by reading the code.

## Git and commits

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-ufib5w`). Do not push to other branches without explicit permission.
- Do not open a pull request unless the user asks for one.
- Commit messages in this repo use a short imperative subject line, followed by a body explaining the change in plain terms.
- Keep commits focused: one logical change per commit.
