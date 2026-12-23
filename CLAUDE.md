# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, dependency-free browser game called **Sky Fighter**: a Raiden-style vertical shoot-'em-up. The entire game lives in a single self-contained file, `index.html` (about 1,670 lines), with inline CSS and one inline `<script>`.

- `README.md` — a one-line title. It contains no setup or usage instructions.
- `index.html` — the whole game: markup, styles, and logic.

There is no build step, no package manager (no `package.json`), no bundler, no test suite, and no linter configuration. Nothing needs installing.

## Running and testing

- **Run:** open `index.html` directly in a modern browser, or serve the directory with any static server (for example `python3 -m http.server` and visit `/index.html`).
- **Test:** there is no automated test suite. Verify changes by playing the game in a browser: start a run, exercise each difficulty, collect power-ups, use bombs, reach a boss, pause/resume, and check mobile touch controls where relevant.
- **Syntax check (optional):** the script is wrapped in an IIFE and uses `'use strict'`. Extracting the `<script>` block and running `node --check` on it is a quick way to catch syntax errors.

## File layout of `index.html`

1. **`<style>` (around lines 10–361):** all CSS. Layout uses a `#container` holding a `<canvas id="gameCanvas">`, a HUD, a boss bar, touch controls, and an overlay. A `.reduced-motion` body class disables screen shake, flashes, and pulses.
2. **Markup (around lines 362–421):** HUD (`#score`, `#best`, `#mult`, `#weaponName`, `#weaponLvl`, `#hearts`, `#bombs`), boss bar (`#bossBarWrap`), top bar buttons (`#muteBtn`, `#motionBtn`, `#pauseBtn`), touch controls (`#moveZone`, `#fireBtn`, `#bombBtn`), and the start/title overlay (`#overlay`, `#startBtn`, difficulty buttons `.diffBtn`).
3. **Script (starts at line 422):** a single IIFE containing all game logic, in roughly these sections:
   - **DOM references and constants:** `STORAGE_*` keys, `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (background palettes per stage), `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`), `BOSSES` (six bosses with names, colors, and `hpMul`).
   - **Audio:** `ensureAudio()` lazily creates the `AudioContext` (browsers require a user gesture first). Helpers `beep()` and `noiseBurst()` synthesize sound effects; `sfx` holds the named effects.
   - **HUD and feedback helpers:** `renderHearts`, `renderBombs`, `flashHit`, `flashBomb`, `showComboPop`, `showStageBanner`, `screenShake`, `announce` (screen-reader live region).
   - **Performance:** `trackPerf` samples frame times and steps a `quality` level (0–2) up or down to reduce work on slow devices.
   - **Input:** keyboard (`window` `keydown`), mouse steering and firing on the canvas, and touch via the virtual joystick and the FIRE/BOMB buttons. `canvasPointFromEvent` maps pointer coordinates into the logical play field.
   - **Canvas sizing:** `resize()` fits the fixed logical resolution `BASE_W = 480`, `BASE_H = 720` to the viewport.
   - **Game state:** `resetGame()` initializes a run. `update(dt)` advances the simulation (player, bullets, enemies, power-ups, collisions, stages). `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `spawnExplosion`, `addScore`, `breakChain` (score multiplier), `useBomb`, `fireWeapon`, `applyPowerUp`, and `loseLife` cover the mechanics.
   - **Boss attacks:** `BOSS_PATTERNS` is a list of bullet-pattern functions (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`). `updateBoss` and `killBoss` manage boss phases.
   - **Lifecycle:** `endGame()`, `togglePause()`.
   - **Rendering:** `drawPlane`, `drawBossShip`, `drawClouds`, and `draw()`, which renders each frame.
   - **Main loop:** `loop(now)` computes a clamped `dt` (max 0.05 s), calls `update` and `draw` when running and not paused, and re-queues itself with `requestAnimationFrame`.

## Persistent state

Settings are stored in `localStorage` under these keys. Changing a key name or value format breaks existing players' saved data, so treat them as a compatibility surface.

| Key | Meaning |
| --- | --- |
| `skyfighter.bestScore` | Highest score (number) |
| `skyfighter.muted` | `'1'` when sound is muted |
| `skyfighter.difficulty` | `easy`, `normal`, or `hard` |
| `skyfighter.reducedMotion` | `'1'` / `'0'`; defaults to the `prefers-reduced-motion` media query when unset |

## Conventions

- **Single file:** keep the game self-contained in `index.html`. Do not add external dependencies, CDN links, or build tooling unless the user asks for them.
- **Style:** the code uses modern ES syntax (`const`/`let`, arrow functions), 2-space indentation, single quotes in JavaScript, and short section banners such as `// ---------- Section ----------`. Match the surrounding code.
- **Tuning constants:** game balance lives in the constant tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`, `KILLS_PER_STAGE`). Prefer editing those over hard-coding numbers in logic.
- **Accessibility:** keep the `aria-live` announcements, `title`/`aria-label` attributes, and reduced-motion handling working when changing UI or effects.
- **Touch and desktop:** any new control needs both a keyboard/mouse path and a touch path, or an explicit reason it is desktop-only.
- **Performance:** the game runs per-frame. Avoid allocating large arrays or creating new `AudioContext`s in the loop, and respect the `quality` level when adding expensive effects.

## Git workflow

- Development branch for this work: `claude/gifted-tesla-fol6oq`. Push there with `git push -u origin claude/gifted-tesla-fol6oq`.
- Do not open a pull request unless the user explicitly asks for one.
- Commit messages should describe the change in the imperative mood and end with the attribution lines required by the session.
