# CLAUDE.md

Guidance for Claude Code working in this repository.

## What this repo is

A small static web project: **Sky Fighter**, a Raiden-style vertical shoot-'em-up rendered on a 2D `<canvas>`.

- `index.html` — the entire game: inline CSS, markup, and one inline `<script>` IIFE (~1,670 lines).
- `README.md` — placeholder title only.

There is no package manager, build step, bundler, test suite, linter, or server code. Do not add tooling unless asked.

## Running it

Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`). No install step is needed.

## Code layout inside `index.html`

The script is one closure (`(function () { 'use strict'; ... })();`). Roughly in order:

1. **DOM references** — `getElementById` lookups at the top.
2. **Storage keys** — `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`.
3. **Adaptive quality** — `trackPerf` samples frame times and steps a `quality` level (0–2) when the average frame time drifts.
4. **Config tables** — `DIFFICULTIES` (spawn rate, enemy speed/fire chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky/cloud palettes), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six named bosses), `BOSS_PATTERNS` (bullet patterns).
5. **Audio** — Web Audio helpers (`ensureAudio`, `beep`, `noiseBurst`) with per-event sound effects. Audio is created lazily on first user gesture.
6. **Rendering helpers** — `drawPlane`, `drawBossShip`, `drawClouds`, HUD helpers (`renderHearts`, `renderBombs`, banners, screen shake, flashes).
7. **Input** — keyboard, mouse/pointer on the canvas, and touch joystick + fire/bomb buttons.
8. **Game logic** — `resetGame`, `update(dt)`, spawning, collision (`rectsOverlap`), scoring/combo (`addScore`, `breakChain`), `useBomb`, `fireWeapon`, `applyPowerUp`, `updateBoss`, `killBoss`, `loseLife`, `endGame`, `togglePause`.
9. **Render** — `draw()` and `loop(now)`, driven by `requestAnimationFrame` with `dt` capped at 50 ms.

Game state is plain module-level `let` variables inside the closure. Nothing is exported.

## Controls

- **Move:** arrow keys / WASD via `keys[e.code]`, mouse position over the canvas (mouse steers), or touch joystick (drag left side).
- **Fire:** hold `Space`, press and hold the mouse on the canvas, or hold the FIRE button on touch.
- **Bomb:** `X` or either Shift key, or the bomb button on touch.
- **Pause:** `P` or `Escape`.
- Space is `preventDefault`-ed so it does not scroll the page.

## Persistence

Only `localStorage` is used, and only for the four `skyfighter.*` keys above. Reads are not wrapped in try/catch, so keep that in mind if you add more storage access (private-mode browsers can throw).

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Don't introduce external CDN scripts or fonts.
- Match the existing style: 2-space indent, single quotes in JS, `const` by default, small named functions, comments as `// ---------- Section ----------` dividers.
- Game-balance numbers live in the config tables near the top of the script. Prefer changing those over hard-coding new magic numbers in the update loop.
- Keep the layout working on phones: the page uses `touch-action: none`, `viewport-fit=cover`, and safe-area insets. Check touch changes at phone width.
- Preserve accessibility hooks: the `srLive` live region is used by `announce()`, and reduced-motion is honored both from the OS preference and the in-game toggle.

## Verifying changes

There are no automated tests. For any gameplay or rendering change, open the page in a browser and play a few stages (or use the browser console to set up state), watching for console errors. Check both desktop and a narrow/mobile viewport when touching layout or input.

## Git

- Develop on the branch the session specifies (currently `claude/gifted-tesla-id26sp`). Do not push to other branches without permission.
- Keep commits focused; the history so far is two commits ("Initial commit" and the game addition).
