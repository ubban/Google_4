# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser.

Files:

- `index.html` — the entire game: markup, CSS (`<style>`), and game logic (`<script>`), in one self-contained file (~1,670 lines). No build step, no dependencies.
- `README.md` — minimal placeholder.

There is no `package.json`, bundler, test suite, linter, or CI config. Nothing needs to be installed.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000/
```

## Architecture of `index.html`

The game is a single `<canvas id="gameCanvas">` driven by a `requestAnimationFrame` loop (`loop(now)` → `update(dt)` → `draw()`). Keep these conventions in mind when editing:

- **DOM refs** are grabbed once at the top of the `<script>` block (`canvas`, `overlay`, HUD elements, touch controls, etc.). Add new element lookups there, not inside hot paths.
- **Tunable data** lives in constants near the top of the script:
  - `DIFFICULTIES` — `easy` / `normal` / `hard` spawn rates, enemy speed, shoot chance, lives, bombs, boss HP multiplier.
  - `KILLS_PER_STAGE` — kills needed before a boss spawns (`stageKills >= KILLS_PER_STAGE`, ~line 1204).
  - `THEMES` — six sky palettes, selected by `(stage - 1) % THEMES.length`.
  - `ENEMY_TYPES` — `grunt`, `interceptor`, `tank` (with `minStage` gating).
  - `BOSSES` — six boss designs, selected by `(stage - 1) % BOSSES.length` in `spawnBoss()`. Boss HP is `(70 + stage * 35) * difficulty.bossHpMul * design.hpMul`.
- **Persistence** uses `localStorage` with `skyfighter.*` keys (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Reads and writes are direct; keep that in mind if you change storage behavior, since private/blocked storage can throw.
- **Audio** is generated with the Web Audio API (`ensureAudio`, `beep`, `noiseBurst`, the `sfx` table). No audio files. Audio is created lazily on first user gesture; do not construct `AudioContext` at load time.
- **Input** is handled in three places: keyboard (`keydown`/`keyup` into a `keys` map), mouse on the canvas, and touch (virtual joystick in `moveZone`, plus `fireBtn` / `bombBtn`).
- **Accessibility/perf**: `reducedMotion` (honors `prefers-reduced-motion` and a user toggle) and an adaptive `quality` level driven by `trackPerf(dt)` that reduces effects when frame times are slow. Live status messages go through `announce()` into the `srLive` region.
- **Rendering helpers**: `drawPlane`, `drawBossShip`, `drawClouds`. Boss attack patterns are the `fire*` functions (`fireRadial`, `fireAimedSpread`, `fireCross`, `fireHomingSeeded`, etc.) called from `updateBoss`.

### Controls (for reference when testing)

- Move: arrow keys or WASD; mouse/touch joystick on mobile.
- Fire: Space (hold), or hold the fire button / mouse button.
- Bomb: X or Shift.
- Pause: P or Escape.

## Conventions

- **Keep it one file.** The project deliberately ships as a single HTML file. Do not split out a build system, framework, or separate asset pipeline unless the user asks for it.
- **No external dependencies.** Use vanilla JS, inline CSS, and Web Audio. Icons are inline SVG data URIs.
- **Match the existing style:** 2-space indentation, single quotes in JS, `const`/`let`, arrow functions for callbacks, and short section-comment headers where the file already uses them.
- **Mobile matters.** The layout uses `viewport-fit=cover` and touch controls; verify changes to HUD or controls at phone width.
- **Preserve storage keys.** Renaming `skyfighter.*` keys will reset players' saved best scores and settings.

## Verifying changes

There is no automated test suite. To verify a change:

1. Open `index.html` in a browser (or serve it locally) and check the browser console for errors.
2. Start a run on each difficulty and confirm the HUD, weapons, bombs, and stage banner behave as expected.
3. For gameplay balance changes, play through at least one stage transition and one boss fight.
4. For input changes, test both keyboard and touch (or browser touch emulation).

If you add a test harness or tooling later, document the commands here.

## Git workflow

- Default development branch for this session: `claude/gifted-tesla-tiu6dd`.
- Commit with clear, imperative messages describing the gameplay or code change.
- Do not open a pull request unless the user asks for one.
