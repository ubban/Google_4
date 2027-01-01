# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small static web project. Its only real content is **Sky Fighter**, a
Raiden-style vertical shoot-'em-up rendered on a `<canvas>`.

| File         | Purpose                                                                 |
|--------------|-------------------------------------------------------------------------|
| `index.html` | The entire game: markup, CSS, and JavaScript in one file (~1670 lines). |
| `README.md`  | Minimal placeholder; currently a single timestamp line.                 |

There is no build step, no package manager, no dependencies, and no test suite.
Open `index.html` in a browser to play.

## Running and verifying changes

- Run locally by opening `index.html` directly, or serve the directory with any static
  server (e.g. `python3 -m http.server`).
- There are no automated tests or linters configured. Verify changes by playing the game
  in a browser, ideally at both desktop and mobile-sized viewports, since the game has
  touch controls.

## Architecture of `index.html`

The file is organized in three blocks:

1. **`<style>`** (approx. lines 10–361): layout, HUD, overlays, touch controls, and
   responsive sizing.
2. **`<body>` markup** (approx. lines 362–421): the `<canvas id="gameCanvas">`, HUD
   elements (score, best, multiplier, weapon, hearts, bombs), icon buttons (mute, reduced
   motion, pause), the start/game-over overlay, the difficulty selector, touch controls,
   and a screen-reader live region (`#srLive`).
3. **Single IIFE `<script>`** (approx. lines 422–1668), wrapped in `(function () { 'use strict'; ... })()`.
   Nothing is exposed on `window`; keep new code inside this scope.

### Main script sections

Roughly in file order:

- **DOM references and storage keys.** `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`,
  `STORAGE_REDUCED` are the `localStorage` keys under the `skyfighter.*` namespace.
- **Audio (`sfx`, `beep`, `noiseBurst`, `ensureAudio`).** Procedural sound via the Web Audio
  API; no audio files. Audio is created lazily on the first user gesture.
- **Config tables.**
  - `DIFFICULTIES` (`easy` / `normal` / `hard`): spawn rates, enemy speed and fire chance,
    starting lives and bombs, and boss HP multiplier.
  - `THEMES`: background palettes cycled per stage.
  - `ENEMY_TYPES`: `grunt`, `interceptor` (weaving), and `tank` (4 HP).
  - `BOSSES`: six bosses (VANGUARD → TITAN), each with colours and an `hpMul`.
  - `KILLS_PER_STAGE = 18`.
- **Adaptive quality.** `trackPerf` samples frame times and steps a `quality` level (0–2)
  that reduces visual effects when the frame rate drops.
- **Input.** Keyboard (arrows/WASD to move, Space to fire, X/Shift for bomb, P/Esc to
  pause), mouse (canvas follows the pointer, mouse button fires), and touch (on-screen
  joystick in `#moveZone`, fire and bomb buttons).
- **Game state and loop.** `resetGame()` initializes state. `update(dt)` advances the
  simulation, `draw()` renders, and `loop(now)` drives both via `requestAnimationFrame`.
  `dt` is clamped to 50 ms. Updates and draws only run when `running && !paused`.
- **Weapons and power-ups.** Two weapons, `vulcan` and `laser`. Each has levels 1–3; a
  `weapon` power-up levels up the current weapon and, once maxed, switches to the other one
  (`applyPowerUp`). Power-up types: `life`, `bomb`, `weapon`.
- **Bosses.** `BOSS_PATTERNS` is a per-boss list of bullet-pattern functions
  (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`,
  `fireHomingSeeded`, `fireDoubleRing`). `updateBoss`, `killBoss`, and the boss HP bar
  (`bossBarWrap`) handle the encounter.
- **Scoring.** `addScore` applies the multiplier, and `breakChain` resets it when the
  player is hit. `endGame` writes the best score to `localStorage`.
- **Drawing.** `drawPlane`, `drawBossShip`, `drawClouds`, and `draw()` produce everything
  on the canvas; there are no image assets.

### Accessibility and preferences

- Reduced motion can be set from the OS (`prefers-reduced-motion`) or toggled with the
  motion button; the choice persists in `localStorage`. Screen shake, flashes, and pulses
  are gated on this setting.
- `announce(text)` writes to `#srLive` for screen readers.
- Mute state and difficulty persist across reloads.

## Conventions

- Keep everything in `index.html` unless there is a clear reason to split it. If files are
  split later, update this document.
- Use `const`/`let`, ES2017+ syntax, and the existing naming style (camelCase for
  functions and variables, UPPER_SNAKE_CASE for config constants).
- Tune gameplay through the config tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`,
  `BOSS_PATTERNS`) rather than hard-coding magic numbers in update logic.
- Preserve the `skyfighter.*` `localStorage` key names so existing players keep their
  best score and settings.
- Canvas logical size is `BASE_W = 480` × `BASE_H = 720`; `resize()` scales it to the
  viewport. Coordinates in game logic use this base size.
- Don't add external dependencies, CDN links, or network calls without a discussion; the
  game is intentionally a single offline file.

## Git workflow

- Default development branch for this task series: `claude/gifted-tesla-qb5mu3`.
- Commit messages should be short and imperative, with a body when the change needs
  explanation.
