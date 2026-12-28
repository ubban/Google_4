# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, dependency-free front-end project. Its only substantial content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs as a single HTML5 canvas page.

| Path | Purpose |
| --- | --- |
| `index.html` | The entire game: markup, CSS (`<style>`), and game logic (`<script>`), all inline. |
| `README.md` | Minimal placeholder. Currently only the title line. |
| `CLAUDE.md` | This file. |

There is no build step, no package manager, no test suite, and no bundler. Nothing needs to be installed.

## Running and testing

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- There are no automated tests or linters configured. Verify changes by playing the game in a browser. For mobile-related changes, check the touch layout with device emulation.
- Playwright and Chromium are available in the cloud environment if an automated check is needed. Do not run `playwright install`.

## Architecture of `index.html`

The script is one IIFE (`(function () { 'use strict'; ... })();`). Everything is private to it, so nothing is exposed on `window`.

Major sections, in file order:

1. **DOM references**: `const xEl = document.getElementById(...)`. All HUD, overlay, and touch elements are looked up once at the top.
2. **Persistence keys**: `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion` in `localStorage`. Keep these names stable, because they hold players' saved state.
3. **Adaptive quality**: `trackPerf` samples frame time over 45 frames and steps `quality` (0 full, 1 medium, 2 low) to keep the frame rate up.
4. **Tuning tables**:
   - `DIFFICULTIES`: spawn rate, enemy speed, enemy fire chance, starting lives and bombs, boss HP multiplier.
   - `KILLS_PER_STAGE` (18): kills needed to advance a stage.
   - `THEMES`: six sky palettes, cycled by stage.
   - `ENEMY_TYPES`: `grunt`, `interceptor` (weaving), and `tank` (tougher, unlocks at stage 2).
   - `BOSSES`: six bosses, each with colors and an `hpMul`.
   - `BOSS_PATTERNS`: bullet patterns (radial, aimed spread, columns, spiral, cross, homing, double ring).
5. **Audio**: `ensureAudio()` lazily creates the `AudioContext` on the first user gesture. `beep` and `noiseBurst` build the sound effects. `sfx` is the sound-effect table. Mute is saved in `localStorage`.
6. **Input**:
   - Keyboard: arrows or WASD to move; Space or hold the fire button to shoot; `X` or either Shift to use a bomb; `P` or Escape to pause.
   - Touch: a virtual joystick in `#moveZone`, plus `#fireBtn` and `#bombBtn`. `#touchControls` appears only on touch-capable devices.
   - Mouse: moving over the canvas steers the ship, and mouse down fires.
7. **Game state**: `resetGame()` creates a fresh run. `update(dt)` advances the simulation, and `draw()` renders it. `loop(now)` drives both through `requestAnimationFrame`. `dt` is clamped to 50 ms.
8. **Progression**: `addScore` and the kill-chain multiplier (`breakChain`), power-ups (`applyPowerUp`: weapon level, bomb, extra life), stage advancement, and boss fights (`spawnBoss`, `updateBoss`, `killBoss`).
9. **Game over and pause**: `loseLife`, `endGame`, and `togglePause`. `endGame` saves the best score when it is beaten.

Canvas is a fixed logical size of `BASE_W = 480` by `BASE_H = 720`. `resize()` scales it to fit the viewport.

## Conventions

- **Keep it a single file.** The project is deliberately self-contained. Do not add a build system, npm dependencies, or extra files unless the user asks for them.
- **Vanilla JS and CSS only.** No frameworks and no external CDN scripts.
- **Keep the IIFE.** Don't expose game internals on `window`.
- **Name storage keys with the `skyfighter.` prefix.** Changing a key silently resets player data.
- **Tune with the tables.** Add balance changes to `DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, or `BOSS_PATTERNS` rather than hard-coding numbers in the update loop.
- **Respect accessibility settings.** The `reducedMotion` option (which defaults from `prefers-reduced-motion`) tones down screen shake and flashes. Keep that behaviour when adding effects. Announce important events through the `srLive` live region with `announce()`.
- **Keep `touch-action: none`** on interactive game elements so mobile scrolling does not interfere.

## Git and workflow

- Default branch: `main`. Feature work for this session goes on `claude/gifted-tesla-ps4k7w`.
- Commit messages should describe the gameplay or UI change in the imperative mood, with a short body when the change is non-trivial.
- Do not open pull requests unless the user asks for one.

## Keeping this file current

Update this file whenever the structure changes: new files, renamed sections, new controls, new storage keys, or new tuning tables. Keep it accurate rather than long. If a section of this file no longer matches `index.html`, fix the file in the same change.
