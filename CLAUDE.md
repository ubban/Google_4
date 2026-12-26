# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up written as a single-file HTML5 canvas game.

| File | Purpose |
| --- | --- |
| `index.html` | The whole game: markup, CSS (`<style>`), and JavaScript (one IIFE in `<script>`). |
| `README.md` | Placeholder README (title only). |
| `CLAUDE.md` | This file. |

There is no build step, no bundler, no package manager, no test suite, and no linter configuration. Do not introduce one unless the user asks for it.

## Running it

Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000/
```

Nothing needs to be installed.

## Code layout inside `index.html`

- **Markup (`<body>`)**: `#gameCanvas` (the 480×720 logical play field), the HUD (score, best, multiplier, weapon, hearts, bombs, boss bar), the start/pause overlay (`#overlay`), touch controls (`#touchControls`: joystick, FIRE, BOMB), and a screen-reader live region (`#srLive`).
- **Styles (`<style>`)**: HUD pills, glassmorphic overlay card, touch controls, and the vignette/flash effects.
- **Script (`<script>`)**: a single `(function () { 'use strict'; ... })()` closure. Everything is private to it; there are no globals to rely on.

Within the script, the major sections are, in order:

1. **DOM references and constants** — element lookups, `STORAGE_*` keys, `DIFFICULTIES`, `THEMES` (six background palettes cycled per stage), `ENEMY_TYPES`, `BOSSES`, `KILLS_PER_STAGE`.
2. **Settings and persistence** — best score, mute, difficulty, and reduced motion are saved to `localStorage` under the `skyfighter.*` keys.
3. **Adaptive quality** — `trackPerf` samples frame times and steps a `quality` level (full / medium / low) to keep frame rate up.
4. **Audio** — a Web Audio synth (`ensureAudio`, `beep`, `noiseBurst`, and the `sfx` table). No audio files are loaded.
5. **HUD and effects** — `renderHearts`, `renderBombs`, combo pops, stage banners, screen shake, flashes.
6. **Input** — keyboard (`keys`), touch joystick and buttons, and mouse steering/firing on the canvas. Input is normalized to the logical 480×720 space via `resize()`.
7. **Game state and loop** — `resetGame`, `update(dt)`, `draw()`, and `loop(now)` driven by `requestAnimationFrame`. Game logic lives in `update`; rendering lives in `draw` and its helpers (`drawPlane`, `drawBossShip`, `drawClouds`).
8. **Weapons, power-ups, and bombs** — `fireWeapon`, `applyPowerUp`, `useBomb`, and the Vulcan/Laser weapon levels.
9. **Bosses** — `spawnBoss`, `updateBoss`, `killBoss`, and the attack pattern library `BOSS_PATTERNS` (radial, spread, columns, spiral, cross, homing, double ring).
10. **Flow** — `loseLife`, `endGame`, `togglePause`, and the start button handler.

## Controls (as implemented)

- Keyboard: Arrows / WASD move, Space fires, X or Shift drops a bomb, P or Esc pauses.
- Mouse: move to steer, click to fire.
- Touch: drag on the left to fly, tap FIRE, tap BOMB.

## Conventions

- **Keep it one file.** The project is intentionally a single self-contained `index.html`. Put new markup, CSS, and JS in that file unless the user asks for a split.
- **Stay inside the IIFE.** Do not add top-level globals. Expose nothing new on `window` unless there is a clear need.
- **Use the existing constants.** Tune difficulty through `DIFFICULTIES`, enemies through `ENEMY_TYPES`, and bosses through `BOSSES` / `BOSS_PATTERNS`, rather than hard-coding numbers in the update loop.
- **Keep the logical resolution.** Game coordinates are 480×720. Scale through `resize()`; do not hard-code CSS pixel sizes for gameplay.
- **Respect reduced motion and mute.** New visual effects should honor `reducedMotion` (skip or tone down screen shake, flashes, and similar), and new sounds should go through the `muted` check.
- **Persist settings through the `skyfighter.*` keys** so existing saved data keeps working. Add a new key rather than repurposing an old one.
- **Keep accessibility hooks working.** Announce important state changes through `announce()` (the `#srLive` region), and keep the overlay and buttons keyboard-reachable.
- **Preserve the performance safeguards.** Avoid per-frame allocations in hot paths where practical, and keep new effects compatible with the adaptive `quality` level.

## Verifying changes

There is no automated test suite. To check a change:

1. Load `index.html` in a browser (or serve it locally) and make sure the console shows no errors.
2. Start a game, then exercise the area you changed: movement, firing, a bomb, a power-up, pause/resume, a stage transition, a boss fight, and game over.
3. Check the touch layout at a phone-sized viewport if you touched layout, controls, or CSS.
4. For a quick syntax check of the inline script, extract it and run `node --check` on the extracted file.

If you cannot run the game in the current environment, say so explicitly in your reply rather than claiming it was verified.

## Git and PRs

- Develop on the branch assigned for the session. Do not push to other branches without permission.
- Do not open a pull request unless the user asks for one.
- Commit messages should describe the change in plain terms; keep the body focused on what changed and why.
