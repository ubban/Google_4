# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a small static project. Its only real content is **Sky Fighter**, a
Raiden-style vertical shoot-em-up written as a single self-contained HTML5 canvas
page.

| File        | Purpose                                                                 |
|-------------|-------------------------------------------------------------------------|
| `index.html`| The entire game: markup (~360 lines), CSS (`<style>`), and JS (`<script>`), about 1,670 lines total |
| `README.md` | Placeholder title only                                                  |

There is **no build step, no package manager, no test suite, no linter, and no CI**
configuration. Do not add tooling unless the user asks for it.

## Running the game

Open `index.html` directly in a browser, or serve the folder with any static server
(for example `python3 -m http.server`). Nothing needs to be installed.

## Code layout inside `index.html`

- **`<style>`** (around lines 10–360): all visual styling. Layout is a fixed
  `480×720` logical playfield (`BASE_W`, `BASE_H`) that scales to the viewport.
- **Markup** (around lines 362–430): `#container` holds the `<canvas id="gameCanvas">`,
  the HUD (`#hud`), boss bar, combo/stage banners, top-bar buttons (mute, reduced
  motion, pause), touch controls (`#touchControls`), and the start/game-over
  `#overlay`.
- **Script** (starts around line 422): one IIFE `(function () { ... })()` that holds
  all state and logic. Nothing is exported and nothing is global.

Key sections of the script, in file order:

1. **Constants** — `STORAGE_*` keys, `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES`
   (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES`.
2. **Persistence and settings** — best score, mute, difficulty, and reduced-motion
   preference, all in `localStorage`.
3. **Audio** — a lazily created `AudioContext` (`ensureAudio`) with synthesized
   effects through `beep` / `noiseBurst` and a named `sfx` table.
4. **HUD helpers** — hearts, bombs, combo pops, stage banners, screen shake, hit flash.
5. **Input** — keyboard (`keys` map), touch joystick and buttons, and mouse. Input is
   handled in `keydown`/`keyup`, the touch listeners, and the canvas mouse listeners.
6. **Game state and lifecycle** — `resetGame`, `update(dt)`, `loseLife`, `endGame`,
   `togglePause`.
7. **Entities and combat** — `spawnEnemy`, `spawnBoss`, `fireWeapon`, `useBomb`,
   `applyPowerUp`, and the boss attack patterns in `BOSS_PATTERNS`, driven by `updateBoss`.
8. **Rendering** — `draw()` and its helpers (`drawPlane`, `drawBossShip`,
   `drawClouds`), called from the `loop(now)` requestAnimationFrame loop.

### Game rules to keep in mind

- Difficulty (`easy` / `normal` / `hard`) changes spawn rate, enemy speed, enemy
  fire chance, starting lives and bombs, and boss HP multiplier. Edit the
  `DIFFICULTIES` table rather than hard-coding values elsewhere.
- Stages advance every `KILLS_PER_STAGE` kills, and each stage reuses a `THEMES` entry.
  A boss appears at stage transitions.
- Kills build a combo chain. `breakChain` resets it, and the chain multiplies score.
- Weapons: Vulcan and Laser, each with power levels. Power-ups include weapon upgrade,
  bomb, and extra life.
- Controls: arrows or WASD to move, Space to fire (hold, or the on-screen FIRE button),
  X / Shift / BOMB to use a bomb, P / Esc to pause.

## Conventions

- **Keep it one file.** The project is deliberately a single HTML page. Put new
  markup, styles, and script in `index.html` unless the user asks for a split.
- **Plain JavaScript, no dependencies.** Do not introduce frameworks, bundlers, or
  CDN libraries without asking.
- **Stay inside the IIFE.** Do not add globals. Expose nothing unless it is required.
- **Keep the existing style.** Use `const` by default, `let` for mutable state,
  two-space indentation, single quotes, and the naming already used (`SCREAMING_CASE`
  for constant tables, `camelCase` for functions and state).
- **Preserve persistence keys.** `skyfighter.bestScore`, `skyfighter.muted`,
  `skyfighter.difficulty`, and `skyfighter.reducedMotion` are user data in `localStorage`.
  Renaming them silently resets players' saved progress.
- **Respect reduced motion.** Any new screen shake, flash, or pulse effect should check
  the `reducedMotion` flag, as the existing ones do.
- **Keep the layout responsive.** The game must work on both desktop and touch
  devices. Test any HUD or control change at phone width as well as desktop width.
- **Accessibility.** Announce important state changes through `announce()` (the
  `#srLive` live region), and keep button `title` / label text meaningful.

## Verifying changes

There is no automated test harness, so verify by hand:

1. Open `index.html` in a browser (or serve it statically) and check the browser console
   for errors.
2. Play through a start → game over cycle on at least one difficulty.
3. For gameplay changes, exercise the affected path directly (for example, bombs for
   bomb changes, a boss fight for boss changes, the pause key for pause changes).
4. For layout changes, check desktop and a narrow touch-sized viewport.

If a change adds real logic that is hard to verify by hand, it is reasonable to suggest
extracting it into a small testable function, but do not restructure the file unprompted.

## Git

- Default development branch for this session: `claude/gifted-tesla-6p8i47`.
- Commit with clear messages that describe the gameplay or code change.
- Do not open a pull request unless the user asks for one.
