# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is a single-page HTML5 canvas game, **Sky Fighter** — a Raiden-style vertical shoot-em-up.

- `index.html` — the entire game: markup, CSS (`<style>`), and JavaScript (`<script>`) in one file.
- `README.md` — minimal project readme.

There is no build step, no package manager, no test suite, and no external dependencies. Open `index.html` in a browser to run it.

## Architecture (`index.html`)

- **Structure:** HUD and overlay DOM elements, a `<canvas id="gameCanvas">`, touch controls, and a single IIFE in the `<script>` block (`'use strict'`).
- **Loop:** `requestAnimationFrame(loop)` drives `update(dt)` then `draw()`. Delta time is used for frame-rate independence.
- **Adaptive quality:** `trackPerf(dt)` samples frame times and steps a `quality` level (0 full, 1 medium, 2 low) to keep frame rate up.
- **Config tables** (near the top of the script — tune gameplay here):
  - `DIFFICULTIES` — `easy` / `normal` / `hard`: spawn rate, enemy speed, enemy fire chance, starting lives, bombs, boss HP multiplier.
  - `KILLS_PER_STAGE` — kills needed before a boss warning and boss fight.
  - `THEMES` — sky/cloud/sun palettes cycled per stage.
  - `ENEMY_TYPES` — `grunt`, `interceptor`, `tank` (with `minStage` gating).
  - `BOSSES` — boss names, colors, and HP multipliers; `BOSS_PATTERNS` holds the bullet patterns (radial, spread, spiral, cross, homing, double ring).
- **Progression:** kills increment `stageKills`; reaching `KILLS_PER_STAGE` triggers `spawnBoss()`. Defeating a boss (`killBoss()`) advances `stage`.
- **Weapons and power-ups:** Vulcan/Laser weapon with 3 levels (`fireWeapon()`, `applyPowerUp()`), limited bombs (`useBomb()`), and a kill-chain score multiplier (`addScore()`, `breakChain()`).
- **Rendering:** `drawPlane`, `drawBossShip`, `drawClouds`, and `draw()` — all canvas 2D, no sprite assets. Keep it that way unless asked otherwise.
- **Audio:** Web Audio API, created lazily in `ensureAudio()` (browsers require a user gesture). Sound effects are synthesized via `beep()` and `noiseBurst()`.

## Persistence

`localStorage` keys (prefix `skyfighter.`):

| Key | Purpose |
| --- | --- |
| `skyfighter.bestScore` | High score |
| `skyfighter.muted` | Mute toggle (`'1'`/`'0'`) |
| `skyfighter.difficulty` | Selected difficulty |
| `skyfighter.reducedMotion` | Reduced-motion override; defaults to the `prefers-reduced-motion` media query |

Changing these key names will reset players' saved data — avoid renaming them without a migration.

## Controls

- **Keyboard:** Arrow keys or WASD to move; Space to fire; X or Shift to use a bomb; P or Escape to pause.
- **Touch:** on-screen joystick (`moveZone`), fire button, and bomb button.
- **Mouse:** moving over the canvas steers the ship (`mouseActive`); the fire button also works with mouse.

## Conventions

- Keep the game as a **single self-contained HTML file** unless the user asks for a split. No frameworks, no bundlers.
- Use plain ES2015+ JavaScript, `const`/`let`, and arrow functions consistent with the existing code.
- Preserve the `'use strict'` IIFE wrapper and avoid leaking globals.
- Keep rendering on the 2D canvas API. Respect the reduced-motion setting when adding new screen effects (shake, flashes, parallax).
- Any new user-facing text should be announced for screen readers through the existing `announce()` helper where appropriate.

## Verifying changes

No automated tests exist. To verify a change:

1. Open `index.html` in a desktop browser and play through at least one stage and one boss.
2. Check touch controls with a mobile viewport (browser devtools device emulation).
3. Confirm the HUD, pause overlay, and game-over screen still render, and that the best score persists across reloads.
4. Test all three difficulties if you touched balance values.

## Git

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-71cqhq`). Do not push to `main` without explicit permission.
- Keep commit messages descriptive and focused on gameplay or UI changes.
