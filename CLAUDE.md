# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

**Sky Fighter** is a single-page, Raiden-style vertical shoot-'em-up built as an HTML5 canvas game. The whole game lives in one file, `index.html` (inline `<style>` and one inline `<script>`). There is no build step, no bundler, no package manager, and no external dependencies.

`README.md` is a placeholder and contains no setup instructions.

## Repository layout

- `index.html` — the entire game: markup, CSS, and JavaScript.
- `README.md` — minimal placeholder.
- `CLAUDE.md` — this file.

## Running the game

No build or install is needed. Open `index.html` directly in a browser, or serve the directory with any static file server.

There is no test suite, linter, or CI configuration in the repo. Verify changes by playing the game in a browser, including the touch controls when relevant (the layout is designed for phones too).

## Code structure (`index.html`)

- **Markup**: a `<canvas id="gameCanvas">`, a pill-style HUD (score, best, multiplier, weapon, hearts, bombs), an overlay card for title/pause/game-over, a stage banner, a boss health bar, a vignette and flash layer for hit feedback, and on-screen touch controls (joystick, fire, bomb).
- **Styles**: one `<style>` block. Colors and layout are defined inline; the page is dark-mode only (`color-scheme: dark`).
- **Script**: one `<script>` containing a single IIFE with `'use strict'`. Everything is private to that closure. Key sections, in file order:
  - DOM references and persistence keys (`STORAGE_*` constants).
  - Settings tables: `DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`, and `KILLS_PER_STAGE`.
  - Audio: a small Web Audio `beep` / `noiseBurst` sfx layer, created lazily via `ensureAudio()` on user gesture.
  - Input: keyboard (`keys[e.code]`), a touch joystick, fire and bomb buttons, and mouse on the canvas.
  - Game state: `resetGame()` initializes the per-run variables (score, stage, kills, weapon, lives, bombs, and so on).
  - Entities and drawing: `drawPlane`, `drawBossShip`, `draw()`, and parallax `drawClouds`.
  - Simulation: `update(dt)` is the per-frame step. It handles spawning, collisions, power-ups, and boss logic. Boss attack patterns are the `fire*` helpers (radial, aimed spread, columns, spiral, cross, homing, double ring).
  - Flow: `loseLife()`, `killBoss()` (advances the stage), `endGame()`, and `togglePause()`.
  - Main loop: `loop(now)` drives `update` and `draw` via `requestAnimationFrame`.

### Gameplay model

- Stages progress by kills: after `KILLS_PER_STAGE` kills a boss spawns. Each stage picks its boss from `BOSSES` and its color/background from `THEMES` (both cycle with `(stage - 1) % length`).
- Boss HP scales with stage (`70 + stage * 35`), multiplied by the difficulty's `bossHpMul` and the boss design's `hpMul`.
- Weapons: Vulcan (default) and Laser, each with power levels. Smart bombs are limited and clear the screen while damaging bosses.
- A kill-chain score multiplier (`addScore`, `breakChain`) rewards consecutive kills.

### Persistence

Settings and the best score use `localStorage` under these keys (defined near the top of the script):

| Key | Meaning |
| --- | --- |
| `skyfighter.bestScore` | Best score across runs |
| `skyfighter.muted` | `'1'` when sound is muted |
| `skyfighter.difficulty` | Selected difficulty name (default `normal`) |
| `skyfighter.reducedMotion` | `'1'` / `'0'`; defaults from the OS `prefers-reduced-motion` setting when unset |

Changing a key name or its format will silently reset players' saved data. Treat these as a public contract.

### Accessibility

The page includes an `aria-live` region (`srLive`) fed by `announce()`, which reports stage changes, boss defeat, and game over. Preserve this when adding new state changes. Reduced motion (`reducedMotion`, initialized from the OS preference unless the user has set it) turns off hit flashes entirely and scales screen shake down via `screenShake()`.

## Conventions

- Keep everything in `index.html` unless there is a clear reason to split it. The single-file, no-build design is intentional.
- Stay within vanilla JS and the Canvas 2D API. Do not add dependencies or a build step without asking.
- Put tunable numbers in the existing settings tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coding them in logic.
- Frame-based motion should use the `dt` passed to `update(dt)`, not a fixed per-frame step, so the game stays consistent across refresh rates.
- Use `announce()` for any new player-facing state change so screen-reader users get the same information.
- Respect `touch-action: none` and the existing touch layout. Test changes at phone width; the viewport meta disables user scaling.
- Match the existing style: 2-space indentation, single quotes in JavaScript, and short section comments where the code is not obvious.

## Git workflow

- Development branch: `claude/gifted-tesla-gef2eg`. Commit and push work there.
- Do not open a pull request unless explicitly asked.
- Keep commit messages descriptive and focused on the gameplay or UI change.
