# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small static web project. Its only substantive content is **Sky Fighter**, a Raiden-style vertical shoot-em-up built as a single-file HTML5 canvas game.

| Path | Purpose |
| --- | --- |
| `index.html` | The entire game: markup, CSS, and JavaScript in one file (~1,670 lines). |
| `README.md` | Minimal placeholder (title only). |
| `CLAUDE.md` | This file. |

There is no build step, no package manager, no test suite, and no dependencies. Nothing is fetched from a CDN.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Architecture of `index.html`

The file has three sections, in order: `<style>` (around line 10), the markup body (`<canvas id="gameCanvas">` around line 363), and one `<script>` block (around line 422) wrapped in an IIFE with `'use strict'`.

Inside the script, the code is organized by `// ----------` section comments:

- **DOM lookups and constants**: element references, `STORAGE_*` localStorage keys, `DIFFICULTIES`, `THEMES` (stage backdrops), `ENEMY_TYPES`, `BOSSES`.
- **Adaptive performance**: `trackPerf` averages frame time over 45 frames and steps a `quality` level (0 full, 1 medium, 2 low) to keep the game responsive.
- **Audio**: `ensureAudio`, `beep`, `noiseBurst`, and an `sfx` object built on the Web Audio API. Audio is created lazily on the first user gesture.
- **Canvas sizing**: `BASE_W = 480`, `BASE_H = 720`. `resize()` scales the canvas to fit the window, capped at 1.6x.
- **Input**: keyboard (`keys` map keyed by `e.code`), mouse/pointer steering and firing via `canvasPointFromEvent`, and a touch joystick plus FIRE/BOMB buttons on touch devices.
- **Game state and update**: `resetGame`, `update(dt)`, enemy and boss spawning, power-ups, bombs, weapon firing, kill-chain scoring (`addScore`, `breakChain`), stage progression (`KILLS_PER_STAGE = 18`).
- **Boss patterns**: `BOSS_PATTERNS` is an array of bullet-pattern functions (`fireRadial`, `fireAimedSpread`, `fireSpiralBurst`, `fireHomingSeeded`, and others). `updateBoss` and `killBoss` drive the fight.
- **Rendering**: `drawPlane`, `drawBossShip`, `drawClouds` (parallax layers), and `draw()`. Drawing is canvas-only; HUD elements are regular DOM nodes updated from the game loop.
- **Loop**: `loop(now)` clamps `dt` to 50 ms, calls `trackPerf`, then `update` and `draw` while the game is running and not paused.

### Persistence

Settings and high score are stored in `localStorage` under these keys (all prefixed `skyfighter.`):

- `bestScore`
- `muted` (`'1'` when muted)
- `difficulty` (`easy`, `normal`, or `hard`; defaults to `normal`)
- `reducedMotion` (falls back to the `prefers-reduced-motion` media query when unset)

Every access to `localStorage` is currently unguarded. If you add new storage use, consider wrapping it in try/catch, since storage can throw in private windows or when site data is blocked.

## Controls (for reference when testing)

- Move: mouse, arrow keys, or WASD
- Fire: Space, or hold the mouse button
- Bomb: `X` or Shift
- Pause: `P` or Esc
- Mobile: drag on the left to fly, tap FIRE, tap BOMB

## Conventions

- **Keep the game as a single file** unless the user asks for a split. Do not introduce a bundler, framework, or npm dependencies without asking.
- **Match the existing style**: 2-space indentation, single quotes in JavaScript, `const` by default, `camelCase` for functions and variables, `UPPER_SNAKE_CASE` for tuning tables and constants.
- **Tuning lives in data tables.** Prefer adjusting `DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`, and `BOSS_PATTERNS` over hard-coding numbers in logic.
- **Respect the accessibility features.** Changes to motion or screen effects should honor `reducedMotion`. HUD updates that matter to players should go through `announce()` so screen readers pick them up.
- **Use `dt`-based movement.** Game updates are frame-rate independent; new movement or timers should scale by `dt` rather than per-frame counts.

## Verifying changes

There are no automated tests or linters configured. To verify a change:

1. Load `index.html` in a browser and check the browser console for errors.
2. Play through at least one stage, including a boss fight, and test the bomb, pause, and difficulty switch.
3. For layout or touch changes, check both a desktop viewport and a narrow mobile viewport.

If you can run a headless browser, Playwright is the simplest way to automate step 1 and step 2.

## Git

- Development branch for this work: `claude/gifted-tesla-gi5h6q`. Commit and push there.
- Do not open a pull request unless the user explicitly asks for one.
