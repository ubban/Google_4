# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-em-up built as a single-file HTML5 canvas game.

- `index.html` — the entire game: markup, CSS (`<style>`, ~lines 10–359), and JavaScript (`<script>`, ~lines 422–1667).
- `README.md` — minimal project readme.

There is no build step, no package manager, no bundler, no framework, and no test suite. Do not add one unless asked.

## Running the game

Open `index.html` directly in a browser, or serve the folder with any static server, e.g.:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Code layout inside `index.html`

The script is one IIFE (`(function () { 'use strict'; ... })();`). Within it, roughly in order:

1. **DOM references** — `const xxxEl = document.getElementById(...)` block near the top of the script.
2. **Storage keys** — `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion` (all in `localStorage`).
3. **Adaptive performance** — `trackPerf()` samples frame times and steps a `quality` level (0 full, 1 medium, 2 low).
4. **Config tables** — `DIFFICULTIES` (easy/normal/hard: spawn rate, enemy speed, shot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six boss designs).
5. **Audio** — `ensureAudio()`, `beep()`, `noiseBurst()`, and an `sfx` object. Audio is created lazily on first user gesture.
6. **UI helpers** — `renderHearts`, `renderBombs`, `flashHit`, `showComboPop`, `showStageBanner`, `screenShake`, `announce` (screen-reader live region).
7. **Input** — keyboard (`keys` map, arrows/WASD, Space fire, X/Shift bomb, P/Esc pause), mouse (`mouseTarget`, `firing`), and touch (`joystickStart/Move/End`, FIRE and BOMB buttons).
8. **Game state and logic** — `resetGame()`, `update(dt)` (movement, firing, spawning, collisions, power-ups), `fireWeapon()`, `useBomb()`, `addScore()`/`breakChain()` (kill-chain multiplier), `loseLife()`, `endGame()`, `togglePause()`.
9. **Bosses** — `spawnBoss()`, `updateBoss(dt)`, `killBoss()`, and the `BOSS_PATTERNS` array of bullet patterns (radial, aimed spread, columns, spiral, cross, homing, double ring).
10. **Rendering** — `draw()` and helpers (`drawPlane`, `drawBossShip`, `drawClouds`). Drawing is pure canvas 2D; there is no sprite sheet.
11. **Loop** — `loop(now)` drives `update` and `draw` via `requestAnimationFrame`. `dt` is capped at 50 ms, and updates are skipped while paused or not running.

Canvas is a fixed logical size (`BASE_W = 480`, `BASE_H = 720`). `resize()` only sets the CSS display size, scaling up to 1.6× to fit the window.

## Conventions

- **Keep it a single file.** Put new CSS in the `<style>` block and new JS inside the existing IIFE. Do not split into modules or add external dependencies or CDN links without asking.
- **Preserve the IIFE and `'use strict'`.** Don't leak globals.
- **Tune gameplay through the config tables** (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coding magic numbers in logic.
- **Respect reduced motion.** Screen shake, hit flashes, and pulses should be gated on the `reducedMotion` flag (also toggled by the 🎆 button), and new visual effects should honor it.
- **Keep accessibility hooks working.** Announce important state changes through `announce()`; keep ARIA labels and `title` attributes on icon buttons.
- **Persist user settings** through the existing `skyfighter.*` `localStorage` keys. Wrap new storage reads in a way that tolerates missing values.
- **Mobile and desktop both matter.** Any new control needs both a keyboard/mouse path and a touch path.
- **Performance.** The game runs every frame; avoid per-frame allocations in hot paths where practical, and respect the `quality` level when adding expensive effects.

## Testing and verification

There is no automated test suite. To verify a change:

1. Open `index.html` in a browser (or use the Playwright/Chromium available in this environment) and confirm there are no console errors.
2. Start a game, then check the affected path: movement, firing, a bomb, a stage transition, a boss fight, pause/resume, and game over.
3. For UI or layout changes, check both a desktop viewport and a phone-sized viewport, including the touch controls.
4. Confirm that high score, mute, difficulty, and reduced-motion settings persist across a reload.

## Git

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-hh2hfy`). Do not push to `main` without explicit permission.
- Commit messages should be short imperative summaries, with a body for anything non-trivial, in the style of the existing history (e.g. `Add Sky Fighter: Raiden-style vertical shoot-em-up game`).
- Do not open pull requests unless explicitly asked.
