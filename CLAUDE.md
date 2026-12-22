# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Sky Fighter is a Raiden-style vertical shoot-'em-up that runs in the browser. The whole game is a single self-contained file, `index.html`, with inline CSS and one inline `<script>` IIFE. There is no build step, no bundler, no package manager, and no test suite.

Files:
- `index.html` — the entire game (markup, styles, and logic, about 1,670 lines).
- `README.md` — minimal project readme.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`). No install step is needed.

## Code structure (inside `index.html`)

- **Markup:** `#container` holds the `<canvas id="gameCanvas">`, HUD (`#hud`), boss bar, combo/stage banners, top-bar buttons (mute, reduced-motion, pause), touch controls (`#touchControls`), and the start/pause overlay (`#overlay`).
- **Constants:** `DIFFICULTIES` (easy/normal/hard tuning), `KILLS_PER_STAGE`, `THEMES` (six stage sky palettes, cycled per stage), `ENEMY_TYPES` (grunt, interceptor, tank), and `BOSSES` (six boss definitions with hull colors and HP multipliers).
- **Persistence:** `localStorage` keys are prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Every read and write is a plain call with no try/catch, so keep that in mind if storage access ever becomes unavailable.
- **Audio:** a Web Audio synthesizer (`beep`, `noiseBurst`, the `sfx` table). Audio context is created lazily by `ensureAudio()` on the first user gesture.
- **Adaptive quality:** `trackPerf()` watches frame time over 45 frames and steps `quality` between full, medium, and low to keep the frame rate up.
- **Game loop:** `update(dt)` handles movement, firing, spawning, collisions, and power-ups; `requestAnimationFrame(loop)` drives it; drawing helpers include `drawPlane` and `drawBossShip`.
- **Weapons and bosses:** `fireWeapon`, `applyPowerUp` (life, bomb, weapon upgrades to level 3, then switching between `vulcan` and `laser`), `BOSS_PATTERNS` (radial, spread, spiral, cross, homing, and double-ring bullet patterns), `updateBoss`, `killBoss`.
- **Player state:** `resetGame()` resets the module-level `let` variables (`score`, `lives`, `maxLives`, `running`, `paused`, `gameOver`, and others).

## Controls (keep in sync with the in-game hint in `#controlsHint`)

- Keyboard: arrows or WASD to move, Space to fire, X or Shift to bomb, P or Escape to pause.
- Mouse: move to steer, click to fire.
- Touch: drag in the left zone to fly, tap FIRE, tap BOMB.

## Conventions

- Keep the game in one file unless the user asks for a restructure. The single-file layout is deliberate.
- Keep the script inside the existing IIFE and `'use strict'` mode. Do not add globals.
- Use `const` for tuning tables, and `let` for mutable per-run state.
- Preserve the CSS custom behaviors the game depends on: `touch-action: none`, `user-select: none`, and the `reduced-motion` body class that gates screen shake, flashes, and pulses.
- Keep new UI accessible: announce important changes through `announce()` (the `#srLive` live region), and respect `reducedMotion` for any new motion effects.
- Keep mobile layout working. Test changes at phone width and in landscape, since the canvas scales via `resize()` and `BASE_W` / `BASE_H` (480 × 720).
- Do not add external script or stylesheet dependencies. The file has none today.

## Verification

There is no automated test suite or linter. To verify a change:
1. Open `index.html` in a browser (or a headless Chromium) and check the browser console for errors.
2. Play through at least one stage on each difficulty for gameplay changes, and check that pause, bomb, and game-over flows still work.
3. For HUD or layout changes, check both desktop and a phone-sized viewport.

## Git

- Development branch for this session: `claude/gifted-tesla-fgkcgb`. Push there with `git push -u origin <branch>`.
- Write commit messages that describe the gameplay or code change.
