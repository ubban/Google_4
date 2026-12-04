# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project containing **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser on a `<canvas>`. The entire game lives in one self-contained file:

- `index.html` (~1,670 lines): inline `<style>`, markup for the HUD/overlays/touch controls, and one inline `<script>` IIFE with all game logic.
- `README.md`: a one-line placeholder title.

There is no package manager, build step, bundler, test suite, linter, or CI configuration. Do not add one unless asked.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- There are no automated tests. Verify changes by loading the game in a browser and playing through the affected behavior (start, difficulty select, stage transitions, boss fights, bomb, pause, game over).
- Check both desktop (keyboard/mouse) and touch layouts when touching HUD, overlay, or control code.

## Code layout (inside `index.html`)

- **Config tables** near the top of the script: `DIFFICULTIES` (spawn rates, enemy speed, shot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES`, and `BOSS_PATTERNS`. Balance changes belong here rather than in the logic.
- **Persistence**: `localStorage` keys are prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Reads must tolerate missing values, as the existing code does.
- **Audio**: a Web Audio synth (`ensureAudio`, `beep`, `noiseBurst`, `panFor`). Audio is created lazily on the first user gesture; keep it that way for autoplay policies.
- **Rendering**: `resize()` fits a fixed `BASE_W × BASE_H` (480×720) logical canvas to the viewport. Draw code (`drawPlane`, `drawBossShip`, `drawClouds`, `draw`) works in logical coordinates.
- **Simulation**: `update(dt)` advances the frame, `fireWeapon`, `useBomb`, `applyPowerUp`, `updateBoss`, and the `fire*` pattern helpers implement boss attacks. `loop(now)` drives the frame loop; `resetGame`, `loseLife`, `endGame`, and `togglePause` manage state transitions.
- **Input**: keyboard (`keys[e.code]`), mouse/pointer via `canvasPointFromEvent`, and a virtual joystick plus FIRE/BOMB buttons for touch (`joystickStart/Move/End`).
- **Accessibility**: `announce()` writes to the `#srLive` live region; a reduced-motion toggle disables screen shake, flashes, and pulses.

Controls (from the start overlay): mouse to steer and click to fire; arrows/WASD to move; Space to fire; X or Shift for bomb; P or Esc to pause. Touch: drag left to fly, tap FIRE, tap BOMB.

## Conventions

- Keep the project as a single self-contained HTML file unless the user asks for a split. Don't introduce external dependencies or CDN scripts without a reason.
- Match the existing style: 2-space indentation, `const`/`let`, `camelCase` functions, `UPPER_SNAKE` for constant tables, and short helper functions.
- Keep the game loop allocation-light; avoid creating objects or closures per frame in hot paths like `update` and `draw`.
- Preserve the mobile/touch behavior (`touch-action: none`, safe-area insets) when editing layout CSS.

## Git

- Default development branch for this session: `claude/gifted-tesla-n4b1q8`. Push there with `git push -u origin <branch>`; don't push to other branches without explicit permission.
- Commit messages should be short imperative summaries describing the gameplay or code change.
