# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

**Sky Fighter** is a Raiden-style vertical shoot-'em-up built as a single-page HTML5 canvas game.

- Everything lives in `index.html`: markup, CSS (`<style>`, ~lines 10–362), and game logic (one inline `<script>` IIFE, ~lines 422 onward).
- No build step, no package manager, no dependencies, no test suite. Open the file in a browser to run it.
- `README.md` is a placeholder; there is no other source code.

## Repository layout

| Path | Purpose |
| --- | --- |
| `index.html` | The entire game (HTML, CSS, JS) |
| `README.md` | Minimal project readme |
| `CLAUDE.md` | This file |

## Running and verifying changes

- Run locally with any static server, e.g. `python3 -m http.server 8000`, then open `http://localhost:8000/index.html`. Opening the file directly via `file://` also works.
- There are no automated tests or linters configured. Verify changes by loading the game in a browser and playing through the affected system (movement, firing, bombs, stage transitions, boss fight, pause, game over).
- For a quick syntax check of the inline script, extract the `<script>` block and run `node --check` on it.

## Code structure inside `index.html`

The script is wrapped in an IIFE with `'use strict'`. Key sections, in order of appearance:

1. **Element references** – `document.getElementById` lookups for the HUD, overlay, touch controls, and buttons.
2. **Config constants**
   - `STORAGE_*` keys (`skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`).
   - `DIFFICULTIES` (`easy` / `normal` / `hard`): spawn rate, enemy speed, enemy fire chance, starting lives and bombs, boss HP multiplier.
   - `KILLS_PER_STAGE` (18) – kills needed to advance a stage.
   - `THEMES` – sky gradient, cloud/sun colors, and name per stage; cycled by stage.
   - `ENEMY_TYPES` and `BOSSES` – enemy stats and boss palettes/HP multipliers.
   - `BOSS_PATTERNS` – bullet pattern functions (radial, aimed spread, columns, spiral, cross, homing, double ring).
3. **Audio** – lazily created via `ensureAudio()`; `beep()` and `noiseBurst()` synthesize all sound effects (no audio files).
4. **Input** – `keys` map fed by `keydown`/`keyup`; touch joystick (`joystick*`), fire and bomb buttons, and mouse/pointer handling on the canvas.
5. **Game state and actions** – `resetGame()`, `fireWeapon()` (Vulcan/Laser, 3 power levels), `useBomb()`, `applyPowerUp()`, `addScore()` / `breakChain()` (kill-chain multiplier), `loseLife()`, `endGame()`, `togglePause()`.
6. **Spawning** – `spawnEnemy()`, `spawnBoss()`, `maybeSpawnPowerUp()`.
7. **Update** – `update(dt)` advances the simulation; `updateBoss(dt)` drives boss phases; `killBoss()` advances the stage.
8. **Rendering** – `drawPlane()`, `drawBossShip()`, `drawClouds()`, `draw()`.
9. **Main loop** – `loop(now)` via `requestAnimationFrame`, with `dt` clamping.

### Keyboard controls

- Move: Arrow keys or `WASD`
- Fire: hold `Space`
- Bomb: `X` or either `Shift`
- Pause: `P` or `Escape`

Touch and mouse controls are provided through the on-screen joystick, fire button, and bomb button.

## Persistence

Settings and the best score are stored in `localStorage` under the `skyfighter.*` keys listed above. Reads are wrapped so the game still works if storage is unavailable or throws; keep that pattern when adding new persisted values.

## Conventions

- Keep everything in the single file unless the user asks for a split. Do not introduce a build tool, framework, or external dependency without an explicit request.
- Match the existing style: 2-space indentation, `const`/`let`, small named helper functions, and `UPPER_SNAKE_CASE` for config constants.
- Game tuning values (speeds, spawn rates, HP multipliers, pattern counts) live in the constant tables near the top of the script. Prefer editing those tables over hard-coding numbers in logic.
- Accessibility features already exist (`reducedMotion` setting, `srLive` live region for announcements, `announce()` helper). Preserve them when changing UI or effects.
- Preserve mobile support: the layout uses viewport-fit and touch controls, and `resize()` scales the canvas to `BASE_W` × `BASE_H` (480 × 720).

## Git

- Development branch for this work: `claude/gifted-tesla-tevs3v`.
- Commit messages: short imperative subject, with a body describing the change when it is non-trivial.
