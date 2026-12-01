# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a single-file, Raiden-style vertical shoot-'em-up that runs in the browser. There is no build step, no package manager, and no test suite.

| File | Purpose |
|------|---------|
| `index.html` | The whole game: inline CSS (`<style>`, ~lines 10–362), markup and HUD (~363–421), and one inline `<script>` (~422–1668) |
| `README.md` | Placeholder. Contains only the repo name and a timestamp. |

Open `index.html` directly in a browser to play. Nothing needs to be installed or compiled.

## Architecture of `index.html`

All game code lives in one IIFE (`(function () { 'use strict'; ... })();`). Nothing is exported to `window`.

- **Rendering:** a single `<canvas id="gameCanvas">` drawn with the 2D context. `BASE_W = 480`, `BASE_H = 720`, and `resize()` (~line 754) scales the canvas to fit the viewport.
- **Main loop:** `loop(now)` (~line 1640) runs on `requestAnimationFrame`. It clamps `dt` to 0.05s, calls `trackPerf`, then `update(dt)` and `draw()` while the game is running and not paused.
- **Adaptive quality:** `trackPerf` watches a 45-frame rolling average and steps `quality` between 0 (full), 1 (medium), and 2 (low) when frame time drifts.
- **Update and draw:** `update(dt)` (~line 1148) owns game state. `draw()` (~line 1520) renders it. `drawPlane`, `drawBossShip`, and `drawClouds` are the sprite helpers.
- **Entities:** enemies come from `ENEMY_TYPES` (grunt, interceptor, tank) and bosses from `BOSSES` (six entries, each with a name, palette, and `hpMul`). Boss attacks are data-driven through `BOSS_PATTERNS` (~line 1372), which call `fire*` helpers such as `fireRadial`, `fireAimedSpread`, and `fireSpiralBurst`.
- **Stages and themes:** `KILLS_PER_STAGE = 18` controls when a boss appears. `THEMES` (six sky palettes) rotates with the stage.
- **Difficulty:** `DIFFICULTIES` (`easy`, `normal`, `hard`) sets spawn rates, enemy speed, enemy fire chance, starting lives and bombs, and boss HP multiplier. The default is `normal`.
- **Audio:** Web Audio API only, with no audio files. `ensureAudio()` creates the context on the first user gesture. `beep()` and `noiseBurst()` synthesize every sound effect.
- **Persistence:** `localStorage` only, under keys prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Every access should stay wrapped so the game still works when storage is unavailable.
- **Input:**
  - Keyboard: arrow keys or WASD to move, Space to fire, X or Shift to use a bomb, P or Escape to pause.
  - Mouse: move over the canvas to steer (`mousemove` on `canvas`), hold the button on the canvas to fire (`mousedown` sets `firing`, cleared by window `mouseup`), and use the on-screen bomb button.
  - Touch: a virtual joystick on `moveZone`, plus `fireBtn` and `bombBtn`. Touch controls appear only on touch-capable devices.
- **Accessibility:** `announce()` writes to the `srLive` ARIA live region. `prefers-reduced-motion` is respected by default, and the user can override it. `body.reduced-motion` reduces screen shake and flashes.

## Working in this repo

- **Keep it a single file** unless the user asks for a split. Do not add a bundler, framework, or npm dependencies without asking.
- **Preserve the constants-first style.** Tuning values belong in the `DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`, and `BOSS_PATTERNS` tables, not scattered through the update loop.
- **Keep the frame loop allocation-light.** Reuse existing entity arrays and avoid creating objects inside hot per-frame code without a reason.
- **Do not break the no-dependency, offline-capable design.** The only external reference is a data-URI favicon.
- **Verify in a browser.** There are no automated tests. For changes to gameplay or rendering, load `index.html` in a browser, play a few stages, and check the console for errors. For HUD or layout changes, also check a narrow mobile viewport.
- **Check touch and keyboard together.** Any input change should work on both paths.

## Conventions

- Use `const` by default and `let` where reassignment is needed. Do not use `var`.
- Keep the existing 2-space indentation and single quotes in JavaScript.
- Use the existing `STORAGE_*` constants for any new persisted value, with the `skyfighter.` prefix.
- New sound effects should be built from `beep` or `noiseBurst`, not from audio files.

## Git

- Default development branch for this session: `claude/gifted-tesla-d7vke1`.
- Write commit messages that describe the gameplay or code change, not the file edited.
- Do not open pull requests unless explicitly asked.
