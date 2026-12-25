# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its one real deliverable is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser as a single HTML5 canvas page.

| File | Purpose |
| --- | --- |
| `index.html` | The entire game: markup, CSS (`<style>`), and JavaScript (`<script>`), about 1,670 lines. |
| `README.md` | Placeholder. Currently contains no project documentation. |
| `CLAUDE.md` | This file. |

There is no build step, package manager, bundler, framework, or test suite. Do not add `package.json`, a build pipeline, or dependencies unless the user asks for them.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- There are no automated tests or linters configured. Verify changes by loading the page and playing: check the title screen, a full run, pause/resume, game over, and the best-score update.
- For visual or input changes, test on desktop (keyboard and mouse) and, where possible, with touch emulation. Touch controls only appear when the device reports touch support.

## Architecture of `index.html`

The JavaScript is one IIFE (`(function () { 'use strict'; ... })();`) with no globals. Keep new code inside it.

Major sections, in the order they appear in the script:

1. **DOM references**: every element is fetched once by id at the top (`canvas`, `overlay`, HUD elements such as `scoreEl`, `heartsEl`, `bombsEl`, `bossBarWrap`, and touch controls such as `fireBtn`, `bombBtn`, `moveZone`).
2. **Persistence keys**: `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED`. All are prefixed `skyfighter.` in `localStorage`. Keep that prefix if you add keys.
3. **Adaptive performance** (`trackPerf`): averages the last 45 frame times and steps a `quality` level (0 full, 1 medium, 2 low) up or down.
4. **Tuning tables**:
   - `DIFFICULTIES` (easy / normal / hard): spawn timing, enemy speed, shoot chance, starting `lives`, starting `bombs`, and `bossHpMul`.
   - `KILLS_PER_STAGE` (18): kills needed to advance a stage.
   - `THEMES`: six sky palettes, one per stage cycle.
   - `ENEMY_TYPES`: `grunt`, `interceptor` (weaving), and `tank` (4 HP, appears from stage 2).
   - `BOSSES`: six bosses, selected by stage.
   Balance changes should go in these tables rather than being hard-coded in update logic.
5. **Audio**: a lazily created `AudioContext` (`ensureAudio`), with `beep` and `noiseBurst` primitives and a `sfx` object of named sounds. Respect `muted`.
6. **Input**: keyboard (`keys` map), mouse (`canvasPointFromEvent`), and touch joystick plus FIRE and BOMB buttons. The `keydown` handler preventDefaults Space.
7. **Game state and systems**: `resetGame`, `spawnEnemy`, `spawnBoss`, `update(dt)`, `fireWeapon`, `useBomb`, `applyPowerUp`, the boss attack patterns in `BOSS_PATTERNS`, `updateBoss`, `killBoss`, `loseLife`, `endGame`, and `togglePause`.
8. **Rendering**: `draw()` plus helpers `drawPlane`, `drawBossShip`, `drawClouds`. Rendering is canvas 2D only.
9. **Loop**: `loop(now)` clamps `dt` to 0.05 s, runs `update` and `draw` only when `running && !paused`, and calls `requestAnimationFrame`.

Canvas logical size is `BASE_W` x `BASE_H` (480 x 720). `resize()` scales it to the viewport.

## Conventions

- **Plain JavaScript and CSS, in one file.** Match the existing style: `const`/`let`, arrow functions for callbacks, two-space indentation, single quotes.
- **Time-based movement.** Multiply per-frame motion by `dt` so behaviour does not depend on frame rate.
- **Accessibility is part of the feature set.** Keep these working when you change UI:
  - The `srLive` live region receives text through `announce()`.
  - Reduced-motion mode (`reducedMotion`, also applied as the `reduced-motion` body class) weakens screen shake in `screenShake()` and turns off the CSS animations listed under `body.reduced-motion` in the stylesheet.
  - Buttons keep their `title` and visible labels.
- **Preserve persistence behaviour.** The best score is written only when a run ends (`endGame`). Mute, difficulty, and reduced-motion settings are saved immediately when changed.
- **Pause** is toggled with `P` or `Esc` (and the on-screen pause button). Anything that starts or resets a game must leave `paused` consistent.
- Do not add external network requests, analytics, or third-party assets. The game is self-contained.

## Git and workflow

- Develop on the branch named in the session instructions. Do not push to other branches without explicit permission.
- Keep commits focused. Commit messages should describe the gameplay or code change in the imperative mood.
- Do not open a pull request unless the user asks for one.
- Do not commit secrets or local environment files. The repository currently has none.

## When updating this file

Keep this file accurate when the code changes. In particular, update it when you:

- add, rename, or remove a file;
- change the tuning tables, the game loop, or the persistence keys;
- introduce a build step, dependency, or test command (replace the "no build / no tests" statements above with the real commands).
