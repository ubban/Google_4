# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a single-page browser game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up. The whole game lives in one file, `index.html`, with inline CSS and an inline `<script>` that is wrapped in an IIFE. There is no build step, no bundler, no package manager, and no test suite.

Files:

- `index.html` — the entire game (markup, styles, and game logic, about 1,670 lines).
- `README.md` — a one-line title. It is not documentation.

## Running it

Open `index.html` in a browser. No server or install is needed. Serving it statically (for example `python3 -m http.server`) also works and is useful when you test touch or storage behavior.

## Code layout inside `index.html`

- **Markup and CSS (roughly lines 1–420):** the `<style>` block holds all styling. The `<canvas id="gameCanvas">` and HUD/overlay elements sit in the `<body>`. Touch controls (`#touchControls`, joystick, fire and bomb buttons) are present in the DOM.
- **Config constants (script, roughly lines 485–527):** `DIFFICULTIES` (spawn rates, enemy speed and fire chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, and `BOSSES` (names, colors, HP multipliers). Tune gameplay here first.
- **Persistence keys:** `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion` in `localStorage`. Keep these names stable, since they hold players' saved state.
- **Audio:** a lazily created `AudioContext` (`ensureAudio`) and synthesized sound effects (`beep`, `noiseBurst`, `sfx`). No audio files are loaded.
- **Adaptive quality:** `trackPerf` samples frame time and steps a `quality` level (0–2) up or down to keep the frame rate up.
- **Game state and update:** `resetGame`, `update(dt)`, `spawnEnemy`, `spawnBoss`, `fireWeapon`, `useBomb`, `applyPowerUp`, `loseLife`, `endGame`, and `togglePause`.
- **Boss patterns:** `BOSS_PATTERNS` and the `fire*` helpers (radial, aimed spread, columns, spiral, cross, homing, double ring), driven by `updateBoss` and `killBoss`.
- **Rendering:** `draw()`, `drawPlane`, `drawBossShip`, `drawClouds`. Drawing is done on a 2D canvas at a fixed logical size (`BASE_W` 480 × `BASE_H` 720), scaled by `resize()`.
- **Main loop:** `loop(now)` uses `requestAnimationFrame`, clamps `dt` to 50 ms, and calls `update` and `draw` only while running and not paused.

## Controls

- Desktop: arrow keys or WASD to move (the `keys` map is keyed by `e.code`), Space to fire, `X` or Shift for a smart bomb, `P` or Escape to pause.
- Touch: left-side joystick for movement, fire and bomb buttons on the right. Mouse and pointer input are also handled by `canvasPointFromEvent`.
- Accessibility: a `#srLive` live region announces events via `announce()`. The `prefers-reduced-motion` media query sets the initial reduced-motion setting, which the player can override and which is saved.

## Conventions

- Keep everything in `index.html` unless there is a clear reason to split it. Do not add a build system, framework, or dependencies without asking.
- Use the existing style: `const`/`let`, arrow functions in callbacks, and the section banners `// ---------- Name ----------`.
- Prefer `textContent` for player-facing text. The HUD currently sets `innerHTML` only in `renderHearts` and `renderBombs` (lines ~685 and ~695), which build markup from numbers, not user input.
- `localStorage` reads and writes are not wrapped in try/catch today (they run at startup and on toggles). Any new storage access should be guarded, because storage can throw in private windows or when site data is blocked.
- Keep the canvas logic framerate-independent by scaling motion by `dt`.
- Check the game at phone width as well as desktop, since touch controls are part of the design.

## Verifying changes

There are no automated tests or linters configured. To verify a change:

1. Open `index.html` in a browser and start a game from the overlay.
2. Exercise the paths you touched: movement, firing, bombs, power-ups, each boss, pause, game over, and the difficulty and mute toggles.
3. Confirm the best score persists across a reload.
4. For touch changes, test with device emulation at a phone size.
5. Watch the browser console for errors.

If you add a test or lint setup, document the commands here.

## Git

- Development branch: `claude/gifted-tesla-g6wl9j`. Commit and push there. Do not push to other branches without permission.
- Do not create a pull request unless explicitly asked.
