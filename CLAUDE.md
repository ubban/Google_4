# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this project is

**Sky Fighter** is a Raiden-style vertical shoot-'em-up that runs in a browser. The entire game is a single self-contained file, `index.html` (~1,670 lines: inline `<style>` at lines 10–359, markup at 361–421, one inline `<script>` IIFE at 422–1667). There is no build step, no package manager, no bundler, no framework, and no test suite.

Files:

- `index.html` — the whole game (markup, CSS, JS).
- `README.md` — a one-line project title.
- `CLAUDE.md` — this file.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- There are no tests, linters, or build commands. Verify changes by loading the page and playing; for scripted checks, a headless Chromium (Playwright) works.
- Keep the file dependency-free. Do not add npm packages, CDN scripts, or a build pipeline unless the user asks for it.

## Code layout (inside `index.html`)

Everything in the script lives inside one `(function () { 'use strict'; ... })()` block.

- **DOM references** (top of script): `canvas`/`ctx`, overlay and HUD elements, touch controls, and boss bar are looked up once by id.
- **Persistence**: `localStorage` keys, all prefixed `skyfighter.`:
  - `skyfighter.bestScore` — high score (written on game over / new best).
  - `skyfighter.muted` — `'1'` when muted.
  - `skyfighter.difficulty` — `easy` | `normal` | `hard`.
  - `skyfighter.reducedMotion` — `'1'`/`'0'`; if unset, follows `prefers-reduced-motion`.
- **Adaptive performance**: `trackPerf(dt)` samples the last 45 frame times and steps `quality` (0 full, 1 medium, 2 low) down when average frame time is slow and back up when it is fast.
- **Config tables** (edit these to tune the game):
  - `DIFFICULTIES` — per-level `spawnBase`, `spawnMin`, `enemySpeed`, `enemyShootChance`, `lives`, `bombs`, `bossHpMul`.
  - `KILLS_PER_STAGE` — kills needed to advance a stage (18).
  - `THEMES` — six stage sky palettes (name, sky gradient, cloud and sun colors), cycled per stage.
  - `ENEMY_TYPES` — `grunt`, `interceptor` (weaving), `tank` (4 HP; appears from stage 2). Each has size, HP, speed multiplier, colors, score, and `minStage`.
  - `BOSSES` — six bosses (VANGUARD, BEHEMOTH, SPECTER, DREADNOUGHT, WRAITH, TITAN) with colors and an `hpMul`. Boss attacks are defined in `BOSS_PATTERNS` (around line 1372).
- **Logical resolution**: `BASE_W = 480`, `BASE_H = 720`. The canvas bitmap is always `480×720`; `resize()` only sets the CSS display size (capped at 1.6× scale) to fit the window.
- **Audio**: Web Audio API, created lazily by `ensureAudio()` on first user input (browsers require a gesture). Sound effects are named helpers on `sfx` (e.g. `shoot`, `laser`, `hit`, `bomb`, `powerup`, `bossHit`, `bossDown`, `stageClear`, `gameover`; explosions via `explodeGrunt`/`explodeInterceptor`/`explodeTank` and `EXPLODE_SFX`).
- **Input**:
  - Keyboard: arrows or WASD to move; `Space` to fire (held = auto-fire); `X` or either `Shift` to use a bomb; `P` or `Escape` to pause.
  - Touch: a virtual joystick (`joystickStart/Move/End`), plus FIRE and BOMB buttons. Touch detection uses `isTouchDevice`.
  - Mouse/pointer handling goes through `canvasPointFromEvent`.
- **Player and weapons**:
  - Two weapon families, `vulcan` and `laser`, each with power levels 1–3 (`fireWeapon()`).
  - Collecting a `weapon` power-up raises the level; past level 3 it toggles to the other weapon family at level 1 (`applyPowerUp()`).
  - Power-up types: `life`, `bomb`, `weapon`. They spawn from `maybeSpawnPowerUp()`.
  - `useBomb()` / `flashBomb()` clear the screen; `loseLife()` handles damage, invulnerability frames, and game over via `endGame()`.
- **Enemy bullets**: fired by pattern helpers named `fire*` (`fireAimedSpread`, `fireColumns`, `fireCross`, `fireDoubleRing`, `fireHomingSeeded`, `fireRadial`, `fireSpiralBurst`). Boss attack sequences cycle through `BOSS_PATTERNS`.
- **Game loop**: `loop(now)` computes `dt`, calls `update(dt)` (movement, spawning, collisions, scoring, boss logic) and then `draw()`. Drawing helpers include `drawPlane`, `drawBossShip`, `drawClouds`, `renderHearts`, `renderBombs`.
- **Flow**: `resetGame()` initializes state; `spawnBoss()` / `killBoss()` manage stage bosses; `showStageBanner()` and `showComboPop()` provide feedback; `togglePause()` pauses; `announce()` writes to a polite ARIA live region for screen readers.

## Conventions

- Keep changes inside `index.html` unless the user asks for a new file. Preserve the single-file structure.
- Keep the `'use strict'` IIFE. Do not introduce globals.
- Use the existing naming style: `camelCase` for functions and variables, `UPPER_SNAKE_CASE` for config constants, `STORAGE_*` for `localStorage` keys.
- Prefer editing the config tables above to tune balance, rather than hardcoding numbers in the loop.
- Any new persistent setting should get a `skyfighter.`-prefixed storage key.
- Respect reduced motion: new screen-shake, flashes, or particle effects should check `reducedMotion` and the `reduced-motion` body class.
- New UI must keep the touch controls and keyboard controls working together, and remain usable on small portrait screens (see `viewport` meta and `touchControls` layout).
- Keep accessibility in mind: announce important state changes through `announce()`.

## Git

- Development branch for this task: `claude/gifted-tesla-2hhcld`. Push there with `git push -u origin <branch>`.
- Do not open pull requests unless the user explicitly asks.
- Commit messages in this repo are short, imperative summaries (e.g. "Add Sky Fighter: Raiden-style vertical shoot-em-up game").
