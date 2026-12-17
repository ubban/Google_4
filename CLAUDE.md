# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser. The entire game is one self-contained file: `index.html` (HTML, CSS, and JavaScript, about 1,670 lines). `README.md` is a placeholder.

- No build step, package manager, bundler, or framework.
- No external scripts, stylesheets, fonts, or images are loaded. Keep it that way unless the user asks for a dependency.
- No test suite or linter is configured.

To run it, open `index.html` in a browser, or serve the directory with any static file server.

## File layout (`index.html`)

- **`<head>`**: viewport meta (locked scaling, `viewport-fit=cover` for mobile notches), theme color, and title.
- **`<style>`** (lines 10–359): all CSS, including the HUD, overlays, touch controls, and the `.reduced-motion` class.
- **`<body>`** (approx. lines 362–421): the HUD and overlay markup, the `<canvas id="gameCanvas">`, and touch controls (`#touchControls`, `#moveZone`, `#fireBtn`, `#bombBtn`).
- **`<script>`** (approx. lines 422–1667): one IIFE wrapping all game logic. Nothing is exposed on `window`.

Main sections of the script, in order:

| Area | Key identifiers |
|---|---|
| DOM refs and storage keys | `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED` (`skyfighter.*` in localStorage) |
| Adaptive quality | `trackPerf`, `quality` (0 full, 1 medium, 2 low), based on a 45-frame rolling average |
| Tuning data | `DIFFICULTIES`, `KILLS_PER_STAGE` (18), `THEMES` (six stage palettes), `ENEMY_TYPES`, `BOSSES` (six bosses) |
| Audio | `ensureAudio`, `beep`, `noiseBurst`, `sfx`, `EXPLODE_SFX` (Web Audio, created lazily on first user gesture) |
| Input | keyboard `keys`, touch joystick (`joystickStart/Move/End`), mouse on canvas |
| Game state | `resetGame`, `update(dt)`, `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `applyPowerUp`, `fireWeapon`, `useBomb`, `loseLife`, `endGame`, `togglePause` |
| Combo and score | `addScore`, `breakChain` |
| Bosses | `BOSS_PATTERNS` (bullet-pattern functions such as `fireRadial`, `fireSpiralBurst`, `fireHomingSeeded`), `updateBoss`, `killBoss` |
| Rendering | `draw`, `drawPlane`, `drawBossShip`, `drawClouds`, `screenShake`, HUD helpers (`renderHearts`, `renderBombs`, `showComboPop`, `showStageBanner`) |
| Main loop | `loop(now)`: `dt` is clamped to 50 ms; `update` and `draw` run only while `running && !paused` |

Canvas logical size is `BASE_W × BASE_H = 480 × 720`. `resize()` scales it to fit the window.

## Conventions

- Keep the single-file structure. Put new CSS in `<style>`, new markup in `<body>`, and new logic inside the existing IIFE.
- Use `const` and `let`. The file runs in strict mode.
- Tuning values (difficulty, enemy stats, boss HP multipliers, spawn rates, themes) belong in the data tables at the top of the script, not inline in logic.
- Persist player settings only through the `skyfighter.*` localStorage keys. Read and write them through the existing constants.
- Respect reduced motion. Check the `reducedMotion` flag before adding screen shake, flashes, or other motion effects, and keep the `.reduced-motion` class in sync.
- Keep accessibility hooks working: announcements go through `announce()` into the `#srLive` live region, and controls need labels.
- Keep the layout working on phones. Touch controls must stay usable at narrow widths, and the page must not scroll horizontally.
- Audio must start only after a user gesture (call `ensureAudio()` from input handlers).

## Working in this repo

- Verify changes by opening the game in a browser and playing, not only by reading the code. Check the start, pause, and game-over flows, weapon and bomb use, boss fights, and the touch controls if you changed input.
- Keep diffs focused. Don't reformat or reorganize unrelated parts of `index.html`.
- Branch and push policy follows the session instructions. Don't open pull requests unless the user asks.
