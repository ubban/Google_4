# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a single-page browser game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up. The entire game lives in one file, `index.html`, with inline `<style>` and an inline `<script>`. There is no build step, no package manager, no framework, and no test suite.

Files:

- `index.html` (~1,670 lines): the complete game (markup, CSS, and JavaScript).
- `README.md`: a one-line title. Keep it accurate if you change the project's description.
- `CLAUDE.md`: this file.

## Running and verifying

- Open `index.html` directly in a browser. No server is required.
- There are no automated tests, linters, or build commands. Verify changes by playing the game in a browser and exercising the path you changed (for example: a new weapon, a boss pattern, or a menu option).
- Headless verification is possible with the pre-installed Playwright/Chromium: load `file://.../index.html`, drive input, and check for console errors.
- Check the page at phone width as well as desktop. The layout and touch controls are part of the game.

## Architecture of `index.html`

The script is one IIFE (`(function () { 'use strict'; ... })();`). Nothing is exported to `window`, so all state is private to that closure. Keep new code inside the IIFE.

Main sections, in the order they appear in the script:

1. **DOM references**: `const xxxEl = document.getElementById(...)` for every HUD, overlay, and control element.
2. **Persistence keys**: `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED`, all under the `skyfighter.*` namespace. Reads and writes go through `localStorage`.
3. **Audio**: `ensureAudio()`, `beep()`, `noiseBurst()`, `panFor()`. Audio is created lazily, after a user gesture.
4. **Tuning tables**:
   - `DIFFICULTIES`: spawn rates, enemy speed, enemy fire chance, starting lives and bombs, and boss HP multiplier for `easy`, `normal`, and `hard`.
   - `KILLS_PER_STAGE` (18): kills required to advance a stage.
   - `THEMES`: six sky palettes, rotated by stage.
   - `ENEMY_TYPES`: `grunt`, `interceptor` (weaving), and `tank`. Each has a `minStage` gate.
   - `BOSSES`: six bosses (`VANGUARD`, `BEHEMOTH`, `SPECTER`, `DREADNOUGHT`, `WRAITH`, `TITAN`) with colors and an `hpMul`.
   - `BOSS_PATTERNS`: bullet patterns (radial, aimed spread, columns, spiral, cross, homing, double ring).
5. **Input**: a `keydown`/`keyup` handler writes to a `keys` map. Touch uses a joystick in `moveZone` and buttons for fire and bomb. Pointer and touch handlers are in the same area.
6. **Game state and lifecycle**: `resetGame()`, `update(dt)`, `applyPowerUp()`, `useBomb()`, `fireWeapon()`, `loseLife()`, `killBoss()`, `endGame()`, `togglePause()`.
7. **Rendering**: `draw()` and its helpers (`drawPlane`, `drawBossShip`, `drawClouds`). Screen shake and the hit or bomb flash are applied here.
8. **Main loop**: `loop(now)` clamps `dt` to 50 ms, calls `update` and `draw` only while `running && !paused`, and calls `requestAnimationFrame`.

Key global-like state to know about: `player` (position, weapon, level, cooldowns, invulnerability), `bestScore`, `muted`, `difficulty`, `reducedMotion`, and the `stage` / `kills` / `stageKills` counters. These are declared with `let` near the top of the game-state section.

## Conventions

- **Single file.** Do not split `index.html` into modules or add a build step unless the user asks for it. The repository is deliberately dependency-free.
- **Tuning lives in tables.** Change difficulty, enemy stats, boss HP, and palettes in the constant tables above, not inline in update logic.
- **Persistence is best-effort.** Preserve the existing `skyfighter.*` keys so saved scores, mute, difficulty, and reduced-motion settings survive. Never store anything that identifies the player.
- **Accessibility and motion.** Respect the `reducedMotion` setting for new visual effects (screen shake, flashes, pulses). Announce important state changes through the `srLive` live region via `announce()`.
- **Touch and desktop parity.** Any new action needs a keyboard binding and a touch control, or a clear reason it cannot have both.
- **Keep the HUD in sync.** When you add a stat or status, update both the markup and the render function that writes it.
- **Dark-only theme.** The page sets `color-scheme: dark`. New UI should match the existing palette (`#05122b`, `#0b1d3a`, `#1976d2`, `#7CFC00`).
- **Comments.** The code is terse and mostly self-explanatory. Add a comment only for non-obvious tuning or behavior.

## Working in this repo

- Develop on the branch assigned to the session. Do not push to other branches without permission.
- Commit in small, focused changes with messages that say what changed in the game.
- Do not create pull requests unless the user asks for one.
- Before committing, open the game in a browser and confirm it loads with no console errors and that the area you changed behaves correctly.
- Do not add dependencies, a `package.json`, or a framework without explicit approval. This would change the project's nature.
