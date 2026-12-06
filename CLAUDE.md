# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

A small static web project. Its only real content is **Sky Fighter**, a Raiden-style
vertical shoot-'em-up that runs in a single browser canvas.

- `index.html` (~1,670 lines): the entire game. HTML, CSS (`<style>`, ~lines 10–362),
  markup (canvas, HUD, overlays, touch controls), and one inline `<script>` IIFE
  (~lines 422–1667) containing all game logic.
- `README.md`: a placeholder. It has no build or setup instructions.

There is no package.json, build step, bundler, test suite, linter, or framework.
Do not add one unless asked.

## Running and verifying

- Open `index.html` directly in a browser, or serve the folder with any static server
  (for example `python3 -m http.server`).
- There are no automated tests. Verify changes by playing the game in a browser, or with
  Playwright (Chromium is pre-installed in the cloud environment; see the environment notes).
- At minimum, confirm the page loads with no console errors after an edit, and that the
  canvas renders and the game starts from the overlay.

## Architecture of the game script

All logic lives in one IIFE. Key sections, in file order:

1. **DOM references**: `const x = document.getElementById(...)` at the top.
2. **Storage keys**: `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`,
   `skyfighter.reducedMotion`. These are read and written with `localStorage`.
3. **Tuning tables**: `DIFFICULTIES` (spawn rate, enemy speed, shot chance, lives, bombs,
   boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES` (per-stage sky palettes),
   `ENEMY_TYPES` (grunt, interceptor, tank), and `BOSSES` (six bosses, cycled by stage).
4. **Audio**: a Web Audio synth (`beep`, `noiseBurst`, the `sfx` object). Audio starts only
   after a user gesture via `ensureAudio()`.
5. **Input**: keyboard (`keys[e.code]`), mouse on the canvas, and touch joystick plus
   FIRE/BOMB buttons.
6. **Game state and update**: `resetGame()`, `update(dt)`, `spawnEnemy`, `spawnBoss`,
   `fireWeapon`, `useBomb`, `applyPowerUp`, `updateBoss`, `loseLife`, and `endGame`.
7. **Boss attack patterns**: `BOSS_PATTERNS` and the `fire*` helpers (radial, spread,
   columns, spiral, cross, homing, double ring).
8. **Rendering**: `draw()`, `drawPlane`, `drawBossShip`, `drawClouds`. Quality is scaled
   by `trackPerf`, which adapts to frame time (0 full, 1 medium, 2 low).
9. **Main loop**: `loop(now)` runs `requestAnimationFrame`. `dt` is clamped to 0.05 s.

Conventions to keep:

- Game time always advances by `dt` (seconds). Do not use frame counts for timing.
- Keep the 480×720 logical canvas (`BASE_W`, `BASE_H`). `resize()` only scales CSS size.
- Use `announce()` (the ARIA live region) for important state changes such as stage and
  boss events, so screen-reader users get them. It is currently used sparingly (five calls).
- Respect `reducedMotion` for screen shake and flashes. Respect `muted` for all SFX.
- Keep `localStorage` access working if it throws (private mode). Current code does not
  wrap it in try/catch. Add that if you touch storage.

## Controls (keep the in-game hint in sync)

- Keyboard: Arrows or WASD to move, Space to fire, X or Shift for bomb, P or Esc to pause.
- Mouse: move to steer, click to fire.
- Touch: drag left zone to fly, FIRE and BOMB buttons.

If you change a control, update the `#controlsHint` text in the markup too.

## Editing guidelines

- Keep the single-file structure. Do not split out modules, a build step, or dependencies
  unless the user asks for it.
- Match the existing style: 2-space indent, `const` by default, arrow functions for
  callbacks, and short section comments with `// ---------- Name ----------`.
- Keep tuning values in the constant tables rather than hard-coding them in logic.
- Do not add external CDN scripts or fonts. The game currently has no network dependencies.
- Do not commit `.env` files, secrets, or generated binaries.

## Git and branches

- Default working branch for this session: `claude/gifted-tesla-71076s`. Push there with
  `git push -u origin <branch>`.
- Do not open a pull request unless the user asks for one.
- Commit messages: imperative subject line, short body if needed.
