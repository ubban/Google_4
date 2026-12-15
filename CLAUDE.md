# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its only real content is **Sky Fighter**, a
Raiden-style vertical shoot-em-up built as a single-file HTML5 canvas game.

| File        | Purpose                                                        |
|-------------|----------------------------------------------------------------|
| `index.html`| The entire game: markup, CSS, and JavaScript (~1,670 lines)    |
| `README.md` | Placeholder title only                                         |

There is no build system, package manager, bundler, linter, or test suite. Nothing
needs to be installed. Open `index.html` in a browser (or serve the directory with any
static server) to play.

## Repository layout and history

- Default work branch for this session: `claude/gifted-tesla-hzrx7c`.
- History: `Initial commit`, then `Add Sky Fighter: Raiden-style vertical shoot-em-up game`.

## How `index.html` is organized

The file has three sections, in order:

1. **`<style>` (lines ~10–359)**: CSS for the canvas container, the pill-style HUD, the
   glassmorphic overlay card, the boss health bar, combo and stage banners, the
   low-health vignette, hit flash, touch controls, and reduced-motion variants.
2. **Markup (lines ~361–421)**: `#container` wraps `<canvas id="gameCanvas">`, the HUD
   (`#score`, `#best`, `#mult`, `#weaponStat`, `#hearts`, `#bombs`), the boss bar
   (`#bossBarWrap`), the top-bar buttons (`#muteBtn`, `#motionBtn`, `#pauseBtn`),
   touch controls (`#touchControls`, `#moveZone`, `#fireBtn`, `#bombBtn`), and the
   start/game-over overlay (`#overlay`, `#startBtn`, `#diffRow`).
3. **`<script>` (lines ~422–1667)**: all game logic, wrapped in a single
   `(function () { 'use strict'; ... })()` block with no modules. Key areas, roughly in file order:
   - **Persistence keys**: `skyfighter.bestScore`, `skyfighter.muted`,
     `skyfighter.difficulty`, `skyfighter.reducedMotion` (all in `localStorage`).
   - **Configuration tables**: `DIFFICULTIES` (easy / normal / hard: spawn rates,
     enemy speed, shoot chance, starting lives and bombs, boss HP multiplier),
     `KILLS_PER_STAGE` (18), `THEMES` (six stage palettes, indexed by `(stage - 1) % 6`),
     `ENEMY_TYPES`, `BOSSES`, and `BOSS_PATTERNS` (radial, aimed spread, columns,
     spiral, cross, homing, double ring).
   - **Audio**: a lazily created `AudioContext` (`ensureAudio`), with `beep`,
     `noiseBurst`, and stereo `panFor` helpers. Audio starts only after a user gesture.
   - **Input**: keyboard (`keydown`/`keyup` on `window`), mouse (`canvas` move/click),
     and touch (virtual joystick on the left, FIRE and BOMB buttons on the right).
   - **Simulation**: `resetGame`, `spawnEnemy`, `spawnBoss`, `update(dt)`,
     `updateBoss(dt)`, `fireWeapon`, `useBomb`, `applyPowerUp`, `addScore`/`breakChain`
     (kill-chain multiplier), `loseLife`, `killBoss`, `endGame`, `togglePause`.
   - **Rendering**: `draw()` plus helpers `drawPlane`, `drawBossShip`, `drawClouds`
     (parallax layers), `spawnExplosion`, `screenShake`, `flashHit`, `flashBomb`.
   - **Main loop**: `loop(now)` drives `requestAnimationFrame`, computes `dt`, and calls
     `update` then `draw`. `trackPerf` and `resize` handle timing and canvas sizing
     (base resolution `BASE_W = 480`, `BASE_H = 720`, scaled to fit).

## Gameplay summary (useful when changing balance or rules)

- Three difficulties; the choice is saved and applied on the next run.
- Weapons: Vulcan and Laser, each with 3 power levels, upgraded by power-ups.
- Bombs are limited per run (3 on easy, 2 on normal and hard) and clear the screen; they
  also damage bosses.
- Each stage is 18 kills. A stage ends in a multi-pattern boss fight with a health bar.
- Score multiplier increases with the kill chain and resets via `breakChain`.
- Power-ups include weapon level, bomb, and extra life.

## Controls

- Desktop: mouse to steer and click to fire, or Arrow keys / WASD to move, Space to
  fire, X or Shift to bomb, P or Esc to pause.
- Mobile: drag on the left side to fly, tap FIRE, tap BOMB.

## Working conventions

- **Keep it a single file** unless the user asks for a split. Keep CSS, markup, and JS
  in `index.html`.
- **No dependencies.** Do not add npm packages, CDN scripts, or frameworks without an
  explicit request.
- **Preserve the existing style**: 2-space indentation, `const`/`let`, plain functions,
  and short `function name()` helpers grouped by concern.
- **Test by playing.** There is no automated test suite. For any gameplay or rendering
  change, load `index.html` in a browser and verify the affected path (start, fire,
  bomb, boss, pause, game over, and mobile layout if touch code changed). Check the
  browser console for errors.
- **Respect the accessibility settings.** Any new screen shake, flash, or pulse effect
  must honor the reduced-motion toggle (`reducedMotion`, `skyfighter.reducedMotion`).
  Keep the `#srLive` live region updated for important announcements via `announce()`.
- **Persistence changes**: keep the `skyfighter.*` key names stable. Renaming a key
  silently resets players' saved best score, mute, difficulty, and motion settings.
  Wrap `localStorage` access in a way that still works if storage is unavailable.
- **Balance changes** belong in the config tables (`DIFFICULTIES`, `ENEMY_TYPES`,
  `BOSSES`, `BOSS_PATTERNS`) rather than being hard-coded into the update loop.

## Git and commits

- Develop on the branch assigned to the session. Do not push to other branches without
  explicit permission.
- Commit messages describe the change in the imperative mood. Multi-part changes use a
  summary line followed by a bulleted or paragraph body, as in the existing
  `Add Sky Fighter` commit.
- Do not open pull requests unless the user explicitly asks for one.
