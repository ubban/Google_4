# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is **Sky Fighter**, a single-page HTML5 canvas vertical shoot-'em-up in the style of Raiden. There is no build step, no package manager, and no test suite.

- `index.html` contains the whole game: markup, CSS in one `<style>` block, and JavaScript in one IIFE `<script>` block (starts around line 422).
- `README.md` is a placeholder and has no project documentation.
- The only git remote branches in use are `main` and `claude/gifted-tesla-7igiqm`.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`). Nothing needs to be installed.

## Code layout inside `index.html`

The script is organised by section. Keep new code in the matching section:

- **Config constants** (around lines 463–530): storage keys (`STORAGE_*`), `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (one per stage, cycling), `ENEMY_TYPES` (grunt, interceptor, tank), and `BOSSES` (six bosses with hull colours and `hpMul`).
- **Audio** (`ensureAudio`, `beep`, `noiseBurst`): all sound is synthesised with the Web Audio API. There are no audio files. Respect `muted`.
- **UI helpers** (`renderHearts`, `renderBombs`, `flashHit`, `showComboPop`, `showStageBanner`, `screenShake`): HUD and feedback effects.
- **Input** (`joystickStart/Move/End`, `canvasPointFromEvent`, key handlers near line 770): mouse, touch joystick, keyboard.
- **Game state** (`resetGame`, `update`, `updateBoss`, `killBoss`, `loseLife`, `endGame`, `togglePause`): the core simulation, run once per frame from `loop`.
- **Spawning and weapons** (`spawnEnemy`, `spawnBoss`, `fireWeapon`, `applyPowerUp`, `BOSS_PATTERNS` and the `fire*` helpers): enemy waves, bullet patterns, power-ups.
- **Rendering** (`drawPlane`, `drawBossShip`, `drawClouds`, `draw`): everything is drawn on the canvas each frame.

`BASE_W = 480` and `BASE_H = 720` define the logical play field. `resize()` scales the canvas to fit the window.

## Controls

- Mouse: move to steer, click to fire.
- Keyboard: arrows or WASD to move, Space to fire, X or Shift for a bomb, P or Esc to pause.
- Touch: drag on the left to fly, tap FIRE, tap BOMB.
- `KeyX`, `ShiftLeft` and `ShiftRight` trigger `useBomb()`. `KeyP` and `Escape` trigger `togglePause()`.

## Persistence

Settings and the best score are stored in `localStorage` under these keys:

- `skyfighter.bestScore`
- `skyfighter.muted`
- `skyfighter.difficulty` (`easy`, `normal` or `hard`)
- `skyfighter.reducedMotion`

Reads and writes are not wrapped in try/catch. If you add new persisted state, keep the same `skyfighter.*` prefix. Reduced motion defaults to the `prefers-reduced-motion` media query until the user sets it.

## Conventions

- Keep the game a single self-contained `index.html` unless the user asks for a split. Do not add external dependencies or CDN scripts.
- Use plain ES2015+ JavaScript, matching the existing style: 2-space indentation, `const` and `let`, and no framework.
- Use the existing constant tables for tuning values (difficulty, enemy stats, boss HP multipliers) and avoid new magic numbers in the update loop.
- Keep mobile support working. Touch input and the `viewport-fit`/safe-area CSS are deliberate.
- Respect the reduced-motion setting when adding screen shake, flashes or other motion effects.

## Verifying changes

There are no automated tests or linters. To check a change:

1. Open `index.html` in a browser (or a headless Chromium) and confirm there are no console errors.
2. Play through at least one stage, a boss fight, and a game over. Check bombs, power-ups, pause and difficulty switching.
3. For visual or layout changes, check both a desktop viewport and a phone-sized viewport.

If you cannot run the game, say so in the summary and describe what you checked by reading the code.

## Git

- Develop on `claude/gifted-tesla-7igiqm`. Do not push to `main` without explicit permission.
- Do not open pull requests unless the user asks.
