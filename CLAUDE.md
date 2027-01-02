# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up built as a
single-file HTML5 canvas game. There is no build step, no package manager, and no
test suite.

Files:

- `index.html` — the entire game: markup, inline `<style>`, and one inline `<script>`
  (an IIFE with `'use strict'`).
- `README.md` — minimal placeholder.
- `CLAUDE.md` — this file.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static
  server (e.g. `python3 -m http.server`).
- There are no automated tests or linters configured. Verify changes by playing the
  game in a browser, checking the console for errors, and exercising the affected
  feature on desktop keyboard and on a touch-sized viewport.

## Architecture of `index.html`

The script is organized by comment-banner sections, in roughly this order:

1. **DOM references** — `const xEl = document.getElementById(...)` for every HUD,
   overlay, and touch-control element. IDs in the markup must stay in sync with these.
2. **Persistence keys** — `skyfighter.bestScore`, `skyfighter.muted`,
   `skyfighter.difficulty`, `skyfighter.reducedMotion` in `localStorage`. Changing a key
   name silently resets that user setting, so treat them as a stable contract.
3. **Adaptive performance** — `trackPerf()` samples frame times and steps a `quality`
   level (0–2) up or down to keep frame rate acceptable.
4. **Audio** — a lazily created `AudioContext` (`ensureAudio()`), with `beep()` and
   `noiseBurst()` as the only sound primitives. Sound is muted via the `muted` flag.
5. **Tunables** — the data tables that drive balance:
   - `DIFFICULTIES` (`easy` / `normal` / `hard`): spawn timing, enemy speed, enemy fire
     chance, starting `lives` and `bombs`, and `bossHpMul`.
   - `KILLS_PER_STAGE` (18): kills needed to trigger a boss.
   - `THEMES`: six sky palettes, cycled by stage.
   - `ENEMY_TYPES`: `grunt`, `interceptor` (weaving), `tank` (4 HP, from stage 2).
   - `BOSSES`: six boss designs (VANGUARD → TITAN), each with an `hpMul`.
6. **HUD and feedback** — hearts, bomb pips, combo popups, stage banner, screen shake,
   hit flash, bomb flash. Screen effects should respect `reducedMotion`.
7. **Input** — keyboard, touch joystick plus fire/bomb buttons, and mouse on the canvas.
   Controls are listed below.
8. **Game state** — `resetGame()` initializes the module-level `let` variables
   (`score`, `lives`, `stage`, `kills`, `paused`, `gameOver`, …) and entity arrays.
9. **Drawing helpers** — `drawPlane()` and `drawBossShip()` draw procedural vector
   art; there are no image assets.
10. **Spawning** — `spawnEnemy()`, `spawnBoss()`, `maybeSpawnPowerUp()`, and
    `spawnExplosion()`.
11. **Combat and scoring** — `addScore()` with a kill-chain multiplier that `breakChain()`
    resets, `fireWeapon()` (Vulcan/Laser, 3 power levels), and `useBomb()` (clears the
    screen and damages bosses).
12. **Update loop** — `update(dt)` advances entities, collisions, and stage progression;
    `applyPowerUp()` handles `life`, `bomb`, and `weapon` pickups.
13. **Boss system** — `BOSS_PATTERNS` is an array of bullet-pattern functions
    (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`,
    `fireHomingSeeded`, `fireDoubleRing`); `updateBoss()` and `killBoss()` manage phases.
14. **Game flow** — `loseLife()`, `endGame()` (writes the best score), `togglePause()`.
15. **Render and loop** — `draw()` and `loop(now)`, driven by `requestAnimationFrame`.
    The loop is started once at the bottom of the script.

## Controls

| Action        | Keyboard                         | Touch                 |
|---------------|----------------------------------|-----------------------|
| Move          | Arrow keys or `W` `A` `S` `D`    | Left-side joystick    |
| Fire          | `Space` (held)                   | Fire button (held)    |
| Bomb          | `X` or `Shift`                   | Bomb button           |
| Pause         | `P` or `Esc`                     | —                     |

Space is suppressed from page scrolling. The mouse moves the ship when over the canvas
and fires on `mousedown`.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Do not add a build
  step, bundler, or dependencies without an explicit request.
- Preserve the single IIFE and `'use strict'`. Add new state as `let` variables in the
  game-state section, and reset them in `resetGame()`.
- Balance changes belong in the tunables tables (`DIFFICULTIES`, `ENEMY_TYPES`,
  `BOSSES`, `BOSS_PATTERNS`), not scattered through logic.
- Use `dt`-scaled movement in `update()` so gameplay speed is frame-rate independent.
- Any new visual effect that shakes or flashes the screen must check `reducedMotion`.
- Any new persistent setting gets a `skyfighter.*` localStorage key, following the
  existing naming.
- Keep the accessibility hooks intact: `srLive` announcements via `announce()`, and
  the reduced-motion toggle.

## Git

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-v3ui13`).
- Write commit messages in the imperative mood with a short summary line, followed by a
  body that explains the gameplay or code change when it is not obvious.
- Do not open pull requests unless the user asks for one.
