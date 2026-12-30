# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this project is

**Sky Fighter** — a Raiden-style vertical shoot-'em-up, delivered as a single self-contained HTML5 canvas page.

- The whole game lives in `index.html` (~1,670 lines): markup, CSS in a `<style>` block, and JavaScript in one `<script>` wrapped in an IIFE with `'use strict'`.
- `README.md` is a placeholder and carries no project documentation.
- There is no build step, no bundler, no package manager, no test suite, and no linter configured. Nothing needs to be installed.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- There are no automated tests. Verify changes by playing the game in a browser: start a run, exercise the affected code path, and check the console for errors.
- For mobile-layout or touch changes, test with touch emulation or a narrow viewport; the layout uses `viewport-fit=cover` and a joystick/fire/bomb touch overlay.

## Code layout (inside `index.html`)

Top to bottom:

1. **Markup** — `#container` holds the `<canvas id="gameCanvas">`, HUD (`#hud`, `#topBar`, `#bossBarWrap`), transient popups (`#comboPop`, `#stageBanner`), touch controls (`#touchControls`), and the start/pause/game-over `#overlay` card with difficulty buttons (`.diffBtn`).
2. **`<style>`** — all styling, including the `.reduced-motion` body class and the `.sr-only` utility.
3. **Script, in an IIFE** — grouped by section comments:
   - **Config constants:** `STORAGE_*` localStorage keys, `DIFFICULTIES` (spawn rates, enemy speed/fire chance, starting lives and bombs, boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES` (six sky palettes that cycle by stage), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses with colours and HP multipliers).
   - **Adaptive performance:** `trackPerf` samples frame times and steps a `quality` level (0–2) up or down.
   - **Audio:** Web Audio helpers — `ensureAudio`, `beep`, `noiseBurst`, and an `EXPLODE_SFX` map. Audio is created lazily on the first user gesture.
   - **UI helpers:** hearts/bombs rendering, hit and bomb flashes, combo pops, stage banners, screen shake, mute/motion/difficulty toggles.
   - **Resize and input:** `BASE_W × BASE_H` = 480 × 720 logical canvas, scaled by `resize()`. Keyboard (`keys[e.code]`), mouse (steer and click-to-fire on canvas), and touch (joystick, fire and bomb buttons).
   - **Game state:** `resetGame()` initialises run state; `update(dt)` advances the simulation; `draw()` renders; `loop(now)` is the `requestAnimationFrame` driver.
   - **Weapons and power-ups:** `fireWeapon()` (Vulcan/Laser, 3 levels), `useBomb()` (screen-clearing, also damages bosses), `maybeSpawnPowerUp`, `applyPowerUp` (`life`, `bomb`, `weapon`).
   - **Bosses:** `spawnBoss`, `updateBoss`, `killBoss`, and a family of pattern emitters (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`) selected via `BOSS_PATTERNS`.
   - **Game flow:** `loseLife`, `endGame`, `togglePause`. Best score is written to localStorage on game over.
   - **Rendering helpers:** `drawPlane`, `drawBossShip`, `drawClouds`, parallax and sun glow.

## Game-flow facts worth knowing

- Reaching `KILLS_PER_STAGE` kills in a stage schedules a boss (spawned ~1.2 s later via `setTimeout`). The stage counter only increments in `killBoss()`, when that boss is defeated; the theme is `THEMES[(stage - 1) % THEMES.length]`.
- Score is multiplied by a kill-chain combo; `breakChain()` resets it when the player loses a life (`loseLife()`) and when the chain timer runs out.
- Persisted keys in localStorage: `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. Changing these names breaks saved player data — treat them as a public contract.
- Reduced motion defaults to the `prefers-reduced-motion` media query unless the player has set it explicitly.

## Controls (keep the in-game hint in sync)

The on-screen hint is `#controlsHint` (around line 417). If you add or change a control, update that text as well as the code.

- Mouse: move to steer, click to fire.
- Keyboard: arrows/WASD move, Space fire, X or Shift bomb, P or Esc pause.
- Touch: drag left zone to fly, tap FIRE, tap BOMB.

## Conventions

- Keep it a single file. Do not introduce a build step, framework, or external dependency unless the user asks for it.
- Keep the IIFE and `'use strict'`; do not leak new globals onto `window`.
- Put tunable numbers in the config constants (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coding them in logic.
- Respect the `reducedMotion` flag and the `quality` level when adding visual effects (particles, shake, flashes).
- Use `announce()` for any new state change that a screen-reader user should hear.
- Match the existing style: 2-space indentation, single quotes in JS, `const`/`let` (no `var`), arrow functions for callbacks.

## Git

- Development branch for this work: `claude/gifted-tesla-0pqeqb`.
- Commit messages in this repo are short imperative summaries, with an optional bulleted body describing the change.
