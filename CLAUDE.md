# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a small repo containing **Sky Fighter**, a Raiden-style vertical
shoot-'em-up played in the browser. There is no build system, package manager,
or test suite.

## Layout

- `index.html` — the entire game: inline `<style>`, markup, and one IIFE-wrapped
  `<script>` (canvas 2D rendering, game loop, audio, input, persistence).
- `README.md` — a one-line project title.
- `.git/` — the repo; work happens on the `claude/gifted-tesla-qtdoq4` branch.

## Running it

Open `index.html` directly in a browser, or serve the directory with any static
server (e.g. `python3 -m http.server`). No install step is needed.

## Architecture notes (inside `index.html`)

- **Fixed logical resolution:** `BASE_W = 480`, `BASE_H = 720`. The canvas is
  scaled to fit the viewport in `resize()`. Game coordinates always use the
  base size, so keep new positions/sizes in that space.
- **Tunable data at the top of the script:**
  - `DIFFICULTIES` (`easy` / `normal` / `hard`) — spawn rates, enemy speed and
    fire chance, starting lives and bombs, boss HP multiplier.
  - `KILLS_PER_STAGE` — kills needed to advance a stage.
  - `THEMES` — per-stage sky gradients, cloud/sun tints, and names.
  - `ENEMY_TYPES` and `BOSSES` — enemy and boss stats and colors.
- **Persistence:** `localStorage` keys prefixed `skyfighter.` (`bestScore`,
  `muted`, `difficulty`, `reducedMotion`). Access is not wrapped in try/catch
  today; keep that in mind if you add new storage.
- **Main loop:** `update(dt)` advances state, `draw()` renders, and `loop(now)`
  drives both via `requestAnimationFrame`. `trackPerf()` adapts a `quality`
  level (0–2) when frame times slip, so visual extras should respect `quality`.
- **Audio:** Web Audio API, created lazily by `ensureAudio()` (browsers require a
  user gesture first). Sound helpers are `beep()` and `noiseBurst()`; `muted`
  gates them.
- **Input:** keyboard (arrows/WASD move, Space fire, X or Shift bomb, P/Esc
  pause), mouse on the canvas, and touch controls (virtual joystick, FIRE and
  BOMB buttons). Touch handlers call `preventDefault` and are non-passive.
- **Accessibility:** `prefers-reduced-motion` is respected and can be toggled
  in-game; `announce()` writes to an ARIA live region (`#srLive`).

## Conventions

- Keep the game as a single self-contained HTML file unless the user asks for a
  split. Do not add external script or stylesheet CDNs without being asked.
- Match the existing style: `const` by default, `let` for mutable state,
  two-space indentation, single quotes in JS, and DOM lookups cached at the top
  of the IIFE.
- Preserve mobile behavior (touch controls, `touch-action: none`, safe-area
  insets) when changing HUD or layout.
- Balance changes belong in the data tables above, not scattered through the
  update logic.

## Verification

No automated tests exist. After changing game logic or rendering, load
`index.html` in a browser and check at least: starting a run, firing and
bombing, a stage transition, a boss fight, pausing/resuming, game over, and the
best-score persistence across a reload. For layout changes, check a narrow
(phone-sized) viewport as well as desktop.

## Git

- Develop on `claude/gifted-tesla-qtdoq4`. Do not push to other branches without
  explicit permission.
- Do not open a pull request unless the user asks for one.
