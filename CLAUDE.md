# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, dependency-free web project. Its only app is **Sky Fighter**, a Raiden-style vertical shoot-em-up that runs as a single HTML5 canvas page.

Files:

- `index.html` (~1670 lines): the whole game. Inline `<style>` (lines ~10–420), markup and HUD (~360–420), and one inline `<script>` IIFE (~422–1669) holding all game logic.
- `README.md`: a placeholder. Keep it short if you edit it.

There is no build step, package manager, test suite, or linter. Nothing is bundled or transpiled.

## Running and checking changes

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- There are no automated tests. Verify gameplay changes by playing in a browser and checking the console for errors. Check the touch controls on a narrow or mobile viewport when you change input or layout.

## Code architecture (inside `index.html`)

The script is one IIFE with `'use strict'`. Keep new code inside it rather than adding globals.

- **Rendering:** a single 2D context (`ctx`) on `#gameCanvas`. Logical size is `BASE_W × BASE_H` (480×720), scaled by `resize()`. Drawing helpers include `drawPlane`, `drawBossShip`, `drawClouds`, and `draw()`.
- **Main loop:** `loop(now)` calls `trackPerf(dt)`, then `update(dt)` and `draw()` while the game is running and not paused. `dt` is clamped to 0.05 s. Keep frame-time-dependent logic in `update` and use `dt`.
- **Adaptive quality:** `quality` (0 full, 1 medium, 2 low) is driven by a rolling average of frame times in `trackPerf`. Respect it when adding expensive effects.
- **Tuning tables** are at the top of the script and are the place to change balance:
  - `DIFFICULTIES` (spawn rate, enemy speed and fire chance, lives, bombs, boss HP multiplier)
  - `KILLS_PER_STAGE`
  - `THEMES` (per-stage sky and cloud palettes)
  - `ENEMY_TYPES` (grunt, interceptor, tank; `minStage` gates which appear)
  - `BOSSES` (six bosses, cycled by stage; `hpMul`)
  - `BOSS_PATTERNS` and the `fire*` helpers (boss bullet patterns)
- **Entities and state:** `resetGame()` initializes game state. Enemies, bullets, power-ups, and particles are plain arrays updated in `update(dt)`. Collision uses `rectsOverlap`.
- **Weapons and power-ups:** `fireWeapon()` implements Vulcan and Laser at three levels. `applyPowerUp(type)` handles weapon level, bomb, and extra life. `useBomb()` clears the screen and damages bosses.
- **Scoring:** `addScore` applies a kill-chain multiplier. `breakChain()` resets it.
- **Lifecycle:** `loseLife()`, `killBoss()`, `endGame()`, and `togglePause()`. Overlay and stats are shown through the `overlay` element and its `hidden` attribute.
- **Input:** keyboard (`keys[e.code]`), pointer via `canvasPointFromEvent`, and touch (`joystickStart/Move/End`, plus fire and bomb buttons). Touch handlers use `preventDefault` with `{ passive: false }`.
- **Audio:** Web Audio, created lazily in `ensureAudio()` after a user gesture. Helpers are `beep()` and `noiseBurst()`, with stereo panning via `panFor()`. Respect `muted`.
- **Accessibility:** `announce()` writes to the `#srLive` live region. `reducedMotion` toggles the `reduced-motion` body class and skips screen shake and similar effects.

## Persistence

Settings and scores use `localStorage` with these keys:

- `skyfighter.bestScore`
- `skyfighter.muted`
- `skyfighter.difficulty`
- `skyfighter.reducedMotion`

Renaming a key resets that user's saved value, so change keys only deliberately. Wrap any new storage access in try/catch, because storage can be unavailable in private windows or with blocked site data. The current code does not do this, so it is a good place to improve if you touch those lines.

## Conventions

- Plain HTML, CSS, and vanilla JavaScript (ES2015+ syntax already in use: `const`/`let`, arrow functions, template strings). Do not add frameworks, bundlers, or CDN dependencies without asking.
- Keep the single-file structure unless the user asks to split it.
- Match the existing style: two-space indentation, `const` by default, section comments in the form `// ---------- Name ----------`, and descriptive camelCase function names.
- Do not add new global variables or `window` properties. Attach listeners to elements that already exist in the DOM lookup block at the top of the script.
- Keep changes minimal and focused. Balance changes should go in the tuning tables rather than in the logic.

## Git

- Development branch for this session: `claude/gifted-tesla-6w1tuv`. Push there with `git push -u origin <branch>`. Do not push to `main` without explicit permission.
- Commit messages should be short and imperative, with a body when the change is non-trivial. Match the style of the existing commits in `git log`.
- Do not create pull requests unless explicitly asked.
