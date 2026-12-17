# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs as a single HTML5 canvas page.

| File | Purpose |
| --- | --- |
| `index.html` | The entire game: inline CSS, inline JavaScript, and the `<canvas>` element. About 1,670 lines. |
| `README.md` | Minimal project title. |
| `CLAUDE.md` | This file. |

There is no build step, no package manager, no bundler, no test suite, and no linter configured. Do not add them unless asked.

## Running the game

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- No dependencies are loaded from a CDN. Everything is inline, so the game works offline.

## Architecture of `index.html`

The file has three parts, in order: a `<style>` block, the HTML markup (HUD, overlays, and the `#gameCanvas` canvas), and one `<script>` block.

Inside the script, the code is organised roughly as follows:

- **Configuration constants** near the top:
  - `STORAGE_*` keys for `localStorage` (see below).
  - `DIFFICULTIES` table: `easy`, `normal`, `hard`. Each entry sets spawn timing, enemy speed, enemy fire chance, starting lives and bombs, and a boss HP multiplier.
  - `KILLS_PER_STAGE` (currently 18). Killing this many enemies triggers the boss for the stage.
  - `THEMES`, `ENEMY_TYPES` (grunt, interceptor, tank), and `BOSSES`.
- **Canvas sizing**: `BASE_W = 480`, `BASE_H = 720`. `resize()` scales the canvas to fit the viewport. Game logic uses the base coordinate space.
- **Input**: keyboard and mouse handlers, plus touch controls (a left-side joystick and on-screen FIRE and BOMB buttons). Mobile support is part of the core experience, so test changes to input on touch as well as on desktop.
- **Audio**: a Web Audio API layer built from `beep()` and `noiseBurst()`. Audio is created lazily on the first user gesture via `ensureAudio()`. Browsers block audio before a gesture, so keep that ordering.
- **Game state and loop**: `resetGame()` initialises state. `update(dt)` advances the simulation. `draw()` renders. `loop(now)` is a `requestAnimationFrame` loop that drives both using delta time, clamped to 50 ms so a backgrounded tab does not jump. Pause is handled by `togglePause()`.
- **Weapons and power-ups**: `fireWeapon()` and `applyPowerUp()`. Weapons have three power levels. Smart bombs are limited per life and are triggered by `useBomb()`.
- **Bosses**: `spawnBoss()`, `updateBoss()`, and `killBoss()`. Each boss design has a movement and a firing pattern. `BOSS_PATTERNS` maps boss designs to bullet patterns by index.
- **Scoring**: `addScore()` applies a kill-chain multiplier that `breakChain()` resets.
- **Rendering helpers**: `drawPlane()`, `drawBossShip()`, `drawClouds()`, plus HUD helpers such as `renderHearts()`, `renderBombs()`, `showComboPop()`, `showStageBanner()`, and `screenShake()`.
- **Accessibility**: a reduced-motion setting (`reducedMotion`) turns off or dampens screen shake, flashes, and similar effects. Any new motion effect should respect it.

### Persisted state

The game stores these keys in `localStorage`. Keep the names stable, because changing them resets players' saved data.

| Key | Meaning |
| --- | --- |
| `skyfighter.bestScore` | High score |
| `skyfighter.muted` | `'1'` when audio is muted |
| `skyfighter.difficulty` | Selected difficulty name |
| `skyfighter.reducedMotion` | `'1'` or `'0'`. If unset, the default comes from the system preference |

Every `localStorage` access should tolerate failure (private mode, blocked storage). Wrap reads and writes in `try/catch` if you add new ones.

### Controls (for reference when changing input)

- Mouse: move to steer, click to fire.
- Keyboard: Arrow keys or WASD to move, Space to fire, X or Shift to bomb, P or Esc to pause.
- Touch: drag left to fly, tap FIRE, tap BOMB.

## Conventions

- **Single-file design.** Keep the game in `index.html` unless the user asks for a split. Do not introduce a framework or a build step for a change that can be made in place.
- **Plain JavaScript, ES2017+ syntax.** Match the existing style: two-space indentation, `const` and `let`, arrow functions for callbacks, and named `function` declarations for game routines.
- **Keep numbers in the constants tables.** Tuning values belong in `DIFFICULTIES`, `BOSSES`, `ENEMY_TYPES`, or the other config objects, not inline in logic.
- **Do not add external dependencies or CDN links** without asking. The game is intentionally self-contained.
- **Preserve the mobile layout.** The HUD uses `clamp()` font sizes and wraps with `flex-wrap`. Check layout at phone widths when touching CSS.

## Verifying changes

There is no automated test suite. Verify by:

1. Opening `index.html` in a browser and playing through at least one stage and one boss fight.
2. Checking all three difficulties if you touched `DIFFICULTIES` or spawn logic.
3. Checking pause, mute, and reduced-motion toggles if you touched those paths.
4. Checking touch controls in a mobile-sized viewport if you touched input, HUD, or layout.
5. Confirming there are no console errors on load or during play.

If you cannot run a browser in the environment, say so in your summary and describe what you verified by reading the code.

## Git workflow

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-m7h6rv`). Do not push to other branches without explicit permission.
- Write commit messages in the imperative mood, with a short subject line and a body that explains the why when it isn't obvious.
- Do not open a pull request unless the user asks for one.
- Do not commit secrets or local settings files.
