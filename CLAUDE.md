# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up built as a single-file HTML5 canvas game.

- `index.html` — the entire game: inline CSS (`<style>`, roughly lines 10–359), markup (`<body>`, roughly lines 361–421), and one IIFE-wrapped `<script>` (roughly lines 422–1667).
- `README.md` — placeholder; contains no project documentation.

There is no build step, package manager, bundler, test suite, or linter. Do not add one unless asked.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- There are no automated tests. Verify changes by playing the game in a browser, covering at least: starting a run, firing, taking damage, bombs, power-ups, a stage transition, a boss fight, game over, and pause.
- Test both desktop (keyboard) and narrow/mobile viewports, since the canvas scales and touch controls are shown on touch devices.

## Architecture

The script is a single closure with a fixed-timestep-style loop driven by `requestAnimationFrame` (`loop`, near the end of the file). Key parts, in file order:

- **Config constants** — `DIFFICULTIES` (spawn rates, enemy speed and shoot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES` (six stage skies, cycled by `(stage - 1) % THEMES.length`), `ENEMY_TYPES` (grunt, interceptor, tank), and `BOSSES` (six bosses, each with a `hpMul`).
- **Persistence** — `localStorage` keys prefixed `skyfighter.`: `bestScore`, `muted`, `difficulty`, `reducedMotion`. Every read and write should stay tolerant of storage being unavailable.
- **Adaptive quality** — `trackPerf` samples frame times and steps a `quality` level (0 full, 1 medium, 2 low) up or down to hold frame rate.
- **Audio** — a lazily created `AudioContext` (`ensureAudio`), with synthesized `beep` and `noiseBurst` effects. No audio files are loaded.
- **Canvas sizing** — fixed logical resolution `BASE_W × BASE_H` (480 × 720), scaled to fit the viewport by `resize`.
- **Input** — keyboard state is tracked in `keys[e.code]`. Touch uses an on-screen joystick (`joystickStart` / `joystickMove` / `joystickEnd`) and `canvasPointFromEvent` for pointer coordinates.
- **Game state** — `resetGame` initializes everything. `update(dt)` advances the simulation, `draw()` renders it, and `loop` ties them together.
- **Weapons and power-ups** — `fireWeapon` handles the Vulcan/Laser systems with three power levels; `applyPowerUp` handles weapon level, bomb, and extra life.
- **Bosses** — `BOSS_PATTERNS` is a list of bullet-pattern generators (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`). `updateBoss` drives them, and `killBoss` advances the stage.
- **Overlay and HUD** — `renderHearts`, `renderBombs`, `showComboPop`, `showStageBanner`, `flashHit`, `screenShake`, and `announce` (a screen-reader live region).

## Controls

| Action | Keyboard | Touch / mouse |
| --- | --- | --- |
| Move | Arrow keys or WASD | Joystick in the move zone (touch) |
| Fire | Hold Space | Hold the FIRE button (touch or mouse) |
| Smart bomb | X or Shift | BOMB button |
| Pause | P or Escape | Pause icon in the header (`#pauseBtn`) |
| Mute | — | Mute icon in the header (`#muteBtn`) |
| Reduced motion | — | Motion icon in the header (`#motionBtn`) |

## Conventions

- Keep the game as one self-contained HTML file. Do not split out modules, add external dependencies, or add network requests unless the user asks.
- External assets are limited to inline `data:` URIs (for example the favicon).
- Use the existing naming style: `camelCase` for functions and variables, `UPPER_SNAKE_CASE` for constants, and `STORAGE_*` for `localStorage` keys.
- Preserve the `prefers-reduced-motion` behavior. Screen shake, flashes, and similar effects should respect `reducedMotion`.
- Keep HUD and overlay text accessible: route important state changes through `announce`.
- Match the existing indentation (2 spaces) and the file's style. Keep comments sparse and explanatory.

## Git

- Development branch: `claude/gifted-tesla-4gs2sz`. Push there, not to other branches, unless the user says otherwise.
- Do not open a pull request unless the user asks for one.
- Commit messages should describe the gameplay or code change in the imperative mood.
