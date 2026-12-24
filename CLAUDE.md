# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo (`Google_4`) is a small, dependency-free static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up written as a single-page HTML5 canvas game.

Files:

- `index.html` — the entire game: inline `<style>`, markup, and one IIFE-wrapped `<script>` (~1,670 lines).
- `README.md` — stub; currently just a title line.

There is no build step, no package manager, no test suite, and no linter configuration. Do not add tooling unless the user asks for it.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- There are no automated tests. Verify changes by loading the page and playing: check the title/overlay, a full stage, the boss fight, pause (P / Esc), bomb (X / Shift), and game over.
- Check both desktop and narrow/touch layouts when touching HUD, overlay, or touch-control CSS. The canvas is sized by `resize()` against `BASE_W = 480`, `BASE_H = 720`.

## Architecture of `index.html`

Everything lives in one `(function () { 'use strict'; ... })()` closure. Nothing is exported to `window`, so do not rely on globals.

Major sections, in file order (search for the comment headers / function names):

1. **DOM references** — `const xxxEl = document.getElementById(...)` at the top of the script. Add new HUD or overlay elements here.
2. **Storage keys** — `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED`, all prefixed `skyfighter.`. Persisted via `localStorage`.
3. **Config tables**
   - `DIFFICULTIES` (`easy` / `normal` / `hard`): spawn rates, enemy speed and fire chance, starting lives and bombs, boss HP multiplier.
   - `KILLS_PER_STAGE` — kills needed to advance a stage and trigger a boss.
   - `THEMES` — per-stage sky gradient, cloud/sun colours, and name.
   - `ENEMY_TYPES` — `grunt`, `interceptor` (weaving), `tank` (multi-HP, unlocks at stage 2).
   - `BOSSES` — six bosses cycled by stage, each with colours and `hpMul`.
   - `BOSS_PATTERNS` — bullet patterns (radial, aimed spread, columns, spiral, cross, homing, double ring) used by `updateBoss`.
4. **Audio** — `ensureAudio()` lazily creates the `AudioContext`; `beep()`, `noiseBurst()`, and the `sfx` object synthesize all sound. There are no audio files.
5. **Adaptive quality** — `trackPerf()` samples frame time over 45 frames and steps `quality` (0–2) up or down to shed or add visual effects. Respect `quality` when adding particle-heavy effects.
6. **Input** — keyboard (`keys[e.code]`), mouse on the canvas (`canvasPointFromEvent`), and touch (a virtual joystick in `moveZone`, plus `fireBtn` and `bombBtn`).
7. **Game state and loop** — `resetGame()`, `update(dt)`, `draw()`, `loop(now)`. `dt` is clamped to 50 ms. `loop` only calls `update` and `draw` when `running && !paused`.
8. **Scoring and progression** — `addScore`, kill-chain multiplier (`breakChain`), `applyPowerUp`, `loseLife`, `endGame`, `killBoss`.

### Controls (keep docs in sync if these change)

- Move: arrows or WASD; drag with mouse/touch joystick.
- Fire: Space (held) or the fire button.
- Bomb: X or Shift, or the bomb button.
- Pause: P or Escape.
- Difficulty, mute, and reduced-motion toggles are in the overlay/HUD.

## Conventions

- **Single file.** Keep HTML, CSS, and JS in `index.html` unless the user asks for a split. If you split it, update this file and the README.
- **No dependencies.** Use vanilla JS and Canvas 2D. No frameworks, CDNs, or npm packages without explicit approval.
- **Style.** Match the existing code: 2-space indentation, single quotes in JS, `const` by default, arrow functions for callbacks, and `function` declarations for game logic. Keep the section comment headers (`// ---------- Name ----------`).
- **Game-state changes.** Update `resetGame()` when you add mutable state so restarts stay clean. Persist anything that should survive a reload through the `skyfighter.*` `localStorage` keys.
- **Balance numbers live in the config tables**, not scattered through logic. Add tunable values there.
- **Accessibility.** Respect `reducedMotion` for shakes, flashes, and pulses. Announce important state changes through `announce()` (it writes to the `srLive` region).
- **Mobile.** Keep `touch-action: none` on game elements and make sure new controls work with touch as well as keyboard and mouse.

## Git and workflow

- Develop on the branch assigned to the session (currently `claude/gifted-tesla-4d9aqi`). Do not push to other branches without explicit permission.
- Commit messages in this repo are descriptive, with a summary line followed by bullet-point detail (see `git log`).
- Do not open a pull request unless the user explicitly asks for one.
- Do not commit secrets or local settings files.

## Known gaps

- No tests, linting, or CI.
- `README.md` is a placeholder; it does not describe the game or how to run it.
