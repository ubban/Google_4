# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this project is

**Sky Fighter** is a single-file, browser-based, Raiden-style vertical shoot-'em-up. There is no build step, no package manager, and no test suite.

- `index.html` — the entire game: inline CSS, markup, and one IIFE-wrapped `<script>` that holds all logic and rendering on a `<canvas>`.
- `README.md` — a placeholder stub.
- Git: development happens on `claude/gifted-tesla-sqocpf` (see the Git section below).

## Running it

Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`). Nothing needs to be installed.

## Layout of `index.html`

Top to bottom:

1. **Head** — viewport meta (no zoom, `viewport-fit=cover`), an inline SVG favicon, and `theme-color` `#0b1d3a`.
2. **`<style>`** — dark color scheme, full-viewport canvas centered with `max-width/max-height: 100%`, HUD as absolutely positioned pill chips, vignette and flash overlays, and touch control styling.
3. **Body markup** (around line 363) — the `#gameCanvas`, HUD elements (`#hearts`, `#bombs`, `#weaponStat`, `#multStat`, boss bar), start/pause overlay with `#controlsHint`, the difficulty buttons (`.diffBtn`), mute/motion/pause buttons, touch controls (`#moveZone`, `#fireBtn`, `#bombBtn`), and an `aria-live` region (`#srLive`).
4. **`<script>`** (around line 422) — one IIFE containing everything below.

### Script structure

- **Storage keys**: `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. All reads and writes go straight to `localStorage`.
- **Tuning tables** (all data-driven; prefer editing these over hard-coding numbers):
  - `DIFFICULTIES` — `easy` / `normal` / `hard`, controlling spawn rates, enemy speed and fire chance, starting `lives` and `bombs`, and `bossHpMul`.
  - `KILLS_PER_STAGE` — kills needed to advance a stage (18).
  - `THEMES` — six sky palettes that cycle per stage.
  - `ENEMY_TYPES` — `grunt`, `interceptor` (weaving), `tank` (4 HP, stage 2+).
  - `BOSSES` — six bosses (VANGUARD → TITAN) with colors and `hpMul`.
  - `BOSS_PATTERNS` and the `fire*` helpers — boss bullet patterns (radial, aimed spread, columns, spiral, cross, homing, double ring).
- **Adaptive quality**: `trackPerf` samples frame time and steps `quality` between 0 (full), 1 (medium), and 2 (low) to keep the frame rate up.
- **Audio**: a lazily created `AudioContext` (`ensureAudio`) with `beep` and `noiseBurst` helpers. Audio starts only after a user gesture.
- **Simulation**: `update(dt)` handles movement, firing, collisions, spawning, power-ups, and chain scoring (`addScore`, `breakChain`). `dt` is clamped to 50 ms.
- **Rendering**: `draw()` paints the sky, clouds, sprites (`drawPlane`, `drawBossShip`), particles, and HUD sync. `loop(now)` drives both via `requestAnimationFrame`.
- **Game state**: `resetGame`, `loseLife`, `killBoss`, `endGame`, `togglePause`. The best score is persisted in `endGame`.
- **Input**: keyboard (`keys[e.code]`), mouse (move to steer, hold to fire), and touch (left-side joystick, FIRE and BOMB buttons). `Space` is prevented from scrolling.

### Controls (from the in-game hint)

- Move: mouse, arrows, or WASD. Fire: Space or mouse button. Bomb: X or Shift.
- Pause: P or Escape. Mobile: drag left side to fly, tap FIRE, tap BOMB.

## Conventions

- **Keep it a single file** unless the user asks otherwise. The project is intentionally dependency-free and opens directly from disk.
- **No external dependencies or CDNs.** Use only browser-native APIs.
- **Preserve the IIFE.** Keep new globals out of `window`; attach listeners inside the wrapper.
- **Use the tuning tables** for balance changes rather than scattering literals through the update and draw code.
- **Respect accessibility hooks.** Changes that add visual shake, flashes, or motion should honor the `reducedMotion` setting and the `prefers-reduced-motion` media query. Announcements for screen readers go through `announce()`.
- **Keep touch and keyboard parity.** Any new action must work on both the keyboard and the touch controls.
- **Mobile first.** Layout must work at phone widths; the page uses `overflow: hidden` and `touch-action: none` on purpose, so do not add scrolling.
- **Mind performance.** This runs per frame on canvas. Avoid per-frame allocations in hot paths, and respect the `quality` level when adding effects.

## Verifying changes

There are no automated tests or linters. To verify a change:

1. Open `index.html` in a browser (or serve it locally) and check the browser console for errors.
2. Play through at least one stage, a boss fight, a life loss, and game over.
3. Check each difficulty, pause/resume, mute, and the reduced-motion toggle.
4. Check touch controls with a mobile-sized viewport, if the change touches input or layout.

## Git

- Develop on `claude/gifted-tesla-sqocpf`. Do not push to other branches without explicit permission.
- Keep commits focused. Write messages that describe the gameplay or code change.
