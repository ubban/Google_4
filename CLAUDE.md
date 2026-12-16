# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a single-page HTML5 canvas game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up.

- The entire app lives in `index.html`: markup, CSS in one `<style>` block, and game logic in one inline `<script>` wrapped in an IIFE with `'use strict'`.
- There is no build step, no package manager, no dependencies, and no test suite. Open the file in a browser to run it.
- `README.md` is a placeholder and carries no project documentation.

## Layout of `index.html`

- `<head>`: meta tags, an inline SVG favicon, and the stylesheet. Colors and HUD, overlay, and touch-control styles are all here.
- `<body>`: the `#gameCanvas` canvas, HUD elements (`#score`, `#best`, `#mult`, `#weaponName`, `#weaponLvl`, `#hearts`, `#bombs`, `#bossBarWrap`), the start/pause/game-over `#overlay`, and the mobile `#touchControls` (`#moveZone`, `#fireBtn`, `#bombBtn`).
- Script sections, roughly in order: DOM element lookups and `STORAGE_*` keys; audio (`ensureAudio`, `beep`, `noiseBurst`); HUD rendering and effects; canvas sizing (`resize`, with a fixed logical resolution `BASE_W = 480`, `BASE_H = 720`, scaled to fit); input (keyboard, mouse steering, joystick, touch buttons); game state (`resetGame`); entity drawing and spawning (`drawPlane`, `drawBossShip`, `spawnEnemy`, `spawnBoss`); the main loop and update logic.
- Difficulty is defined in the `DIFFICULTIES` table (`easy`, `normal`, `hard`). It sets spawn rates, enemy speed and fire chance, starting lives, bomb count, and a boss HP multiplier. Change balance there rather than in scattered literals.

## Persisted state

Stored in `localStorage` under these keys. Changing a key name or value format will drop players' saved data, so treat these as a compatibility surface:

| Key | Meaning |
| --- | --- |
| `skyfighter.bestScore` | High score (number) |
| `skyfighter.muted` | `'1'` when audio is muted |
| `skyfighter.difficulty` | Selected difficulty name |
| `skyfighter.reducedMotion` | `'1'` / `'0'`; absent means use the system preference |

## Controls (keep the in-game hint in sync)

- Desktop: mouse to steer, click to fire; arrows/WASD to move; Space to fire; X or Shift for a bomb; P or Esc to pause.
- Touch: drag on the left to fly, tap FIRE, tap BOMB.
- The hint text is in `#controlsHint`. Update it whenever a binding changes.

## Working conventions

- Keep the project as one self-contained file unless the user asks for a split. Do not add a bundler, framework, or npm dependencies without a clear reason.
- Preserve the mobile layout: `viewport-fit=cover`, safe-area insets, `touch-action: none`, and no page scroll. Test any HUD or control change at phone width.
- Respect the reduced-motion setting (`body.reduced-motion`) when adding screen shake, flashes, or animations.
- Keep audio gated behind a user gesture (`ensureAudio()` runs on first input). Browsers block audio before that.
- Keep the `'use strict'` IIFE structure. Do not leak globals.
- When editing, use the existing naming style (camelCase, `STORAGE_*` and `DIFFICULTIES` constants in UPPER_CASE for config).

## Verifying changes

There are no automated tests. Verify by loading `index.html` in a browser (a headless Chromium with Playwright works) and playing through the affected path: start, fire, bomb, pause, game over, and restart. Check the console for errors. For layout changes, check a phone-sized viewport as well as desktop.

## Git

- Development branch for this work: `claude/gifted-tesla-qod05y`. Push there and do not push to other branches without explicit permission.
- Commit messages should describe the gameplay or code change. Keep the subject short and imperative, as in the existing history ("Add Sky Fighter: ...").
- Do not open pull requests unless the user asks.
