# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small, dependency-free front-end project. Its only substantive content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in a single HTML file.

- `index.html` (~1,670 lines): the entire game. Inline `<style>`, markup, and one inline `<script>` IIFE. No build step, no bundler, no npm packages, no external CDN scripts or fonts.
- `README.md`: a one-line title placeholder. Keep it accurate if the project description changes.

There is no test suite, linter, or package manifest. Verification is manual: open the page in a browser.

## Running the game

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`) and visit it.
- For an automated check, Playwright with the pre-installed Chromium works (see the environment notes); load `file:///…/index.html` and drive it with keyboard events.

## Code layout inside `index.html`

The script is one IIFE. Major sections, in source order:

1. **Storage keys and settings**: `STORAGE_*` constants for `localStorage` (best score, mute, difficulty, reduced motion). Every read and write is a direct `localStorage` call, so guard new calls the same way if you add them.
2. **HUD and feedback helpers**: `announce` (screen-reader live region), `renderHearts`, `renderBombs`, combo pop, stage banner, screen shake, vignette flash.
3. **Config tables**: `DIFFICULTIES` (easy / normal / hard), `KILLS_PER_STAGE`, `THEMES` (six sky palettes, cycled by `(stage - 1) % THEMES.length`), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses, one per stage).
4. **Audio**: lazily created `AudioContext` (`ensureAudio`), with `beep` and `noiseBurst` helpers. Audio is created only after a user gesture.
5. **Input**: keyboard (`keys` map keyed by `e.code`), touch joystick, mouse steering, and fire/bomb buttons.
6. **Game state**: globals such as `score`, `lives`, `bombCount`, `stage`, `chain`, `multiplier`, and `running` / `paused` / `gameOver`. `resetGame()` restores them.
7. **Simulation**: `update(dt)` advances entities, enemy spawns, collisions, power-ups, and stage progression. Boss attacks are in `BOSS_PATTERNS` and the `fire*` helpers.
8. **Rendering**: `draw()` and its helpers (`drawPlane`, `drawBossShip`, `drawClouds`). Quality is scaled by `trackPerf` (`quality` 0 / 1 / 2).
9. **Loop and lifecycle**: `loop(now)` runs `update` then `draw` each frame with `dt` capped at 0.05 s. `startBtn`, `loseLife`, `endGame`, and `togglePause` manage flow.

Controls (also shown in the in-game hint): mouse to steer and click to fire; arrows or WASD to move; Space to fire; X or Shift for a smart bomb; P or Esc to pause. On touch devices: drag left to fly, tap FIRE, tap BOMB.

## Conventions

- Keep the project a single self-contained HTML file unless the user asks for a restructure. Do not add a build system or dependencies without a clear request.
- Match the existing style: 2-space indentation, `const` / `let`, arrow functions for callbacks, and section comments with `// ---------- Name ----------`.
- Tuning belongs in the config tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coded in logic.
- Preserve the responsive layout and the phone-width behaviour: the canvas scales via `resize()` against `BASE_W` × `BASE_H` (480 × 720), and touch controls appear only on touch devices.
- Preserve accessibility hooks: keep the `announce()` live-region calls for meaningful state changes, and keep the reduced-motion setting respected by visual effects.
- Keep changes to `localStorage` keys stable, since they hold player data (best score, settings). If a key must change, handle the old value.

## Working in this repo

- Work on the branch designated for the session; do not push to other branches without permission.
- Before committing, open the game in a browser (or run a headless check) and confirm it loads without console errors and that a round plays.
- Keep commits focused. Reference the file and section changed in the commit message.
- Update this file when the layout, controls, or conventions change.
