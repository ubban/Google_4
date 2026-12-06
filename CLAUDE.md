# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a single-page browser game called **Sky Fighter**: a Raiden-style vertical shoot-'em-up. The entire game lives in one file, `index.html` (~1,670 lines: inline `<style>`, markup, and one inline `<script>` IIFE). `README.md` is a stub.

There is no build step, package manifest, bundler, linter, or test suite. Do not add one unless asked.

## Running it

Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`). No install step is needed.

## Code layout (inside `index.html`)

The script is wrapped in `(function () { 'use strict'; ... })();`. Everything is private to that closure; nothing is exposed on `window`.

Rough order of sections inside the script:

1. **DOM refs** — `document.getElementById` lookups for HUD, overlay, and touch controls. IDs in markup must match these names.
2. **Storage keys** — `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion` (all `localStorage`).
3. **Accessibility helpers** — `announce()` writes to the `#srLive` live region.
4. **Adaptive performance** — `trackPerf()` samples frame times and steps a global `quality` (0 full / 1 medium / 2 low).
5. **Config tables** — `DIFFICULTIES`, `THEMES` (stage backgrounds, cycled per stage), `ENEMY_TYPES`, `BOSSES`, `KILLS_PER_STAGE` (18).
6. **Audio** — Web Audio synthesis only (`ensureAudio`, `beep`, `noiseBurst`, `sfx` map). No audio files.
7. **HUD and effects** — `renderHearts`, `renderBombs`, `flashHit`, `showComboPop`, `showStageBanner`, `screenShake`.
8. **Input** — keyboard (`keys[e.code]`), touch joystick and fire/bomb buttons, mouse aim on the canvas.
9. **Game state and spawning** — `resetGame`, `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `addScore` / combo chain (`breakChain`).
10. **Weapons and bosses** — `fireWeapon`, `applyPowerUp`, and the `BOSS_PATTERNS` array of bullet-pattern functions (`fireRadial`, `fireSpiralBurst`, `fireHomingSeeded`, etc.).
11. **Update / draw** — `update(dt)` is the simulation step, `draw()` renders to `#gameCanvas`.
12. **Main loop** — `loop(now)` clamps `dt` to 50 ms, then calls `update` and `draw` only when `running && !paused`.

### Key conventions

- **Fixed logical resolution:** `BASE_W = 480`, `BASE_H = 720`. `resize()` scales the canvas to fit the window. Game coordinates always use the base size.
- **Time-based movement:** update functions take `dt` in seconds. New movement or timers should use `dt`, not frame counts.
- **Game-over guard:** `loseLife()` returns early when `gameOver` or `player.invuln > 0`. Preserve this when adding damage sources.
- **Difficulty** is read from `DIFFICULTIES[difficulty]` and sets lives, bombs, spawn rate, enemy shooting chance, and boss HP multiplier.
- **Reduced motion** is controlled by the `reduced-motion` body class and the `reducedMotion` flag. CSS disables several overlay/flash/banner animations, and `flashHit` / `flashBomb` return early when it is on.
- **Pause:** `P` or `Escape` toggles pause. The Start button resumes if paused, otherwise it starts a new run.
- **Controls:** arrows/WASD move, Space fires, `X` / Shift bombs, `P`/Esc pauses. Touch devices get on-screen controls (`#touchControls.enabled`).

## Editing guidelines

- Keep everything in `index.html` unless the user asks for a split. Do not introduce frameworks, npm dependencies, or a build step.
- Keep the single IIFE and `'use strict'`. Do not leak globals.
- When adding a constant-driven feature (enemy, boss, theme, difficulty), extend the existing config tables rather than hard-coding values in logic.
- When touching HUD or overlay markup, update the matching `getElementById` reference in the script and keep IDs unique.
- Preserve the `localStorage` keys so saved best score, mute, difficulty, and motion settings survive updates. Wrap new storage access defensively if it could fail (private mode, blocked storage).
- Verify changes by loading the page in a browser and playing through: start, shoot, take damage, use a bomb, pause/resume, and reach a stage transition or boss. There are no automated tests to run.

## Git

- Development branch for this work: `claude/gifted-tesla-tds96a`. Push there; do not push to other branches without permission.
- Do not open a pull request unless explicitly asked.
