# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a small static web project. Its only real content is **Sky Fighter**, a
Raiden-style vertical shoot-em-up written as a single HTML5 canvas page.

| File | Purpose |
| --- | --- |
| `index.html` | The entire game: markup, CSS (`<style>`, ~lines 10–361), and JavaScript (`<script>`, ~lines 422–end). |
| `README.md` | Placeholder README (title only). |
| `CLAUDE.md` | This file. |

There is no build step, no package manager, no bundler, no test suite, and no server
requirement. Open `index.html` in a browser to play.

## Working on the game

- **Edit `index.html` directly.** Keep the game as one self-contained file unless the
  user asks for a split. Do not add a framework or build tooling without a request.
- **Verify by running it.** There are no automated tests. For behaviour changes, load
  `index.html` in a browser (Playwright is available in the cloud environment) and check
  the affected flow: start, play, pause, bomb, stage change, boss, game over, best score.
- **Keep the IIFE wrapper.** All game code lives inside `(function () { 'use strict'; ... })();`.
  Nothing is exposed on `window`; add new globals only inside that scope.
- **Canvas is fixed at 480×720 logical pixels** (`BASE_W`, `BASE_H`) and scaled by `resize()`.
  Use the base coordinates in game logic, not CSS pixels.

## Code map (inside the `<script>`)

- **DOM refs** – all `getElementById` lookups are grouped at the top.
- **Persistence** – `localStorage` keys are prefixed `skyfighter.`:
  `bestScore`, `muted`, `difficulty`, `reducedMotion`. Keep that prefix for new keys.
- **Tuning tables** – `DIFFICULTIES` (spawn rates, enemy speed/fire chance, lives, bombs,
  boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES` (per-stage sky palettes),
  `ENEMY_TYPES` (grunt / interceptor / tank), `BOSSES` (six bosses, cycled by stage),
  `BOSS_PATTERNS` (bullet patterns). Prefer changing these tables over hard-coding numbers.
- **Audio** – a WebAudio `sfx` object built from `beep()` and `noiseBurst()`. `ensureAudio()`
  must run from a user gesture before any sound plays.
- **Input** – keyboard (`keys[e.code]`), mouse steering and click-to-fire on the canvas,
  touch joystick (`moveZone`) plus FIRE/BOMB buttons for mobile.
- **Game state** – `resetGame()` initialises state; `update(dt)` advances the simulation;
  `draw()` renders; `loop(now)` drives both via `requestAnimationFrame`.
- **Flow** – `loseLife()`, `endGame()`, `togglePause()`, `killBoss()`, `applyPowerUp()`.

## Conventions

- Plain ES2015+ JavaScript, `const`/`let`, no dependencies.
- Respect the **reduced motion** toggle: screen shake, hit flash, and vignette pulse are
  gated on `reducedMotion`. New visual effects that move the screen should be gated too.
- Accessibility: announce important state changes through `announce()` (the `#srLive`
  region). Buttons need `title` or visible text.
- Keep touch and mouse/keyboard paths both working when touching input code.
- Match the existing code style (2-space indent, single quotes, semicolons).

## Git

- Development branch for this work: `claude/gifted-tesla-pl8zb9`. Push there with
  `git push -u origin <branch>`.
- Do not open a pull request unless the user asks for one.
- Commit messages are imperative and descriptive. The repo history currently has two
  commits: the initial commit and the Sky Fighter import.
