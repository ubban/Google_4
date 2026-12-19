# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is a small, dependency-free browser game, **Sky Fighter**: a Raiden-style
vertical shoot-em-up. The entire game lives in one file, `index.html`
(inline `<style>` and one inline `<script>`, drawn on a `<canvas id="gameCanvas">`).

- `README.md` is a placeholder with no setup or build steps.
- There is no package manager, build step, bundler, test suite, or linter.

## Running the game

Open `index.html` directly in a browser, or serve the folder with any static server
(for example `python3 -m http.server` from the repo root) and visit it on localhost.

## Code layout (`index.html`)

- **Markup and CSS** (roughly lines 1–420): HUD pills (score, best, multiplier, weapon,
  hearts, bombs), overlay card, boss bar, touch controls, and a few effect layers
  (`vignette`, `flash`, `comboPop`, `stageBanner`).
- **Script** (starts around line 422): a single IIFE with `'use strict'`. Everything
  is private to that closure. Notable sections, in order:
  - DOM lookups and constants: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES`,
    `ENEMY_TYPES`, `BOSSES`, `STORAGE_*` keys.
  - Audio: `ensureAudio`, `beep`, `noiseBurst`. Sound is synthesized with the Web Audio API,
    so there are no audio files.
  - Input: keyboard (`keys` map), touch joystick and fire/bomb buttons, and mouse.
  - Game state and loop: `resetGame`, `update(dt)`, `draw()`, `loop(now)` (driven by
    `requestAnimationFrame`).
  - Combat: enemy and boss spawning, `fireWeapon`, `useBomb`, `BOSS_PATTERNS` (bullet
    patterns), `killBoss`, `loseLife`, `endGame`.
  - Persistence and settings: `localStorage` for best score, mute, difficulty, and
    reduced motion.

## Controls (for reference when testing)

- Move: arrow keys / WASD (keyboard), joystick (touch), or the mouse on the canvas.
- Fire: hold Space, click the canvas (mouse), or hold the fire button (touch).
- Bomb: `X` or Shift.
- Pause: `P` or Escape.

## Conventions

- Keep the game as a single self-contained HTML file unless the user asks for a split.
  Do not add external network dependencies, CDN scripts, or a build step without asking.
- Keep the existing style: 2-space indentation, `const`/`let`, arrow functions for
  event handlers, and short helper functions with descriptive names.
- Gameplay tuning belongs in the constants at the top of the script (`DIFFICULTIES`,
  `BOSSES`, `ENEMY_TYPES`, `KILLS_PER_STAGE`) rather than scattered magic numbers.
- Persisted values use the `skyfighter.*` `localStorage` key prefix. Wrap new storage
  reads with sensible defaults, since private browsing or blocked storage can throw.
- Mobile matters: the viewport meta disables user scaling, and touch controls appear on
  touch devices. Test layout changes at phone width as well as desktop.
- Respect the reduced-motion setting when adding new screen shake, flashes, or
  particle effects.

## Verifying changes

There are no automated tests. To verify a change:

1. Open the page in a browser (or serve it locally) and check the console for errors.
2. Play through a few waves, including a boss fight, and check the HUD, score, and
   game-over flow.
3. Check pause/resume, mute, difficulty switching, and reduced-motion toggles.
4. For layout or touch changes, check a phone-sized viewport.

## Git

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-iig3m5`).
- Do not open pull requests unless the user asks for one.
