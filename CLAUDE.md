# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small, dependency-free browser game called **Sky Fighter**: a Raiden-style vertical shoot-'em-up rendered on a `<canvas>`.

The entire game lives in one file, `index.html` (~1,670 lines): inline CSS in `<style>`, markup, and one inline `<script>` block (starts around line 422) wrapped in an IIFE. `README.md` is a one-line title.

There is no build step, package manager, framework, test suite, or linter. Do not introduce any of these unless the user asks.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- Verify changes by playing the game in a browser. Check at least: start/restart, firing, bombs, a stage transition, a boss fight, game over, and the best-score persistence.
- Test the mobile layout too. The page uses a touch joystick and fire/bomb buttons, and the canvas scales to the viewport.

## Code layout inside `index.html`

Roughly in order of appearance in the script:

- **Storage keys** (`STORAGE_*`): `localStorage` keys prefixed `skyfighter.` for best score, mute, difficulty, and reduced motion. Keep the prefix if you add new keys.
- **Tuning tables**:
  - `DIFFICULTIES` (easy / normal / hard): spawn rates, enemy speed, shot chance, lives, bombs, and boss HP multiplier.
  - `KILLS_PER_STAGE`, `THEMES` (background palettes per stage), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses, cycled by stage).
- **Audio**: Web Audio helpers (`ensureAudio`, `beep`, `noiseBurst`). Audio is created lazily on the first user gesture; don't create it on page load.
- **HUD**: `renderHearts`, `renderBombs`, plus flash/combo/stage-banner helpers. HUD elements are DOM nodes above the canvas, not drawn on it.
- **Input**: keyboard (`keys` map on `e.code`), touch joystick and buttons, and mouse/pointer on the canvas.
- **Game state and logic**: `resetGame`, `update(dt)`, `spawnEnemy`, `spawnBoss`, power-ups (`applyPowerUp`), bombs (`useBomb`), scoring and chain multiplier (`addScore`, `breakChain`), `loseLife`, `endGame`, `togglePause`.
- **Boss patterns**: `BOSS_PATTERNS` and the `fire*` helpers (radial, spread, columns, spiral, cross, homing, double ring).
- **Rendering**: `draw()` and the `draw*` helpers. Canvas is a fixed logical size `BASE_W` x `BASE_H` (480 x 720) scaled by `resize()`.
- **Main loop**: `loop(now)` uses `requestAnimationFrame`, clamps `dt` to 0.05 s, and calls `trackPerf(dt)`, `update`, and `draw`.

## Conventions

- Keep the game as a single self-contained HTML file unless the user asks for a split. Don't add external scripts, fonts, or CDN links without a reason.
- Movement and timers should use `dt` (seconds, clamped in `loop`), not frame counts, so speed stays consistent across refresh rates.
- Respect the `reducedMotion` setting when adding screen shake, flashes, or other motion effects.
- Preserve mobile support: any new control needs a touch path as well as a keyboard path, and `touch-action`/`user-select` must stay disabled on the game surface.
- Use the existing `announce()` helper for new player-facing status text so it stays available to screen readers.
- Match the surrounding code style: 2-space indent, `const`/`let`, and arrow functions for callbacks.
- Don't commit save data or change the `skyfighter.*` storage keys without a migration plan, because existing players would lose their best score or settings.

## Git

- Development branch: `claude/gifted-tesla-fx1a5a`. Commit and push there (`git push -u origin claude/gifted-tesla-fx1a5a`).
- Don't open a pull request unless the user asks for one.
- Commit messages: short imperative summary line, followed by a body when the change needs explaining.
