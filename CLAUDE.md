# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a static, dependency-free browser game: **Sky Fighter**, a Raiden-style
vertical shoot-em-up. The whole game lives in a single file, `index.html`
(inline `<style>`, markup, and one IIFE-wrapped `<script>`, roughly 1,670 lines).
There is no build step, no package manager, and no test suite.

Files:

- `index.html` - the entire game (HTML, CSS, JS, canvas rendering, audio, input).
- `README.md` - a placeholder; currently only a title and a timestamp.
- `CLAUDE.md` - this file.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static
  server (for example `python3 -m http.server` and visit `/index.html`).
- There are no tests, linters, or build commands. Verify changes by loading the
  game in a browser and playing through the affected path. Headless Chromium is
  available in the cloud environment via Playwright (see the environment notes)
  and is a good way to check for console errors.
- Do not add a build system, bundler, or npm dependencies unless the user asks.
  Keeping the game as one self-contained file is a deliberate choice.

## Code layout inside `index.html`

The script is one IIFE (`(function () { 'use strict'; ... })();`). Roughly, in order:

1. **DOM references**: `const xxxEl = document.getElementById(...)` for HUD,
   overlay, touch controls, and buttons.
2. **Persistence keys and config**: `STORAGE_*` keys (`skyfighter.*`), `DIFFICULTIES`,
   `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES`.
3. **Audio**: `ensureAudio()`, `beep()`, `noiseBurst()`, and the `EXPLODE_SFX` map.
   Audio is created lazily on the first user gesture.
4. **HUD and effects**: `renderHearts`, `renderBombs`, `flashHit`, `showComboPop`,
   `showStageBanner`, `screenShake`, and the accessibility helper `announce()`.
5. **Layout and input**: `resize()` (fixed `BASE_W = 480`, `BASE_H = 720` logical
   space), joystick handling for touch, pointer mapping via `canvasPointFromEvent`
   (mouse steers, click fires), and the keyboard handler (`keys[e.code]`; arrows or
   WASD move, `Space` fire, `X`/`Shift` bomb, `P`/`Esc` pause).
6. **Game state**: `resetGame()` initializes everything. `update(dt)` is the per-frame
   simulation: spawning, movement, collisions, scoring, stage progression.
7. **Weapons and bosses**: `fireWeapon()`, `applyPowerUp()`, the `fire*` pattern
   helpers, `BOSS_PATTERNS`, `updateBoss()`, `killBoss()`.
8. **Lifecycle**: `loseLife()`, `endGame()`, `togglePause()`.
9. **Rendering**: `draw()` plus the sprite helpers `drawPlane`, `drawBossShip`,
   `drawClouds`. Drawing is pure canvas 2D; there are no image assets.
10. **Main loop**: `loop(now)` clamps `dt` to 0.05 s, calls `update` then `draw`,
    and runs under `requestAnimationFrame`. The start button handler is at the bottom.

Keep new code in the matching section. Prefer adding constants to the config block
rather than hard-coding numbers in logic.

## Conventions

- **Single file, vanilla JS, ES2015+ syntax** inside the existing IIFE. Do not
  introduce modules, frameworks, or external CDN scripts without an explicit request.
- Keep `'use strict'` and the IIFE wrapper. Do not leak globals.
- Match the existing style: two-space indentation, single quotes, `const`/`let`,
  arrow functions for callbacks, and short helper functions with descriptive names.
- Game balance lives in `DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, and `BOSS_PATTERNS`.
  Change tuning there, not in the update loop.
- Time-based logic uses `dt` in seconds, scaled from `loop()`. Do not tie movement
  to frame count.
- Persisted player settings use `localStorage` with the `skyfighter.` prefix. Wrap
  new storage reads and writes defensively, since storage can be blocked (private
  windows, strict browser settings) and the game must still run without it.
- Accessibility features already exist: reduced motion (`skyfighter.reducedMotion`,
  defaulting to `prefers-reduced-motion`), the `srLive` live region via `announce()`,
  and mute. Preserve them when changing effects, and gate heavy screen shake or flashes
  on the reduced-motion setting.
- Touch support is detected at runtime (`isTouchDevice`). Any new control needs
  both keyboard and touch paths, or a clear reason it is keyboard-only.

## Working in this repo

- Development branch for this work: `claude/gifted-tesla-ng03l5`. Do not push to
  other branches without explicit permission.
- Commit messages should describe the gameplay or code change in the imperative
  mood, with the standard attribution trailers the session asks for.
- Make small, focused commits. Since the game is one file, a diff can look large
  for a small change; review it carefully and avoid reformatting untouched code.
- Do not commit generated or local artifacts (screenshots, Playwright output,
  `node_modules`). If you need them for verification, keep them outside the repo.

## Known gaps

- No automated tests or CI. Regressions are caught only by manual play, so test
  the specific path you changed (stage transitions, boss phases, bomb, pause,
  game over, difficulty switch, mute) before finishing.
- `README.md` is a placeholder. Expand it if the user asks for project docs.
