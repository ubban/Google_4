# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser on a single HTML5 `<canvas>`. Players switch weapons, drop smart bombs, and fight stage bosses.

The whole game lives in one self-contained file:

- `index.html` (~1,670 lines): inline `<style>`, markup, and one inline `<script>` IIFE. There are no external scripts, stylesheets, images, or build steps.
- `README.md`: a placeholder. It is not a project description.

There is no `package.json`, bundler, linter, or test suite. Do not add one unless asked.

## Running and verifying

- Open `index.html` directly in a browser, or serve the folder with any static server (for example `python3 -m http.server`).
- Verify changes by playing the game in a browser. Check the start overlay, movement and firing, a bomb, a boss fight, pause, and the game-over screen. Use a headless browser (Playwright) for automated checks if needed.
- Check both desktop (keyboard) and touch layouts when you change input or HUD code.

## Code layout inside `index.html`

The inline script is one IIFE with `'use strict'`. Its sections, roughly in source order, are:

1. **DOM references**: `const x = document.getElementById(...)`. Element IDs are part of the contract with the markup and CSS. Renaming an ID means updating all three.
2. **Storage keys**: `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. Keep these stable, or existing players lose their saved settings.
3. **Adaptive performance** (`trackPerf`): lowers a `quality` level (0 full, 1 medium, 2 low) when frames run slow.
4. **Data tables**: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (grunt, interceptor, tank), and `BOSSES`. Tune gameplay here first.
5. **Audio**: a lazily created `AudioContext` (`ensureAudio`), with `beep`, `noiseBurst`, and a named `sfx` table. Audio stays silent until the first user gesture.
6. **HUD and feedback**: hearts, bombs, combo pop, stage banner, screen shake, flash, and an `aria-live` region (`announce`).
7. **Input**: keyboard (`keys` map), a virtual joystick and fire/bomb buttons for touch, and mouse aiming on the canvas.
8. **Game state**: `resetGame`, `update(dt)`, `draw()`, spawns, collisions (`rectsOverlap`), scoring with combo chains (`addScore`, `breakChain`), power-ups (`applyPowerUp`), and bombs (`useBomb`).
9. **Boss system**: `BOSS_PATTERNS` are bullet-pattern functions (radial, spread, columns, spiral, cross, homing, double ring). `updateBoss` and `killBoss` drive them.
10. **Flow**: `loseLife`, `endGame`, `togglePause`, and a `loop(now)` driven by `requestAnimationFrame`. The update step is capped at `dt = 0.05` seconds.

## Conventions

- **Keep it one file.** Put new CSS in the existing `<style>` block and new JS in the existing IIFE. Do not split files or add dependencies unless the user asks.
- **Plain JavaScript and ES2015+.** Use `const`/`let`, arrow functions, and template literals, as the file already does. Do not add a transpiler.
- **Fixed logical resolution.** The canvas is `480×720` (`BASE_W`/`BASE_H`) and is scaled to fit the window in `resize()`. Write game coordinates against that size, not against CSS pixels.
- **Time-based motion.** Movement and timers use `dt` in seconds. Do not tie speeds to frame count.
- **Respect reduced motion.** Effects such as screen shake and flashes check the `reducedMotion` flag. Keep new visual effects behind it.
- **Accessibility.** Announce important state changes through `announce()`. Keep buttons as real `<button>` elements with labels.
- **Persist settings through the existing keys** and `localStorage` calls. Wrap any new storage in the same pattern.
- **Match the existing style:** two-space indentation, single quotes in JS, and short section banners like `// ---------- Name ----------`.

## Gameplay balance

Most balance changes live in the data tables above. Before changing a number, check its effect on all three difficulties (`easy`, `normal`, `hard`). Keep boss HP multipliers (`hpMul`, `bossHpMul`) in mind when changing damage or fire rate.

## Git workflow

- Develop on the branch assigned to the session (currently `claude/gifted-tesla-2ea4xn`). Do not push to `main` without explicit permission.
- Do not create pull requests unless the user asks.
- Commit messages should be short and imperative, for example `Add Sky Fighter: ...` or `Fix boss bullet spawn position`.
