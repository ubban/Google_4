# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser as a single-page HTML5 canvas app.

- `index.html`: the entire game. Inline `<style>`, markup, and one `<script>` IIFE. No external assets, libraries, or network calls.
- `README.md`: placeholder title only.

There is no build step, package manager, bundler, linter, or test suite. Do not add one unless asked.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, for example `python3 -m http.server` from the repo root, then visit `http://localhost:8000`.

To verify a change, load the page in a browser and play it. Check the affected behavior by hand. For visual or interactive checks, use the `run` skill or a headless Chromium with Playwright.

## Code layout inside `index.html`

The script is one IIFE with `'use strict'`. Sections, in order:

1. **DOM references**: `const` lookups by element id. Keep HUD, overlay, and touch-control ids in sync with the markup.
2. **Storage keys**: `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`.
3. **Adaptive performance**: `trackPerf` lowers `quality` (0 full, 1 medium, 2 low) when frame time is high.
4. **Tuning tables**: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES`. Balance changes usually belong here.
5. **Audio**: a Web Audio synth (`ensureAudio`, `beep`, `noiseBurst`). Sound is generated, not loaded.
6. **UI helpers**: hearts, bombs, combo popups, stage banner, screen shake, mute/motion toggles, difficulty selection, `resize`.
7. **Input**: keyboard (`keys[e.code]`), pointer, and touch joystick and buttons.
8. **Game state and logic**: `resetGame`, `update(dt)`, spawning, collisions, weapons, power-ups, bombs, scoring, lives, and game over.
9. **Bosses**: `BOSS_PATTERNS` (bullet patterns), `updateBoss`, `killBoss`.
10. **Rendering**: `draw()`, plane and boss drawing, clouds, and the parallax background.
11. **Main loop**: `loop(now)` uses `requestAnimationFrame` with a delta time. The loop runs `update` and `draw` only when `running && !paused`.

## Controls

- Move: arrow keys or WASD.
- Fire: hold Space, or hold the on-screen fire button (mouse or touch).
- Bomb: X or Shift.
- Pause: P or Escape.
- Touch: left-side joystick, right-side fire and bomb buttons.

## Game rules worth knowing

- Difficulties are `easy`, `normal`, and `hard`. Each sets spawn rates, enemy speed, shot chance, starting lives, starting bombs, and a boss HP multiplier.
- Each stage needs `KILLS_PER_STAGE` kills, after which a boss spawns (`spawnBoss`). The background theme and boss change by stage.
- Kill chains raise the score multiplier. The chain breaks when its timer runs out (`breakChain`) and when the player loses a life.
- Weapons are Vulcan and Laser, each with power levels. Power-ups can raise weapon level, add a bomb, or add an extra life.
- Best score persists in `localStorage`. Every `localStorage` access must be safe to fail, for example in private browsing.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Do not add npm dependencies or CDN scripts without asking.
- Match the existing style: 2-space indentation, single quotes in JS, `const` by default, and short section comments using `// ---------- Name ----------`.
- Keep the game loop allocation-light. Avoid creating new objects or closures every frame in `update` or `draw` when a pooled or reused value works.
- Respect `reducedMotion` for any new screen shake, flash, or pulse effect.
- Respect `muted` for any new sound. Route new audio through the existing helpers.
- Keep touch support working. Any new control needs a touch path as well as a keyboard path.
- Keep the page responsive. It scales to the viewport through `resize()` and `BASE_W`/`BASE_H`. Do not hard-code pixel sizes for the canvas.

## Git and workflow

- Default development branch for this session: `claude/gifted-tesla-z5vuel`. Do not push to other branches without permission.
- Do not open a pull request unless the user asks for one.
- Commit messages should describe the gameplay or code change in the imperative mood, with a short body when the change is non-trivial.

## When updating this file

Keep this file accurate when the code changes. Update it when you add a new file, change how the game is run, add a control, change a tuning table's structure, or introduce tooling. Do not copy large code blocks into it.
