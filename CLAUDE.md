# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

**Sky Fighter** is a Raiden-style vertical shoot-'em-up that runs as a single-page HTML5 canvas app. There is no build step, no package manager, and no external dependencies.

Files:

| Path | Purpose |
| --- | --- |
| `index.html` | The entire game: inline `<style>`, markup, and one IIFE `<script>` containing all logic. |
| `README.md` | Minimal project readme. |

To run it, open `index.html` in a browser. There is no test suite, linter, or CI configuration in the repo.

## Architecture of `index.html`

- **Markup:** a `#gameCanvas` canvas, a `#hud` pill row (score, best, multiplier, weapon, hearts, bombs), an `#overlay` card for title/game-over with difficulty buttons, a boss health bar (`#bossBarWrap`), a stage banner, a combo popup, hit vignette and flash layers, and touch controls (`#touchControls`: joystick, fire, bomb).
- **Script:** one `'use strict'` IIFE. All state is in closure-level `let` variables (`player`, `bullets`, `enemies`, `enemyBullets`, `powerUps`, `particles`, `boss`, `stage`, `stageKills`, `lives`, `bombCount`, `score`, `frame`, etc.). `resetGame()` reinitializes them.
- **Main loop:** `requestAnimationFrame(loop)` clamps `dt` to 0.05 s, calls `trackPerf`, then `update(dt)` and `draw()` while running and not paused.
- **Adaptive quality:** `quality` (0 full, 1 medium, 2 low) is raised or lowered from a 45-frame rolling average of frame time.
- **Audio:** Web Audio via `ensureAudio()`, `beep()` and `noiseBurst()`, exposed through an `sfx` object (e.g. `sfx.powerup`, `sfx.bossDown`, `sfx.stageClear`). Mute is persisted.

## Game systems

- **Difficulty** (`DIFFICULTIES`): `easy`, `normal` (default), `hard`. Each sets spawn timing, enemy speed, enemy shoot chance, starting lives, starting bombs, and a boss HP multiplier.
- **Stages:** `KILLS_PER_STAGE = 18`. After the quota is met and no boss is active, a boss is spawned about 1.2 s later. Defeating a boss (`killBoss`) increments `stage`, resets `stageKills`, and awards 500 points. `THEMES` cycles the sky palette by stage.
- **Enemies** (`ENEMY_TYPES`): `grunt` (1 HP, stage 1+), `interceptor` (weaving, fast, stage 1+), `tank` (4 HP, stage 2+).
- **Bosses** (`BOSSES`): six named bosses, cycled by stage. Each has its own colors and HP multiplier. Attacks come from `BOSS_PATTERNS` (radial, aimed spread, columns, spiral burst, cross, seeded homing, double ring).
- **Weapons:** `vulcan` and `laser`, each with 3 power levels. A weapon power-up raises the level; at level 3 it switches weapon and resets the level to 1.
- **Power-ups** (`applyPowerUp`): `life` (+1 heart, capped), `bomb` (+1 bomb, capped), `weapon` (as above). Power-ups drop from destroyed enemies via `maybeSpawnPowerUp`.
- **Bombs** (`useBomb`): clear all enemy bullets and enemies on screen (each enemy is worth 5 points) and deal 24 damage to the active boss.
- **Kill chain:** `addScore` increments `chain`; the multiplier is `1 + min(9, floor(chain / 5))`. `breakChain()` resets it, which happens when the player is hit.
- **Lives and invulnerability:** `loseLife()` decrements lives, grants 1.5 s of invulnerability (`player.invuln`), and breaks the chain; `endGame()` shows the overlay when lives reach 0.
- **Persistence:** `localStorage` keys `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. Reduced motion defaults to the `prefers-reduced-motion` media query until the user toggles it.

## Controls

- **Keyboard:** Arrow keys or WASD to move, Space to fire, X or Shift to bomb, P or Escape to pause.
- **Mouse:** move the pointer over the canvas to steer, hold the mouse button to fire.
- **Touch:** left-side joystick (`#moveZone`), fire button, and bomb button.

## Conventions for editing

- Keep the game as a single self-contained `index.html` unless the user asks for a split. Do not add a build step or dependencies without asking.
- Keep all game logic inside the existing IIFE. Do not add globals.
- Use the existing `STORAGE_*` constants for any new persisted setting, and prefix keys with `skyfighter.`.
- When adding an enemy, boss, or power-up, extend the matching table (`ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`, `applyPowerUp`) instead of hard-coding a new branch.
- Respect `reducedMotion` and `quality` when adding visual effects (particles, shake, flashes).
- Preserve the accessibility hooks: announcements go through `announce()` into the `#srLive` region.
- Test by opening the page in a browser and playing through at least one stage boss, on both keyboard and touch layouts if the change touches input.
