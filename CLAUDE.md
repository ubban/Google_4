# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, dependency-free browser game: **Sky Fighter**, a Raiden-style vertical shoot-'em-up. The entire game lives in a single self-contained file, `index.html` (~1,670 lines: inline `<style>`, markup, and one inline `<script>`). `README.md` is a placeholder and has no setup instructions.

## Repository layout

| Path | Purpose |
| --- | --- |
| `index.html` | The whole game: CSS, DOM, canvas rendering, Web Audio sound effects, input handling, and game logic. |
| `README.md` | Minimal project readme. |
| `CLAUDE.md` | This file. |

There is no build step, package manager, test suite, linter, or bundler. Do not introduce one unless the user asks for it.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static file server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Code structure (inside `index.html`)

The script is one IIFE (`(function () { 'use strict'; ... })();`). Major sections, in file order:

- **DOM references**: `const xxxEl = document.getElementById(...)` near the top of the script.
- **Config constants**: `STORAGE_*` localStorage keys, `DIFFICULTIES` (spawn rates, enemy speed, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`), and `BOSSES` (six bosses with colors and HP multipliers).
- **Persisted settings**: best score, mute, difficulty, and reduced motion are stored in `localStorage` under the `skyfighter.*` keys.
- **Audio**: `ensureAudio()` lazily creates the `AudioContext`. `beep()`, `noiseBurst()`, and the `sfx` object synthesize all sound effects. There are no audio files.
- **UI feedback**: HUD helpers (`renderHearts`, `renderBombs`, `showComboPop`, `showStageBanner`, `screenShake`, `flashHit`, `flashBomb`) and a screen-reader live region (`announce`).
- **Layout and input**: `resize()` scales a fixed `480 x 720` logical canvas (`BASE_W`/`BASE_H`) to the viewport. Keyboard, mouse-aim, touch joystick, fire, and bomb controls are wired at the bottom of the setup section.
- **Game state and logic**: `resetGame()`, `spawnEnemy()`, `spawnBoss()`, `maybeSpawnPowerUp()`, `fireWeapon()`, `useBomb()`, `addScore()` (with combo chain via `breakChain()`), `applyPowerUp()`, `loseLife()`, `endGame()`, `togglePause()`.
- **Boss AI**: `BOSS_PATTERNS` is an array of per-boss attack cycles built from helpers such as `fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, and `fireDoubleRing`. `updateBoss()` and `killBoss()` drive them.
- **Update and draw**: `update(dt)` advances the simulation. `draw()` renders everything onto the canvas, using the `drawPlane`, `drawBossShip`, and `drawClouds` helpers.
- **Main loop**: `loop(now)` uses `requestAnimationFrame`, caps `dt` at 0.05 s, calls `update` then `draw` while running and not paused, and calls `trackPerf` for frame-time monitoring.

Entry point: the `startBtn` click handler at the end of the script calls `ensureAudio()`, then `resetGame()`, and starts the loop.

## Conventions

- **Keep it a single file.** Put new CSS in the `<style>` block, new markup in `<body>`, and new JavaScript in the existing IIFE. Do not split files or add external dependencies without an explicit request.
- **Preserve the IIFE and `'use strict'`.** Do not leak globals.
- **Use the existing style**: 2-space indentation, single quotes in JS, `const` by default, arrow functions for callbacks, and small named helper functions.
- **Tune gameplay through the config tables** (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`, `BOSS_PATTERNS`) rather than hard-coding magic numbers in logic.
- **Logical coordinates.** Game objects use the `480 x 720` logical space. Do not hard-code pixel sizes that depend on the viewport.
- **Frame-rate independence.** Movement and timers should be scaled by `dt` (seconds), as `update(dt)` already does.
- **Accessibility.** Respect `reducedMotion` (screen shake and flashes are gated by it). Keep the `srLive` announcements and ARIA labels working when changing UI text.
- **Audio must stay user-gesture gated.** Create or resume `AudioContext` only from `ensureAudio()`, which is called from user input.
- **Mobile.** Changes to controls must keep the touch joystick and fire/bomb buttons working, and must preserve `preventDefault` on touch handlers where it is already used.

## Testing and verification

There is no automated test suite. Verify changes by:

1. Opening `index.html` in a browser (desktop and, if touching input or layout, a narrow mobile viewport).
2. Playing through the start, pause (`P`/`Esc`), bomb (`X`/`Shift`), game over, and best-score persistence paths.
3. Checking the browser console for errors.
4. For boss or difficulty changes, playing at least one stage at each affected difficulty.

Do not add a test framework unless asked. If you add a headless check (for example with Playwright), keep it out of the game file and out of the default workflow.

## Git workflow

- Keep commits focused. Describe gameplay changes in the commit subject (for example, "Add new boss pattern to Titan").
- Do not commit local-only files or secrets.

## Things to avoid

- Do not convert the project to a framework, bundler, or TypeScript setup unless explicitly requested.
- Do not add external CDNs or network calls. The game is designed to run offline from a single file.
- Do not remove the `localStorage` keys in use (`skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`). Renaming them would reset players' saved settings.
