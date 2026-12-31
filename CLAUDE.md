# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small static web project. Its only app is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser on a single HTML5 `<canvas>`.

## Repository layout

| Path        | Purpose                                                                 |
| ----------- | ----------------------------------------------------------------------- |
| `index.html` | The entire game: inline CSS (`<style>`), markup, and inline JS (`<script>`). No build step, no dependencies. |
| `README.md`  | Minimal project readme.                                                 |
| `CLAUDE.md`  | This file.                                                              |

There is no package manager, bundler, test suite, or linter configured. Everything lives in `index.html`.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Code structure of `index.html`

- **Markup/CSS**: a fixed full-screen `#container` holding `#gameCanvas`, a HUD (`#hud`: score, best, multiplier, weapon, hearts, bombs), an `#overlay` for menus and results, touch controls (`#touchControls`: joystick, fire, bomb), a boss bar, a `#vignette` damage effect, and a `#srLive` region for screen readers.
- **Script**: a single IIFE with `'use strict'`. Sections, in order of appearance:
  - DOM references and `STORAGE_*` keys (localStorage: best score, mute, difficulty, reduced motion).
  - Adaptive performance (`trackPerf`): drops a `quality` level when frame time is high.
  - Tuning tables: `DIFFICULTIES`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`, and `KILLS_PER_STAGE`.
  - Audio: lazily created `AudioContext` (`ensureAudio`), with `beep` and `noiseBurst` helpers feeding the `sfx` object.
  - Input: keyboard (`keys`), pointer and touch joystick handling, and `canvasPointFromEvent`.
  - Game state: `resetGame`, `update(dt)`, `draw()`, `loop(now)` driven by `requestAnimationFrame`. `dt` is clamped to 50 ms.
  - Gameplay helpers: spawning (`spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`), weapons (`fireWeapon`), bombs (`useBomb`), power-ups (`applyPowerUp`), boss attacks (`fire*` pattern functions, `updateBoss`, `killBoss`), and `loseLife` / `endGame` / `togglePause`.

## Gameplay reference (for keeping code and docs in sync)

- **Controls**: move with arrow keys / `A`–`D`, the mouse (drag on the canvas), or the touch joystick. Fire with `Space`, holding the mouse button on the canvas, or the touch Fire button. `X` or `Shift` drops a smart bomb (touch: Bomb button). `P` or `Esc` pauses.
- **Difficulty** (`easy`, `normal`, `hard`): sets spawn rate, enemy speed, enemy fire chance, starting lives and bombs, and boss HP multiplier.
- **Enemies**: `grunt`, `interceptor` (weaves), and `tank` (4 HP, appears from stage 2).
- **Stages**: 18 kills advance the stage. Each stage uses the next theme in `THEMES`; bosses are drawn from `BOSSES` and fight with patterns from `BOSS_PATTERNS`.
- **Power-ups**: `life`, `bomb`, and `weapon`. A weapon power-up raises the weapon level up to 3, then toggles between `vulcan` and `laser`.
- **Scoring**: base points per enemy type, with a combo chain/multiplier (`addScore`, `breakChain`).

## Conventions

- Keep the game self-contained in `index.html` unless the user asks for a split. Do not add a build step or external dependencies without a clear request.
- Keep tuning values in the existing constant tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coding them in logic.
- Preserve accessibility hooks: the `#srLive` announcements, the reduced-motion toggle (`body.reduced-motion`), and the `prefers-reduced-motion` default.
- Use the `skyfighter.*` localStorage keys for persisted settings; do not rename them, since that would reset players' saved data.
- Preserve the `'use strict'` IIFE scope. Do not expose new globals.
- Keep the HUD and touch controls working at small viewport sizes; test layout changes at phone and desktop widths.

## Verifying changes

There are no automated tests. To verify a change:

1. Load `index.html` in a browser (or via a static server) and check the browser console for errors.
2. Start a game, then exercise the changed path: movement, firing, bombs, pause, stage transition, boss fight, and game over.
3. Reload the page and confirm best score, mute, difficulty, and reduced-motion settings persist.

## Git workflow

- Develop on the branch assigned for the session; do not push to other branches without permission.
- Write clear, present-tense commit messages describing the gameplay or code change.
- Do not create pull requests unless explicitly asked.
