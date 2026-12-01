# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser. The whole game is one self-contained file:

- `index.html` (~1,670 lines): inline `<style>`, markup, and one inline `<script>` IIFE. No build step, no bundler, no package manager, no external dependencies.
- `README.md`: a stub. Keep it as is unless asked to expand it.

There are no tests, linters, or CI configured.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- There is no automated test suite. Verify changes by playing the game in a browser. Check at least: starting a run, shooting and bombing, a stage transition, a boss fight, game over, and the best-score update.
- For UI or gameplay changes, a headless Playwright check is useful. Use the pre-installed Chromium as described in the environment instructions.

## Code layout inside `index.html`

The script is one IIFE with `'use strict'`. Its sections, roughly in file order:

1. **DOM refs and storage keys**: `STORAGE_*` constants use the `skyfighter.*` prefix in `localStorage`.
2. **Adaptive quality**: `trackPerf` samples frame times and steps `quality` (0 full, 1 medium, 2 low).
3. **Tuning data**: `DIFFICULTIES` (spawn rates, enemy speed and fire chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, and `BOSSES`. Balance changes usually belong here.
4. **Audio**: a Web Audio synth (`ensureAudio`, `beep`, `noiseBurst`). There are no audio files.
5. **HUD and effects**: hearts, bombs, combo pop, stage banner, screen shake, flash.
6. **Input**: keyboard (`keys` map, `e.code`), touch joystick and fire/bomb buttons, and mouse on the canvas.
7. **Game state and logic**: `resetGame`, `update(dt)`, spawning, `fireWeapon`, power-ups, `useBomb`, scoring and combo chain, `loseLife`, `endGame`, and pause.
8. **Bosses**: `BOSS_PATTERNS` are bullet patterns (radial, spread, spiral, cross, homing, and so on). `updateBoss` and `killBoss` drive them.
9. **Rendering**: `draw()` and the `draw*` helpers draw everything on a 2D canvas. The logical size is `BASE_W` × `BASE_H` (480 × 720), scaled by `resize()`.
10. **Main loop**: `loop(now)` clamps `dt` to 0.05 s, then calls `update` and `draw` while the game is running and not paused.

Keep new code in the existing style: `const` and `let`, arrow functions for callbacks, two-space indentation, and single quotes.

## Conventions

- **Single file.** Do not split the game into modules or add a build step unless the user asks. Keep CSS in the `<style>` block and JS in the existing `<script>`.
- **No dependencies.** Use the Canvas 2D and Web Audio APIs already in use. Do not add libraries or CDN links without asking.
- **Persistence** goes through the `skyfighter.*` `localStorage` keys. Wrap new reads and writes in try/catch, since storage can be unavailable in private windows or sandboxed frames. The existing code does not do this yet, so treat it as a known gap when touching these lines.
- **Accessibility.** Respect `prefers-reduced-motion` (the `reducedMotion` flag and `reduced-motion` body class). Announce important state changes through `announce()` to the `srLive` region. Keep the touch controls and keyboard controls working together.
- **Time-based movement.** Move things using `dt` so the game runs at the same speed at any frame rate.
- **Randomness** uses `Math.random()`. There is no seeded RNG, so runs are not reproducible.

## Git and branches

- Develop on `claude/gifted-tesla-730b5r` unless the user says otherwise. Do not push to other branches without permission.
- Do not open a pull request unless the user asks for one.
- Commit messages should describe the change in plain language. Do not include model names in commits, PRs, or code comments.

## Out of scope unless asked

- Refactoring into multiple files, adding a framework, or adding a build system.
- Adding analytics, network calls, or external assets.
- Changing the README beyond what is needed.
