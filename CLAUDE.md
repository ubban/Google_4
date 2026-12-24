# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a small, single-page HTML5 canvas game called **Sky Fighter** — a Raiden-style vertical shoot-em-up. There is no build system, no package manager, no test suite, and no dependencies.

Files:

- `index.html` (~1,670 lines) — the entire game: inline `<style>`, markup, and one inline `<script>` wrapped in an IIFE.
- `README.md` — a one-line title only.
- `.git/` — the repository. Default branch is `main`; active development branch is `claude/gifted-tesla-hq58ia`.

## Running it

No build step. Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`) and visit it. Nothing needs to be installed.

## Code layout (inside `index.html`)

- **Markup (`<body>`, ~line 361)**: `#container` holds the `#gameCanvas`, HUD (`#hud`: score, best, multiplier, weapon, hearts, bombs), boss bar, combo/stage banners, top-bar buttons (mute, reduced-motion, pause), touch controls (`#touchControls`: move zone, joystick, FIRE, BOMB), and the start/game-over `#overlay` with difficulty buttons.
- **Script (~line 422)**: one IIFE. Sections, in source order:
  - Constants: `STORAGE_*` keys, `DIFFICULTIES`, `KILLS_PER_STAGE` (18), `THEMES` (six stage backdrops), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six boss definitions), `BOSS_PATTERNS` (per-boss bullet patterns).
  - Audio: lazily created `AudioContext` via `ensureAudio()`, with `beep()` / `noiseBurst()` helpers and an `sfx` object. Respects the mute toggle.
  - HUD helpers: `renderHearts`, `renderBombs`, `showComboPop`, `showStageBanner`, `screenShake`, `announce` (screen-reader live region).
  - Input: keyboard (`keys[e.code]`), mouse (steer and fire on canvas), and touch (joystick + fire/bomb buttons). Mobile controls appear only on touch devices.
  - Game state and loop: `resetGame()`, `update(dt)`, `draw()`, `loop(now)`, plus `togglePause()`, `endGame()`, `loseLife()`.
  - Entities: `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `spawnExplosion`, `drawPlane`, `drawBossShip`, `updateBoss` / `killBoss`.
  - Weapons and bullets: `fireWeapon()` (Vulcan and Laser, each with 3 levels), `useBomb()` (clears the screen and damages bosses), `applyPowerUp()`.
- **Persistence (`localStorage`)**: `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. Keep these keys stable; changing them silently resets players' saved settings and best score.

## Game rules worth knowing

- **Difficulty** (`DIFFICULTIES`): `easy`, `normal` (default), `hard` — they set spawn rate, enemy speed, enemy fire chance, starting lives, starting bombs, and boss HP multiplier.
- **Stages**: a stage ends after `KILLS_PER_STAGE` (18) kills, which triggers that stage's boss (about 1.2s after a warning banner). Defeating the boss advances `stage` and the backdrop from `THEMES`. Tanks appear from stage 2; grunts and interceptors from stage 1.
- **Bosses**: their HP scales by `hpMul` and the difficulty's `bossHpMul`. Each boss has its own attack pattern set in `BOSS_PATTERNS`.
- **Power-ups** (`maybeSpawnPowerUp`): extra life (6%), bomb (8%), weapon upgrade (20%). A weapon upgrade raises level 1→3, then toggles Vulcan ↔ Laser.
- **Score**: base points per enemy, multiplied by a kill-chain combo (`addScore`, `breakChain`).
- **Reduced motion**: defaults to the OS `prefers-reduced-motion` setting. It disables screen shake, hit flash, and pulse effects.

## Conventions

- Keep the game in a single self-contained `index.html` unless the user asks for a restructure. Don't introduce a build step, bundler, or framework without an explicit request.
- Follow the existing style: 2-space indentation, `const`/`let`, small named functions, and constants in `UPPER_SNAKE_CASE`.
- Game coordinates are in a fixed `BASE_W × BASE_H` (480 × 720) space; `resize()` scales the canvas to the viewport. Use these base units for new positions, speeds, and sizes.
- Time-based movement uses the `dt` passed into `update(dt)`. Don't hard-code per-frame increments.
- Any new sound must go through `ensureAudio()` and respect `muted`. Any new screen effect must respect `reducedMotion`.
- Keep touch and keyboard controls in parity when adding new actions.

## Verifying changes

There are no automated tests or linters. To verify a change:

1. Open `index.html` in a browser (or serve the folder) and check the browser console for errors.
2. Play through: start, fire, bomb, pick up power-ups, reach a stage transition, and defeat or lose to a boss.
3. Check the pause (`P`/`Esc`), mute, reduced-motion, and difficulty toggles.
4. For layout changes, check a narrow viewport and a touch-emulated viewport.

## Git

- Develop on `claude/gifted-tesla-hq58ia`; don't push to `main` without explicit permission.
- Write commit messages in the imperative mood, with a short summary line and a body that explains the change, matching the style of existing commits.
