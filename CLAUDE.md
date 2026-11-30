# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this project is

**Sky Fighter** is a Raiden-style vertical shoot-'em-up that runs in the browser as a single-page HTML5 canvas game. The whole game lives in `index.html`: inline CSS in `<style>`, markup, and one IIFE-wrapped inline `<script>`. `README.md` is only a placeholder.

There is no build step, package manager, bundler, test suite, or linter. Do not add one unless asked.

## Repository layout

- `index.html`: the entire game (~1,670 lines).
- `README.md`: placeholder title only.
- `CLAUDE.md`: this file.

## Running it

Open `index.html` directly in a browser, or serve the folder with any static server (e.g. `python3 -m http.server`). No install step is needed.

## Code map (`index.html`)

Inside the main IIFE in the `<script>` block, roughly in order:

- **DOM refs and storage keys**: `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED` (all under the `skyfighter.*` prefix in `localStorage`).
- **Adaptive quality**: `trackPerf` drops render quality (`quality` 0–2) when frame time stays high.
- **Tuning tables**:
  - `DIFFICULTIES`: spawn rates, enemy speed and fire chance, starting `lives`, starting `bombs`, `bossHpMul`.
  - `KILLS_PER_STAGE` (18).
  - `THEMES`: sky gradients per stage, cycled by stage.
  - `ENEMY_TYPES`: `grunt`, `interceptor` (weaving), `tank` (4 HP, unlocks at stage 2).
  - `BOSSES`: six bosses in order (VANGUARD → TITAN), each with colors and `hpMul`.
- **Audio**: WebAudio synth (`beep`, `noiseBurst`, `sfx.*`). `ensureAudio()` must run from a user gesture.
- **HUD and feedback**: `renderHearts`, `renderBombs`, `flashHit`, `flashBomb`, `showComboPop`, `showStageBanner`, `screenShake`, and `announce` (an `aria-live` region for screen readers).
- **Layout and input**: `resize()` scales a fixed `BASE_W × BASE_H` (480×720) logical canvas. Keyboard, mouse, and touch (virtual joystick plus fire/bomb buttons) all feed the same state.
- **Game state**: `resetGame()` sets `player`, `bullets`, `enemies`, `enemyBullets`, `particles`, `powerUps`, and `boss`.
- **Simulation**: `update(dt)` handles spawning, movement, collisions, power-up pickup, and score. Other helpers are `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `fireWeapon`, `useBomb`, `addScore` (kill-chain multiplier), `breakChain`, `applyPowerUp`, `loseLife`, `killBoss`, `endGame`, and `togglePause`.
- **Boss patterns**: `BOSS_PATTERNS` and the `fire*` helpers (radial, aimed spread, columns, spiral, cross, seeded homing, double ring). `updateBoss(dt)` drives them.
- **Rendering**: `draw()` runs each frame and calls `drawPlane`, `drawBossShip`, and `drawClouds` (parallax layers).
- **Loop**: `loop(now)` clamps `dt` to 50 ms, then calls `update` and `draw` only when running and not paused.

Controls:
- Keyboard: arrows/WASD move, Space fires, `X` / Shift bombs, `P` / Esc pauses.
- Touch and mouse: see the input handlers near lines 769–861.

## Conventions

- **Single file**: keep the game in `index.html` unless the user asks for a split. Don't introduce modules, frameworks, or a build step.
- **Vanilla JS**: no libraries. Keep the existing style: `const` and `let`, arrow functions, the IIFE scope, and no globals beyond what already exists.
- **Dependencies**: none. Don't add CDN scripts or fonts without asking.
- **Game-loop discipline**: time-based movement uses `dt` (seconds). Don't use frame counts for gameplay timing.
- **Persistence**: only through the existing `skyfighter.*` `localStorage` keys. The current code does not wrap these calls in try/catch, so new storage access should do so to keep the game working when storage is blocked. Keep new keys under the same prefix.
- **Accessibility**: respect `reducedMotion`. `screenShake` scales the magnitude down and caps duration, and `flashHit` returns early. Announce important state changes through `announce()`.
- **Mobile**: keep the layout usable at phone widths. The page disables zoom and touch scrolling on purpose; don't remove those viewport and `touch-action` settings.
- **Tuning**: balance changes should go in the existing tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`) rather than new hardcoded numbers in logic.
- **Style**: 2-space indentation, single quotes in JS, semicolons.

## Verifying changes

There are no automated tests. After a gameplay or rendering change:

1. Open `index.html` in a browser (or use the Playwright browser available in the cloud environment) and check the browser console for errors.
2. Play through a few stages on each difficulty if the change touches spawning, scoring, or bosses.
3. Check the mobile layout (narrow viewport) if the change touches HUD or controls.
4. Check that the pause, mute, difficulty, and reduced-motion toggles still work.

Say clearly in the final report what was and was not verified.

## Git

- Develop on the branch the session specifies. Don't push to other branches without permission.
- Don't open a pull request unless asked.
- Keep commits focused. Commit messages should describe the change in the imperative mood.
