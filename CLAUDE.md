# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser. It is a single self-contained file:

- `index.html` — all markup, CSS, and JavaScript (~1,700 lines, no build step, no dependencies).
- `README.md` — placeholder; currently only a title.

There is no package manager, test suite, linter, or bundler. Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`) to play.

## Repository layout

```
index.html   # the entire game
README.md    # minimal project readme
```

Keep the game in a single file unless the user asks for a split. Do not introduce a build system, framework, or npm dependencies without an explicit request.

## Architecture of `index.html`

Top to bottom:

1. **`<head>`** — viewport meta locked to device width (mobile-first), theme color, and an inline SVG favicon.
2. **`<style>`** — dark color scheme; HUD is a pill-style bar with heart lives and bomb icons; the overlay is a glassmorphic card; combo popups, stage banners, screen shake, and low-health vignette are CSS animations. Respect the `body.reduced-motion` class, which disables these animations.
3. **`<body>`** — `#container` wraps a single `<canvas id="gameCanvas">`, plus HUD, overlay, touch controls, and the stage banner/combo UI elements.
4. **`<script>`** — a single plain (non-module) block of JavaScript with top-level state and functions:
   - **Persistence keys** (`STORAGE_*`): `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. All reads and writes go through `localStorage`.
   - **Config tables**: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage backdrops), `ENEMY_TYPES` (with `minStage` gating), and `BOSSES` (per-stage boss designs). Tune gameplay here rather than hard-coding numbers in logic.
   - **Audio**: a small WebAudio synth (`beep`, `noiseBurst`) with an `sfx` table and stereo panning. Audio is created lazily via `ensureAudio()` on the first user gesture.
   - **HUD/UI helpers**: `renderHearts`, `renderBombs`, `flashHit`, `showComboPop`, `showStageBanner`, `screenShake`, `announce` (screen-reader live region).
   - **Input**: keyboard (`keydown`/`keyup` on `window`, using `e.code`), a virtual joystick for touch, pointer/canvas handling, and a motion-sensor option (`updateMotionBtn`).
   - **Game state**: `resetGame()` initializes everything; state is held in top-level `let` variables (`stage`, `kills`, `stageKills`, `spawnTimer`, `frame`, etc.).
   - **Simulation**: `update(dt)` advances the world each frame — player movement, firing (`fireWeapon`), enemy spawning (`spawnEnemy`, `spawnBoss`), collisions (`rectsOverlap`), power-ups (`applyPowerUp`), bombs (`useBomb`), and kill-chain scoring (`addScore`, `breakChain`).
   - **Boss patterns**: `BOSS_PATTERNS` plus `fire*` helpers (radial, aimed spread, columns, spiral, cross, homing, double ring). `updateBoss` drives them; `killBoss` advances the stage.
   - **Rendering**: `draw()` paints the parallax background, sprites (`drawPlane`, `drawBossShip`), particles, and HUD overlays on the canvas. `drawClouds` handles the scrolling cloud layers.
   - **Main loop**: `loop(now)` uses `requestAnimationFrame`, computes `dt`, and calls `update` then `draw`. `trackPerf` monitors frame timing.
   - **Lifecycle**: `loseLife`, `endGame`, `togglePause` (also bound to `P`/`Escape`), and `resize` (scales the canvas to fit the viewport, base resolution 480×720).

## Controls (for reference when editing input code)

- Move: arrow keys or `WASD`
- Fire: `Space` (hold for continuous fire)
- Smart bomb: `X` or either `Shift`
- Pause: `P` or `Escape`
- Mobile: on-screen joystick and buttons; `touch-action: none` is set deliberately, so do not remove it.

## Conventions

- **Plain JavaScript, ES2017+ syntax**, consistent with the existing file: `const`/`let`, arrow functions for callbacks, two-space indentation, single quotes in JS.
- **Keep the canvas base resolution at 480×720** (`BASE_W`, `BASE_H`) unless the user asks to change it; `resize()` handles scaling.
- **Time-based updates**: logic should use the `dt` passed to `update`, not frame counts, so gameplay is stable across refresh rates. The existing `frame` counter is only used for difficulty ramping.
- **Accessibility**: new player-facing status text should go through `announce()`. New animations must be disabled or simplified under `body.reduced-motion`.
- **Persistence**: any new saved setting should get a `skyfighter.*` key and be read defensively (fall back to a default when `localStorage` is missing or the value is unparseable).
- **Audio** only starts after a user gesture; do not call `AudioContext` construction at load time.
- Prefer adding entries to the config tables (`ENEMY_TYPES`, `BOSSES`, `THEMES`, `DIFFICULTIES`) over new special-case branches.

## Testing and verification

There is no automated test setup. To verify a change:

1. Open `index.html` in a desktop browser and play through at least one stage and a boss fight.
2. Check the mobile layout (browser device emulation) for HUD overlap and joystick behavior.
3. Toggle mute, pause, difficulty, and reduced-motion, then reload to confirm they persist.
4. Check the browser console for errors.

If you add a test harness, keep it outside `index.html` unless the user wants it inline.

## Git

- Development branch for automated work: `claude/gifted-tesla-679rcv`. Push there; do not push to other branches without permission.
- Do not open a pull request unless the user explicitly asks for one.
- Commit messages: short imperative subject line, followed by a body that explains the why when it isn't obvious.
