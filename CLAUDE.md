# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

A small, dependency-free browser game: **Sky Fighter**, a Raiden-style vertical shoot-'em-up. The entire game lives in one file, `index.html` (~1,670 lines): inline CSS in `<style>`, markup in `<body>`, and all game logic in a single inline `<script>` wrapped in an IIFE with `'use strict'`.

Other files:
- `README.md` — a placeholder; contains only the repo name and a timestamp.

There is no build step, no package manager, no bundler, no test suite, and no linter configuration. Nothing needs to be installed.

## Running and verifying

- **Run:** open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server` from the repo root and visit `http://localhost:8000/`).
- **Verify changes:** there are no automated tests. Load the page in a browser, start a game, and exercise the affected path. For anything touching rendering, input, or audio, check it in both mouse/keyboard and touch layouts if feasible.
- Keep the file loadable with no network access: do not add external scripts, fonts, or stylesheets unless the user asks for them.

## Code layout inside `index.html`

Roughly in file order:

1. **Markup and CSS** (`<style>` through `<body>` start): HUD elements (`#score`, `#best`, `#mult`, `#weaponName`, `#weaponLvl`, `#hearts`, `#bombs`), the overlay and start screen (`#overlay`, `#startBtn`, `.diffBtn`), touch controls (`#touchControls`, `#moveZone`, `#fireBtn`, `#bombBtn`), and a `<canvas id="gameCanvas">`. CSS includes a `.reduced-motion` body class that disables motion effects.
2. **Setup** — DOM lookups, `STORAGE_*` keys, and an `announce()` helper that writes to a screen-reader live region (`#srLive`).
3. **Adaptive performance** — `trackPerf()` samples frame times and steps a `quality` level (0–2) up or down.
4. **Tuning data** (top of the script, easiest place to balance the game):
   - `DIFFICULTIES` — spawn rates, enemy speed and shoot chance, starting lives and bombs, boss HP multiplier.
   - `KILLS_PER_STAGE` — kills needed to advance a stage.
   - `THEMES` — sky gradients, cloud and sun colors per stage. Cycled through as stages advance.
   - `ENEMY_TYPES` — `grunt`, `interceptor` (weaves), `tank` (4 HP, minimum stage 2).
   - `BOSSES` — six bosses with colors and `hpMul`.
   - `BOSS_PATTERNS` — bullet patterns (radial, aimed spread, columns, spiral, cross, homing, double ring).
5. **Audio** — `ensureAudio()` lazily creates the `AudioContext`. `beep()`, `noiseBurst()`, and `EXPLODE_SFX` generate all sound procedurally. No audio files.
6. **Input** — keyboard listeners (`keys` map), mouse and touch handlers, and a virtual joystick (`joystickStart/Move/End`). Input is normalized by `canvasPointFromEvent()`.
7. **Game state and lifecycle** — `resetGame()` initializes `player`, `bullets`, `enemies`, `enemyBullets`, `particles`, `powerUps`, and `boss`. `startBtn` begins a run; `endGame()`, `loseLife()`, `killBoss()`, and `togglePause()` handle the rest.
8. **Update** — `update(dt)` runs the simulation: movement, firing, spawning, collisions, power-up pickup, and stage progression. `updateBoss(dt)` handles boss phases.
9. **Draw** — `draw()` renders everything to the canvas, with `drawPlane()`, `drawBossShip()`, and `drawClouds()`. `loop(now)` is the `requestAnimationFrame` driver: it clamps `dt` to 0.05s, then calls `update` and `draw` only when running and not paused.

Key conventions:
- Time is in seconds: `update(dt)` takes a delta in seconds and multiplies speeds by `dt`.
- Coordinates and sizes are in the logical 480×720 space (`BASE_W`, `BASE_H`); `resize()` scales the canvas to fit the window.
- Power-ups are `{ type: 'life' | 'bomb' | 'weapon' }`, applied by `applyPowerUp()`.
- Enemies, bullets, and particles are plain objects in arrays that get filtered as they leave the screen or die.

## Persistence

Four `localStorage` keys, all prefixed `skyfighter.`:
- `bestScore` — high score, updated in `endGame()`.
- `muted` — `'1'` or `'0'`.
- `difficulty` — `easy` | `normal` | `hard`.
- `reducedMotion` — `'1'` or `'0'`. If unset, falls back to `prefers-reduced-motion`.

Current reads and writes are **not** wrapped in try/catch. If you touch them, guard against storage being unavailable (private mode, blocked site data), since an exception at load would stop the script before the game starts.

## Making changes

- **Keep it a single file** unless the user explicitly asks to split it. The zero-build, open-and-play setup is a deliberate property.
- **Balance changes** belong in the tuning tables near the top of the script, not scattered through `update()`.
- **Preserve the controls hint** (`#controlsHint`) when changing bindings, and update it to match.
- **Match the existing style:** 2-space indentation, single quotes, `const`/`let`, arrow functions in callbacks, and short section comments with `// ---------- Name ----------`.
- **Don't introduce dependencies** or external network calls.
- **Accessibility:** announce important state changes through `announce()`, and respect `reducedMotion` for new screen-shake, flash, or particle effects.

## Git

- Development branch for this session: `claude/gifted-tesla-vh8evs`. Commit and push there; don't push to other branches without permission.
- Don't open a pull request unless explicitly asked.
