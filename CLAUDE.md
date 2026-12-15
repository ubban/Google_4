# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is **Sky Fighter**, a single-file, browser-based, Raiden-style vertical shoot-'em-up. It is a static page with no build step, no package manager, no dependencies, and no test suite.

| File | Purpose |
| --- | --- |
| `index.html` | The entire game: markup (~360 lines), inline CSS, and one inline `<script>` IIFE (~1,300 lines) that holds all game logic, rendering, audio, and input. |
| `README.md` | Placeholder. Only the repo title and a stray timestamp. Not documentation. |

There is no `package.json`, bundler, linter config, or CI. Do not add tooling unless asked.

## Running and verifying

- Open `index.html` directly in a browser, or serve the folder with any static server (for example `python3 -m http.server`).
- There are no automated tests. Verify changes by playing the game in a browser. For a headless check, the pre-installed Playwright/Chromium can load the page and read the console for errors.
- Test both desktop (keyboard/mouse) and touch layouts when changing controls or HUD. The page sets a 480×720 logical canvas (`BASE_W`/`BASE_H`) and scales it with `resize()`.

## Code structure (`index.html`)

Everything lives inside one IIFE (`(function () { 'use strict'; ... })()`), so nothing is global. Key sections, in file order:

1. **DOM references**: `const x = document.getElementById(...)` at the top of the script. Element IDs in the markup must match these lookups exactly.
2. **Persistence keys**: `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion` in `localStorage`. Reads and writes are not wrapped in try/catch, so a blocked storage environment will throw.
3. **Adaptive quality** (`trackPerf`): averages the last 45 frame times and steps a `quality` level (0 full, 1 medium, 2 low) to keep frame time under control.
4. **Tuning tables**:
   - `DIFFICULTIES`: `spawnBase`, `spawnMin`, `enemySpeed`, `enemyShootChance`, `lives`, `bombs`, `bossHpMul`.
   - `KILLS_PER_STAGE` (18): kills needed to advance a stage.
   - `THEMES`: six stage sky palettes, cycled per stage.
   - `ENEMY_TYPES`: `grunt`, `interceptor` (weaves), `tank` (4 HP, stage 2+).
   - `BOSSES`: six bosses (VANGUARD, BEHEMOTH, SPECTER, DREADNOUGHT, WRAITH, TITAN) with hull/core colors and an `hpMul`.
5. **Audio**: Web Audio API, created lazily by `ensureAudio()` on the first user gesture. `beep()` and `noiseBurst()` are the primitives, and the `sfx` object exposes named sounds. `EXPLODE_SFX` maps enemy types to explosion sounds.
6. **Input**: keyboard (`keys` map keyed by `e.code`), mouse on the canvas (steers the ship, click fires), and touch (left-side joystick, FIRE and BOMB buttons).
7. **Game state and lifecycle**: `resetGame()`, `update(dt)`, `draw()`, `loseLife()`, `endGame()`, `togglePause()`, and the `loop(now)` requestAnimationFrame driver. `dt` is clamped to 50 ms.
8. **Weapons and power-ups**:
   - Two weapons, `vulcan` (spread shot) and `laser` (piercing), each with levels 1–3. `fireWeapon()` builds bullets.
   - `applyPowerUp()` handles `life`, `bomb`, and `weapon` pickups. A weapon pickup levels up to 3, then switches weapon and resets to level 1.
   - `maybeSpawnPowerUp()` drops pickups by probability.
9. **Bosses**: `spawnBoss()` picks a design by stage (`BOSSES[(stage - 1) % 6]`) and scales HP by stage and difficulty. `BOSS_PATTERNS` holds per-boss attack pattern arrays built from helpers (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`). `updateBoss()` runs the attacks, and `killBoss()` increments `stage` and resets the kill count.
10. **Rendering**: `draw()` plus helpers (`drawPlane`, `drawBossShip`, `drawClouds`, `renderHearts`, `renderBombs`). Visual effects include `screenShake`, `flashHit`, `flashBomb`, and `showComboPop`. These respect the reduced-motion setting.
11. **Accessibility**: `announce()` writes to the `#srLive` live region. The reduced-motion toggle adds a `reduced-motion` class to `<body>`.

## Conventions

- Keep the game in one file unless the user asks for a split. Preserve the single IIFE and `'use strict'`.
- Put tuning numbers in the existing constant tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`, `BOSS_PATTERNS`) rather than scattering magic numbers.
- Match the existing style: two-space indentation, single quotes in JS, `const` by default, and small named helper functions.
- Any new user-facing control needs a matching `id` in the markup, an accessible label or `title`, and keyboard support where it applies.
- Gate new visual shake, flash, or pulse effects on the reduced-motion setting.
- Guard any new `localStorage` access, or keep it consistent with existing unguarded calls if that is the local pattern.

## Git workflow

- Develop on the branch assigned to the session. Do not push to other branches without explicit permission.
- Do not open a pull request unless the user explicitly asks for one.
- Commit only when asked, and never commit secrets.
