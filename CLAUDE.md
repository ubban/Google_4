# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

**Sky Fighter** is a Raiden-style vertical shoot-'em-up that runs entirely in the browser. The whole game is a single self-contained file, `index.html`, with inline CSS and one inline `<script>` that wraps everything in an IIFE. There is no build step, no bundler, no package manager, no framework, and no external dependencies.

Repository contents:

- `index.html` — the complete game (markup, styles, and logic).
- `README.md` — minimal project readme.

## Running the game

No build or install is needed. Either:

- open `index.html` directly in a modern browser, or
- serve the directory with any static server (for example `python3 -m http.server`) and open the page.

## Architecture (`index.html`)

- **Rendering:** a single `<canvas id="gameCanvas">` using the 2D context. The logical resolution is fixed at `BASE_W = 480`, `BASE_H = 720`; `resize()` scales the canvas CSS size to fit the window (capped at 1.6x).
- **Loop:** `requestAnimationFrame` drives `loop(now)`, which clamps `dt` to 0.05 s, calls `trackPerf(dt)` (adaptive `quality` level), then `update(dt)` and `draw()` while `running && !paused`.
- **State:** module-level `let` variables inside the IIFE (`player`, `bullets`, `enemies`, `enemyBullets`, `particles`, `powerUps`, `boss`, `score`, `lives`, `stage`, `chain`, `multiplier`, and so on). `resetGame()` initializes them for a new run; `endGame()` stops the loop state.
- **Tunables** are plain constant objects near the top of the script:
  - `DIFFICULTIES` (`easy` / `normal` / `hard`): spawn rates, enemy speed, enemy shoot chance, starting lives, starting bombs, boss HP multiplier.
  - `KILLS_PER_STAGE` — kills needed before a boss appears.
  - `THEMES` — six sky palettes, cycled by stage (`(stage - 1) % THEMES.length`).
  - `ENEMY_TYPES` — `grunt`, `interceptor`, `tank` (with `minStage` gating).
  - `BOSSES` — six boss designs (`VANGUARD` through `TITAN`), each with its own colors and `hpMul`; their attack patterns live in `BOSS_PATTERNS` and the `fire*` helpers.
- **Systems:**
  - Weapons: `vulcan` and `laser`, each with a level (`fireWeapon`, `applyPowerUp`).
  - Smart bombs: `useBomb()` clears the screen and damages bosses.
  - Kill-chain multiplier: `addScore`, `breakChain`; losing a life breaks the chain.
  - Stages: `spawnEnemy`, `spawnBoss`, `killBoss` (advances `stage`).
  - Audio: Web Audio API via `sfx` helpers (`beep`, `noiseBurst`). `ensureAudio()` must run from a user gesture before sound plays.
  - Input: keyboard (`keys` map keyed by `KeyboardEvent.code`), mouse on the canvas, and touch (virtual joystick, FIRE, and BOMB buttons).
- **Persistence:** `localStorage` keys, all prefixed `skyfighter.`: `bestScore`, `muted`, `difficulty`, `reducedMotion`. Every access to them should tolerate storage being unavailable.
- **Accessibility:** `announce()` writes to the `#srLive` aria-live region. The `reduced-motion` class on `<body>` disables shake, flash, vignette, and pulse animations, and is set from user preference or `prefers-reduced-motion`.

## Controls (for reference when changing input code)

- Mouse: move to steer, click to fire.
- Arrows / WASD: move. Space: fire. X or Shift: bomb. P or Esc: pause.
- Touch: drag in the left zone to fly, tap FIRE, tap BOMB.

## Conventions

- Keep the game in a single file unless the user explicitly asks for a split. Do not add a build system, package manager, or external libraries without asking.
- Use only the existing style of the file: 2-space indentation, single quotes in JS, `const`/`let`, and small named functions inside the IIFE.
- Put new tunable numbers in the existing constant objects (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, etc.) rather than hardcoding them in update logic.
- Preserve mobile behavior: `touch-action: none`, the viewport meta, and the touch control layout must keep working at phone widths.
- Any new visual effect that shakes, flashes, or pulses must also respect the reduced-motion setting.
- Any new persistent setting needs a `skyfighter.`-prefixed key and a safe read/write.
- Do not block the main loop with heavy work; the frame budget is what `trackPerf` monitors.

## Testing

There is no automated test suite or linter in the repository. Verify changes by loading the game in a browser and playing through at least one stage transition and one boss fight, on both desktop (keyboard and mouse) and a narrow/touch viewport. Check the browser console for errors. If you add tests, state the command to run them here.

## Git

- Development branch for this work: `claude/gifted-tesla-5yhtgm`. Do not push to other branches without explicit permission.
- Keep commits focused. Write messages in the imperative mood and describe the gameplay or UI effect of the change.
- Do not create pull requests unless the user asks for one.
