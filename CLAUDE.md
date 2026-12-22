# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, dependency-free web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs as a single HTML5 canvas page.

## Repository layout

| Path        | Purpose                                                                 |
|-------------|-------------------------------------------------------------------------|
| `index.html`| The entire game: markup, CSS (`<style>`), and JavaScript (`<script>`).  |
| `README.md` | Minimal project readme.                                                 |
| `CLAUDE.md` | This file.                                                              |

There is no build step, no package manager (`package.json` is absent), no bundler, and no test suite committed to the repo.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000/index.html
```

## Architecture of `index.html`

Everything lives in one file, in this order:

1. **`<head>`**: viewport meta (no zoom, `viewport-fit=cover` for notched devices), theme color, and an inline SVG favicon as a data URI.
2. **`<style>`**: dark color scheme, a fixed full-screen `#container`, the `#gameCanvas` element, and the HUD (`#hud`, `.stat` pills, hearts, bombs), overlays, touch controls, and keyframe animations. Animations are gated by the `.reduced-motion` body class.
3. **`<body>` markup**: the canvas, the HUD, the start/pause/game-over overlay (`#overlay`), the top bar (mute / motion / pause buttons), touch controls (joystick `#moveZone`, `#fireBtn`, `#bombBtn`), boss health bar, and an `aria-live` region (`#srLive`) for screen-reader announcements.
4. **`<script>`**: one IIFE (`'use strict'`) containing all game logic. Key sections, in source order:
   - **DOM references and constants**: element lookups, `STORAGE_*` localStorage keys.
   - **Adaptive performance** (`trackPerf`): a rolling 45-frame average steps `quality` between 0 (full), 1 (medium), and 2 (low). Lower quality trims particles and disables shadow-blur glow.
   - **Tuning tables**: `DIFFICULTIES` (spawn rates, enemy speed and fire chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (background palettes per stage), `ENEMY_TYPES` (grunt, interceptor, tank), and `BOSSES` (Vanguard, Behemoth, Specter, Dreadnought, Wraith, Titan; cycled by stage).
   - **Audio** (`ensureAudio`, `beep`, `noiseBurst`, `sfx.*`): a Web Audio synth with a master gain into a dynamics compressor. Sounds are short layered sequences with optional stereo panning (`panFor`). Audio is created lazily on the first user gesture via `ensureAudio()`.
   - **Input**: keyboard (`keys[e.code]`), touch joystick, fire and bomb buttons, and mouse steering on the canvas. Keyboard and touch take priority over mouse steering when they have active input.
   - **Game state and update**: `resetGame`, `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `fireWeapon`, `useBomb`, `update(dt)`, `applyPowerUp`, `updateBoss`, `killBoss`, `loseLife`, `endGame`, `togglePause`.
   - **Boss attack patterns**: `BOSS_PATTERNS` and its helpers (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`). Each boss design has a telegraph flash before its attacks fire.
   - **Rendering**: `draw()`, `drawPlane`, `drawBossShip`, `drawClouds`. Driven by `loop(now)` via `requestAnimationFrame`.
   - **Start**: the start button calls `ensureAudio()`, then `resetGame()`.

### Persisted state

Stored in `localStorage` under the `skyfighter.*` prefix:

| Key                       | Value                                             |
|---------------------------|---------------------------------------------------|
| `skyfighter.bestScore`    | Highest score (number)                            |
| `skyfighter.muted`        | `'1'` when muted                                  |
| `skyfighter.difficulty`   | `'easy'`, `'normal'`, or `'hard'`                 |
| `skyfighter.reducedMotion`| `'1'` or `'0'`; defaults to the OS `prefers-reduced-motion` setting when unset |

Reads are not wrapped in try/catch, so keep that in mind if you add storage access to code paths that may run in restricted browser contexts.

## Conventions

- **Single file, no dependencies.** Keep the game in `index.html` unless the user asks for a restructure. Do not add a framework, bundler, or CDN script without an explicit request.
- **Keep everything inside the IIFE.** Do not leak globals. Only the markup needs IDs; scripts reference them through `document.getElementById`.
- **Tuning lives in the constant tables.** Prefer adjusting `DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`, and `KILLS_PER_STAGE` over hard-coding numbers in logic.
- **Game coordinates use a fixed base size.** `BASE_W = 480`, `BASE_H = 720`. `resize()` scales the canvas to the viewport, so write game logic in base-size coordinates.
- **Respect reduced motion and performance tiers.** New visual effects should check `reducedMotion` (screen shake, flashes, pulses) and `quality` (particle counts, `shadowBlur`).
- **Accessibility.** Announce significant game events (life lost, boss defeated, game over) through `announce()` so they reach `#srLive`. Keep touch targets usable on phones.
- **Mobile first.** The layout must work at phone width with no horizontal scroll. Test touch input, not just the keyboard.
- **Match existing style.** Two-space indentation, `const`/`let`, arrow functions for callbacks, and short comment banners (`// ---------- Section ----------`) to delimit sections.

## Making changes

1. Read the relevant section of `index.html` before editing. The file is large (~1,700 lines), so search for the section name first.
2. Keep changes minimal and local to the feature. Avoid reformatting unrelated code.
3. Verify by running the game in a browser. There is no automated test suite. If you have a headless browser available, start the game, click **Start**, exercise the changed feature, and check the console for errors. Check at least:
   - Desktop (keyboard and mouse) and a touch or narrow viewport.
   - All three difficulty settings if the change touches gameplay balance.
   - Mute and reduced-motion toggles if the change touches audio or visuals.
   - Pause and game-over flow if the change touches state transitions.
4. Do not commit changes unless asked. When you do commit, use a clear, present-tense summary line describing the gameplay or UI change.

## Known constraints

- The project is browser-only. There is no server-side code and no build output to ship.
- Audio requires a user gesture before it can start; keep `ensureAudio()` on input handlers.
- The HUD uses `pointer-events: none`; interactive controls must live outside it or explicitly re-enable pointer events.
