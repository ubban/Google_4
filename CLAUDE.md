# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a small static web project. It currently contains one game:

- **Sky Fighter** — a Raiden-style vertical shoot-'em-up in a single HTML5 canvas page.

There is no framework, no bundler, no package manager, and no test suite.

## Files

| Path | Purpose |
| --- | --- |
| `index.html` | The entire game: markup, CSS (`<style>`, ~lines 10–359), and JavaScript (`<script>`, ~lines 422–1667). |
| `README.md` | Placeholder; contains only the project title. |
| `CLAUDE.md` | This file. |

## Running it

No build step. Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000
```

There are no tests, linters, or CI configured. Verify changes by loading the page and playing it (or by running it in a headless browser).

## Architecture of `index.html`

Everything runs inside one IIFE (`(function () { 'use strict'; ... })();`). Nothing is exported to `window`.

Major sections of the script, in order:

1. **DOM references** — `const xEl = document.getElementById(...)` for every HUD, overlay, and touch element.
2. **Storage keys** — `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion` in `localStorage`.
3. **Accessibility helpers** — `announce()` writes to the `#srLive` live region.
4. **Adaptive quality** — `trackPerf()` samples frame times and steps a `quality` level (0 full, 1 medium, 2 low) to keep the frame rate up.
5. **Tuning tables** — `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (grunt, interceptor, tank), and `BOSSES` (six bosses with hp multipliers).
6. **Audio** — a lazily created `AudioContext` (`ensureAudio()`), with `beep()` and `noiseBurst()` for synthesized sound effects. Mute is persisted.
7. **UI effects** — hearts/bombs rendering, hit flash, bomb flash, combo popups, stage banner, screen shake. Shake and flash are disabled by reduced-motion mode.
8. **Input** — keyboard (`keys[e.code]`), mouse/pointer steering and click-to-fire on the canvas, and touch joystick plus FIRE/BOMB buttons.
9. **Game state and rules** — `resetGame()`, `update(dt)` (movement, firing, collisions, spawns, stage progression), `applyPowerUp()`, `useBomb()`, `fireWeapon()`, scoring with a kill-chain multiplier (`addScore`, `breakChain`).
10. **Bosses** — `spawnBoss()`, `updateBoss(dt)`, `killBoss()`, and a library of bullet patterns in `BOSS_PATTERNS` (radial, aimed spread, columns, spiral, cross, homing, double ring).
11. **Lifecycle** — `loseLife()`, `endGame()` (updates best score), `togglePause()`.
12. **Rendering** — `draw()` with helpers `drawPlane()`, `drawBossShip()`, `drawClouds()`. Uses a fixed logical resolution of `BASE_W = 480` × `BASE_H = 720`, scaled by `resize()`.
13. **Main loop** — `loop(now)` runs `update` then `draw` each frame, with `dt` clamped to 50 ms. Started with `requestAnimationFrame(loop)`.

### Controls (keep the UI hint in sync)

- Keyboard: arrows / WASD move, Space fire, X or Shift bomb, P or Esc pause.
- Mouse: move to steer, click to fire.
- Touch: drag left zone to fly, FIRE and BOMB buttons.

The on-screen hint lives in `#controlsHint` inside `index.html`. Update it whenever controls change.

## Conventions

- Keep the game in a single self-contained `index.html` unless the user asks to split it. Do not add a build system, dependencies, or external CDN scripts without asking.
- Plain ES2015+ JavaScript, `const`/`let`, arrow functions, no modules.
- Tuning values (speeds, spawn rates, HP, scores) belong in the existing constant tables rather than scattered as magic numbers.
- Persist user settings through the existing `STORAGE_*` keys so that naming stays consistent.
- Respect the reduced-motion setting for any new screen shake, flashing, or pulsing effect.
- Keep the file's existing style: two-space indentation, single quotes in JS, short section comments of the form `// ---------- Name ----------`.

## Making changes

- Read the relevant section before editing; the script is long (~1,650 lines) and most behavior is interdependent (for example, bosses reuse the bullet helpers and the score chain).
- Smoke-test in a browser after any change to `update`, `draw`, or input handling: start a game, fire, use a bomb, pick up a power-up, reach a boss, pause/resume, and game over.
- Check the browser console for errors. The game should not throw during play.
- When changing a visible behavior or control, update the on-screen hint and this file if the architecture notes are affected.

## Git

- Default development branch for this work: `claude/gifted-tesla-lgk2m0`. Push there with `git push -u origin <branch>`.
- Write clear commit messages describing the gameplay or code change.
- Do not open pull requests unless explicitly asked.
