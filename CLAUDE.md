# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a single-file, Raiden-style vertical shoot-'em-up that runs in the browser on a 2D canvas. The entire game (HTML, CSS, and JavaScript) lives in `index.html`. `README.md` is a placeholder and has no project documentation.

There is no build step, no package manager, no dependencies, and no test suite. To run the game, open `index.html` in a browser (or serve the directory with any static file server).

## Repository layout

```
index.html   # The whole game: <style> (~lines 10-359), markup (~361-421), <script> (~422-1667)
README.md    # Placeholder
```

Inside the `<script>`, everything is wrapped in one IIFE (`(function () { 'use strict'; ... })();`). Nothing is exported and nothing is global.

## Code map (inside index.html)

- **Config tables** (~lines 485-527): `DIFFICULTIES` (easy / normal / hard: spawn rate, enemy speed, shoot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES` (six per-stage sky palettes), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses with colors and HP multiplier).
- **Persistence keys**: `localStorage` entries `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. Changing these keys resets players' saved settings.
- **Audio** (~545-680): `ensureAudio()` creates the Web Audio context lazily on the first user gesture. `beep()` and `noiseBurst()` generate all sound effects procedurally, so there are no audio assets.
- **Input** (~769-870): keyboard (`keydown`), touch joystick and FIRE/BOMB buttons, and mouse steering and firing on the canvas.
- **Game state** (~875-912): `resetGame()` initializes a run.
- **Rendering** (~913-1021, ~1507-1639): `drawPlane`, `drawBossShip`, and `draw()`. Drawing is done with canvas 2D primitives only.
- **Simulation** (~1022-1506): `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `update(dt)`, `applyPowerUp`, `useBomb`, `fireWeapon`, the boss attack patterns in `BOSS_PATTERNS`, `updateBoss`, `killBoss`, `loseLife`, `endGame`, and `togglePause`.
- **Main loop** (~1640-1666, followed by the start-button handler and the closing IIFE): `loop(now)` is driven by `requestAnimationFrame`. `dt` is clamped to 0.05 s. `trackPerf(dt)` runs every frame.
- **Accessibility**: `announce()` writes to the `#srLive` live region. A reduced-motion toggle (`#motionBtn`) disables screen shake, flashes, and pulses. It defaults to the `prefers-reduced-motion` media query.

## Working conventions

- **Keep it a single file.** Do not split `index.html` into modules or add a bundler unless the user asks. The project is intentionally zero-build.
- **Do not add dependencies or external assets.** Audio is procedural and graphics are canvas primitives. Keep it that way.
- **Keep the game loop deterministic in structure.** Game logic belongs in `update(dt)` and rendering in `draw()`. Do not mix them.
- **Respect the reduced-motion path.** Any new screen shake, flash, or pulse must check `reducedMotion`.
- **Announce important state changes** through `announce()` so screen-reader users get the same information.
- **Preserve the touch and keyboard controls** listed in `#controlsHint` when changing input handling.

## Verifying changes

There are no automated tests or linters in the repo. To verify a change:

1. Open `index.html` in a browser (or run a local static server) and check the browser console for errors.
2. Play through at least one full stage, one boss fight, and one game-over to confirm the changed path works.
3. Check each difficulty if the change touches balance values.
4. Test on a touch device or with touch emulation if the change touches input or HUD layout.

When you can run a headless browser, you can also drive the page with Playwright to confirm the start button, pause, and game-over flow still work.

## Git

- Develop on the branch assigned for the session. Do not push to other branches without explicit permission.
- Keep commits focused. The repo has a short history, so match the existing style of concise imperative subject lines.
