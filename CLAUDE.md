# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a single-file, browser-based vertical shoot-em-up (Raiden-style) game. There is no build step, no package manager, and no test suite.

- `index.html` — the entire game: markup, CSS (`<style>`, ~lines 10–362), canvas element, and one inline IIFE `<script>` (~line 422 onward).
- `README.md` — placeholder; contains no project documentation.

To run it, open `index.html` in a browser. Nothing needs to be installed.

## Architecture (inside `index.html`)

All game code lives in a single `(function () { 'use strict'; ... })()` closure. Key sections, in file order:

- **DOM refs and storage keys** — elements are looked up once at the top. Persistent settings use `localStorage` under the `skyfighter.*` prefix: `bestScore`, `muted`, `difficulty`, `reducedMotion`.
- **Adaptive performance** — `trackPerf` samples frame times over 45 frames and steps `quality` (0 full / 1 medium / 2 low) to keep frame rate up.
- **Config tables** — `DIFFICULTIES` (easy/normal/hard: spawn rate, enemy speed, shoot chance, lives, bombs, boss HP multiplier), `THEMES` (six background palettes that rotate per stage), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses, cycled by stage). `KILLS_PER_STAGE = 18`.
- **Audio** — Web Audio API, created lazily by `ensureAudio()` on first user gesture. Helpers: `beep`, `noiseBurst`, `panFor`. Muted via the `muted` flag.
- **Input** — keyboard (`keys` map on `window` keydown/keyup), touch joystick (`joystickStart/Move/End`), and fire/bomb buttons (touch and mouse). Pointer coordinates map through `canvasPointFromEvent`.
- **Layout** — `resize()` scales a fixed logical canvas of `BASE_W × BASE_H` (480×720) to the window.
- **Game state and logic** — `resetGame()` initializes state; `update(dt)` runs each frame (movement, firing, spawns, collisions, scoring, power-ups, bombs, boss updates); `applyPowerUp`, `useBomb`, `fireWeapon`, `loseLife`, `endGame`, `togglePause`.
- **Boss patterns** — `BOSS_PATTERNS` is an array of bullet-pattern functions (radial, aimed spread, columns, spiral, cross, homing, double ring). `updateBoss` picks and runs them; `killBoss` handles defeat.
- **Rendering** — `draw()` renders the frame; `drawPlane`, `drawBossShip`, `drawClouds` are the sprite/background helpers. Drawing is procedural (canvas paths); there are no image assets.
- **Main loop** — `loop(now)` clamps `dt` to 50 ms, calls `update` and `draw` only when running and not paused, then re-queues via `requestAnimationFrame`.

## Controls

| Action | Keyboard | Touch / mouse |
| --- | --- | --- |
| Move | Arrow keys or WASD | Left-side joystick |
| Fire (hold) | Space | Fire button |
| Bomb | X or Shift | Bomb button |
| Pause | P or Escape | Pause button |

## Conventions

- Keep the game in a single self-contained HTML file unless the user asks for a split. Do not add a bundler, framework, or dependencies without an explicit request.
- Preserve the IIFE and `'use strict'`. New globals should not leak out of the closure.
- Tuning values live in the config tables near the top of the script (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`). Prefer changing those over hard-coding numbers in logic.
- Respect the `reducedMotion` setting when adding screen shake, flashes, or particle effects. Gate new visual effects on `reducedMotion` or `quality` where appropriate.
- Announce state changes for screen readers through the existing `announce()` helper, which writes to the `srLive` region.
- Use `localStorage` keys with the `skyfighter.` prefix for any new persisted setting.

## Testing and verification

There is no automated test suite or linter. To verify a change:

1. Open `index.html` in a browser and play through at least one stage.
2. Check the affected difficulty levels if you touched tuning values.
3. Check both keyboard and touch controls if you touched input code.
4. Check with `prefers-reduced-motion` on if you touched effects.

A quick syntax check of the inline script is possible with Node by extracting the `<script>` block into a temporary file and running `node --check` on it.

## Git

- Development branch: `claude/gifted-tesla-3oz2ge`.
- Commit messages should be short and describe the gameplay or code change.
