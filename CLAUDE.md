# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs as a single-page HTML5 canvas game. The whole game lives in one file:

- `index.html` (~1,670 lines): inline `<style>`, the HUD/overlay markup, and one inline `<script>` wrapped in an IIFE with `'use strict'`.
- `README.md`: placeholder title only.

There is no build step, no package manager, no bundler, no framework, and no test suite. Nothing needs to be installed. To run the game, open `index.html` in a browser (or serve the directory with any static server).

## Working conventions

- **Keep it a single file** unless the user asks for a split. Styles stay in the `<style>` block and logic stays in the IIFE. Do not introduce external dependencies, CDNs, or a build step without asking.
- **No network calls.** The game is self-contained; persistence is `localStorage` only.
- **Preserve the IIFE and `'use strict'`.** Top-level globals should not leak out of the script.
- **Match the existing style:** `const`/`let`, arrow functions for callbacks, two-space indentation, single quotes in JS, and short section comments.
- **Verify changes in a browser.** There are no automated tests, so after editing gameplay, rendering, or input code, load `index.html` and play through the affected path (start, fire, bomb, pause, boss, game over). Check the browser console for errors.
- **Mind the mobile path.** Touch controls (`#touchControls`, joystick, FIRE/BOMB buttons) and the `resize()` logic share the same game state as keyboard and mouse input. A change to input or layout should be checked in both.

## Architecture (inside `index.html`)

The script is organized roughly in this order:

1. **DOM references**: `getElementById` lookups for the canvas, HUD, overlay, and touch controls.
2. **Constants**
   - `STORAGE_*` keys (see Persistence below).
   - `DIFFICULTIES`: `easy` / `normal` / `hard` tuning (spawn rates, enemy speed, shoot chance, starting lives and bombs, boss HP multiplier).
   - `KILLS_PER_STAGE` (18): kills needed to advance a stage.
   - `THEMES`: six sky palettes that cycle by stage.
   - `ENEMY_TYPES`: `grunt`, `interceptor` (weaving), `tank` (4 HP, unlocks at stage 2).
   - `BOSSES`: six bosses (VANGUARD, BEHEMOTH, SPECTER, DREADNOUGHT, WRAITH, TITAN), each with colors and an HP multiplier.
   - `BOSS_PATTERNS`: per-boss arrays of attack functions, one picked per phase.
3. **Audio**: `ensureAudio()` creates the `AudioContext` lazily on the first user gesture. `beep()` and `noiseBurst()` synthesize sound effects. The `sfx` object maps named effects (`uiClick`, `powerup`, explosion variants) to these.
4. **UI helpers**: `renderHearts`, `renderBombs`, `showComboPop`, `showStageBanner`, `screenShake`, `flashHit`, `flashBomb`, and `announce()` (screen-reader live region).
5. **Input**: keyboard (`keys` map, `keydown`/`keyup`), mouse (`canvasPointFromEvent`, steer and click-to-fire), and touch (joystick, `fireBtn`, `bombBtn`).
6. **Game state and loop**
   - `resetGame()` initializes state.
   - `update(dt)` advances the simulation: player, enemies, bullets, power-ups, collisions, and stage progression.
   - `draw()` renders the frame. `loop(now)` drives `update` and `draw` through `requestAnimationFrame`.
   - `trackPerf(dt)` monitors frame time.
7. **Gameplay systems**
   - Weapons: `fireWeapon()` implements Vulcan and Laser, each with 3 levels.
   - Power-ups: `maybeSpawnPowerUp()` drops `life`, `bomb`, or `weapon` pickups. `applyPowerUp()` applies them. The weapon pickup upgrades level, then toggles weapon type.
   - Bombs: `useBomb()` clears the screen and damages bosses. Stock starts at the difficulty's bomb count at the start of a game, is capped by `maxBombs`, and goes up by one per bomb pickup. It is not restored on life loss.
   - Scoring: `addScore()` applies the kill-chain multiplier. `breakChain()` resets it.
   - Bosses: `spawnBoss()`, `updateBoss()`, `killBoss()`. Pattern helpers (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`) build the bullet patterns.
   - Lives: `loseLife()`. `endGame()` shows the overlay and saves the best score.
   - Pause: `togglePause()`.
8. **Start-up**: the Start button calls `ensureAudio()`, then `resetGame()`. `requestAnimationFrame(loop)` runs at the end.

## Controls

| Action | Keyboard | Mouse | Touch |
| --- | --- | --- | --- |
| Move | Arrows / WASD | Move cursor over canvas | Drag left zone (joystick) |
| Fire | Space (hold) | Click the canvas | FIRE button (hold) |
| Bomb | X or Shift | — | BOMB button |
| Pause | P or Esc | Pause button | Pause button |

Mute and reduced-motion toggles are in the top bar.

## Persistence

All saved state uses `localStorage` under these keys. Keep names stable, since changing them resets player data.

| Key | Meaning |
| --- | --- |
| `skyfighter.bestScore` | Best score (number) |
| `skyfighter.muted` | `'1'` if muted |
| `skyfighter.difficulty` | `easy`, `normal`, or `hard` |
| `skyfighter.reducedMotion` | `'1'` or `'0'`. If unset, falls back to `prefers-reduced-motion` |

## Accessibility

- `#srLive` is an `aria-live` region. Use `announce(text)` for important state changes (stage start, boss, game over), not for every frame.
- Reduced motion disables or softens screen shake, flashes, and the low-health pulse. Respect `reducedMotion` in any new visual effect that moves the camera or flashes the screen.

## Git

- Development branch for this work: `claude/gifted-tesla-kem0nl`. Commit and push there; do not push to other branches without explicit permission.
- Don't open a pull request unless the user asks for one.
- Commit messages should describe the gameplay or UI change in plain terms, following the style of the existing history (short imperative subject, bullet-point body when there are several changes).
