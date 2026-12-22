# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this project is

Google_4 is a small static web project containing one game: **Sky Fighter**, a
Raiden-style vertical shoot-'em-up rendered on an HTML5 `<canvas>`.

- `index.html` — the entire game: markup, CSS, and JavaScript in one file (~1,670 lines).
- `README.md` — a placeholder; it has no setup or usage instructions.

There is no build step, package manager, bundler, test suite, linter, or CI
configuration. Do not invent one. To run the game, open `index.html` in a browser
(or serve the directory with any static file server).

## Layout of `index.html`

- **`<style>`** (~lines 10–360): dark color scheme, HUD pills, touch controls,
  overlay card, and animations. Uses `env(safe-area-inset-*)` for notched phones.
- **Body markup** (~lines 362–420): `#gameCanvas`, the HUD (`#score`, `#best`,
  `#mult`, `#weaponLvl`, `#hearts`, `#bombs`), the boss bar, combo/stage banners,
  top buttons (`#muteBtn`, `#motionBtn`, `#pauseBtn`), touch controls
  (`#joystickBase`, `#bombBtn`, `#fireBtn`), and the start/pause overlay
  (`#overlay`, `#startBtn`, difficulty buttons in `#diffRow`).
- **`<script>`** (~lines 422–1669): one IIFE containing all game logic.
  Roughly in order:
  - Config constants: `STORAGE_*` keys, `DIFFICULTIES`, `KILLS_PER_STAGE`,
    `THEMES`, `ENEMY_TYPES`, `BOSSES`, `BASE_W = 480`, `BASE_H = 720`.
  - Audio: `ensureAudio()`, `beep()`, `noiseBurst()` (Web Audio API, created lazily on first user gesture).
  - Input: keyboard (`keys[e.code]`), mouse/pointer, and touch joystick handling.
  - Game state and systems: `resetGame()`, `spawnEnemy()`, `spawnBoss()`,
    `maybeSpawnPowerUp()`, `fireWeapon()`, `useBomb()`, `applyPowerUp()`, `addScore()`/`breakChain()`.
  - Boss attack patterns: `BOSS_PATTERNS` and the `fire*` helpers.
  - Frame loop: `update(dt)`, `draw()`, `loop(now)` (driven by `requestAnimationFrame`).
  - Session flow: `loseLife()`, `endGame()`, `togglePause()`, `killBoss()`.

## Controls (as implemented)

| Action | Keyboard | Mouse / Touch |
|---|---|---|
| Move | Arrows or WASD | Mouse move; drag the left zone (touch) |
| Fire | Space (held) | Click; FIRE button (touch) |
| Bomb | X or Shift | BOMB button (touch) |
| Pause | P or Esc | ⏸ button |
| Mute / reduced motion | — | Top-bar buttons |

## Persistence

The game uses `localStorage` under these keys (defined near the top of the script):

- `skyfighter.bestScore`
- `skyfighter.muted`
- `skyfighter.difficulty`
- `skyfighter.reducedMotion`

Any change to these keys, or their value formats, affects players' saved data.
Keep reads and writes tolerant of missing or malformed values, as the existing
code does with `|| 0` / `|| 'normal'` fallbacks.

## Conventions

- **Single file.** Keep the game in `index.html` unless the user asks for a split.
  Do not add a build system, framework, or external dependencies without a clear request.
- **Vanilla JS, ES2017+ style.** Match the existing `const`/`let`, arrow functions,
  and IIFE scoping. Do not add globals; everything stays inside the IIFE.
- **Coordinates.** Game logic runs in the fixed `BASE_W × BASE_H` (480×720) space;
  `resize()` scales the canvas to the viewport. Use base-space units when adding
  entities or UI positions.
- **Time.** Updates take a `dt` argument; keep movement and timers frame-rate independent.
- **Accessibility.** Respect the reduced-motion setting for screen shake, flashes,
  and pulses (`reducedMotion`). Announce important state changes through the
  `#srLive` live region via `announce()`.
- **Audio.** Create `AudioContext` only after a user gesture (`ensureAudio()`), and
  honor the `muted` flag.

## Working on this repo

- Verify changes by loading `index.html` in a browser and playing through the
  affected path (start, combat, boss, pause, game over). There are no automated tests to run.
- Check both desktop (keyboard/mouse) and touch layouts when touching HUD, overlay,
  or control code, since both are implemented in the same file.
- Keep commits focused. Development happens on the branch named in the session
  instructions; do not push to other branches without explicit permission.
