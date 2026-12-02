# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up written as a single self-contained HTML5 canvas page.

- `index.html` — the entire game: markup, CSS (inline `<style>`), and JavaScript (one IIFE in an inline `<script>`). About 1,670 lines.
- `README.md` — placeholder; currently only a title.

There is no build step, no package manager, no bundler, no test suite, and no external dependencies. Everything is inline. Don't introduce any of those unless the user asks.

## Running the game

Open `index.html` directly in a browser, or serve the folder with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

To verify a change in a real browser, use the pre-installed Playwright/Chromium (`require('playwright')`, `chromium.launch()` with no options). Do not run `playwright install`.

## Architecture of `index.html`

Read top to bottom, the file is organised as follows:

1. **`<head>` / `<style>`** — dark color scheme, pill-style HUD (`#hud`), overlay card, vignette/flash effects, touch control layout, and the `heartBeat` keyframes. Mobile-first: `touch-action: none` and `user-scalable=no` are intentional.
2. **`<body>` markup** — canvas `#gameCanvas`, HUD elements, overlay (title/start/pause/game-over), boss bar, touch controls (`#moveZone`, `#fireBtn`, `#bombBtn`), and an ARIA live region `#srLive` used by `announce()`.
3. **Tuning tables** (top of the script) — these are the main knobs for balance:
   - `DIFFICULTIES` — spawn rates, enemy shoot chance, starting lives/bombs, boss HP multiplier per difficulty (`easy` / `normal` / `hard`).
   - `KILLS_PER_STAGE` — kills needed before a stage boss.
   - `THEMES` — sky gradients and cloud/sun colors per stage (cycled).
   - `ENEMY_TYPES` — `grunt`, `interceptor`, `tank`, with HP, speed, score and `minStage`.
   - `BOSSES` — six bosses, cycled per stage, with `hpMul` and colors.
   - `BOSS_PATTERNS` — bullet-pattern functions (radial, aimed spread, columns, spiral, cross, homing, double ring).
4. **Persistence** — `localStorage` keys are prefixed `skyfighter.`: `bestScore`, `muted`, `difficulty`, `reducedMotion`. Every read/write must stay inside a safe pattern; storage can be unavailable (private mode), so keep the defaults working if it throws. Changing a key name orphans existing player data, so don't rename them casually.
5. **Audio** — Web Audio synthesis only (`beep`, `noiseBurst`, `ensureAudio`, `panFor`). No audio files. Audio is created lazily on first user gesture (`ensureAudio()`), which browsers require.
6. **Adaptive quality** — `trackPerf()` drops or raises a `quality` level (0–2) based on a rolling frame-time average. Visual effects consult `quality`; keep new expensive effects gated by it.
7. **Game state and logic** — `resetGame()`, `update(dt)`, `fireWeapon()`, `useBomb()`, `applyPowerUp()`, `updateBoss()`, `killBoss()`, `loseLife()`, `endGame()`, `togglePause()`. Weapons are Vulcan/Laser with 3 power levels; bombs clear the screen and damage bosses; a kill-chain multiplier (`addScore`, `breakChain`) scales score.
8. **Rendering** — `draw()` and helpers (`drawPlane`, `drawBossShip`, `drawClouds`). The canvas is a fixed logical size `BASE_W × BASE_H` (480 × 720) scaled by `resize()`. Coordinates in game logic use these logical units, not CSS pixels.
9. **Input** — keyboard (`keys` map keyed by `e.code`), mouse/pointer on the canvas (`canvasPointFromEvent`), and touch (joystick, fire, bomb). Keep all three working when adding controls.
10. **Main loop** — `loop(now)` clamps `dt` to 50 ms, skips update/draw while paused or not running, and calls `requestAnimationFrame`.

### Key bindings (keep the on-screen hint in sync)

| Action | Keys / input |
| --- | --- |
| Move | Arrow keys / WASD, mouse drag, left-side joystick on touch |
| Fire | Space (hold), or click/hold on canvas, FIRE button |
| Bomb | `X` or Shift, BOMB button |
| Pause | `P` or Esc |
| Mute / reduced motion | Buttons in the HUD |

The instructions text lives in `#controlsHint` (around line 417). If you change a binding, update that text too.

## Conventions

- **Single file.** Keep the game in `index.html`. Split it into modules or add a build step only if the user asks for it.
- **No dependencies.** Do not add CDN scripts or npm packages without asking.
- **Plain ES2015+ JavaScript** inside the existing IIFE, `'use strict'`, `const`/`let`, arrow functions. Match the existing style: two-space indent, single quotes, semicolons.
- **Constants in SCREAMING_CASE** at the top of their section; tuning values belong in the tables above rather than being hard-coded in logic.
- **Accessibility is intentional.** Preserve `aria-*` attributes, the `#srLive` announcements via `announce()`, the reduced-motion toggle (`body.reduced-motion`), and the `prefers-reduced-motion` default. Respect `safe-area-inset` on mobile.
- **Don't break mobile.** Changes to HUD, overlay or touch layout must still work at phone width without horizontal scroll.

## Making changes

- Read the relevant section of `index.html` before editing; the file is large, so use targeted reads/greps (e.g. `grep -n "function update" index.html`).
- After a gameplay or rendering change, run the game in a browser and check at least: start, fire, take a hit, use a bomb, reach a boss, pause/resume, and game-over. Screenshot at `deviceScaleFactor: 2` when verifying visuals.
- Keep balance changes in the tuning tables where possible, and mention the values changed in the commit message.

## Git

- Current working branch for this session: `claude/gifted-tesla-r0azfu`. Commit and push there (`git push -u origin <branch>`); don't push to other branches without permission.
- Only create a pull request when the user explicitly asks for one.
- Commit history so far: `Initial commit`, then `Add Sky Fighter: Raiden-style vertical shoot-em-up game`.
