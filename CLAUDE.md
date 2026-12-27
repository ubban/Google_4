# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

A small, dependency-free single-page HTML5 canvas game, **Sky Fighter** (a Raiden-style vertical shoot-em-up).

- `index.html` — the entire game: markup, CSS (`<style>`), and JavaScript (`<script>`), all in one file (~58 KB).
- `README.md` — a placeholder; not documentation of the game.
- No package manager, build step, bundler, test suite, or linter is configured. There is no `package.json`.

## Running and verifying changes

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- There are no automated tests. Verify changes by playing the game in a browser: start a run, check the affected behavior, and check the browser console for errors.
- For mobile-related changes, test the touch controls (joystick, FIRE, BOMB) or use a device emulator.

## Code layout (inside `index.html`)

The game script is a single IIFE (`(function () { 'use strict'; ... })();`). Keep new code inside it so globals stay clean.

Major sections, roughly in file order:

- **DOM references** — `document.getElementById(...)` lookups at the top of the IIFE. Keep element IDs in the markup and these lookups in sync.
- **Storage keys** — `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion` (all `localStorage`). Renaming a key orphans players' saved data.
- **Adaptive performance** — `trackPerf` adjusts a `quality` level (0–2) from frame timings.
- **Config tables** — the main tuning knobs:
  - `DIFFICULTIES` — spawn rates, enemy speed and shot chance, starting `lives`/`bombs`, and `bossHpMul`.
  - `KILLS_PER_STAGE` — kills needed to advance a stage.
  - `THEMES` — per-stage sky/cloud/sun palettes.
  - `ENEMY_TYPES` — `grunt`, `interceptor`, `tank` (size, HP, speed, score, `minStage`).
  - `BOSSES` — boss names, colors, and HP multipliers (one per stage cycle).
  - `BOSS_PATTERNS` — boss bullet patterns (radial, spread, spiral, cross, homing, double ring).
- **Audio** — a Web Audio `sfx` object built from `beep` and `noiseBurst`. Audio starts lazily via `ensureAudio()` after a user gesture. A mute toggle is persisted.
- **Input** — keyboard (`keys` map keyed by `KeyboardEvent.code`), mouse (`mousemove`/`mousedown` on the canvas), and touch (`joystickStart`/`joystickMove`/`joystickEnd`, plus FIRE and BOMB buttons). Keyboard and joystick input take priority when active.
- **State and game logic** — `resetGame`, `update(dt)`, `spawnEnemy`, `spawnBoss`, `applyPowerUp`, `useBomb`, `fireWeapon`, `addScore`/`breakChain` (kill-chain multiplier), `loseLife`, `endGame`, `togglePause`.
- **Rendering** — `draw()`, `drawPlane`, `drawBossShip`, `drawClouds`, and the `loop(now)` requestAnimationFrame driver. `draw()` is the only place that should paint the canvas.
- **UI feedback** — HUD updates (`renderHearts`, `renderBombs`, `showComboPop`, `showStageBanner`), `screenShake`, `flashHit`/`flashBomb`, and `announce()` for screen-reader text via the `srLive` live region.

## Conventions

- Plain ES2015+ JavaScript and CSS. No frameworks, no external dependencies, no CDN imports. Keep the game working offline from a single file.
- Keep everything in `index.html` unless the user asks for a split. Don't add a build step.
- Tuning belongs in the config tables above rather than as magic numbers in logic.
- Respect the `reducedMotion` setting (it disables or softens screen shake, flashes, and similar effects) when adding new visual effects.
- Use the existing `sfx` helpers for sounds, and respect `muted`.
- Keep the touch and keyboard control schemes working together. Any new action needs both a keyboard binding and a touch affordance if it's meant for play.
- Update the on-screen `#controlsHint` text if you change controls.
- Keep the `aria-live` announcements and any new buttons accessible (labels, focus states).

## Gameplay quick reference

- Controls: mouse steers and clicks to fire; Arrows/WASD move; Space fires; X or Shift uses a bomb; P or Esc pauses.
- Mobile: drag the left zone to fly; tap FIRE and BOMB.
- Weapons: Vulcan and Laser, each with 3 power levels. Weapon power-ups advance the level, and past level 3 they switch weapons.
- Power-ups: `life`, `bomb`, `weapon`.
- Each stage ends with a boss fight (health bar) once `KILLS_PER_STAGE` kills are reached. Bosses cycle through `BOSSES` by stage number, and boss HP scales with stage and difficulty.

## Git and workflow

- Develop on the branch assigned to the session (currently `claude/gifted-tesla-7ig4ny`). Don't push to other branches without explicit permission.
- Commit messages should describe the change in plain words. Don't create pull requests unless asked.
- Before committing, open `index.html` in a browser (or otherwise run it) and confirm there are no console errors on load and that the change works.
