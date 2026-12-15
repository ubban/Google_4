# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, self-contained browser game: **Sky Fighter**, a Raiden-style vertical shoot-'em-up.

- The entire game lives in `index.html` (~1,700 lines): inline `<style>`, markup, and a single inline `<script>` wrapped in an IIFE.
- `README.md` is a placeholder and contains no setup instructions.
- There is no package manager, build step, bundler, framework, or test suite. Don't introduce one unless asked.
- Rendering is HTML5 Canvas 2D (`#gameCanvas`), with a DOM-based HUD and overlay on top. Audio uses the Web Audio API.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- There are no automated tests or linters. Verify behavior by loading the game in a browser and playing it. Check the start overlay, the HUD, both weapon types, bombs, the boss fight, and the game-over screen.
- For UI or gameplay changes, test on a narrow/mobile viewport too. The layout uses touch controls and safe-area insets.

## Code structure (`index.html`)

Major sections of the inline script, in rough source order:

| Area | Notes |
| --- | --- |
| DOM refs | All `getElementById` lookups at the top of the IIFE. |
| Storage keys | `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion` (all `localStorage`). |
| Adaptive quality | `trackPerf` lowers/raises a `quality` level based on a 45-frame rolling frame time. |
| `DIFFICULTIES` | `easy` / `normal` / `hard` tuning: spawn rates, enemy speed, shot chance, lives, bombs, boss HP multiplier. |
| `THEMES` | Six sky palettes cycled per stage. |
| `ENEMY_TYPES` | `grunt`, `interceptor`, `tank`, each with `minStage`. |
| `BOSSES` | Six boss designs, indexed by `(stage - 1) % BOSSES.length`. |
| Audio | `ensureAudio`, `beep`, `noiseBurst`, `sfx.*`. Audio starts only after a user gesture. |
| Input | Keyboard (`keys[e.code]`), mouse on the canvas, and virtual joystick/fire/bomb buttons for touch. |
| Game state | `resetGame`, `update(dt)`, `draw()`, `loop(now)`. The loop is `requestAnimationFrame`-driven. |
| Weapons | `fireWeapon` (vulcan spread or laser, by `player.weapon` and `player.level`), `applyPowerUp`. |
| Bosses | `BOSS_PATTERNS` (bullet patterns, indexed by boss design), `updateBoss`, `killBoss`. |
| Flow | `loseLife`, `endGame`, `togglePause`, `startBtn` handler. |

## Conventions

- **Single file.** Keep the game in `index.html` unless the user asks for a split. Don't add a build step to accommodate a split.
- **Vanilla JS only.** No external libraries or CDN scripts. Keep the game working offline.
- **Style.** Match the existing style: 2-space indentation, single quotes in JS, `const`/`let` (no `var`), arrow functions for callbacks, and the `'use strict'` IIFE.
- **Time-based updates.** Game logic takes a `dt` in seconds. Don't tie movement or timers to frame count.
- **Persistence.** Use the existing `STORAGE_*` constants for any new `localStorage` key, with a `skyfighter.` prefix. Wrap storage access so the game still runs if storage is unavailable (private mode, blocked storage).
- **Accessibility.** Respect the existing reduced-motion setting when adding screen shake, flashes, or similar effects. Announce important state changes through the `announce()` live region.
- **Mobile.** Every new control needs touch support. Use `touchstart`/`touchend` with `preventDefault` where the existing controls do.
- **Don't change game balance silently.** Values in `DIFFICULTIES`, `ENEMY_TYPES`, and `BOSSES` are tuned. Call out balance changes explicitly in the commit message or summary.

## Git workflow

- Default development branch for this session: `claude/gifted-tesla-3guepd`. Push there with `git push -u origin <branch>`.
- Don't push to other branches without explicit permission.
- Don't open a pull request unless the user asks for one.
- Keep commits focused. Use imperative, descriptive subject lines.

## Things to avoid

- Don't add `package.json`, bundlers, frameworks, or CI config without a request.
- Don't commit secrets or credentials. None are expected in this project.
- Don't rewrite or reformat large parts of `index.html` when making a small fix. Keep diffs minimal so changes are easy to review in a single-file game.
