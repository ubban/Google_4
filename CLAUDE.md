# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up implemented as a single-page HTML5 canvas game.

Files:

- `index.html` — the entire game: inline `<style>`, markup, and one inline `<script>` IIFE (~1,500 lines). No build step, no bundler, no external dependencies.
- `README.md` — placeholder (title only).
- `.git/` — the repository. Feature branch for this work: `claude/gifted-tesla-9fhnuk`.

There is no package manager, test suite, linter, or CI configuration in the repo.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, e.g.:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000/index.html
```

Verify changes by playing them in a browser (desktop and a narrow mobile viewport), since there are no automated tests.

## Code layout inside `index.html`

- **Markup**: `#container` holds `<canvas id="gameCanvas">`, the HUD (`#hud` with score, best, multiplier, weapon, hearts, bombs), `#overlay` (title/game-over card with difficulty buttons and `#startBtn`), `#stageBanner`, `#comboPop`, `#bossBarWrap`, `#vignette`, `#flash`, and `#touchControls` (joystick zone, FIRE, BOMB).
- **Styles**: one `<style>` block. Colors and layout are inline; keep new styles there too.
- **Script**: a single `(function () { 'use strict'; ... })()` IIFE. Nothing is exported to `window`; keep it that way unless a global is needed.
  - Persistence keys: `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion` (all via `localStorage`).
  - `DIFFICULTIES` table (`easy` / `normal` / `hard`): spawn timing, enemy speed, enemy fire chance, lives, starting bombs, boss HP multiplier.
  - `KILLS_PER_STAGE = 18` — kills needed before a stage boss spawns.
  - `THEMES`, `ENEMY_TYPES` (gated by `minStage`), `BOSSES` (name, HP multiplier, attack design), `BOSS_PATTERNS` (bullet patterns: radial, aimed fan, columns, spiral, cross, homing, double ring).
  - Audio is synthesized with the Web Audio API (`beep`, `noiseBurst`, `sfx` table); `ensureAudio()` must run from a user gesture before sound plays.
  - Fixed logical resolution `BASE_W = 480`, `BASE_H = 720`, scaled by `resize()`.
  - Game loop: `update(dt)` for simulation and draw functions (`drawPlane`, `drawBossShip`, etc.) for rendering.

## Controls (for reference when changing input code)

- Keyboard: Arrows / WASD move, Space fires, X or Shift drops a bomb, P or Esc pauses.
- Mouse: move to steer, click to fire (`canvas` mousemove / mousedown).
- Touch: left joystick zone to fly, FIRE and BOMB buttons. Touch handlers use `{ passive: false }` where they call `preventDefault`.

## Accessibility and preferences

- `#srLive` is an ARIA live region; game events are announced through `announce()`. Keep announcements for significant state changes (stage start, boss defeat, game over).
- A reduced-motion toggle (`body.reduced-motion`) disables screen shake, hit flashes, and pulses. New visual effects that shake, flash, or pulse must respect it.
- Mute and reduced-motion states persist across sessions.

## Conventions

- Keep the project a single self-contained HTML file unless the user asks for a restructure. Do not add a build system or dependencies without a request.
- Use `const`/`let`, the existing 2-space indentation, and single quotes in the script.
- Gameplay tuning lives in the constants and tables near the top of the script (`DIFFICULTIES`, `KILLS_PER_STAGE`, `ENEMY_TYPES`, `BOSSES`, boss HP formula `70 + stage * 35`). Prefer changing those over hard-coding numbers in logic.
- Mobile-first: the viewport is locked (`user-scalable=no`) and `touch-action: none` is set. Check layout at phone width after HUD or overlay changes.
- Keep text in the UI and in the `<meta>` description consistent with the game name, "Sky Fighter".

## Git workflow

- Develop on `claude/gifted-tesla-9fhnuk`; push with `git push -u origin claude/gifted-tesla-9fhnuk`.
- Do not open pull requests unless explicitly asked.
- Commit messages in this repo are descriptive, with a short summary line followed by bulleted detail (see `c4dc8f6`).
