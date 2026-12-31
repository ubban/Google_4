# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is **Sky Fighter**, a single-page, Raiden-style vertical shoot-'em-up game that runs in the browser. There is no build step, no package manager, and no test suite.

- `index.html`: the entire game. It contains the HTML markup, the CSS (in a `<style>` block), and the JavaScript (in one `<script>` block wrapped in an IIFE with `'use strict'`).
- `README.md`: a placeholder. It holds only the repo name and a timestamp.

The game was added in commit `c4dc8f6` ("Add Sky Fighter: Raiden-style vertical shoot-em-up game").

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- There are no dependencies to install and nothing to compile.
- There are no automated tests or linters configured. Verify changes by playing the game in a browser. For touch controls, use a mobile viewport or device emulation.

## Code layout inside `index.html`

The script is organized as plain functions and `const`/`let` state inside one IIFE. Roughly in file order:

1. **DOM references**: `const ... = document.getElementById(...)` for every HUD element, overlay element, and control button.
2. **Tuning tables**:
   - `DIFFICULTIES` (easy / normal / hard): spawn timing, enemy speed, enemy shoot chance, starting lives and bombs, and boss HP multiplier.
   - `KILLS_PER_STAGE`: kills required to advance a stage.
   - `THEMES`: sky gradient, cloud, and sun colors, and a display name for each stage background. Stages cycle through these.
   - `ENEMY_TYPES`: `grunt`, `interceptor` (weaving), and `tank` (4 HP, appears from stage 2), each with size, HP, speed, colors, score, and `minStage`.
   - `BOSSES`: six bosses (VANGUARD, BEHEMOTH, SPECTER, DREADNOUGHT, WRAITH, TITAN) with colors and an `hpMul`.
   - `BOSS_PATTERNS`: bullet-pattern functions (radial, aimed spread, columns, spiral, cross, homing, double ring) that bosses cycle through.
3. **Persistence**: `localStorage` keys `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, and `skyfighter.reducedMotion`.
4. **Audio**: a lazily created `AudioContext` (`ensureAudio`). Sound effects are synthesized with `beep` and `noiseBurst`. The `sfx` object groups the named effects.
5. **HUD and effects**: `renderHearts`, `renderBombs`, `flashHit`, `flashBomb`, `showComboPop`, `showStageBanner`, and `screenShake`.
6. **Input**: keyboard (`keys` map), touch joystick (`joystickStart/Move/End`), fire and bomb buttons, and mouse steering and firing on the canvas.
7. **Game state**: `score`, `lives`, `bombCount`, `stage`, `chain`/`multiplier`, `enemies`, `bullets`, `enemyBullets`, `powerUps`, and related arrays.
8. **Game logic**: `resetGame`, `update(dt)` (movement, firing, collisions, cleanup), `fireWeapon`, `applyPowerUp`, `updateBoss`, `killBoss`, `loseLife`, `endGame`, and `togglePause`.
9. **Rendering**: `draw()` renders the background, clouds, player and enemy planes, bosses, bullets, and power-ups onto the canvas. `drawPlane` and `drawBossShip` handle the sprites.
10. **Main loop**: `loop(now)` computes a clamped `dt` (max 0.05 s), calls `trackPerf`, runs `update` and `draw` while the game is running and not paused, then requests the next frame. `startBtn` starts the game.

### Performance

`trackPerf` watches frame time and sets `quality` (0 = full, 1 = medium, 2 = low). Lower quality reduces visual effects. Keep new per-frame work cheap, and respect the quality level for new particle or glow effects.

### Accessibility

- The `#srLive` element is an `aria-live` region. Use `announce(text)` for important game events so screen-reader users hear them.
- A reduced-motion setting (`reducedMotion`, toggled by `#motionBtn`) disables screen shake, flashes, and pulses. New motion effects must respect it.
- The mute toggle (`#muteBtn`) must silence all audio. Route new sounds through the existing `beep` / `noiseBurst` helpers so they honor `muted`.

## Controls (for reference when testing)

- Desktop: mouse to steer and click to fire, or Arrows/WASD to move, Space to fire, X or Shift for a bomb, P or Esc to pause.
- Mobile: drag left side to fly, tap FIRE, tap BOMB.

## Conventions

- Keep everything in `index.html` unless there is a clear reason to split it. The project is intentionally dependency-free.
- Match the existing style: 2-space indentation, single quotes in JS, `const` by default, and tuning values in the constant tables near the top of the script rather than hard-coded in logic.
- Add new enemy types, bosses, or themes by extending the existing tables and keeping the `minStage` and `hpMul` fields consistent with them.
- Keep the code inside the IIFE. Do not add globals.
- Do not add a build system, frameworks, or external assets without asking first.

## Git

- Development branch for this work: `claude/gifted-tesla-5yq0cz`.
- Do not open a pull request unless explicitly asked.
