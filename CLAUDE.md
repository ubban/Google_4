# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a single-file, Raiden-style vertical shoot-'em-up that runs in the browser. There is no build step, no package manager, no framework, and no external assets.

- `index.html` — the entire game: inline CSS (`<style>`), markup (`<body>`), and one inline `<script>` wrapped in an IIFE with `'use strict'`.
- `README.md` — placeholder title only.

## Running the game

No build or install is needed. Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`) and visit it.

There is currently no test suite, linter, or CI configuration. Verify changes by playing the game in a browser (desktop keyboard/mouse and, ideally, touch layout).

## Code layout inside `index.html`

The script is organized in sections, roughly in this order:

1. **DOM references** — `const xxx = document.getElementById(...)` at the top of the IIFE. Every HUD element, overlay, and touch control is fetched here.
2. **Tuning constants** — `DIFFICULTIES` (spawn rates, enemy speed/shoot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES`.
3. **Persistence** — `localStorage` keys prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). All reads should tolerate missing or invalid values.
4. **Audio** — a WebAudio synthesizer (`ensureAudio`, `beep`, `noiseBurst`, `sfx`). There are no audio files; sounds are generated at runtime. `ensureAudio()` must be called from a user gesture.
5. **HUD and effects** — `renderHearts`, `renderBombs`, `showComboPop`, `showStageBanner`, `screenShake`, flash/vignette helpers.
6. **Input** — keyboard (`keys[e.code]`), touch joystick and fire/bomb buttons, and mouse via `canvas`.
7. **Game state and lifecycle** — `resetGame`, `update(dt)`, `draw()`, `loseLife`, `endGame`, `togglePause`, and the `loop(now)` rAF driver.
8. **Entities and combat** — `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `applyPowerUp`, `fireWeapon`, `useBomb`, scoring/combo logic (`addScore`, `breakChain`).
9. **Boss patterns** — `BOSS_PATTERNS` and the `fire*` helpers (radial, spread, columns, spiral, cross, homing, double ring), driven by `updateBoss`.
10. **Rendering** — `drawPlane`, `drawBossShip`, `drawClouds`, and `draw()`.

Game logic runs on a fixed logical canvas of **480×720** (`BASE_W`, `BASE_H`), scaled by `resize()`. Keep coordinates in logical units.

Time-based movement uses `dt` in seconds, clamped to 0.05 in the loop. Keep updates frame-rate independent by multiplying by `dt`.

## Conventions

- Keep everything in `index.html` unless there is a clear reason to split files. Do not add a bundler, framework, or npm dependency without asking.
- Stay inside the existing IIFE and `'use strict'` mode. Don't introduce globals.
- Use `const`/`let`, arrow functions for callbacks, and the existing naming style (camelCase functions, UPPER_SNAKE constants).
- Prefer adding tuning values to the `DIFFICULTIES`, `ENEMY_TYPES`, or `BOSSES` tables over hard-coding magic numbers in logic.
- Accessibility features exist and should be preserved: `announce()` writes to the `srLive` region, and the reduced-motion toggle (`reducedMotion` in JS, `body.reduced-motion` in CSS) dampens screen shake (`screenShake`) and flashing effects. New motion or flashing effects should respect it.
- Audio must stay muted-aware: honor the `muted` flag for any new sound.
- Touch and keyboard controls should both keep working when you change input code. Test the touch-only path (`touchControls`) when touching input.
- Don't add comments that narrate what the code does; comment only non-obvious intent.

## Making changes

- Read the relevant section before editing; `index.html` is ~1,700 lines, so use targeted search (`grep -n`) rather than guessing line numbers.
- After changing gameplay, check at least: game start, a stage transition (every `KILLS_PER_STAGE` kills), a boss fight, pause/resume, game over, and the best-score update.
- Don't commit generated artifacts, editor state, or `node_modules`; this repo currently has none of these and should stay that way.

## Git

- Development branch: `claude/gifted-tesla-43gp3f`. Push there with `git push -u origin claude/gifted-tesla-43gp3f`.
- Don't open a pull request unless explicitly asked.
