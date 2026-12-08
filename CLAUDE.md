# CLAUDE.md

Guidance for working in this repository.

## What this is

**Sky Fighter** is a Raiden-style vertical shoot-'em-up that runs in the browser. The whole game is a single self-contained file, `index.html`, with inline CSS and an inline `<script>` that draws everything on a `<canvas>`. `README.md` is a placeholder.

There is no build step, no package manager, no framework, and no external dependencies. Nothing is loaded from a CDN.

## Repository layout

- `index.html` — the entire game: markup (HUD, overlays, touch controls), styles, and game logic (~1,670 lines).
- `README.md` — placeholder, currently just the project name.
- `CLAUDE.md` — this file.

## Running and testing

- Run it by opening `index.html` in a browser, or by serving the directory with any static server (for example `python3 -m http.server`).
- There is no test suite, linter, or build. Verify changes by loading the page and playing through the affected behaviour. Check the browser console for errors.
- For touch-related changes, test with a mobile viewport or device emulation as well as desktop.

## Code structure inside `index.html`

The game script is one IIFE (`(function () { 'use strict'; ... })()`). Keep new code inside it rather than adding globals.

Main sections, in rough order of appearance:

- **DOM references** — `document.getElementById(...)` lookups at the top of the script. Add new elements here.
- **Persistence keys** — `STORAGE_*` constants (`skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`). Reads and writes to `localStorage` are used for these settings only.
- **Config tables** — `THEMES` (sky palettes per stage), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (name, colours, and an `hpMul` health multiplier), and `DIFFICULTIES` (spawn timing and related tuning).
- **Audio** — `ensureAudio`, `beep`, `noiseBurst`, and the `sfx` helpers. Audio is created lazily on the first user gesture, and it respects the mute toggle.
- **HUD and effects** — `renderHearts`, `renderBombs`, `flashHit`, `showComboPop`, `showStageBanner`, `screenShake`.
- **Input** — keyboard handlers (`keydown`/`keyup`), touch joystick and fire/bomb buttons, and mouse steering on the canvas.
- **Game state and flow** — `resetGame`, `update(dt)`, `loseLife`, `endGame`, `togglePause`, and the main `loop(now)` driven by `requestAnimationFrame`.
- **Spawning and combat** — `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `applyPowerUp`, `fireWeapon`, `useBomb`, and the chain/multiplier logic (`addScore`, `breakChain`).
- **Boss attacks** — `BOSS_PATTERNS` plus the `fire*` pattern helpers (radial, aimed spread, columns, spiral, cross, homing, double ring) and `updateBoss` / `killBoss`.
- **Rendering** — `draw()` with helpers such as `drawPlane`, `drawBossShip`, and `drawClouds`. All drawing goes through the 2D context.

## Conventions

- **Frame-rate independence:** `update(dt)` takes a delta time. Scale movement, timers, and cooldowns by `dt` rather than assuming a fixed frame rate.
- **Difficulty:** read tuning values from the `DIFFICULTIES[difficulty]` object, not from hard-coded numbers, so all three levels stay consistent.
- **Accessibility:** respect the reduced-motion setting (`reducedMotion` / `body.reduced-motion`) for screen shake, flashes, and other large motion. Announce important state changes through the `announce()` live region.
- **Input parity:** every action should work with keyboard, mouse, and touch. The control hint text at `#controlsHint` documents the current bindings. Update it if you change a binding.
- **Mobile-first layout:** the page disables zoom and uses `touch-action: none`. Keep the HUD and touch controls usable at phone widths, and keep safe-area insets in mind.
- **Persistence:** store only the small per-player settings and the best score in `localStorage`. Wrap storage access in a way that still works when storage is unavailable.
- **Styling:** keep styles in the existing `<style>` block and keep the current dark colour scheme.

## Working on this repo

- Keep changes small and targeted. The game is a single file, so review diffs carefully and avoid unrelated reformatting.
- Do not add a build system, frameworks, or external script/style dependencies unless the user asks for them.
- Branch and commit as normal. Development for this repository happens on `claude/gifted-tesla-pvfkik`.
