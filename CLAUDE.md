# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small, dependency-free browser game: **Sky Fighter**, a Raiden-style vertical shoot-'em-up. The entire game lives in a single file, `index.html` (inline CSS and one inline `<script>` IIFE, drawn on a 2D canvas). There is no build step, no package manager, no test suite, and no server requirement.

Files:
- `index.html` — the whole game (markup, styles, and logic).
- `README.md` — one-line title only.
- `CLAUDE.md` — this file.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`) and visit it. Nothing needs to be installed.

## Architecture (inside `index.html`)

- **Layout:** a fixed logical canvas of `BASE_W = 480` x `BASE_H = 720`, scaled to fit the viewport in `resize()`. The HUD (`#hud`: score, best, multiplier, weapon, hearts, bombs) is HTML overlaid on the canvas. Touch controls (`#touchControls`: joystick `#moveZone`, `#fireBtn`, `#bombBtn`) appear for touch input.
- **Config constants** (near the top of the script):
  - `DIFFICULTIES` — `easy` / `normal` / `hard`, controlling spawn rates, enemy speed, enemy fire chance, starting `lives`, starting `bombs`, and `bossHpMul`.
  - `KILLS_PER_STAGE = 18` — kills needed before a boss appears.
  - `THEMES` — six stage backgrounds (sky gradient, cloud/sun tints, name); cycled by stage.
  - `ENEMY_TYPES` — `grunt`, `interceptor` (weaving), `tank` (4 HP, from stage 2).
  - `BOSSES` — six bosses (VANGUARD, BEHEMOTH, SPECTER, DREADNOUGHT, WRAITH, TITAN) with colors and `hpMul`, plus `BOSS_PATTERNS` (bullet patterns such as radial, aimed spread, spiral, cross, homing, double ring).
- **Game state:** module-level `let`s in the IIFE (`player`, `bullets`, `enemies`, `enemyBullets`, `powerUps`, `boss`, `score`, `lives`, `stage`, etc.). `resetGame()` initializes a run; `update(dt)` advances one frame; the draw functions (`drawPlane`, `drawBossShip`, ...) render it.
- **Power-ups** (`maybeSpawnPowerUp`, `applyPowerUp`): `life`, `bomb`, and `weapon` (toggles `vulcan` <-> `laser`).
- **Audio:** synthesized with the Web Audio API (`ensureAudio`, `beep`, `noiseBurst`); no audio files. Mute is persisted.
- **Adaptive quality:** `trackPerf()` samples frame times and steps a `quality` level (0–2) up or down to keep the frame rate up.
- **Accessibility:** a `#srLive` aria-live region is updated through `announce()`; a reduced-motion toggle disables screen shake, flashes, and pulses; it defaults to the OS `prefers-reduced-motion` setting.

## Persistence

`localStorage` keys (all prefixed `skyfighter.`):
- `skyfighter.bestScore`
- `skyfighter.muted`
- `skyfighter.difficulty`
- `skyfighter.reducedMotion`

Any change to these keys' meaning or format should be treated as a breaking change for existing players.

## Controls

- **Keyboard:** arrow keys or WASD to move; Space to fire (hold for continuous fire); X or Shift to drop a bomb; P or Escape to pause.
- **Mouse:** move the pointer over the canvas to steer; hold the mouse button to fire.
- **Touch:** left-side virtual joystick to move; FIRE and BOMB buttons on the right.

## Conventions for changes

- Keep the game self-contained: no external scripts, stylesheets, or fonts unless explicitly requested. Keep everything inline in `index.html`.
- Preserve the existing style: 2-space indentation, `const`/`let`, `'use strict'` inside the IIFE, and DOM references grabbed once at the top.
- Use game-balance changes via the constant tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `KILLS_PER_STAGE`) rather than hard-coding numbers in logic.
- Keep the layout working at phone width (viewport meta is `user-scalable=no`; `touch-action: none` is set). Test touch and keyboard paths when changing input code.
- Respect the reduced-motion setting when adding any new screen shake, flash, or pulse effect.
- There is no automated test suite. Verify changes by loading the game in a browser and playing through at least one stage, and check the console for errors.

## Git

- Development branch for this work: `claude/gifted-tesla-9sxjfi`.
- Commit messages should be short and descriptive in the imperative mood.
