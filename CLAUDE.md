# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

A small static web project containing one game: **Sky Fighter**, a Raiden-style vertical shoot-'em-up rendered on an HTML5 canvas. There is no build system, no package manager, no test suite, and no server-side code.

| File | Purpose |
| --- | --- |
| `index.html` | The entire game: inline `<style>`, markup, and one IIFE-wrapped `<script>` (~1,670 lines). |
| `README.md` | Placeholder title only. |
| `CLAUDE.md` | This file. |

## Running it

Open `index.html` directly in a browser. No install or build step is needed. For quick checks, a static server also works (for example `python3 -m http.server` from the repo root).

## Architecture of `index.html`

**Markup** (lines ~362–420): a `#container` holds a `<canvas id="gameCanvas">` (logical size 480×720, scaled to fit the viewport, capped at 1.6×), the HUD (`#hud`, `#hearts`, `#bombs`, `#score`, `#best`, `#mult`, weapon label), boss bar (`#bossBarWrap`), combo/stage popups, touch controls (`#touchControls`, joystick and FIRE/BOMB buttons), and the start/pause/game-over overlay (`#overlay`, `#overlayCard`, difficulty buttons `.diffBtn`).

**Script** (lines ~422–1667), organized by comment banners:

- **Config constants**: `DIFFICULTIES` (spawn rates, enemy speed, shoot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE = 18`, `THEMES` (six sky palettes cycled per stage), `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`), `BOSSES` (six bosses: VANGUARD, BEHEMOTH, SPECTER, DREADNOUGHT, WRAITH, TITAN).
- **Persistence**: `localStorage` keys `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. Changing these names breaks saved player data.
- **Adaptive quality**: `trackPerf()` steps a `quality` level (0–2) down when the average frame time over 45 frames is slow.
- **Audio**: a lazily created Web Audio context (`ensureAudio`) with `beep` / `noiseBurst` helpers and an `sfx` object. Respects the mute flag.
- **Input**: keyboard state in `keys[e.code]`; mouse/touch steering and firing via `canvasPointFromEvent` and the virtual joystick (`joystickStart/Move/End`).
- **Game state and loop**: `resetGame()` initializes state; `update(dt)` runs physics, collisions, spawning, and scoring; `draw()` renders everything; `loop(now)` drives both via `requestAnimationFrame`.
- **Weapons**: `fireWeapon()` with two weapon types (`vulcan`, `laser`) and power levels 1–3.
- **Power-ups**: `maybeSpawnPowerUp()` drops, with these probabilities per enemy kill: `life` 6%, `bomb` 8%, `weapon` 20%. `applyPowerUp()` handles them. A weapon pickup raises the level up to 3, then toggles vulcan ↔ laser and resets to level 1.
- **Bosses**: `spawnBoss()` runs 1.2 s after the 18th kill in a stage. `BOSS_PATTERNS` (radial, aimed spread, columns, spiral burst, cross, seeded homing, double ring) are selected in `updateBoss()`. `killBoss()` advances `stage`.
- **Game flow**: `loseLife()`, `endGame()` (writes best score), `togglePause()`.
- **Accessibility**: `announce()` writes to a polite live region (`#srLive`). The reduced-motion setting (`reducedMotion`, initialized from `prefers-reduced-motion`) dampens screen shake and turns off the hit and bomb flashes.

## Controls (from the in-game hint)

- Mouse: move to steer, click to fire.
- Arrow keys / WASD: move. Space: fire.
- X or Shift: bomb (clears the screen and damages bosses).
- P or Esc: pause.
- Touch: drag left side to fly (virtual joystick), tap FIRE, tap BOMB.

## Conventions

- Keep the game in a single self-contained `index.html` unless the user asks for a split. Do not add a bundler or dependencies without a clear reason.
- Preserve the IIFE wrapper and `'use strict'`. New globals should not leak outside it.
- Keep existing `localStorage` key names stable.
- Game balance lives in the constants block near the top of the script (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `KILLS_PER_STAGE`, the power-up drop thresholds). Prefer changing those over hard-coding new numbers in logic.
- Canvas coordinates use the logical 480×720 space; do not use CSS pixel sizes inside the game logic.

## Verification

There is no test suite or linter configured. To check a change:

1. Open `index.html` in a browser (or serve it locally) and confirm there are no console errors.
2. Play through at least one stage to a boss on Normal, and check HUD updates, power-up pickups, bomb use, pause, and game over.
3. For mobile-facing changes, test with touch emulation.

Playwright is available in the cloud environment for automated checks if needed.

## Git

- Default development branch for this session: `claude/gifted-tesla-ngctfr`.
- Commit messages should describe the gameplay or code change in plain words.
