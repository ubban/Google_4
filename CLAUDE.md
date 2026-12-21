# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is **Sky Fighter**, a single-file, Raiden-style vertical shoot-'em-up built with HTML5 Canvas and vanilla JavaScript. There is no build step, no package manager, no framework, and no test suite.

Files:

- `index.html` (~1670 lines): the entire game. CSS is in a `<style>` block, markup is in the body, and all game logic is in one IIFE inside a `<script>` block.
- `README.md`: a stub. Keep it short; do not put design notes there unless asked.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- There are no automated tests or linters configured. Verify changes by playing the game in a browser, ideally at both desktop and phone-sized viewports, since touch controls are part of the game.
- Keep it dependency-free. Do not add a bundler, npm packages, or external scripts unless the user asks for them.

## Code layout inside `index.html`

The script is a single `(function () { 'use strict'; ... })()` closure. Roughly in order:

1. **DOM references**: `const xxxEl = document.getElementById(...)`.
2. **Storage keys**: `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`.
3. **Config tables**: `DIFFICULTIES` (easy / normal / hard), `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses, cycled per stage), `KILLS_PER_STAGE`.
4. **Audio**: lazily created `AudioContext` via `ensureAudio()`, with `beep()` and `noiseBurst()` synth helpers. Sound effects are procedural; there are no audio files.
5. **Layout and input**: `resize()` scales a fixed `BASE_W × BASE_H` (480 × 720) logical canvas to the viewport. Keyboard state is kept in `keys[e.code]`. Touch controls are a virtual joystick (`joystickStart/Move/End`) plus fire and bomb buttons.
6. **Game state**: `resetGame()` builds the initial state. `update(dt)` advances the simulation, `draw()` renders it, and `loop(now)` drives both via `requestAnimationFrame`. `dt` is clamped to 50 ms.
7. **Combat**: `fireWeapon()` and the weapon level system, `applyPowerUp()` (life, bomb, weapon), `useBomb()`, and boss attack patterns in `BOSS_PATTERNS` (radial, aimed spread, columns, spiral, cross, homing, double ring).
8. **Adaptive quality**: `trackPerf(dt)` samples the last 45 frames and steps a `quality` level (0 full, 1 medium, 2 low) to keep the frame rate up.
9. **Lifecycle**: `loseLife()`, `endGame()`, `togglePause()`, `killBoss()`.

### Conventions used in the code

- Plain `let`/`const`, arrow functions, and small named helper functions. No classes.
- Entities are plain objects in arrays. Collision uses `rectsOverlap(a, b)`.
- Anything that changes the HUD should update the matching element, and anything user-facing that is not visual should go through `announce(text)` so screen readers hear it.
- Respect `reducedMotion`. Screen shake, flashes, and pulses are gated on it (see `screenShake`, `flashHit`, `flashBomb`, and the `body.reduced-motion` CSS rules).
- Persisted settings are read and written with the `skyfighter.*` keys. Keep those names stable, since changing them would reset players' saved best score and preferences.

## Controls (for reference when testing)

- Move: arrow keys or WASD (touch: drag the left zone for a virtual joystick; mouse: move to steer).
- Fire: hold Space or click (touch: hold the fire button).
- Bomb: `X` or Shift (touch: bomb button).
- Pause: `P` or Escape.
- Mute and reduced-motion toggles are in the HUD.

## Making changes

- Keep changes small and local to the relevant section of `index.html`. Do not reformat or reorder unrelated code.
- Do not split the game into multiple files unless the user asks. The single-file layout is intentional.
- When tuning balance, change the values in `DIFFICULTIES`, `ENEMY_TYPES`, or `BOSSES` rather than hard-coding numbers in the logic.
- Check that the page still works on a narrow mobile viewport (16px side gutter, no horizontal scroll) after any layout or CSS change.
- Do not introduce external network calls or analytics.

## Git

- Development branch for this work: `claude/gifted-tesla-tjxwag`. Push there with `git push -u origin <branch>`. Do not push to other branches without explicit permission.
- Commit messages should be short and imperative, describing the gameplay or code change.
