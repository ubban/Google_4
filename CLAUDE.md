# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

A single-page HTML5 canvas game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up. The entire game lives in one file, `index.html` (inline `<style>` and one inline `<script>`, no external assets, no dependencies).

| File | Purpose |
| --- | --- |
| `index.html` | The whole game: markup, CSS, and JavaScript |
| `README.md` | Placeholder README (currently holds only a title and a stray timestamp line) |
| `CLAUDE.md` | This file |

## Running and verifying

- No build step, package manager, bundler, test suite, or linter exists. Do not invent `npm` or test commands.
- To run: open `index.html` in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- To verify a change, play the affected path in a browser (the `run` skill or Playwright work for this). Reading the code is not enough for gameplay changes.

## Code layout inside `index.html`

The script is one IIFE (`(function () { 'use strict'; ... })();`). Roughly, in file order:

1. **DOM references**: every element is looked up once by id at the top (`canvas`, `overlay`, HUD spans `score`/`best`/`mult`/`weaponName`/`weaponLvl`/`hearts`/`bombs`, touch controls, boss bar, etc.).
2. **Storage keys**: `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion` (all `localStorage`).
3. **Accessibility and perf**: `announce()` writes to a live region; `trackPerf()` adapts a `quality` level (0 full, 1 medium, 2 low) from frame times.
4. **Tuning data**:
   - `DIFFICULTIES` (`easy` / `normal` / `hard`): spawn timing, enemy speed, shoot chance, starting `lives`, starting `bombs`, `bossHpMul`.
   - `KILLS_PER_STAGE = 18`: kills needed before a boss spawns.
   - `THEMES`: six sky palettes cycled per stage.
   - `ENEMY_TYPES`: `grunt`, `interceptor` (weaving), `tank` (4 HP, unlocks at stage 2).
   - `BOSSES`: six boss designs (VANGUARD, BEHEMOTH, SPECTER, DREADNOUGHT, WRAITH, TITAN) with colors and `hpMul`.
5. **Audio**: a lazily created `AudioContext` (`ensureAudio()`), with `beep()` / `noiseBurst()` building an `sfx` object (shoot, laser, bomb, powerup, explosions, UI click).
6. **Input**: keyboard (`keys[e.code]`), touch joystick plus fire/bomb buttons, and mouse (desktop canvas aiming and firing).
7. **Game state and logic**: `resetGame()`, `spawnEnemy()`, `spawnBoss()`, `maybeSpawnPowerUp()`, `update(dt)`, `fireWeapon()`, `useBomb()`, `applyPowerUp()`, `loseLife()`, `endGame()`, `togglePause()`.
8. **Boss patterns**: `BOSS_PATTERNS` is an array of bullet-pattern functions (radial, aimed spread, columns, spiral, cross, homing, double ring); `updateBoss(dt)` cycles through them, and `killBoss()` advances the stage.
9. **Rendering**: `draw()`, plus helpers `drawPlane`, `drawBossShip`, `drawClouds` (parallax layers). `loop(now)` drives the frame loop.
10. **Start**: the `startBtn` click handler begins the run.

### Key gameplay rules (keep in sync when changing them)

- **Weapons**: two types, `vulcan` (spread shot) and `laser` (piercing lanes). Each has levels 1-3. A weapon power-up raises the level; past level 3 it toggles to the other weapon and resets to level 1.
- **Bombs**: `useBomb()` clears enemy bullets and enemies and deals 24 damage to a boss. Triggered by `X`, `Shift`, or the touch bomb button.
- **Lives and bombs** are capped per difficulty (`maxLives`, `maxBombs`). Life and bomb power-ups refill up to those caps.
- **Score multiplier**: a kill chain (`addScore`, `breakChain`) raises `mult`.
- **Stages**: a stage ends when its boss dies (`killBoss()`), then the next stage starts with the next theme and boss.
- **Game over**: `endGame()` records the best score and stage to localStorage.
- **Controls**: arrows/WASD move (read in `update`), `Space` fires, `X`/`Shift` bomb, `P`/`Esc` pause. Mouse steers the ship toward the cursor on the canvas and holds fire while pressed. Touch uses a left-side drag joystick plus FIRE and BOMB buttons.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Don't add a build step or dependencies without an explicit request.
- Keep the code style already in use: `const` by default, 2-space indentation, single quotes in JS, and `'use strict'` inside the IIFE.
- Stay inside the IIFE. Don't add globals; the only global hooks are the event listeners already present.
- Tuning changes belong in the constant tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`, `KILLS_PER_STAGE`), not hard-coded in logic.
- Respect the existing accessibility work: keep the `announce()` live-region messages in sync with state changes, and keep `reducedMotion` gating screen shake and motion effects.
- Keep touch support working. Any new input must have a keyboard path and, where relevant, a touch path.
- Don't change the storage key names. Changing them silently wipes players' saved best score, mute, difficulty, and motion settings.

## Git

- Develop on the branch named by the session (currently `claude/gifted-tesla-tynsc1`). Don't push to other branches without permission.
- Commit messages in this repo are short imperative subjects with a bulleted body describing the feature, as in the existing history.
- Don't open a pull request unless the user asks for one.
