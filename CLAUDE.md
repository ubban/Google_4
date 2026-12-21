# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser. The whole game is one self-contained file:

- `index.html` (~1,670 lines): inline `<style>`, markup, and one inline `<script>` IIFE containing all game logic, rendering, audio, and input.
- `README.md`: minimal placeholder.

There is no build step, no package manager, no framework, no test suite, and no linter configured. Do not add any of these unless asked.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server. No install step is needed.

## Code layout inside `index.html`

The script is a single `(function () { 'use strict'; ... })();` block. Major sections, in source order:

| Section | Purpose |
| --- | --- |
| DOM lookups | `getElementById` handles for HUD, overlay, touch controls, boss bar |
| Storage keys | `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion` |
| `announce`, `trackPerf` | Screen-reader live region; adaptive quality (0 full / 1 medium / 2 low) based on a 45-frame rolling average |
| Audio (`ensureAudio`, `beep`, `noiseBurst`, `sfx`) | WebAudio synthesis only; no audio asset files |
| HUD helpers | `renderHearts`, `renderBombs`, `flashHit`, `showComboPop`, `showStageBanner`, `screenShake` |
| Config constants | `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS` |
| Canvas sizing | `BASE_W = 480`, `BASE_H = 720`, scaled to fit the window (max 1.6x) |
| Input | Keyboard (`keys` map), mouse on canvas, virtual joystick and buttons for touch |
| Game state and spawning | `resetGame`, `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `spawnExplosion`, scoring and chain/multiplier |
| Weapons and bombs | `fireWeapon` (vulcan and laser), `useBomb`, `applyPowerUp` |
| Boss attacks | `fire*` pattern helpers (radial, aimed spread, columns, spiral, cross, homing, double ring), `updateBoss`, `killBoss` |
| Flow | `loseLife`, `endGame`, `togglePause` |
| Rendering | `drawPlane`, `drawBossShip`, `drawClouds`, `draw` |
| Main loop | `loop(now)` uses `requestAnimationFrame`; `dt` is clamped to 50 ms |

Game state lives in module-level `let` variables (`player`, `bullets`, `enemies`, `enemyBullets`, `particles`, `powerUps`, `boss`, `score`, `lives`, `stage`, and so on). `resetGame()` is the single place that initializes a new run, so any new per-run state must be reset there.

## Gameplay facts to keep consistent

- **Difficulty** (`DIFFICULTIES`): `easy`, `normal` (default), `hard`. Each sets spawn rate, enemy speed, enemy fire chance, lives, bombs, and a boss HP multiplier.
- **Stages**: advance after `KILLS_PER_STAGE` (18) kills. Each stage picks a theme from `THEMES` (cycled). Bosses appear from `BOSSES` and cycle by stage.
- **Enemies**: `grunt`, `interceptor` (weaves), and `tank` (4 HP, from stage 2).
- **Power-ups**: `life`, `bomb`, and `weapon` (toggles vulcan/laser and raises weapon level).
- **Scoring**: a chain multiplier builds on consecutive kills and resets via `breakChain()`.
- **Controls**: mouse, arrows/WASD, Space to fire, X or Shift for bomb, P or Esc to pause. Touch uses a left-side joystick plus FIRE and BOMB buttons. Keyboard and joystick input take priority when active.
- The control hint text in the markup (`#controlsHint`) must be updated if controls change.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Do not introduce external dependencies, CDN scripts, or asset files.
- Match the existing style: 2-space indentation, `const`/`let`, arrow functions for callbacks, single quotes in JS, and section banner comments of the form `// ---------- Name ----------`.
- Use WebAudio synthesis for any new sound effect (follow the `beep` / `noiseBurst` pattern) and respect the `muted` flag.
- Respect `reducedMotion` for any new screen shake, flash, or particle effect.
- Persisted values go through `localStorage` with a `skyfighter.`-prefixed key. Wrap reads and writes so the game still works if storage is unavailable.
- Accessibility: announce important state changes through `announce()` and keep ARIA labels on controls.
- Keep the game playable at the `BASE_W` x `BASE_H` logical resolution; coordinates are in canvas pixels, not CSS pixels.

## Verifying changes

There is no automated test suite. To verify a change:

1. Open `index.html` in a browser (or use a headless Chromium with Playwright) and start a game.
2. Check the affected path directly: for example, a new boss pattern should be exercised at its stage, and a new power-up should be collected in play.
3. Check all three difficulties if gameplay numbers changed, and check touch controls if input code changed.
4. Confirm no console errors appear during play, pause, game over, and restart.

## Git workflow

- Develop on the branch assigned to the session (currently `claude/gifted-tesla-lbvzt2`). Do not push to other branches without explicit permission.
- Do not create pull requests unless explicitly asked.
- Commit messages should describe the gameplay or code change in the imperative mood.
