# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small static web project whose only app is **Sky Fighter**, a Raiden-style vertical shoot-'em-up built as a single self-contained HTML5 canvas page.

## Repository layout

| Path | Purpose |
| --- | --- |
| `index.html` | The entire game: inline `<style>`, markup, and one IIFE `<script>` (~1,700 lines). |
| `README.md` | Minimal project readme. |
| `CLAUDE.md` | This file. |

There is no build step, no package manager, no bundler, and no test suite. Nothing is compiled or transpiled.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- There are no automated tests or linters configured. Verify changes by loading the page and playing through the affected behavior, ideally at both desktop and mobile viewport sizes.
- Check the browser console for errors after any change.

## Code structure (inside `index.html`)

The script is wrapped in a single `(function () { ... })();` IIFE, so nothing leaks to `window`. Key sections, in file order:

- **Constants**: `STORAGE_*` keys, `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (one per stage, cycled), `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`), `BOSSES` (six bosses), `BASE_W`/`BASE_H` (480x720 logical canvas).
- **Audio**: `ensureAudio`, `beep`, `noiseBurst`, and an `sfx` object. Audio is created lazily on first user gesture.
- **UI helpers**: `renderHearts`, `renderBombs`, `flashHit`, `flashBomb`, `showComboPop`, `showStageBanner`, `screenShake`, `announce` (screen-reader live region).
- **Input**: keyboard (`keydown`/`keyup` into a `keys` map keyed by `e.code`), mouse on the canvas, and touch (virtual joystick in `moveZone`, `fireBtn`, `bombBtn`).
- **Game state and loop**: `resetGame`, `update(dt)`, `draw()`, `loop(now)`. `dt` is clamped to 50 ms. Updates and drawing run only when `running && !paused`.
- **Combat**: `fireWeapon`, `useBomb`, `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `applyPowerUp`, `addScore` / `breakChain` (kill-chain multiplier), `loseLife`, `endGame`.
- **Bosses**: `BOSS_PATTERNS` is an array of bullet-pattern functions (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`). `updateBoss` and `killBoss` drive them.
- **Rendering**: `drawPlane`, `drawBossShip`, `drawClouds`, `draw`.

## Controls (keep in sync with the in-game hint)

- Mouse: move to steer, click to fire.
- Keyboard: Arrow keys or WASD to move, Space to fire, X or Shift to bomb, P or Esc to pause.
- Touch: drag in the left zone to fly, tap FIRE, tap BOMB.

The control summary is in the `#controlsHint` element. Update it whenever controls change.

## Persistence

`localStorage` keys, all prefixed `skyfighter.`:

- `skyfighter.bestScore`: best score.
- `skyfighter.muted`: `'1'` when muted.
- `skyfighter.difficulty`: `easy`, `normal`, or `hard`.
- `skyfighter.reducedMotion`: `'1'` or `'0'`. If unset, it defaults to the `prefers-reduced-motion` media query.

Storage access is not wrapped in try/catch. Guard it if you add new keys that might run in restricted contexts.

## Conventions

- Keep everything in `index.html` unless there is a clear reason to split. Do not add a build step or dependencies without asking.
- Use plain JavaScript (ES2017+ features already in use) and no frameworks.
- Tune gameplay through the constant tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coding numbers in logic.
- Respect the reduced-motion setting for any new screen shake, flash, or pulse effect.
- Preserve accessibility hooks: announce important state changes through `announce()` and keep buttons labeled with `title` or text.
- Keep the layout working on small touch screens. The HUD and touch controls must remain usable at phone sizes.

## Git

- Development branch for this work: `claude/gifted-tesla-pi8jmd`.
- Commit messages: short imperative summary line, followed by a body describing the change when it is non-trivial.
- Do not open pull requests unless explicitly asked.
