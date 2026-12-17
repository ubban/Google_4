# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its only real content is **Sky Fighter**, a
Raiden-style vertical shoot-'em-up written as a single self-contained HTML5 canvas page.

- `index.html` (~1,670 lines): the entire game. CSS is in a `<style>` block, markup in the
  body, and all game logic in one IIFE inside a `<script>` block at the bottom.
- `README.md`: a one-line title. Keep it accurate if the project description changes.

There is no build system, package manager, bundler, test suite, or linter. Do not add
one unless the user asks for it.

## Running the project

Open `index.html` directly in a browser, or serve the directory with any static server, for
example `python3 -m http.server` from the repo root. No install step is needed.

## Code layout inside `index.html`

The script is one strict-mode IIFE. Roughly in order:

1. **DOM lookups**: every element is fetched once by id at the top of the script. If you add
   a UI element, add its id to the markup and grab it here.
2. **Persistence keys**: `localStorage` keys are prefixed `skyfighter.` (`bestScore`, `muted`,
   `difficulty`, `reducedMotion`). Storage reads and writes are not wrapped in try/catch today.
3. **Tuning tables**: `DIFFICULTIES`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`,
   `BOSSES`, and `KILLS_PER_STAGE`. Balance changes usually belong here, not in the logic.
4. **Audio**: `ensureAudio()`, `beep()`, `noiseBurst()`, and the `sfx` helpers. Audio is created
   lazily on the first user gesture, which browsers require.
5. **Input**: keyboard (`keys[e.code]`), a virtual joystick and fire/bomb buttons for touch,
   and mouse movement on the canvas.
6. **Game state and update**: `resetGame()`, `update(dt)`, the weapon and bomb functions, and
   `spawnEnemy()`/`spawnBoss()`. Bosses are driven by `BOSS_PATTERNS` (radial, aimed spread,
   spiral, cross, homing, and similar), advanced in `updateBoss(dt)`.
7. **Rendering**: `draw()`, `drawPlane()`, `drawBossShip()`, and `drawClouds()`. Rendering is
   pure canvas 2D with no sprites or image assets.
8. **Main loop**: `loop(now)` calls `trackPerf(dt)`, then `update` and `draw` while the game is
   running and not paused. `dt` is clamped to 0.05 s. `trackPerf` lowers a `quality` level
   (0 full, 1 medium, 2 low) when frame times slip, so keep expensive per-frame work bounded.

The game is always a single file. Do not split it into modules or add external assets unless
the user asks, because the single-file form is what makes it easy to open and share.

## Conventions

- **Keep it dependency-free.** Use vanilla JS and the canvas 2D API. Do not add libraries or
  CDN scripts without a clear reason.
- **Preserve the existing style.** Two-space indentation, single quotes in JS, `const` by
  default, and small named helper functions. Match the surrounding code.
- **Respect accessibility hooks.** The page has an ARIA live region (`srLive`) fed through
  `announce()`, a reduced-motion mode that disables screen shake and similar effects, and a
  pause button. New visual effects should honor `reducedMotion`.
- **Support touch and keyboard.** Any new control needs both a keyboard path and a touch path.
- **Mobile layout.** The viewport is locked (`user-scalable=no`) and the canvas scales to a
  480x720 base (`BASE_W`, `BASE_H`) via `resize()`. Verify layout changes at phone width.
- **Use the `skyfighter.` prefix** for any new `localStorage` key.

## Verifying changes

There are no automated tests. To check a change:

1. Open `index.html` in a browser and play through at least one stage.
2. Exercise the paths you touched: weapons and bombs, power-ups, a boss fight, pause and
   resume, difficulty switching, mute, and the reduced-motion toggle.
3. Check the touch controls at a phone-sized viewport, using browser devtools device emulation.
4. Watch the console for errors.

If you add logic that can be unit-tested in isolation, say so in your summary and propose a
test setup rather than adding a framework on your own.

## Git workflow

- Develop on the branch assigned for the session. Do not push to other branches without
  explicit permission.
- Write commit messages in the imperative mood with a short subject line. Describe the
  gameplay or UI change in the body, the way the existing commit does.
- Do not open pull requests unless the user asks for one.

## Notes for future changes

- Balance numbers are spread across the tuning tables. When you change difficulty, check
  all three difficulty entries and the boss `hpMul` values together.
- Boss patterns are functions that push bullets into a shared array. When you add a pattern,
  register it in `BOSS_PATTERNS` and confirm it stays within the screen bounds.
- The `quality` setting affects how many effects are drawn. Make sure a new effect still
  looks acceptable at quality level 2.
