# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a single-page HTML5 canvas game called **Sky Fighter**, a Raiden-style vertical shoot-'em-up. There is no build system, package manager, or test suite.

Files:

- `index.html` — the entire game: markup, CSS (`<style>`), and JavaScript (`<script>`) in one file (~58 KB).
- `README.md` — minimal project readme.
- `CLAUDE.md` — this file.

## Running and verifying

- Open `index.html` directly in a browser, or serve the folder with any static server (e.g. `python3 -m http.server`).
- No install, build, lint, or test step exists. Verify changes by loading the page and playing through the affected behavior.
- Canvas is a fixed logical size of **480×720** (`BASE_W`/`BASE_H`), scaled to fit the window (max 1.6×).

## Code layout (`index.html`)

- **DOM:** HUD elements (`#score`, `#best`, `#mult`, `#weaponName`/`#weaponLvl`, `#hearts`, `#bombs`), boss bar (`#bossBarWrap`), overlay/start card (`#overlay`, `#startBtn`, `.diffBtn`), top-bar buttons (`#muteBtn`, `#motionBtn`, `#pauseBtn`), touch controls (`#touchControls`, `#moveZone`, `#fireBtn`, `#bombBtn`), and a screen-reader live region (`#srLive`).
- **Config tables** (top of the script, easy to tune):
  - `DIFFICULTIES` — `easy` / `normal` / `hard`: spawn rates, enemy speed and shoot chance, starting `lives`, starting `bombs`, and `bossHpMul`.
  - `KILLS_PER_STAGE` — kills required to advance a stage (18).
  - `THEMES` — six sky palettes cycled per stage.
  - `ENEMY_TYPES` — `grunt`, `interceptor` (weaving), `tank` (4 HP, stage 2+).
  - `BOSSES` — six bosses (VANGUARD → TITAN), each with colors and `hpMul`.
  - `BOSS_PATTERNS` — bullet patterns (radial, aimed spread, columns, spiral, cross, homing, double ring).
- **Game loop:** `update(dt)` advances state, `draw()` renders, `loop(now)` drives both via `requestAnimationFrame`.
- **Key functions:** `resetGame`, `fireWeapon`, `useBomb`, `spawnEnemy`, `spawnBoss`, `updateBoss`, `killBoss`, `maybeSpawnPowerUp`, `applyPowerUp`, `loseLife`, `endGame`, `togglePause`.
- **Power-ups:** `life`, `bomb`, `weapon` (weapon level up to 3 for Vulcan/Laser).
- **Audio:** Web Audio via `ensureAudio()`, `beep()`, `noiseBurst()`, and the `sfx` object. Audio starts only after a user gesture.
- **Adaptive quality:** `trackPerf()` lowers the `quality` level (0–2) when frame time is high.

## Persistence

`localStorage` keys (keep names stable so saved data survives):

- `skyfighter.bestScore`
- `skyfighter.muted`
- `skyfighter.difficulty`
- `skyfighter.reducedMotion`

## Controls (keep in sync with `#controlsHint`)

- **Desktop:** mouse to steer and click to fire; arrows/WASD to move; Space to fire; X or Shift for bomb; P or Esc to pause.
- **Touch:** drag the left zone to fly, tap FIRE, tap BOMB.

## Conventions

- Keep the project as a single self-contained HTML file unless the user asks to split it.
- Keep the JS inside the existing IIFE and `'use strict'`; don't add globals.
- Tune gameplay through the config tables above rather than hard-coding magic numbers in logic.
- Preserve accessibility hooks: `aria-live` announcements via `announce()`, the reduced-motion toggle, and the `prefers-reduced-motion` default.
- Respect the existing `touch-action`/`user-select` settings and safe-area insets; don't break mobile layout.
- Keep changes focused; don't reformat unrelated code.

## Git

- Default branch: `main`. Development branch for this work: `claude/gifted-tesla-lok55o`.
- Commit messages: short imperative summary, with a body for non-trivial changes.
- Don't open pull requests unless explicitly asked.
