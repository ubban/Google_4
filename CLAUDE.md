# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

A small, dependency-free browser game: **Sky Fighter**, a Raiden-style vertical shoot-'em-up. The entire game is a single self-contained file, `index.html` (HTML + CSS + JavaScript, about 1,670 lines). `README.md` is a placeholder and contains no project documentation.

There is no build step, no package manager, no test suite, and no linter configured. To run the game, open `index.html` in a browser, or serve the directory with any static file server.

## Repository layout

```
index.html   # The whole game: markup (#container, #hud, #touchControls, #overlay),
             # inline <style>, and one IIFE <script> containing all game logic
README.md    # Placeholder only
```

Inside the `<script>` block the code is wrapped in `(function () { 'use strict'; ... })();`. Nothing is exported and there are no globals, so all state lives in that closure.

## Architecture of the script

Sections appear in this order, marked by `// ---------- ... ----------` comments:

- **Setup and DOM refs**: `canvas` / `ctx`, and `getElementById` lookups for the HUD, overlay, and touch controls.
- **Storage keys**: `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion` (all in `localStorage`).
- **Adaptive performance**: `trackPerf()` samples frame times and moves `quality` between 0 (full), 1 (medium), and 2 (low).
- **Config tables**:
  - `DIFFICULTIES` (easy / normal / hard): spawn rate, enemy speed, enemy shoot chance, starting lives and bombs, and boss HP multiplier.
  - `THEMES`: six sky palettes, cycled by `(stage - 1) % THEMES.length`.
  - `ENEMY_TYPES`: `grunt`, `interceptor` (weaves), and `tank` (4 HP, appears from stage 2).
  - `BOSSES`: six bosses (VANGUARD, BEHEMOTH, SPECTER, DREADNOUGHT, WRAITH, TITAN), each with colours and an `hpMul`.
  - `KILLS_PER_STAGE = 18`: kills needed to trigger a boss fight.
- **Audio**: a WebAudio `sfx` object built from `beep()` and `noiseBurst()`. `ensureAudio()` creates the context lazily on first user gesture.
- **Input**: keyboard (`keys[e.code]`), mouse (steer and fire on the canvas), and touch (virtual joystick on `#moveZone`, plus `#fireBtn` and `#bombBtn`).
- **Game state and flow**: `resetGame()`, `update(dt)`, `draw()`, `loop(now)`, plus `togglePause()`, `loseLife()`, `endGame()`, `killBoss()`.
- **Weapons and power-ups**: `fireWeapon()` and `applyPowerUp()`. Power-ups are `life`, `bomb`, and `weapon`. Weapon upgrades go through levels 1–3, then switch between `vulcan` and `laser`.
- **Bosses**: `spawnBoss()`, `updateBoss()`, and `BOSS_PATTERNS`, a set of bullet-pattern helpers (radial, aimed spread, columns, spiral, cross, homing, double ring).
- **Rendering**: `drawPlane()`, `drawBossShip()`, `drawClouds()`, and `draw()`.
- **Bootstrap**: reads saved settings, calls `setDifficulty()`, then starts `requestAnimationFrame(loop)`.

## Controls (from the in-game hint)

- Keyboard: Arrows or WASD to move, Space to fire, X or Shift for a bomb, P or Esc to pause.
- Mouse: move to steer, click to fire.
- Touch: drag on the left to fly, tap FIRE, tap BOMB.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Do not add a build step, framework, or npm dependency without asking.
- Keep the code in the existing style: vanilla JS, `const` by default, `'use strict'` inside the IIFE, and ES2015+ features only.
- Tune gameplay through the config tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `KILLS_PER_STAGE`) rather than hard-coding numbers in the loops.
- Respect the accessibility paths: `reducedMotion` softens screen shake and skips hit/bomb flashes, and `announce()` writes to the `aria-live` region. New feedback should go through those paths.
- Persist user preferences only through the existing `skyfighter.*` keys, or add new keys with the same prefix.
- Do not store the best score or other progress anywhere other than `localStorage`.

## Verifying changes

There are no automated tests. After changing game logic or markup:

1. Open `index.html` in a browser, or run a static server, and check the console for errors.
2. Start a game, then check movement, firing, a bomb, a power-up, a boss fight, pause, and game over.
3. For layout or touch changes, check both desktop and a narrow mobile viewport.

A headless Playwright run is a reasonable way to check for JavaScript errors.

## Git

- Default branch work goes on feature branches. Commit and push only when asked.
- Commit messages should be short and imperative, in the style of the existing history (for example, "Add Sky Fighter: Raiden-style vertical shoot-em-up game").
