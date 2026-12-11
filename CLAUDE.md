# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

A small, dependency-free static web project. The only game is **Sky Fighter**, a Raiden-style vertical shoot-'em-up, implemented as a single self-contained file:

- `index.html` (~1,670 lines): all markup (`<body>` overlay, HUD, touch controls), all CSS (`<style>` in `<head>`), and all game logic (one `<script>` IIFE at the end of `<body>`).
- `README.md`: a one-line title. No build, package manager, or test suite exists.

## Running it

No build step. Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server` and visit `http://localhost:8000`). There are no npm scripts, linters, or tests to run.

## Code layout inside `index.html`

The script is one IIFE. Roughly in order:

1. **DOM lookups**: `const xEl = document.getElementById(...)`, all cached at the top.
2. **Persistence keys**: `STORAGE_*` constants under the `skyfighter.*` prefix (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Reads and writes go through `localStorage`.
3. **Tuning data**: `DIFFICULTIES` (easy/normal/hard), `THEMES` (one per stage, cycled), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (cycled by stage), `BOSS_PATTERNS` (attack patterns indexed by boss).
4. **Audio**: a lazily created Web Audio context (`ensureAudio`), with `beep`, `noiseBurst`, and a `sfx` table. Audio starts only after a user gesture.
5. **Perf and quality**: `trackPerf` samples frame times and sets `quality` (0 full, 1 medium, 2 low). Particle counts and glow scale with it.
6. **Input**: keyboard (`keys` map keyed by `e.code`), mouse, and touch (a joystick on the left, FIRE and BOMB buttons on the right).
7. **Game state and loop**: `resetGame`, `update(dt)`, `draw()`, and `loop(now)` driven by `requestAnimationFrame`. `dt` is clamped to 50 ms.

Entities are plain objects in arrays (`bullets`, `enemies`, `enemyBullets`, `particles`, `powerUps`) plus a single `boss`. Collision uses `rectsOverlap`.

## Controls (keep in sync with the on-screen hint)

- Keyboard: Arrows or WASD to move, Space to fire, X or Shift to bomb, P or Esc to pause.
- Mouse: move to steer, click to fire.
- Touch: drag left side to fly, tap FIRE, tap BOMB.

The hint text is at `index.html` around the `#controlsHint` element. Update it whenever bindings change.

## Conventions

- **Keep it one file.** Do not split the game into modules or add a bundler unless the user asks. Inline CSS and JS are intentional.
- **No external dependencies or CDN scripts.** The page works offline. Only the favicon is inline SVG data.
- **Logical resolution is 480×720** (`BASE_W`, `BASE_H`). `resize()` scales the canvas to fit the window (capped at 1.6×). Coordinates in game code use the logical size.
- **Use `e.code` for keyboard input**, not `e.key`, so bindings stay layout-independent.
- **Tuning lives in data tables** (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`, `THEMES`). Prefer adding or adjusting entries there over hardcoding numbers in logic.
- **Respect accessibility settings.** `prefers-reduced-motion` seeds `reducedMotion`, and the user can override it with the motion button. Screen-reader text goes through `announce()` and the `#srLive` region.
- **Respect the audio mute setting** and persist it via `STORAGE_MUTE`.
- **Degrade gracefully when storage fails.** Wrap `localStorage` access in try/catch if you add new reads or writes, since private windows and blocked site data can throw.
- **Mobile layout matters.** The page uses `viewport-fit=cover` and touch controls. Check that new UI works at phone width with no horizontal scroll.
- Match the existing style: 2-space indentation, single quotes in JS, `const` by default, short comments only where the intent is not obvious.

## Making changes

- Keep edits small and local. Most features touch the tuning tables, `update`, and `draw`, so check all three.
- Verify gameplay changes in a real browser, not just by reading the code: start a run, test the affected control, and watch the console for errors. Playwright with the pre-installed Chromium works well for this.
- Do not commit generated files, screenshots, or `node_modules`. There is no `.gitignore` yet; add one if you introduce tooling.

## Git

- Default development branch for this workspace: `claude/gifted-tesla-lpayvx`. Commit and push there; do not push to other branches without explicit permission.
- Do not open a pull request unless the user asks.
