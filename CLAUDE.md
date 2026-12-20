# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Sky Fighter is a Raiden-style vertical shoot-'em-up that runs entirely in the browser. The whole game is a single self-contained file, `index.html`: inline CSS, markup, and one inline `<script>` that wraps everything in an IIFE. There is no build step, no bundler, no package manager, and no external dependencies.

`README.md` is a placeholder and contains no project documentation.

## Running and verifying

- Run the game by opening `index.html` directly in a browser, or by serving the directory with any static server (for example `python3 -m http.server`).
- There is no test suite, linter, or build. Verify changes by playing the game in a browser (desktop keyboard/mouse and, if possible, touch emulation) and checking the browser console for errors.
- For UI or gameplay changes, exercise the affected path in a real browser rather than relying on reading the code alone.

## Code layout (`index.html`)

- **Markup/CSS** (roughly lines 1–362): HUD (score, best, multiplier, weapon, hearts, bombs), boss health bar, combo and stage banners, top-bar buttons (mute, reduced motion, pause), touch controls, and the start/game-over overlay.
- **Script** (starts around line 422): a single IIFE. Major sections, in order:
  - Storage keys and persisted settings (`skyfighter.*` keys in `localStorage`).
  - Adaptive performance (`trackPerf`) that steps a `quality` level (0–2) based on frame times.
  - Tuning tables: `DIFFICULTIES`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES`, `KILLS_PER_STAGE`.
  - Audio: a lazily created `AudioContext` (`ensureAudio`), `beep`/`noiseBurst` helpers, and the `sfx` object.
  - Input: keyboard (`keys` map), virtual joystick and buttons for touch, and mouse steering/firing on the canvas.
  - Game state and logic: `resetGame`, `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `fireWeapon`, `useBomb`, `update(dt)`, `applyPowerUp`, `updateBoss`, `killBoss`, `loseLife`, `endGame`, `togglePause`.
  - Boss attack patterns: the `BOSS_PATTERNS` array and the `fire*` helpers it calls.
  - Rendering: `drawPlane`, `drawBossShip`, `drawClouds`, `draw()`, and the `loop(now)` requestAnimationFrame driver.

## Game rules worth knowing

- Logical canvas size is 480×720 (`BASE_W`/`BASE_H`); `resize()` scales it to the viewport. Keep game coordinates in these logical units.
- Difficulty (`easy` / `normal` / `hard`) sets spawn rates, enemy speed, enemy fire chance, starting lives, starting bombs, and a boss HP multiplier. Change balance in `DIFFICULTIES` rather than in scattered call sites.
- Stages advance every `KILLS_PER_STAGE` (18) kills; each stage then ends in a boss from `BOSSES`, cycling through the `THEMES` palettes.
- Enemy types are `grunt`, `interceptor` (weaving), and `tank` (multi-hit, available from stage 2). Power-up types are `life`, `bomb`, and `weapon`.
- Weapons are Vulcan and Laser (toggled by a `weapon` power-up) with a weapon level that power-ups raise.
- Score uses a kill-chain multiplier that is reset by `breakChain()`.
- Persisted state (in `localStorage`, each access should stay guarded in case storage is unavailable):
  - `skyfighter.bestScore`
  - `skyfighter.muted`
  - `skyfighter.difficulty`
  - `skyfighter.reducedMotion`

## Conventions

- Keep the game as a single file unless the user explicitly asks to split it. Do not introduce a build tool, framework, or CDN dependency without asking.
- Match the existing style: plain ES2015+ JavaScript, `const`/`let`, arrow functions for callbacks, two-space indentation, and semicolons.
- Put tunable numbers in the existing tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) instead of hard-coding them in logic.
- Respect the existing accessibility and device support: keep the `srLive` announcements, the reduced-motion toggle (screen shake, flashes, pulses), and the touch controls working alongside keyboard and mouse.
- Keep audio creation behind user gestures (`ensureAudio`), since browsers block audio that starts without one.

## Git

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-um9zg4`). Do not push to other branches without explicit permission.
- Do not open a pull request unless the user explicitly asks for one.
