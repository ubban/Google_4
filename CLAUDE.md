# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is **Sky Fighter**, a Raiden-style vertical shoot-em-up built as a single self-contained HTML5 canvas game.

- Everything lives in `index.html`: markup (`<body>`), CSS (`<style>`, roughly lines 10–421), and one IIFE-wrapped `<script>` (starting near line 422).
- `README.md` is a one-line stub.
- There is **no build step, no package manager, no dependencies, and no test suite**. Do not add `package.json`, bundlers, or frameworks unless the user asks for them.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- There are no automated tests or linters configured. Verify changes by playing the game in a browser: start a run, check HUD updates, pause/resume, bombs, boss fights, game over, and the best-score persistence.
- For mobile-layout changes, check the touch controls (`#touchControls`) at a narrow viewport.

## Code structure (inside `index.html`)

The script is organized by `// ----------` section comments. Key areas, in file order:

1. **DOM references**: `const xxxEl = document.getElementById(...)` block at the top of the IIFE. Element IDs in the markup must stay in sync with these lookups.
2. **Storage keys**: `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED` (all prefixed `skyfighter.`). Changing a key orphans players' saved data.
3. **Adaptive performance**: `trackPerf` lowers/raises a `quality` level (0–2) based on average frame time.
4. **Tuning tables**:
   - `DIFFICULTIES` (`easy` / `normal` / `hard`): spawn rates, enemy speed and shoot chance, starting `lives`, starting `bombs`, `bossHpMul`.
   - `KILLS_PER_STAGE` (18): kills needed to advance a stage.
   - `THEMES`: sky gradients and cloud/sun colors, cycled per stage.
   - `ENEMY_TYPES`: `grunt`, `interceptor` (weaves), `tank` (4 HP, spawns from stage 2).
   - `BOSSES`: six boss designs (VANGUARD → TITAN), with `hpMul`.
5. **Audio**: `ensureAudio()` lazily creates the Web Audio context (must be triggered from a user gesture). `sfx.*` helpers (`beep`, `noiseBurst`) produce all sounds procedurally; there are no audio files.
6. **HUD and feedback**: `renderHearts`, `renderBombs`, `flashHit`, `flashBomb`, `showComboPop`, `showStageBanner`, `screenShake`. `announce()` writes to the `#srLive` region for screen readers.
7. **Input**: keyboard (`keys` map, `KeyP`/`Escape` pause, `KeyX`/`Shift` bomb), mouse (steer and click-to-fire on the canvas), and touch joystick plus FIRE/BOMB buttons.
8. **Game state and entities**: `resetGame()`, `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `spawnExplosion`, `addScore` / `breakChain` (kill-chain score multiplier), `useBomb`, `fireWeapon`.
9. **Update and draw**: `update(dt)` runs game logic; `draw()` renders with `drawPlane`, `drawBossShip`, `drawClouds`. `loop(now)` is the `requestAnimationFrame` driver; `dt` is clamped to 0.05 s.
10. **Power-ups**: types `life`, `bomb`, `weapon` (`applyPowerUp`). Weapon levels 1–3 (Vulcan / Laser).
11. **Bosses**: `BOSS_PATTERNS` (radial, aimed spread, columns, spiral, cross, homing, double ring), driven by `updateBoss`; `killBoss` advances the stage.
12. **Lifecycle**: `loseLife` (with invulnerability window), `endGame` (saves best score), `togglePause`.

## Conventions

- Keep the single-file structure. New features go in `index.html` unless the user asks for a split.
- Keep the IIFE and `'use strict'`. Don't leak new globals.
- Use `const` for tuning constants and add new values to the existing tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coding numbers in logic.
- Use `addEventListener` for wiring; the code does not use inline `onclick` handlers.
- Any user-visible state change should be mirrored to `announce()` for accessibility, and motion effects (shake, flash, pulse) must respect the reduced-motion toggle (`reducedMotion`).
- Persist user preferences through `localStorage` using a new `STORAGE_*` constant with the `skyfighter.` prefix. Note that current `localStorage` calls are not wrapped in try/catch.
- Match existing style: 2-space indentation, single quotes in JS, semicolons, and compact one-line object literals for tuning data.

## Git

- Development branch for this work: `claude/gifted-tesla-p0m4y8`.
- Do not open pull requests unless explicitly asked.
- Commit messages should describe the gameplay or UI change briefly; the history uses a short title plus bulleted body for larger features.
