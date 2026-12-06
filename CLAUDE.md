# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, dependency-free static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up implemented as a single self-contained HTML5 canvas page.

| Path | Purpose |
| --- | --- |
| `index.html` | The entire game: markup, CSS (`<style>`, lines 10–359), canvas/HUD/overlay markup (~363–421), and all JavaScript (`<script>`, starts ~line 422). |
| `README.md` | Minimal project README. |

There is no build step, package manager, test suite, or linter configured.

## Running and testing

- Open `index.html` directly in a browser, or serve the folder with any static server (for example `python3 -m http.server`). No install is needed.
- There are no automated tests. Verify gameplay changes by playing the game in a browser, and check both desktop (keyboard/mouse) and mobile-sized (touch) layouts.
- Keep the page working as a single file. Do not introduce a bundler, framework, or external CDN dependency unless the user asks for it.

## Architecture of `index.html`

The game lives in one IIFE inside the `<script>` tag. Key pieces, in roughly the order they appear:

- **Constants**: `STORAGE_*` localStorage keys (`skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`), the `DIFFICULTIES` table (spawn rates, enemy speed, shoot chance, lives, bombs, boss HP multiplier), and `KILLS_PER_STAGE` (18).
- **Persistence**: best score, mute, difficulty, and reduced-motion preference are stored in `localStorage`. Reads and writes are direct calls, so keep any new storage access defensive (private-mode browsers can throw).
- **Audio**: Web Audio API synthesis (`beep`, `noiseBurst`); audio is initialized lazily via `ensureAudio()` on the first user gesture.
- **HUD / UI helpers**: `renderHearts`, `renderBombs`, `showComboPop`, `showStageBanner`, `screenShake`, `flashHit`, `flashBomb`, plus an `announce()` live region for accessibility.
- **Input**: keyboard (Arrow keys or WASD to move, Space to fire, X or Shift to bomb, P or Escape to pause), mouse on the canvas, and touch joystick plus fire/bomb buttons. Mobile controls must keep working alongside the keyboard handlers.
- **Game state and loop**: `resetGame()` initializes state; `update(dt)` advances the simulation; drawing helpers (`drawPlane`, `drawBossShip`) render sprites; a single `requestAnimationFrame` loop drives both. `trackPerf` monitors frame timing.
- **Gameplay systems**: `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `fireWeapon` (Vulcan/Laser with 3 power levels), `useBomb` (clears the screen and damages bosses), a kill-chain score multiplier (`addScore`, `breakChain`), and `applyPowerUp`.

## Conventions

- **Single file.** New game code goes in `index.html`, inside the existing IIFE and its section structure. Do not split out modules unless asked.
- **No new dependencies.** Use vanilla JS, CSS, and the canvas API. Fonts and icons should be system fonts or inline SVG, as currently done.
- **Match the existing style.** Two-space indentation, `const`/`let`, arrow functions for callbacks, and named helper functions inside the IIFE.
- **Preserve accessibility hooks.** Keep the `announce()` live region, respect `reducedMotion` for screen shake and flashes, and keep `user-select`/`touch-action` settings that prevent accidental scrolling during play.
- **Keep changes focused.** Don't reformat unrelated CSS or JS while making a targeted change.
- **Difficulty tuning.** Change balance by editing the `DIFFICULTIES` table rather than hard-coding numbers in systems.

## Git workflow

- Develop on the branch specified by the session (currently `claude/gifted-tesla-hksk5j`). Push with `git push -u origin <branch>`.
- Do not open a pull request unless the user explicitly asks for one.
- Commit only when asked, and never commit secrets or local config files.
