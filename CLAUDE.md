# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in a single HTML5 canvas page.

| File | Purpose |
| --- | --- |
| `index.html` | The entire game: markup, CSS (`<style>`, ~lines 10–359), and JavaScript (`<script>`, ~lines 422–1667). |
| `README.md` | Stub README (title only). |
| `CLAUDE.md` | This file. |

There is no build step, no package manager, no bundler, no test suite, and no server-side code. Everything is vanilla HTML/CSS/JS.

## Running and testing

- **Run:** open `index.html` directly in a browser, or serve the folder with any static server (for example `python3 -m http.server`).
- **Tests:** none exist. Verify changes by playing the game in a browser. For automated checks, Playwright is available in the cloud environment (see the environment notes), and the canvas can be driven through keyboard events.
- **Lint/format:** no tooling is configured. Keep the existing style (2-space indent, single quotes in JS, `'use strict'` inside the IIFE).

## Architecture of `index.html`

The script is one IIFE (`(function () { 'use strict'; ... })();`) with no globals. Major sections, in source order:

1. **DOM references**: `const xEl = document.getElementById(...)` for the HUD, overlay, touch controls, and boss bar.
2. **Persistence keys**: `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion` (all in `localStorage`). Renaming a key resets that player setting, so treat them as a stable interface.
3. **Adaptive performance**: `trackPerf(dt)` samples the last 45 frames and steps a `quality` level (0 full, 1 medium, 2 low) that throttles effects.
4. **Tuning data**:
   - `DIFFICULTIES`: spawn rate, enemy speed, enemy fire chance, starting `lives`, starting `bombs`, and `bossHpMul` for `easy`, `normal`, and `hard`.
   - `KILLS_PER_STAGE` (18): kills needed to advance a stage.
   - `THEMES`: six sky palettes, cycled per stage.
   - `ENEMY_TYPES`: `grunt`, `interceptor` (weaves), `tank` (4 HP, unlocks at stage 2).
   - `BOSSES`: six bosses (VANGUARD, BEHEMOTH, SPECTER, DREADNOUGHT, WRAITH, TITAN), each with its own colors and `hpMul`.
5. **Audio**: Web Audio helpers (`ensureAudio`, `beep`, `noiseBurst`, `panFor`). Audio is created lazily on the first user gesture, which browsers require.
6. **Input**: keyboard (`keys[e.code]`), mouse (steer and click to fire on the canvas), and touch (`joystickStart/Move/End`, FIRE and BOMB buttons).
7. **Game state**: module-level `let`s, reset by `resetGame()`. Key ones: `player`, `bullets`, `enemies`, `enemyBullets`, `particles`, `powerUps`, `boss`, `score`, `lives`, `bombCount`, `stage`, `kills`, `chain`, `multiplier`.
8. **Gameplay functions**: `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `fireWeapon`, `useBomb`, `applyPowerUp`, `updateBoss`, `killBoss`, `loseLife`, `endGame`, `togglePause`. The boss attack patterns live in `BOSS_PATTERNS` and the `fire*` helpers above it.
9. **Rendering**: `drawPlane`, `drawBossShip`, `drawClouds`, and `draw()`. Drawing is done with Canvas 2D only.
10. **Main loop**: `update(dt)` then `draw()`, driven by `loop(now)` through `requestAnimationFrame`.

### Gameplay rules worth knowing

- **Weapons:** `vulcan` (default) and `laser`, each with power levels 1–3. The weapon-swap power-up toggles the type.
- **Bombs:** limited per difficulty. A bomb clears enemy bullets, destroys all on-screen enemies (5 points each), and damages the boss by 24 HP. Triggered by X, Shift, or the touch BOMB button.
- **Chain multiplier:** consecutive kills raise `multiplier`. `breakChain()` resets it.
- **Power-ups:** `life`, `bomb`, and `weapon`, each with its own color.
- **Stages:** after `KILLS_PER_STAGE` kills, a boss spawns. Boss HP scales with stage (`70 + stage * 35`, times `hpMul` and difficulty `bossHpMul`).
- **Lives:** `loseLife()` runs a hit flash and screen shake, then grants 1.5 s of invulnerability (`player.invuln`). It calls `endGame()` when lives reach zero.
- **Timestep:** `dt` is clamped to 0.05 s in `loop()`, so a backgrounded tab does not jump forward.

### Controls (from the on-screen hint)

- Mouse: move to steer, click to fire.
- Arrows or WASD: move. Space: fire.
- X or Shift: bomb. P or Escape: pause.
- Touch: drag in the left zone to fly, tap FIRE, tap BOMB.

## Conventions and guidance

- **Keep it one file.** Put new code in `index.html` unless the user asks for a split. Splitting would change how the project is served, so ask first.
- **Keep the IIFE and `'use strict'`.** Do not add globals. Expose nothing on `window` unless needed.
- **Tuning changes go in the data tables** (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than being hard-coded in logic.
- **Respect reduced motion.** Effects gated by `reducedMotion` or `quality` must keep working when those flags change.
- **Keep the game playable on touch.** Any new control needs a touch path, and touch input uses `preventDefault` with `{ passive: false }`.
- **Accessibility:** announce important state changes through `announce()` (the `srLive` live region). Keep `aria` labels on buttons.
- **Canvas size:** the logical play area is `BASE_W` × `BASE_H` (480 × 720) and is scaled by `resize()`. Gameplay coordinates use these base units.
- **Do not add dependencies or a build step** without the user's approval; the project is intentionally dependency-free.

## Git and workflow

- Default working branch for this checkout: `claude/gifted-tesla-7ddww2`.
- Commit messages: short imperative summary, followed by a body when the change is non-trivial, matching the existing history (for example `Add Sky Fighter: ...`).
- Do not open pull requests unless the user asks for one.
- Verify gameplay changes in a browser before reporting them as done. Reading the code is not enough for changes to movement, collision, or timing.
