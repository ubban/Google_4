# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a single-file, vertical shoot-'em-up (Raiden-style) game built with HTML5 Canvas and vanilla JavaScript.

- `index.html` — the entire game: markup, CSS, and JavaScript (~1,670 lines). There is no build step, bundler, or package manager.
- `README.md` — minimal placeholder.

The latest feature commit (`c4dc8f6`) turned the original shooter into a Raiden-style game with weapon levels, smart bombs, stage-based waves, multi-pattern boss battles, and a kill-chain score multiplier.

## Running the game

No build or install step is needed. Open `index.html` directly in a browser, or serve the directory with any static file server, for example:

```
python3 -m http.server 8000
```

then visit `http://localhost:8000/index.html`.

## Testing and linting

There is no test suite, linter, or CI configuration in the repo. Verify changes by loading the game in a browser and playing through the affected behavior. If you add tooling, document the commands here.

## Code structure (inside `index.html`)

- **CSS** lives in a `<style>` block near the top of the file (roughly lines 10–360). HUD, overlay card, touch controls, and themes are styled here.
- **Markup** is a `#container` holding a `<canvas id="gameCanvas">`, the HUD (`#hud`), boss bar, combo/stage popups, top-bar buttons (mute, reduced motion, pause), touch controls, and the start/pause `#overlay`.
- **Script** starts at line 422 and is one IIFE (`(function () { 'use strict'; ... })();`). Within it:
  - **Config constants**: `DIFFICULTIES` (spawn rate, enemy speed, shoot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`, and the `STORAGE_*` keys.
  - **Audio**: `ensureAudio`, `beep`, `noiseBurst`, and a sound-effect table (`EXPLODE_SFX`). Audio is created lazily on the first user gesture.
  - **Game loop**: `resetGame`, `update(dt)`, `draw()`, and `loop(now)`, which is driven by `requestAnimationFrame` and clamps `dt` to 50 ms.
  - **Gameplay**: `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `fireWeapon`, `applyPowerUp`, `useBomb`, `addScore`, `breakChain`, `loseLife`, `killBoss`, `endGame`, `togglePause`.
  - **Input**: keyboard (`keydown`), mouse on the canvas, and touch (`joystickStart`/`joystickMove`, FIRE and BOMB buttons).
  - **Rendering**: `drawPlane`, `drawBossShip`, `drawClouds`, `spawnExplosion`, and the screen-shake and flash helpers.
- The canvas uses a logical size of `BASE_W` × `BASE_H` (480 × 720) and is scaled by `resize()`.

## Persistence

`localStorage` keys (all prefixed `skyfighter.`):

- `skyfighter.bestScore`
- `skyfighter.muted`
- `skyfighter.difficulty`
- `skyfighter.reducedMotion`

Any access to `localStorage` should be wrapped in `try/catch`, since it can throw in private browsing or when storage is blocked.

## Conventions

- Keep the game as a single self-contained `index.html` unless there is a clear reason to split it. Do not add a build system or dependencies without discussing it first.
- Use the existing `const` / `function` style, 2-space indentation, and single quotes in JavaScript.
- Keep gameplay tuning values in the config objects (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`) rather than hard-coding them in logic.
- Preserve accessibility hooks: the `#srLive` live region for announcements (`announce()`), the reduced-motion toggle (`motionBtn`), and the `title`/label attributes on icon buttons.
- Support both desktop (mouse/keyboard) and touch input when changing controls.
- Keep changes to the frame loop cheap; it runs every animation frame.

## Git

- Develop on the branch assigned for the session, and push with `git push -u origin <branch>`.
- Commit messages use a short imperative summary line followed by a bullet-point body describing the change, matching the style of the existing history.
