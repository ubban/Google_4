# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

**Sky Fighter** is a single-file, browser-based vertical shoot-'em-up (Raiden-style). There is no build step, no bundler, no package manager, and no test suite.

Files:

- `index.html` (~1,670 lines) — the entire game: inline `<style>`, markup for the HUD/overlays/touch controls, and one inline `<script>` wrapped in an IIFE with `'use strict'`.
- `README.md` — a stub. Its second line is a timestamp, not real documentation; don't treat it as a spec.

To run: open `index.html` in a browser (or serve the directory with any static server). Nothing needs to be installed.

## Repository layout and conventions

- Keep the game in `index.html`. Don't split it into modules or add a build system unless the user asks for it.
- Don't add dependencies, CDN links, or frameworks without asking. The game is intentionally dependency-free.
- Game code lives inside the IIFE; don't leak globals. Page-level DOM references are `const`s at the top of the script (`document.getElementById(...)`), and HUD/overlay elements are referenced that way too.
- Use the existing `localStorage` keys (all prefixed `skyfighter.`): `bestScore`, `muted`, `difficulty`, `reducedMotion`. Any new persisted setting should follow the same prefix.
- Keep user-visible text and ARIA updates consistent: live announcements go through `announce(text)`, which writes to the `#srLive` region.
- The git default for work here is the branch named in the session instructions (currently `claude/gifted-tesla-6fbbe6`). Don't push to other branches without explicit permission.

## Architecture of `index.html`

**Markup / CSS (lines ~1–421)**
- `#container` holds the `<canvas id="gameCanvas">`, a vignette and flash overlay, the HUD (`#hud`: score, best, multiplier, weapon name/level, hearts, bombs), the boss bar (`#bossBarWrap`), combo and stage-banner pops, `#topBar` buttons (mute, motion, pause, difficulty), touch controls (`#touchControls`: joystick in `#moveZone`, fire and bomb buttons in `#actionZone`), and the start/game-over `#overlay` card.
- Reduced motion is toggled by adding `body.reduced-motion`, which disables several CSS animations.

**Script (lines ~422 onward), in rough order**
1. DOM references and `STORAGE_*` keys.
2. `announce()` and `trackPerf()` — adaptive quality: a rolling 45-frame average drops `quality` (0 full → 2 low) when frames are slow and raises it back when they're fast.
3. Tuning tables: `DIFFICULTIES` (spawn rate, enemy speed, enemy fire chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES` (six sky palettes cycled per stage), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses, cycled; each has a `hpMul`).
4. Audio: a lazily created `AudioContext` (`ensureAudio()`), a `beep()`/`noiseBurst()` synth, and an `sfx` object. All sound is synthesized — there are no audio files.
5. HUD helpers: `renderHearts`, `renderBombs`, `flashHit`, `showComboPop`, `showStageBanner`, `screenShake`, and mute/difficulty setters.
6. Layout: `BASE_W = 480`, `BASE_H = 720` logical play area, scaled to the viewport in `resize()`.
7. Input: keyboard (`keys` map), a virtual joystick and buttons for touch (`joystick*`, `fireBtn`, `bombBtn`), and mouse/pointer on the canvas (`canvasPointFromEvent`). Key bindings:
   - Move: Arrow keys or WASD
   - Fire: hold Space, hold the mouse button on the canvas, or hold the touch FIRE button (`wantsFire = keys['Space'] || firing`). Space's default action is suppressed on keydown.
   - Mouse: moves the ship to the cursor (`mouseActive`) and fires on click
   - Bomb: `X` or either Shift (`useBomb()`)
   - Pause: `P` or `Escape` (`togglePause()`)
8. Game state: `resetGame()` initializes the `player`, `bullets`, `enemies`, `enemyBullets`, `particles`, `powerUps`, and `boss` variables, plus `score`, `lives`, and `stage`.
9. Gameplay:
   - `update(dt)` — the per-frame simulation: movement, firing, enemy spawning, collisions, power-up pickup, scoring, and stage progression.
   - Power-ups (`maybeSpawnPowerUp`, `applyPowerUp`): `life` (+1 life, capped), `bomb` (+1, capped), `weapon` (raises weapon level to 3, then toggles between `vulcan` and `laser` and resets level to 1).
   - Weapons (`fireWeapon`): `vulcan` fires spread shots; `laser` fires piercing lanes (pierce 2 at level 3).
   - Scoring and chain: `addScore`, `breakChain`, multiplier display.
   - Bombs: `useBomb()`.
   - Losing a life: `loseLife()` applies a 1.5 s invulnerability window and screen shake; at zero lives `endGame()` runs.
10. Bosses: `spawnBoss()` fires once `stageKills >= KILLS_PER_STAGE`. `updateBoss()` moves the boss and drives telegraphed attack patterns from `BOSS_PATTERNS` (radial, aimed spread, columns, spiral, cross, homing, double ring). `killBoss()` awards 500 points, advances `stage`, and resets `stageKills`.
11. Rendering: `drawClouds`, `drawPlane`, `drawBossShip`, and `draw()`, then the `loop(now)` requestAnimationFrame loop.

## Persistence and state

- Best score is stored in `localStorage` under `skyfighter.bestScore` and written on game over when beaten.
- Mute, difficulty, and reduced-motion preferences are also persisted. Reduced motion defaults to the `prefers-reduced-motion` media query until the user sets it.
- Pausing is handled by `togglePause()`. The `loop(now)` rAF loop keeps running, but both `update()` and `draw()` are skipped while `paused` is true.

## Making changes

- Tuning changes usually belong in the constant tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`, `KILLS_PER_STAGE`, spawn probabilities in `maybeSpawnPowerUp`). Prefer editing those over hard-coding numbers in logic.
- Keep the game dependency-free and framework-free. Keep the single-file structure.
- Test manually in a browser: start a game on each difficulty, check that pause, bombs, power-ups, boss fights, and game over all work, and check touch controls if you changed input code. There is no automated test suite to run.
- Don't change the `localStorage` key names; existing players' saved data depends on them.

## Known gaps

- No tests, linting, or CI are configured.
- `README.md` contains no real project documentation.
