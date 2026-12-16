# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is **Sky Fighter**, a Raiden-style vertical shoot-'em-up written as a single self-contained HTML5 canvas game.

- `index.html` — the entire game: inline CSS, markup, and one IIFE-wrapped `<script>` (no build step, no dependencies, no external assets).
- `README.md` — minimal project readme.

There is no package.json, bundler, test suite, or linter. Nothing needs to be installed.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`) and visit it. Verify changes by playing in a browser; there are no automated tests.

## Code layout (inside `index.html`)

The script is organized roughly in this order:

1. **Storage keys** — `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. Persisted via `localStorage`; reads and writes should stay defensive, since storage can be blocked.
2. **Tuning tables** — `DIFFICULTIES` (easy/normal/hard: spawn rates, enemy speed and fire chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (sky palettes cycled per stage), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six boss designs, cycled by stage), `BOSS_PATTERNS` (bullet patterns per boss).
3. **Audio** — a lazily created WebAudio context (`ensureAudio`) with `beep` / `noiseBurst` helpers and a named `sfx` set. Audio must only start after a user gesture.
4. **Input** — keyboard (`keys` map keyed by `e.code`), mouse steering and click-to-fire on the canvas, and touch joystick + FIRE/BOMB buttons. Keyboard/joystick input takes priority when active.
5. **Game state and loop** — `resetGame`, `update(dt)`, `draw()`, and `loop(now)` driven by `requestAnimationFrame`. `dt` is clamped to 50 ms. Pause is toggled with P or Esc (`togglePause`).
6. **Gameplay systems** — weapons (`fireWeapon`: Vulcan and Laser, each with power levels), smart bombs (`useBomb`, bombs also damage bosses), power-ups (`maybeSpawnPowerUp`, `applyPowerUp`), kill-chain score multiplier (`addScore`, `breakChain`), stage progression (`KILLS_PER_STAGE` kills triggers a boss via `spawnBoss` / `updateBoss` / `killBoss`), and lives (`loseLife`, `endGame`).

## Conventions

- Keep everything in `index.html` unless there is a clear reason to split files. The single-file, no-build design is intentional.
- No external scripts, fonts, or network requests. Use inline code and `data:` URIs only.
- Preserve the existing style: 2-space indentation, `const`/`let`, arrow callbacks, short helper functions, and tuning values grouped in the top-level tables rather than hard-coded in logic.
- New tunable numbers (enemy stats, spawn rates, boss HP, scoring) belong in the existing tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, etc.).
- Respect the `reducedMotion` setting for any new screen-shake, flash, or pulse effect.
- Keep the layout working on phones: the canvas scales via `resize()` at a 480×720 base size, and touch controls appear only on touch devices.
- Keep the HUD, overlay, and controls hint text (`#controlsHint`) in sync with actual key bindings when they change.

## Working on changes

- Read the relevant section of `index.html` before editing; the file is large (~1,670 lines), so search by identifier rather than reading it end to end.
- After any gameplay change, play-test in a browser across at least one stage transition and one boss fight, and check both keyboard and touch paths when input code changes.
- Keep commits focused. Branch names for this work follow the session's assigned branch; do not push to other branches without permission.
