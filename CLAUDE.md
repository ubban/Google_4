# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small front-end project containing **Sky Fighter**, a Raiden-style vertical shoot-em-up built as a single-page HTML5 canvas game.

| File | Purpose |
| --- | --- |
| `index.html` | The entire game: markup, CSS (`<style>`, roughly lines 10–362), canvas element, and JavaScript (`<script>`, roughly lines 422–1669). |
| `README.md` | Minimal project title. |

There is no `package.json`, bundler, framework, linter, or test suite. Nothing needs to be installed or built. To run the game, open `index.html` in a browser (or serve the directory with any static file server).

## Repository and branching

- Default branch: `main`.
- Development branch for this work: `claude/gifted-tesla-odj53s`. Commit there and push with `git push -u origin claude/gifted-tesla-odj53s`.
- Do not push to other branches without explicit permission.
- Do not open pull requests unless explicitly asked.

## Architecture of `index.html`

The game script is one IIFE (`(function () { 'use strict'; ... })();`). Everything is private to that closure; the only globals touched are `document`, `window`, `localStorage`, and `requestAnimationFrame`.

Major sections, in file order:

1. **DOM references**: `const` lookups by element id at the top of the script (`gameCanvas`, `overlay`, HUD elements such as `score`, `best`, `mult`, `hearts`, `bombs`, `bossBarFill`, buttons such as `startBtn`, `pauseBtn`, `muteBtn`, `motionBtn`, `fireBtn`, `bombBtn`, and `.diffBtn`). If you rename an element id in the markup, update the matching lookup.
2. **Persistence keys**: `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. Changing these strings resets stored user settings and high scores for existing players.
3. **Adaptive performance**: `trackPerf(dt)` samples frame times and steps a `quality` level (0 full, 1 medium, 2 low) up or down.
4. **Tuning tables**, which are the first place to look when changing balance:
   - `DIFFICULTIES`: `easy` / `normal` / `hard`, each with `spawnBase`, `spawnMin`, `enemySpeed`, `enemyShootChance`, `lives`, `bombs`, and `bossHpMul`.
   - `KILLS_PER_STAGE` (currently 18): kills needed to advance a stage.
   - `THEMES`: background palettes cycled per stage.
   - `ENEMY_TYPES`: `grunt`, `interceptor` (weaving), and `tank` (multi-hit), with `hp`, `speedMul`, `score`, and `minStage`.
   - `BOSSES`: boss names, colors, and `hpMul`. Bosses use the `BOSS_PATTERNS` array.
5. **Audio**: a lazily created `AudioContext` (`ensureAudio()`), with `beep()` and `noiseBurst()` primitives and a named `sfx` object. Audio starts only after a user gesture. Respect `muted`.
6. **HUD helpers**: `renderHearts`, `renderBombs`, `flashHit`, `flashBomb`, `showComboPop`, `showStageBanner`, `screenShake`, and `announce()` (writes to the `srLive` aria-live region).
7. **Input**: keyboard (arrows or WASD to move, Space to fire, X or Shift for a bomb, P or Escape to pause), a virtual joystick and fire/bomb buttons for touch (`moveZone`, `fireBtn`, `bombBtn`, shown when `isTouchDevice` is true), and mouse control on the canvas (`canvasPointFromEvent`; mouse down also fires). Keyboard state lives in `keys[e.code]`; fire intent is `keys['Space'] || firing`.
8. **Game state and flow**: `resetGame()`, `update(dt)`, `draw()`, `endGame()`, `togglePause()`, `loseLife()`, `useBomb()`, `fireWeapon()`, `applyPowerUp()`, `spawnEnemy()`, `spawnBoss()`, `killBoss()`, and `addScore()` / `breakChain()` for the kill-chain multiplier.
9. **Rendering**: `drawPlane`, `drawBossShip`, `drawClouds`, and `draw()`. Drawing uses the canvas 2D context directly, with no sprite assets.
10. **Main loop**: `loop(now)` clamps `dt` to 0.05 s, updates and draws only when `running && !paused`, and then calls `requestAnimationFrame`.

The internal coordinate system is fixed at `BASE_W = 480` by `BASE_H = 720`. `resize()` scales the canvas to fit the viewport, so game logic should use base coordinates, not CSS pixels.

## Conventions

- **Keep it a single file** unless the user asks for a split. Inline CSS and JS are the existing pattern, and nothing else is loaded.
- **No external dependencies or network calls.** The game has no `fetch` calls and no CDN links. Preserve that unless asked.
- **Stay in the existing style**: 2-space indentation, single quotes in JS, `const` by default, and the `'use strict'` IIFE wrapper.
- **Persist settings through the `skyfighter.*` keys** and read them with fallbacks, since `localStorage` can be unavailable or hold stale values.
- **Accessibility**: respect `prefers-reduced-motion` (the `reduced-motion` body class and the `reducedMotion` flag gate screen shake and similar effects). Announce important state changes through `announce()`.
- **Touch and desktop**: any new control needs both a keyboard or mouse path and a touch path, because `touchControls` is shown on touch devices.

## Verifying changes

There is no automated test or build step. Verify by hand:

1. Open `index.html` in a browser, or run a static server from the repo root.
2. Check the browser console for errors on load and during play.
3. Play through at least one stage, a boss fight, a bomb use, pause and resume, and game over. Check that the best score persists after reload.
4. Test touch controls with browser device emulation if the change touches input.
5. Test with mute on and with reduced motion on if the change touches audio or visual effects.

Headless Chromium is pre-installed in the cloud environment (`require('playwright')`, no `playwright install` needed) and can be used for scripted smoke tests. Launch it with `--no-sandbox` if running as root.

## Git workflow

- Write commit messages that describe the behavior change, with a short summary line followed by a body when the change is non-trivial.
- Keep commits focused. Gameplay tuning, visual changes, and refactors should go in separate commits when practical.
- Do not commit secrets or local configuration such as `.claude/settings.local.json`.
