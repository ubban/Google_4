# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-em-up built as a single-file HTML5 canvas game.

- `index.html` — the entire game: markup, CSS (`<style>`), and JavaScript (`<script>`, wrapped in one IIFE).
- `README.md` — minimal project readme.

There is no build step, no package manager, no bundler, and no test suite. Open `index.html` in a browser to run the game.

## Working in this repo

- Keep the game as a single self-contained file unless the user asks for a split. Do not introduce npm, a build system, or external runtime dependencies without asking.
- No external network resources are used; keep it that way (no CDN scripts or fonts unless requested).
- Verify changes by loading `index.html` in a browser (for example with Playwright) and playing through the affected path. There are no automated tests to run.
- Preserve the existing code style: `const`/`let`, arrow functions for handlers, small named helper functions, and constants in UPPER_SNAKE_CASE.

## Code map (`index.html`)

Roughly in file order:

| Area | Key identifiers |
|---|---|
| DOM references | `canvas`, `overlay`, `scoreEl`, `heartsEl`, `bombsEl`, `touchControls`, etc. (top of script) |
| Difficulty | `DIFFICULTIES` (easy/normal/hard: spawn rates, enemy speed, shoot chance, lives, bombs, boss HP multiplier) |
| Stages & visuals | `KILLS_PER_STAGE`, `THEMES` (sky palettes cycled per stage), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses, cycled) |
| Persistence | `localStorage` keys `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion` |
| Audio | `ensureAudio`, `beep`, `noiseBurst` (Web Audio API, created lazily on first user gesture) |
| HUD & feedback | `renderHearts`, `renderBombs`, `flashHit`, `showComboPop`, `showStageBanner`, `screenShake`, `announce` (screen-reader live region) |
| Input | `keys` map (keyboard), joystick + fire/bomb buttons (touch), mouse move/click on canvas |
| Game state | `resetGame`, `update(dt)`, `draw()`, `loop(now)` (requestAnimationFrame; `dt` clamped to 0.05s) |
| Weapons & bombs | `fireWeapon` (Vulcan/Laser, 3 power levels), `useBomb`, `applyPowerUp` |
| Bosses | `spawnBoss`, `updateBoss`, `BOSS_PATTERNS` (radial, aimed spread, columns, spiral, cross, homing, double ring), `killBoss` |
| Game flow | `loseLife`, `endGame`, `togglePause`, `breakChain` (combo/kill-chain multiplier) |

### Controls

- Keyboard: arrows or WASD to move; Space to fire; X, Shift to bomb; P or Escape to pause.
- Touch: on-screen joystick (`moveZone`), fire button, bomb button. Shown only on touch devices.
- Mouse: move over the canvas to steer the ship; hold the mouse button on the canvas to fire (released on `mouseup`).

## Conventions and gotchas

- **Fixed logical resolution.** The game logic uses `BASE_W = 480`, `BASE_H = 720`; `resize()` scales the canvas to the window. Keep gameplay coordinates in logical units, not CSS pixels.
- **Frame-rate independence.** Movement and timers use `dt` (seconds). New timers should follow the same pattern rather than counting frames.
- **Audio requires a user gesture.** Create or resume the `AudioContext` through `ensureAudio()` only, and call it from input handlers.
- **Respect reduced motion.** Screen shake and flashes should check `reducedMotion` before running. Mute should suppress all sound through the existing `muted` flag.
- **Persist only through the existing keys.** If you add a setting, use the `skyfighter.*` prefix and wrap storage access so the game still works when `localStorage` is unavailable.
- **Accessibility.** Announce important state changes through `announce()` so the `srLive` region picks them up.
- **Pause is global.** `togglePause()` is triggered by P/Escape and the pause button. While `paused` is true, the loop skips both `update()` and `draw()`.
- **Stages and themes cycle.** Stage number drives `THEMES[(stage - 1) % THEMES.length]` and `BOSSES[(stage - 1) % BOSSES.length]`, so content repeats after the list is exhausted.

## Git

- Development branch for this session: `claude/gifted-tesla-6yuocr`. Do not push to other branches without explicit permission.
- Commit messages: imperative subject line, then a short body describing the change.
- Do not open pull requests unless the user asks.
