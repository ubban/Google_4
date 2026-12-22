# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, dependency-free browser game: **Sky Fighter**, a Raiden-style vertical shoot-em-up.

- `index.html` — the entire game: markup (`<style>` block, HTML overlay/HUD, `<canvas id="gameCanvas">`), and a single inline `<script>` IIFE with all game logic.
- `README.md` — minimal project readme.

There is no build step, package manager, test suite, or bundler. Open `index.html` directly in a browser, or serve the directory with any static server.

## Architecture (inside `index.html`)

All game code lives in one IIFE with `'use strict'`. Key regions, roughly in file order:

- **Config tables**: `DIFFICULTIES` (spawn rate, enemy speed, shoot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (sky gradient / cloud / sun palettes per stage), `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`.
- **Persistence**: `localStorage` keys prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). All reads/writes go through these constants.
- **Audio**: `ensureAudio()` lazily creates the `AudioContext` (must run after a user gesture). Sound effects are synthesized with `beep()` and `noiseBurst()`; `panFor()` handles stereo placement. `EXPLODE_SFX` maps enemy types to sounds.
- **Layout / input**: `resize()` scales a fixed `BASE_W × BASE_H` (480×720) logical playfield to the viewport. Keyboard handlers live on `window`; touch uses a virtual joystick (`joystick*` functions), a fire button and a bomb button.
- **Game state**: `resetGame()` initializes state. `update(dt)` advances the simulation; `draw()` renders everything on the 2D canvas; `loop(now)` drives both via `requestAnimationFrame`, capping `dt` at 0.05s.
- **Combat**: `fireWeapon()` plus pattern helpers (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`). Bosses are driven by `updateBoss(dt)`, `spawnBoss()`, `killBoss()`.
- **Power-ups / scoring**: `maybeSpawnPowerUp()`, `applyPowerUp()`, `addScore()`, `breakChain()` (combo multiplier), `useBomb()`.
- **Lifecycle**: `loseLife()`, `endGame()`, `togglePause()`.
- **Accessibility**: `announce()` writes to the `srLive` ARIA live region; a reduced-motion setting toggles screen shake and effects.
- **Perf**: `trackPerf(dt)` tracks frame timing.

## Controls (for reference when testing)

- Move: Arrow keys or WASD. Fire: Space (or hold touch fire button).
- Bomb: X or Shift. Pause: P or Escape.
- Touch: left-side joystick zone, fire and bomb buttons.

## Conventions

- Keep the game self-contained in `index.html`. Do not add external dependencies, CDN scripts, or a build system unless the user asks for it.
- Preserve the existing style: 2-space indentation, `const`/`let`, arrow functions for handlers, and the single IIFE scope (do not leak globals).
- Logical coordinates are always in the `480×720` base space; use the existing `resize()` scaling rather than reading raw viewport sizes in game logic.
- Frame-dependent movement should use `dt` (seconds) so behavior is consistent across frame rates.
- Wrap `localStorage` access in the existing constants; keep the `skyfighter.` key prefix.
- Any new user-facing state change should be announced via `announce()` for screen readers where appropriate.
- Respect the `reducedMotion` setting when adding screen shake, flashes, or other motion effects.

## Working in this repo

- Verify gameplay changes by loading `index.html` in a browser (desktop and a narrow/touch viewport) and checking the affected flow: start, combat, boss, pause, game over, and restart.
- Keep changes focused. This is a single-file project, so diffs are easy to review; avoid unrelated reformatting of `index.html`.
- Branch and commit workflow follows the session instructions for this repository. Do not open pull requests unless explicitly asked.
