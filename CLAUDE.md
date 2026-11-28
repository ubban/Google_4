# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a single-file, Raiden-style vertical shoot-'em-up built as an HTML5 canvas app.

- `index.html` — the entire game: markup, CSS (`<style>`, ~lines 10–360), and JavaScript (`<script>`, ~line 422 onward). There is no build step, no bundler, and no external dependencies.
- `README.md` — placeholder; contains only a title and a timestamp line.

There is no package manager, test suite, or linter configured. Do not add one unless asked.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000/
```

## Code structure (`index.html`)

The game logic lives in a single IIFE (`(function () { 'use strict'; ... })();`). Key sections, in file order:

- **DOM references** — cached `getElementById` lookups at the top of the IIFE.
- **Persistence keys** — `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED`, all prefixed `skyfighter.`.
- **Adaptive performance** — `trackPerf()` lowers a `quality` level (0–2) when frame time is poor and raises it again when there is headroom.
- **Config tables** — `DIFFICULTIES` (spawn rates, enemy speed/fire chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky/cloud/sun palettes), `ENEMY_TYPES`, `BOSSES`.
- **Audio** — `ensureAudio()`, `beep()`, `noiseBurst()`, with `EXPLODE_SFX` mapping enemy types to sound effects. Audio is created lazily on first user gesture.
- **HUD helpers** — `renderHearts`, `renderBombs`, `showComboPop`, `showStageBanner`, `screenShake`, `flashHit`, `flashBomb`.
- **Input** — keyboard handler (`keys[e.code]`), touch joystick and buttons (shown only on touch devices via `isTouchDevice`), and mouse/pointer handling on the canvas.
- **Game state** — `resetGame()` initializes everything; `update(dt)` advances simulation; `draw()` renders.
- **Weapons and bombs** — `fireWeapon()`, `useBomb()`, `applyPowerUp()`.
- **Bosses** — `spawnBoss()`, `BOSS_PATTERNS` (bullet-pattern functions such as `fireRadial`, `fireSpiralBurst`, `fireHomingSeeded`), `updateBoss()`, `killBoss()`.
- **Lifecycle** — `loseLife()`, `endGame()`, `togglePause()`.
- **Main loop** — `loop(now)` clamps `dt` to 50 ms, then calls `update` and `draw` while running and not paused. `startBtn` starts a run.

### Controls

- Move: arrow keys or WASD (`keys[]`), or the on-screen joystick on touch devices.
- Fire: hold `Space`, or hold the on-screen fire button / mouse button. Firing logic is in `fireWeapon()`.
- Bomb: `X` or either `Shift` key, or the bomb button.
- Pause: `P` or `Escape`.

## Conventions

- **Single file.** Keep the game in `index.html`. Do not split out CSS or JS files, add a build step, or introduce frameworks unless the user asks for it.
- **No dependencies.** Use vanilla JavaScript and the Canvas 2D API. Do not load CDN libraries.
- **Config over constants in logic.** Tunable numbers (difficulty, enemy stats, boss HP multipliers, palettes) belong in the existing config tables near the top of the script, not hard-coded inside update/draw functions.
- **Match the existing style:** 2-space indentation, single quotes in JS, `const`/`let` (no `var`), arrow functions for callbacks, and the `// ---------- Section ----------` comment banners.
- **Persistence:** store values under the `skyfighter.` prefix in `localStorage`, and wrap new reads and writes in the same pattern as existing code. Note that `localStorage` can throw in some privacy modes; if you add new reads, consider guarding them.
- **Accessibility:** respect the reduced-motion setting (`reducedMotion` / `body.reduced-motion`) for any new screen shake, flashes, or large animations. Announce important state changes through `announce()`, which feeds the `srLive` live region.
- **Mobile:** any new control must work with touch input (`touchstart`/`touchend` with `preventDefault` where needed) as well as keyboard and mouse.

## Working in this repo

- Keep changes small and focused. Because everything is in one file, avoid reformatting unrelated sections so diffs stay reviewable.
- After editing, verify the game by loading it in a browser and checking that there are no console errors (for example, with a headless Playwright run). There are no automated tests to run.
- Commit messages should be short and imperative. The existing history uses messages such as `Add Sky Fighter: ...`.
- Develop on the branch assigned for the session. Do not push to other branches without permission.
