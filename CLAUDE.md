# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in a browser canvas.

| File | Purpose |
| --- | --- |
| `index.html` | The entire game: markup, CSS (`<style>`, lines 10–359), and JavaScript (`<script>`, lines 422–1667). |
| `README.md` | Placeholder title only. |

There is no build step, no package manager, no bundler, no test suite, and no linter configured. Do not add one unless asked.

## Running it

Open `index.html` directly in a browser, or serve the folder with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000/
```

## Architecture of `index.html`

Everything runs inside a single IIFE in the inline `<script>`. Major sections, in source order:

- **DOM refs**: `document.getElementById(...)` lookups for the canvas, HUD, overlay, touch controls, and boss bar.
- **Persistence keys**: `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion` in `localStorage`. Reads and writes are direct; keep them guarded if you touch them, since storage can be unavailable.
- **Perf / quality**: `trackPerf(dt)` samples frame times and sets `quality` (0 full, 1 medium, 2 low) to reduce effects on slow devices.
- **Config tables**: `DIFFICULTIES` (spawn rates, enemy speed, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (background palettes per stage), `ENEMY_TYPES` (grunt, interceptor, tank), and `BOSSES` (six boss designs, cycled by stage).
- **Audio**: Web Audio API via `ensureAudio()`, with `beep()`, `noiseBurst()`, and a `sfx` object. Audio is created lazily on first user gesture.
- **Rendering**: `drawPlane`, `drawBossShip`, and `draw()`. Fixed logical size `BASE_W × BASE_H = 480 × 720`, scaled to the window by `resize()` (max scale 1.6).
- **Input**: keyboard (`keys` map by `e.code`), mouse (`mouseTarget`), and touch (virtual joystick, fire and bomb buttons). Touch is enabled when `isTouchDevice` is true.
- **Simulation**: `update(dt)` advances entities. `resetGame()` initializes state, `endGame()` shows the game-over overlay, and `togglePause()` handles pause.
- **Loop**: `loop(now)` clamps `dt` to 50 ms, then calls `update` and `draw` while `running && !paused`.

### Controls

- Move: arrow keys or WASD, mouse, or touch joystick.
- Fire: hold Space (or the fire button on touch).
- Bomb: `X` or Shift.
- Pause: `P` or `Escape`.

## Conventions

- **Keep it one file.** New game code goes into the existing inline `<script>`, and styles into the existing `<style>` block, unless the user asks for a split. Don't introduce external dependencies or CDN links.
- **Use the existing config tables** (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) for tuning values instead of hard-coding numbers in logic.
- **Respect reduced motion.** There is a `reducedMotion` setting, which adds the `reduced-motion` body class. New visual effects like shake, flash, or pulse should honor it.
- **Keep screen-reader announcements working.** Use the existing `announce(text)` helper, which writes to the `#srLive` live region, for important state changes.
- **Preserve the mobile layout.** The game scales to any viewport and has touch controls. Test any HUD or layout change at phone width.
- **Don't break saved state.** Changing a `skyfighter.*` key name or its value format will silently reset players' best score or settings.

## Verification

No automated tests exist. For changes to game logic or rendering:

1. Load `index.html` in a browser and start a run on each difficulty.
2. Check the affected feature directly: the HUD, pause and resume, game over, and the best-score update.
3. If a Playwright-capable environment is available, a headless smoke test that loads the page and checks for console errors is a reasonable lightweight check.

Say plainly in your summary what you did and did not verify.

## Git

- Develop on the branch assigned for the session. Do not push to other branches without permission.
- Do not open a pull request unless explicitly asked.
