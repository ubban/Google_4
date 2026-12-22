# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its main content is **Sky Fighter**, a
Raiden-style vertical shoot-'em-up that runs as a single-page HTML5 canvas game.

## Repository layout

- `index.html` — the entire game: markup, inline CSS (`<style>`), and inline
  JavaScript (`<script>`, wrapped in one IIFE with `'use strict'`).
- `README.md` — one-line project title.
- No build system, package manager, bundler, test suite, or linter is configured.

## Running the game

No install step is needed. Open `index.html` directly in a browser, or serve the
directory with any static server (for example `python3 -m http.server`) and visit
it on localhost. For visual or behavioral checks, drive the page with Playwright
against the local file.

## Code structure inside `index.html`

The script is organized by `// ---------- Section ----------` comment banners.
Keep that convention when adding code. Key sections, roughly in file order:

- **DOM lookups and constants** — elements are fetched once at the top of the IIFE.
  `STORAGE_*` keys are namespaced under `skyfighter.`.
- **Adaptive performance** — `trackPerf` adjusts a `quality` level (0–2) from
  rolling frame times.
- **Tuning tables** — `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky
  palettes), `ENEMY_TYPES`, and `BOSSES`. Balance changes should usually be made
  here rather than in the update logic.
- **Audio** — Web Audio helpers (`ensureAudio`, `beep`, `noiseBurst`). Sound is
  gated by the mute setting.
- **HUD and feedback** — hearts, bombs, combo pops, stage banners, screen shake,
  hit and bomb flashes.
- **Input** — keyboard (`keys` map keyed by `KeyboardEvent.code`), mouse steering
  and firing on the canvas, and touch joystick plus FIRE/BOMB buttons.
- **Game state** — `resetGame`, `update(dt)`, `draw()`, spawners
  (`spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`), weapons (`fireWeapon`,
  `fireRadial`, `fireAimedSpread`), `useBomb`, and `applyPowerUp`.
- **Main loop** — `loop(now)` caps `dt` at 0.05s and calls `update` and `draw`
  only while running and not paused.

## Controls (keep the in-game hint in sync)

- Keyboard: Arrows/WASD move, Space fire, X or Shift bomb, P or Esc pause.
- Mouse: move to steer, click to fire.
- Touch: drag left side to fly, FIRE and BOMB buttons.

The on-screen hint lives in `#controlsHint` in the markup. Update it whenever
controls change.

## Persistence

Settings and the best score are stored in `localStorage` under these keys:

- `skyfighter.bestScore`
- `skyfighter.muted`
- `skyfighter.difficulty`
- `skyfighter.reducedMotion`

Changing a key's name or format will orphan existing player data. Treat such a
change as a breaking change and call it out.

## Conventions

- Keep the game in a single self-contained `index.html` unless the user asks for
  a restructure. Do not add external dependencies or CDN scripts without a reason.
- Keep the file's existing style: 2-space indentation, single quotes in JS,
  `const` by default, and the `// ----------` section banners.
- Preserve accessibility hooks: the `srLive` live region (`announce()`),
  `prefers-reduced-motion` handling, and the `reduced-motion` body class.
- Preserve mobile behavior: the viewport meta tag, `touch-action` handling, and
  the touch control layer.
- Game coordinates use a fixed logical canvas of `BASE_W` × `BASE_H` (480 × 720)
  that is scaled by `resize()`.

## Verification

There is no automated test suite. Before reporting a change as working:

1. Load `index.html` in a headless browser and check for console errors.
2. Start a run, and exercise the area you changed (movement, firing, bombs,
   pause, boss fight, or game over).
3. For UI or layout changes, check both a desktop viewport and a phone-sized
   viewport.

If you cannot run the game, say so and state what was verified by reading the code.

## Git workflow

- Feature work for this session goes on the branch designated in the session
  instructions (currently `claude/gifted-tesla-33odbr`). Do not push to other
  branches without explicit permission.
- Do not open a pull request unless the user asks for one.
- Commit messages should describe the change in plain terms, with a short body
  for anything non-obvious.
