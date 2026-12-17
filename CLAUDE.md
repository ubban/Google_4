# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up written as a single-page HTML5 canvas app.

| File | Purpose |
| --- | --- |
| `index.html` | The entire game: markup, CSS (inline `<style>`), and JavaScript (inline `<script>`, one IIFE). About 1,700 lines. |
| `README.md` | Placeholder. It only contains the project name. |

There is no build step, no package manager, no bundler, no test suite, and no linter configuration. Nothing needs to be installed.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- Verification is manual. Play the game in a browser and check the behavior you changed. Pay particular attention to the touch controls if you touched input code, and to the audio and reduced-motion paths if you touched those.
- If you add tooling (tests, linting, a build), document the commands here.

## Code layout inside `index.html`

- **Markup** (`<body>`, around line 363 onward): canvas `#gameCanvas`, HUD (`#hud`, `#hearts`, `#bombs`, `#weaponStat`, `#multStat`), overlay/title card, touch controls (`#touchControls`, `#moveZone`, `#fireBtn`, `#bombBtn`), and a `#srLive` live region for screen readers.
- **Config constants** (around lines 463–530): storage keys (`skyfighter.*`), `DIFFICULTIES` (easy / normal / hard), `KILLS_PER_STAGE`, `THEMES` (six sky palettes, one per stage cycle), `ENEMY_TYPES`, and `BOSSES`.
- **Systems**: adaptive quality (`trackPerf`, quality levels 0–2), WebAudio sound effects (`beep`, `noiseBurst`, `ensureAudio`), screen shake and flash effects, and the HUD renderers.
- **Game loop**: `resetGame`, `update(dt)`, `draw()`, and `loop(now)`. Entities are plain objects in arrays. Collisions use `rectsOverlap`.
- **Weapons and bombs**: `fireWeapon`, `useBomb`, `applyPowerUp`.
- **Bosses**: `spawnBoss`, `updateBoss`, `BOSS_PATTERNS` (bullet-pattern functions such as `fireRadial`, `fireSpiralBurst`, `fireHomingSeeded`), `killBoss`.
- **Lifecycle**: `loseLife`, `endGame`, `togglePause`.

## Controls (keep these in sync with the README if one is written)

- Move: arrow keys or WASD. Touch: drag the joystick zone.
- Fire: Space (held), or the fire button on touch devices and mouse-down on the fire button.
- Smart bomb: X or Shift, or the bomb button on touch devices.
- Pause: P or Escape.

## Persistence

The game uses `localStorage` with these keys. Do not rename them without a migration, because existing players would lose saved data:

- `skyfighter.bestScore`
- `skyfighter.muted`
- `skyfighter.difficulty`
- `skyfighter.reducedMotion`

All `localStorage` access should stay defensive. Browsers can block storage, so reads and writes must not be able to break startup.

## Conventions

- Keep the game as a single self-contained `index.html` unless there is a clear reason to split it. Do not add external dependencies or CDN scripts without asking.
- Match the existing style: two-space indentation, `'use strict'` inside the IIFE, `const`/`let`, arrow functions for callbacks, and short section comments with `// ---------- Name ----------` banners.
- Keep the game playable on phones. Respect `touch-action: none` and the existing `resize()` scaling against `BASE_W` × `BASE_H` (480 × 720).
- Respect the reduced-motion setting. Screen shake and flashes should be gated by `reducedMotion`.
- Tune balance through the constants (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `KILLS_PER_STAGE`) rather than hard-coding numbers in the loop.

## Git

- Develop on the branch the session was started on (currently `claude/gifted-tesla-da0zxv`). Do not push to other branches without explicit permission.
- Do not open a pull request unless the user asks for one.
- Commit messages should be short and imperative, with a body for anything non-trivial. The existing history uses a one-line subject followed by bullet points.
