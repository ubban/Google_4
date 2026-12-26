# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a small, single-page HTML5 canvas game called **Sky Fighter**, a Raiden-style vertical shoot-'em-up. The whole game lives in one file:

- `index.html` (~58 KB): inline `<style>`, the HUD/overlay markup, and one inline `<script>` IIFE that holds all game logic.
- `README.md`: one-line placeholder. No other docs.

There is no build step, no bundler, no package manager, no test suite, and no dependencies. Open `index.html` in a browser to play.

## Repository layout

```
index.html   # the entire game: CSS, markup, and JS
README.md    # placeholder
CLAUDE.md    # this file
```

Keep it that way unless the user asks for a restructure. Do not add a `package.json`, bundler, or framework without explicit approval.

## Running and verifying

- Run locally by opening `index.html` directly, or serve the folder with any static server (e.g. `python3 -m http.server`) and visit it.
- There are no automated tests or linters configured. Verify changes by loading the page in a browser and playing through the affected path (start, fire, bomb, pause, game over, difficulty switch, mute, mobile controls if touched).
- The Playwright/Chromium setup in the environment can drive the page for smoke tests if needed.

## Architecture of `index.html`

### Markup and styling
- `#container` holds the `<canvas id="gameCanvas">`, screen-effect layers (`#vignette`, `#flash`), HUD (`#hud`: score, best, multiplier, weapon, hearts, bombs), boss bar (`#bossBarWrap`), pop-ups (`#comboPop`, `#stageBanner`), top-right icon buttons (`#muteBtn`, `#motionBtn`, `#pauseBtn`), touch controls (`#touchControls`), and the start/game-over card (`#overlay`).
- `#srLive` is a visually hidden `aria-live` region; game events call `announce(text)` to feed it. Keep announcements in sync with important state changes.
- Styles are plain CSS in the `<style>` block. The body gets a `reduced-motion` class that disables shake/flash/pulse effects.

### Script (single IIFE, `'use strict'`)
Major sections, in roughly file order:

1. **DOM refs and storage keys**: `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED` (all prefixed `skyfighter.` in localStorage).
2. **Adaptive performance**: `trackPerf(dt)` moves a `quality` level (0 full, 1 medium, 2 low) based on a 45-frame average.
3. **Config tables**:
   - `DIFFICULTIES` (`easy` / `normal` / `hard`): spawn rates, enemy speed, shoot chance, starting `lives`, starting `bombs`, `bossHpMul`.
   - `KILLS_PER_STAGE` (18): kills needed to advance a stage.
   - `THEMES`: six sky palettes that cycle per stage.
   - `ENEMY_TYPES`: `grunt`, `interceptor` (weaving), `tank` (4 HP, stage 2+).
   - `BOSSES`: six bosses (VANGUARD → TITAN), each with colors and an `hpMul`.
   - `BOSS_PATTERNS` (further down): attack patterns (radial, aimed spread, columns, spiral, cross, homing, double ring).
4. **Audio**: Web Audio helpers `ensureAudio`, `beep`, `noiseBurst`, and an `sfx` object. Audio is created lazily on the first user gesture (`ensureAudio()`), so keep calls to it inside input handlers.
5. **Input**: keyboard (`keys` map; arrows/WASD move, Space fire, X/Shift bomb, P/Esc pause), mouse (steer and click to fire on the canvas), and touch (`moveZone` joystick, `fireBtn`, `bombBtn`).
6. **Game state**: `resetGame()` initializes `player`, `bullets`, `enemies`, `enemyBullets`, `particles`, `powerUps`, `boss`, plus `score`, `lives`, `maxLives`, `running`, `paused`, `gameOver`.
7. **Systems** (all driven from `update(dt)`):
   - Spawning: `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp` (types: `life`, `bomb`, `weapon`).
   - Combat: `fireWeapon` (Vulcan or Laser, 3 power levels via `player.weapon` / weapon level), `useBomb` (limited smart bombs that clear the screen and damage bosses), `applyPowerUp`.
   - Scoring: `addScore(base)` applies the kill-chain multiplier; `breakChain()` resets it.
   - Boss: `updateBoss(dt)`, `killBoss()`, `BOSS_PATTERNS`.
   - Damage and flow: `loseLife()`, `endGame()`, `togglePause()`, stage advance.
8. **Rendering**: `draw()` with helpers `drawPlane`, `drawBossShip`, `drawClouds` (parallax layers), `spawnExplosion`, screen shake, hit flash, and the low-health vignette.
9. **Loop**: `loop(now)` runs via `requestAnimationFrame`, with a clamped `dt`.
10. **Entry**: the start button calls `ensureAudio()`, then `resetGame()`. Startup ends with `requestAnimationFrame(loop)`.

### Persistence
- Best score: `localStorage['skyfighter.bestScore']`, written on game over when beaten.
- Mute, difficulty, and reduced-motion preference are also stored. Reduced motion defaults to the `prefers-reduced-motion` media query when no saved value exists.
- Storage access is unguarded. If you add more keys, follow the same `skyfighter.*` naming.

## Conventions

- Keep the game in one file and in the existing style: 2-space indentation, `const`/`let`, arrow callbacks, small named functions, and `ALL_CAPS` for config tables.
- Put new tunables in the existing config objects (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, etc.) rather than hard-coding magic numbers in systems.
- Time-based movement uses `dt`. Do not tie speed to frame count.
- Respect the reduced-motion setting for any new shake, flash, or pulse effect.
- Keep touch and keyboard paths working together. Any new control needs both.
- Keep the code free of external network requests and third-party assets; the game is self-contained.

## Git workflow

- Develop on the branch assigned to the session (currently `claude/gifted-tesla-53p8yo`). Do not push to other branches without explicit permission.
- Commit only when asked or when the task calls for it. Write clear commit messages describing the gameplay or code change.
- Do not open pull requests unless the user explicitly asks.

## When making changes

1. Read the affected section of `index.html` before editing; it is large and the file is one unit.
2. Make focused edits rather than rewriting the file.
3. Verify in a browser: the change works, the game still starts, plays, pauses, and ends without console errors.
4. Call out any gameplay balance changes in your summary so the user can judge them.
