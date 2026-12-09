# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this project is

`Google_4` is a single-page HTML5 canvas game called **Sky Fighter**, a Raiden-style vertical shoot-'em-up. The entire game lives in one file, `index.html` (inline CSS and one inline `<script>`). There is no build step, no package manager, no bundler, and no external dependencies or CDN scripts.

Files:

- `index.html` — the whole game: markup, styles, and game logic (~1,670 lines).
- `README.md` — a one-line placeholder title.
- `CLAUDE.md` — this file.

## Running it

Open `index.html` directly in a browser. No server or install step is needed. Touch controls appear automatically on touch-capable devices.

## Architecture of `index.html`

The game logic sits in a single IIFE (`(function () { 'use strict'; ... })()`) inside the `<script>` tag near line 422. Key sections, in file order:

- **DOM references** — cached `getElementById` lookups at the top of the IIFE.
- **Storage keys** — `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion` in `localStorage`.
- **Adaptive performance** — `trackPerf` samples frame times and steps a `quality` level (0 full, 1 medium, 2 low).
- **Tuning tables** — `DIFFICULTIES` (easy / normal / hard: spawn rates, enemy speed, shot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES` (six stage palettes, cycled by stage), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses, cycled by stage).
- **Audio** — a Web Audio synth (`ensureAudio`, `beep`, `noiseBurst`, and an `sfx` object). Audio starts on the first user gesture.
- **Input** — keyboard, touch joystick plus fire/bomb buttons, and mouse/pointer on the canvas. Keyboard and touch input write into `keys` and `joyVec`/`firing`.
- **Game state** — `resetGame()` initializes the `player`, arrays (`bullets`, `enemies`, `enemyBullets`, `particles`, `powerUps`), `boss`, score, lives, bombs, stage, and chain/multiplier.
- **Spawning** — `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp` (power-up types: `life`, `bomb`, `weapon`).
- **Update loop** — `update(dt)` handles movement, firing, collisions, scoring, and stage progression. `updateBoss(dt)` drives boss movement and attack patterns (`BOSS_PATTERNS`: radial, aimed spread, columns, spiral, cross, homing, double ring).
- **Lifecycle** — `loseLife`, `killBoss` (advances the stage), `endGame`, `togglePause`.
- **Rendering** — `draw()` renders everything to the canvas. Helpers include `drawPlane`, `drawBossShip`, and `drawClouds` (parallax layers). The HUD is DOM elements (`#hud`, hearts, bombs, weapon, multiplier, boss bar), not canvas.
- **Main loop** — `loop(now)`, started from the start button handler.

### Gameplay rules worth knowing

- Logical play area is `BASE_W` × `BASE_H` = 480 × 720; `resize()` scales the canvas to fit the viewport.
- Stages: clear `KILLS_PER_STAGE` kills to trigger a boss; defeating the boss starts the next stage and the next theme.
- Enemy types unlock by stage (`minStage`): grunt and interceptor from stage 1, tank from stage 2.
- Kill-chain score multiplier is tracked with `chain`/`chainTimer`/`multiplier`; `breakChain()` resets it.
- Bombs (`useBomb`) clear the screen and damage bosses; the count is set per difficulty.
- Weapon system: Vulcan and Laser, each with power levels; weapon power-ups raise the level.

### Controls

- Move: arrow keys or WASD, or the mouse/pointer over the canvas, or the on-screen joystick.
- Fire: hold on touch/mouse (fire button) — see `firing` in the input section.
- Bomb: `X` or either `Shift`, or the bomb button.
- Pause: `P` or `Escape`.

## Conventions and guidance for edits

- **Keep it a single file** unless the user asks to split it. Don't introduce a build system, framework, or external dependency without an explicit request.
- **Preserve the IIFE and `'use strict'`.** Helpers are function declarations inside the IIFE; don't leak globals.
- **Tune gameplay through the tables** (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`, `BOSS_PATTERNS`) rather than hard-coding magic numbers in update logic.
- **Respect accessibility hooks.** Changes to visual effects should honor `reducedMotion` (body class `reduced-motion`), and new announcements should go through `announce()` for the screen-reader live region.
- **Keep the HUD in the DOM**, styled through the existing CSS. Canvas draws only the playfield.
- **Mobile-first.** The layout uses `touch-action: none`, safe-area insets, and `clamp()` sizing. Verify touch layouts when changing HUD or controls.
- **Persist only via the existing `skyfighter.*` keys** and wrap storage access so a blocked `localStorage` doesn't break the game.

## Verification

There is no test suite, linter, or build configured. To verify a change:

1. Open `index.html` in a browser and play through a full stage and a boss fight.
2. Check both keyboard and touch (or a touch-emulated viewport) controls.
3. Confirm the browser console shows no errors.
4. Check the reduced-motion and mute toggles still work.

## Git

- Development branch for this repo: `claude/gifted-tesla-f4my1k`.
- Commit messages should be short and descriptive; the existing history uses a one-line summary followed by a bulleted body.
