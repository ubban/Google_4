# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

A small static web project containing one game: **Sky Fighter**, a Raiden-style
vertical shoot-'em-up rendered on an HTML `<canvas>`.

- `index.html` — the entire game: markup, CSS (`<style>`, ~lines 10–362), and
  JavaScript (`<script>`, starting ~line 422). There is no separate stylesheet or
  script file.
- `README.md` — a stub containing only the project title. Keep it short; don't
  treat it as a source of truth for behavior.

## Stack and tooling

- Plain HTML, CSS, and vanilla JavaScript. No framework, no bundler, no
  `package.json`, no dependencies to install.
- No build step, linter, or test suite is configured. Do not invent commands
  like `npm test` or `npm run build`; none exist.
- To run locally, open `index.html` in a browser, or serve the directory with any
  static server (e.g. `python3 -m http.server`).

## Code layout inside `index.html`

The script is one IIFE with `'use strict'`. Inside it, the rough sections are:

- **DOM references** — `document.getElementById(...)` lookups at the top.
- **Storage keys** — `STORAGE_*` constants (`skyfighter.bestScore`,
  `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`).
- **Config tables** — `DIFFICULTIES` (easy/normal/hard), `THEMES` (background
  palettes per stage), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES`
  (six bosses, cycled by stage), `KILLS_PER_STAGE`.
- **Audio** — `ensureAudio`, `beep`, `noiseBurst`, and an `sfx` object built on
  the Web Audio API. Audio is created lazily on the first user gesture.
- **Input** — keyboard (`keys[e.code]`), mouse on the canvas, and touch joystick
  plus fire/bomb buttons for mobile.
- **Game state and logic** — `resetGame`, `spawnEnemy`, `spawnBoss`,
  `update(dt)`, power-ups (`applyPowerUp`), weapons (`fireWeapon`, plus the
  boss pattern helpers `fireRadial`, `fireAimedSpread`, `fireColumns`,
  `fireSpiralBurst`), bombs (`useBomb`), and the combo/chain system.
- **Rendering** — `drawPlane`, `drawBossShip`, and the background/particle
  drawing used by the `loop(now)` requestAnimationFrame loop at the bottom.
- **Adaptive quality** — `trackPerf` samples frame times and steps a `quality`
  level (0 full, 1 medium, 2 low) to keep the frame rate up.

Game-wide constants such as the logical play area (`BASE_W = 480`,
`BASE_H = 720`, scaled by `resize()`) are defined near the related code.

## Conventions

- Keep everything in `index.html` unless there is a clear reason to split it.
  If you do split files, update this document to match.
- Match the existing style: 2-space indentation, single quotes in JS, `const` by
  default, arrow functions for callbacks, and `// ----------` section banners.
- Put new tunable values in the existing config tables (`DIFFICULTIES`,
  `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coding magic numbers in
  logic.
- Preserve accessibility hooks when changing UI: the `srLive` live region is
  used through `announce()`, and reduced-motion handling is controlled by the
  `reducedMotion` flag.
- Preserve touch support. Controls must keep working on phone-width viewports
  (the page sets `user-scalable=no` and uses `viewport-fit=cover`).
- Persistence goes through `localStorage` with the `skyfighter.*` keys. Wrap new
  storage access so the game still works if storage is unavailable (private
  browsing, blocked site data).

## Verifying changes

There are no automated tests. After editing the game:

1. Open `index.html` in a browser (or serve the directory) and check that the
   page loads without console errors.
2. Start a run, and exercise the code you changed: movement, firing, bombs,
   power-ups, stage transitions, boss fights, pause/mute, and game over.
3. Check the layout at a phone width and a desktop width.

Be explicit in summaries about what was and wasn't verified. Reading the code is
not the same as running the game.

## Git

- Develop on the branch assigned for this session, and push with
  `git push -u origin <branch>`. Don't push to other branches without permission.
- Don't open a pull request unless explicitly asked.
