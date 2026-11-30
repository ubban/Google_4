# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-em-up built as a single-page HTML5 canvas game.

- `index.html` — the entire game: markup, CSS (`<style>`, ~lines 10–359), and JavaScript (`<script>`, ~lines 422–1667), all inline.
- `README.md` — minimal project readme.

There is no build step, package manager, test suite, or external dependency. Open `index.html` in a browser to play.

## Working in this repo

- **Keep it a single file.** Don't split `index.html` into separate CSS/JS files or add a bundler unless explicitly asked.
- **No dependencies.** Use vanilla JS and the Canvas 2D API. Don't add libraries or CDN links without approval.
- **Verify in a browser.** There are no automated tests. After changing gameplay, rendering, or input, load the page and play-test the affected path (start, fire, bomb, pause, game over, boss fight) rather than relying on reading the code.
- Keep changes focused; don't reformat or restructure unrelated parts of the file, since it's one large file and diffs should stay reviewable.

## Code structure (inside `index.html`)

The script runs inside a single IIFE with `'use strict'`. Major sections, in order:

1. **DOM references** — `getElementById` lookups for every HUD/overlay element.
2. **Storage keys** — `skyfighter.*` keys in `localStorage` (best score, mute, difficulty, reduced motion).
3. **Adaptive performance** — `trackPerf` moves a `quality` level (0 full / 1 medium / 2 low) based on rolling frame time.
4. **Config tables** — `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES`.
5. **Audio** — lazy `ensureAudio()` on user gesture, `beep()`, `noiseBurst()`, and the `sfx` helpers. Respect the mute setting.
6. **HUD/feedback helpers** — hearts, bombs, combo pops, stage banner, screen shake, flash.
7. **Input** — keyboard (`keys` map keyed by `e.code`), touch joystick and fire/bomb buttons, mouse aim on canvas.
8. **Game state & lifecycle** — `resetGame`, `update(dt)`, `draw()`, `loop(now)`, `loseLife`, `endGame`, `togglePause`.
9. **Weapons & bosses** — `fireWeapon`, power-up application, boss bullet patterns (`BOSS_PATTERNS`), `updateBoss`, `killBoss`.

Game logic lives in `update(dt)` and rendering in `draw()`. Keep those responsibilities separate: don't mutate game state inside draw functions.

## Controls (for reference when testing)

| Action | Keyboard | Touch |
|---|---|---|
| Move | Arrows / WASD | Left-side joystick |
| Fire | Space (hold) | Fire button |
| Bomb | X or Shift | Bomb button |
| Pause | P or Esc | Pause button |

Mouse: move the pointer over the canvas to aim/move; mousedown fires.

## Conventions

- **Coordinates:** game logic runs in a fixed base space of `BASE_W × BASE_H` (480×720); `resize()` scales the canvas to the viewport.
- **Timing:** logic is driven by `dt` from `loop(now)`; use `dt`-scaled movement rather than per-frame constants.
- **Difficulty:** tune numbers in `DIFFICULTIES` rather than hard-coding per-difficulty branches.
- **Enemies and bosses:** add new enemy kinds to `ENEMY_TYPES` and new boss visuals/patterns to `BOSSES` / `BOSS_PATTERNS`, keeping the existing shape of each entry.
- **Persistence:** only the existing `skyfighter.*` localStorage keys are used. Wrap new storage reads/writes defensively, since storage can be unavailable (e.g. private browsing).
- **Accessibility:** respect the reduced-motion setting (`body.reduced-motion`, screen shake and flashes should be suppressed or reduced when it is on). Announce important state changes through the `announce()` live region.
- **Mobile:** the layout must keep working on touch devices; test touch controls when changing HUD or overlay layout.

## Git

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-f0upw4`). Don't push to other branches without explicit permission.
- Don't open pull requests unless explicitly asked.
- Commit messages should be short, imperative summaries, with a body for non-trivial changes.
