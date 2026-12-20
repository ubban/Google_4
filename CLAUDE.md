# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser. The entire game is a single self-contained file, `index.html` (HTML, CSS, and JavaScript inline, drawn on a `<canvas>`). `README.md` is a placeholder.

There is no build step, no package manager, no bundler, no test suite, and no linter. Do not add any of these unless asked.

## Running the game

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server` and visit `http://localhost:8000`).
- Verify changes by playing them in a browser. Check the start overlay, a full run, the stage boss, the pause and resume flow, and the game-over screen. Also check the layout at phone width, because touch controls are part of the game.

## Code layout (`index.html`)

- **Markup and CSS**: the `<head>` holds the meta tags, an inline SVG favicon, and a `<style>` block. The body holds the HUD, the overlay card, the touch controls, and the `<canvas id="gameCanvas">`.
- **Script**: one `<script>` containing a single IIFE with `'use strict'`. Everything lives inside that closure. Do not leak globals.
- **Config constants**: `DIFFICULTIES` (easy/normal/hard tuning for spawn rate, enemy speed, shoot chance, lives, bombs, and boss HP multiplier), `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, and `BOSSES`. Tune gameplay here first.
- **Game state**: module-level `let` variables reset by `resetGame()`.
- **Main loop**: `update(dt)` runs the simulation, `draw()` renders, and `loop(now)` drives both with `requestAnimationFrame`.
- **Systems**: weapons (`fireWeapon`, with Vulcan and Laser, each at 3 levels), bombs (`useBomb`), power-ups (`applyPowerUp`: life, bomb, weapon), boss attack patterns (`BOSS_PATTERNS` and the `fire*` helpers), score and combo chain (`addScore`, `breakChain`), and lives (`loseLife`, `endGame`).
- **Audio**: synthesized with the Web Audio API (`ensureAudio`, `beep`, `noiseBurst`). There are no audio asset files.
- **Input**: keyboard (`keys` map, with `e.code`), mouse on the canvas, and touch joystick and buttons on mobile.

## Controls (keep the in-game hint in sync)

- Keyboard: Arrows or WASD to move, Space to fire, X or Shift for a bomb, P or Esc to pause.
- Mouse: move to steer, click to fire.
- Touch: drag left to fly, tap FIRE, tap BOMB.
- The hint text lives in `#controlsHint`. If you change a binding, update that text too.

## Persistence

The game saves settings and the best score in `localStorage` under these keys:

- `skyfighter.bestScore`
- `skyfighter.muted`
- `skyfighter.difficulty`
- `skyfighter.reducedMotion`

Keep the keys stable, because changing them resets players' saved data. Wrap any new storage access in try/catch, since storage can be unavailable (private windows, blocked site data).

## Accessibility

- Respect the reduced-motion setting. It defaults to the OS `prefers-reduced-motion` preference and can be toggled in-game (stored in `skyfighter.reducedMotion`). Screen shake, flashes, and other motion effects should check it.
- Announce important state changes through the existing `announce()` helper, which writes to the `srLive` region.
- Keep the buttons labeled, and keep keyboard reachability for every control.

## Conventions

- Keep the single-file structure unless the user asks for a split. No external dependencies or CDN scripts.
- Match the existing style: 2-space indentation, single quotes in JavaScript, `const` by default, and small named functions.
- Use `dt`-based (time-delta) movement so the game runs at the same speed across frame rates.
- Performance matters for a canvas game. Avoid allocating objects in hot loops when a reuse is simple. `trackPerf` runs an adaptive quality system (`quality` 0 to 2) that steps effects down when frame time is high, so new visual effects should respect that level.

## Git workflow

- Develop on the branch the session names. Do not push to `main` without explicit permission.
- Write commit messages that say what changed and why, in the imperative mood.
- Do not open pull requests unless the user asks for one.
