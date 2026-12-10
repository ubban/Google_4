# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up written as a single-page HTML5 canvas game. Players fly a plane up the screen, fire weapons, drop limited smart bombs, collect power-ups, and defeat stage bosses.

There is no build system, package manager, bundler, test suite, or linter. The whole game lives in one file.

## Repository layout

| Path | Purpose |
| --- | --- |
| `index.html` | The entire game: inline `<style>`, markup/HUD/overlays, and one IIFE-wrapped `<script>` (~1,670 lines). |
| `README.md` | Minimal project title. |
| `CLAUDE.md` | This file. |

## Running the game

- Open `index.html` directly in a browser. No server or install step is needed.
- Optional check for syntax errors in the script block, if Node is available: extract the `<script>` contents and run them through `node --check`.
- Playtesting is manual. Verify gameplay changes in a browser, on desktop and at a phone-sized viewport, since the game supports touch controls.

## Architecture of `index.html`

The script is one `(function () { 'use strict'; ... })();` closure. Its major sections, in file order:

1. **DOM references**: `const` lookups for every HUD, overlay, and touch-control element. Element IDs in the markup must match these lookups.
2. **Storage keys**: `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. Changing a key orphans players' saved settings, so treat them as a stable contract.
3. **Tuning tables**:
   - `DIFFICULTIES` (`easy` / `normal` / `hard`): spawn rate, enemy speed, enemy fire chance, starting lives and bombs, boss HP multiplier.
   - `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES`.
   - `BOSS_PATTERNS`: bullet-pattern functions (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`).
4. **Audio**: a lazily created `AudioContext` (`ensureAudio`) with synthesized `beep` and `noiseBurst` helpers. No audio files are loaded.
5. **Input**: keyboard state map plus pointer, mouse, and touch handlers. Touch uses a virtual joystick (`joystickStart` / `joystickMove` / `joystickEnd`) and on-screen FIRE and BOMB buttons.
6. **Game state and logic**: `resetGame`, `update(dt)` (the main simulation step), `fireWeapon`, `useBomb`, `applyPowerUp`, `updateBoss`, `killBoss`, `loseLife`, `endGame`, `togglePause`.
7. **Rendering**: `draw()` and helpers `drawPlane`, `drawBossShip`, `drawClouds`, plus HUD helpers such as `renderHearts`, `renderBombs`, and `showStageBanner`.
8. **Main loop**: `loop(now)` uses `requestAnimationFrame`, clamps `dt` to 50 ms, and calls `update` then `draw` only when running and not paused.

Key controls (also shown in `#controlsHint`): mouse or arrows/WASD to move, click or Space to fire, X or Shift to bomb, P or Esc to pause.

## Conventions

- **Keep it a single file** unless the user asks for a split. Do not add a build step or external dependencies without a clear reason.
- **Match the existing style**: 2-space indentation, single quotes in JS, `const` by default, arrow functions for callbacks, and the existing section comment banners (`// ---------- Name ----------`).
- **Keep the logic deterministic per frame.** Game updates are driven by `dt`. Use `dt`-scaled movement rather than per-frame constants, so the game runs the same at different frame rates.
- **Respect the reduced-motion setting.** Screen shake, flashes, and similar effects should check `reducedMotion` before running.
- **Keep the game accessible.** Preserve the `aria-live` announcer (`announce` / `srLive`) and the keyboard and touch paths when changing input code.
- **Guard the browser APIs.** `localStorage` access and `AudioContext` creation can fail or be blocked, so keep them inside the existing patterns or wrap them in `try/catch`.
- **Stay within the existing mobile constraints.** The canvas is resized by `resize()` against `BASE_W = 480` and `BASE_H = 720`. Respect `safe-area-inset` values and `touch-action: none`.

## Making changes

1. Read the relevant section of `index.html` before editing. Most changes touch only one of the sections above.
2. For balance changes, edit the tuning tables rather than hard-coding numbers in the logic.
3. After editing, check that the script still parses and play through at least one stage and one boss on the affected difficulty.
4. Do not change storage key names without a migration plan.

## Git workflow

- Default branch: `main` (the remote is `origin`, `https://github.com/ubban/Google_4`).
- Development branch for automated sessions: `claude/gifted-tesla-0bt5tx`. Commit and push there with `git push -u origin claude/gifted-tesla-0bt5tx`.
- Do not create pull requests unless the user explicitly asks for one.
- Do not force-push. If a push is rejected, fetch and merge the remote branch before pushing again.

## Out of scope

- Do not add analytics, tracking, or network calls to the game.
- Do not commit secrets, credentials, or personal data.
