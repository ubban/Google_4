# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is a single-page HTML5 canvas game called **Sky Fighter**, a Raiden-style vertical shoot-em-up.

- Everything lives in `index.html`: markup, CSS (`<style>` at roughly lines 10–361), and one IIFE-wrapped `<script>` (roughly lines 422–1668).
- There is no build step, no package manager, no test suite, and no bundler. Open the file in a browser to run it.
- `README.md` is a placeholder. Its second line is a stray timestamp, not documentation.

## Running and verifying

- Run it by opening `index.html` directly, or serve the directory with any static server (for example `python3 -m http.server`).
- There are no automated tests or lint configs. Verify changes by playing the game in a browser, ideally at both desktop and phone-sized viewports.
- Check the browser console for errors after any change to the script.

## Code layout inside `index.html`

The script is one `(function () { 'use strict'; ... })();` block. Sections, in order:

1. **DOM references**: `const x = document.getElementById(...)` for every HUD, overlay, and touch element. Element IDs are load-bearing, so renaming one requires updating both the markup and the script.
2. **Storage keys**: `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. Changing these resets players' saved settings and high scores.
3. **Adaptive performance**: `trackPerf` adjusts a `quality` level (0 full, 1 medium, 2 low) from a 45-frame rolling average.
4. **Tuning tables**:
   - `DIFFICULTIES` (`easy` / `normal` / `hard`): spawn rate, enemy speed and fire chance, starting lives and bombs, boss HP multiplier.
   - `KILLS_PER_STAGE` (18): kills needed to advance a stage.
   - `THEMES`: six sky palettes that cycle with stage.
   - `ENEMY_TYPES`: `grunt`, `interceptor`, `tank`, with HP, speed, score, and the minimum stage they appear in.
   - `BOSSES`: six bosses (VANGUARD through TITAN), each with colors and an HP multiplier.
   - `BOSS_PATTERNS` (near line 1372): bullet-pattern functions that bosses cycle through.
5. **Audio**: a Web Audio API synth. `ensureAudio()` lazily creates the context, `beep()` and `noiseBurst()` are the primitives, and `sfx.*` exposes named sounds. Audio is created only after a user gesture.
6. **Input**: keyboard (`keys` map, `keydown`/`keyup`), mouse steering and firing on the canvas, and touch (`moveZone` joystick, `fireBtn`, `bombBtn`).
7. **Game state and mechanics**: `resetGame`, `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `fireWeapon`, `useBomb`, `applyPowerUp`, `addScore` (kill-chain multiplier), `breakChain`, `loseLife`, `endGame`, `togglePause`.
8. **Update and draw**: `update(dt)` runs game logic, `draw()` renders, and `loop(now)` drives both through `requestAnimationFrame`. `dt` is clamped to 50 ms.
9. **Start button** handler, which kicks off the first `resetGame`.

### Game rules to keep in mind

- Score: kills give base points scaled by the chain multiplier. The chain resets via `breakChain`.
- Weapons: Vulcan and Laser, each with three power levels, raised by weapon power-ups.
- Bombs: limited per run. They clear the screen and damage bosses.
- Stages: each stage is a wave of enemies. After `KILLS_PER_STAGE` kills, a boss spawns (about 1.2 s later). The boss has a health bar (`bossBarWrap`). Defeating it advances to the next stage and theme.
- Lives: shown as hearts. Bombs are shown in the HUD too.
- Best score persists in `localStorage` under `skyfighter.bestScore`.

## Conventions

- Keep the game in a single self-contained HTML file unless the user asks for a split. Do not add a build step or dependencies without asking.
- Tuning values belong in the constant tables near the top of the script (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`), not scattered through the update logic.
- Preserve accessibility hooks: the `srLive` live region (`announce()`), the `reducedMotion` toggle, and the `title` attributes on icon buttons (mute, motion, pause).
- Preserve mobile support. Touch controls use `touchstart`/`touchend` with `preventDefault` and `{ passive: false }`. Check the phone layout after any HUD or overlay change.
- `localStorage` reads and writes (around lines 517–1477) are not wrapped in try/catch. Storage can throw in private or restricted browsing, so consider guarding them if you touch persistence.
- Git: develop on the branch assigned to the session. Do not push to other branches without explicit permission.

## Known gaps

- No tests, linting, or CI.
- `README.md` contains no real project description.
- Gameplay values are hand-tuned. Changes should be playtested, not only reasoned about.
