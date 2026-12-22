# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a small static project. Its only real content is **Sky Fighter**, a
Raiden-style vertical shoot-em-up written as a single self-contained HTML5 canvas
page.

| File        | Purpose                                                              |
|-------------|----------------------------------------------------------------------|
| `index.html`| The whole game: markup, inline CSS (`<style>`), and one inline `<script>` |
| `README.md` | Placeholder (repo name and a timestamp). No setup steps.             |

There is no build step, no package manager, no test suite, and no external
dependencies. The game runs by opening `index.html` in a browser (or serving the
directory with any static file server).

## Working on the game

- **Keep it single-file.** Markup, styles, and script live in `index.html`. Do not
  split out bundlers, frameworks, or npm dependencies unless the user asks.
- **The script is one IIFE.** The game code sits inside `(function () { ... })();`
  starting near `index.html:423`. Helpers and state are local to that closure.
- **Logical resolution is 480×720** (`BASE_W` / `BASE_H`). The canvas is scaled to fit
  the window, capped at 1.6×. Write game coordinates against the base size.
- **Tuning lives in data tables** near the top of the script, so balance changes
  should usually be edits to these, not to the logic:
  - `DIFFICULTIES`: spawn rate, enemy speed, enemy fire chance, starting lives and
    bombs, boss HP multiplier (`easy` / `normal` / `hard`).
  - `KILLS_PER_STAGE` (18): kills needed to advance a stage.
  - `THEMES`: six sky palettes cycled by stage.
  - `ENEMY_TYPES`: `grunt`, `interceptor` (weaving), `tank` (4 HP, stage 2+).
  - `BOSSES`: six boss designs (`VANGUARD` through `TITAN`), each with an `hpMul`.
- **Main loop:** `update(dt)` advances state, `draw()` renders, and `loop(now)` drives
  both through `requestAnimationFrame`. Updates are skipped while paused or game over.
- **Power-ups** are `life`, `bomb`, and `weapon` (weapon level 1–3). Handling is in the
  pickup branch around `index.html:1305`.
- **Input:** keyboard (arrows/WASD move, Space fire, X or Shift bomb, P or Esc pause),
  mouse (move to steer, hold to fire), and touch (left-side joystick, FIRE and BOMB
  buttons). Keep all three working when changing controls.
- **Audio** is synthesized with the Web Audio API (`beep`, `noiseBurst`, and the `sfx`
  table). Audio is created lazily in `ensureAudio()` after a user gesture. Do not add
  audio files.
- **Persistence** uses `localStorage` with keys prefixed `skyfighter.`:
  `bestScore`, `muted`, `difficulty`, and `reducedMotion`. Every access should tolerate
  storage being unavailable.
- **Accessibility:** respect `prefers-reduced-motion` (it sets the motion toggle and
  gates screen shake and similar effects). Announcements go through the `srLive`
  live region via `announce()`.

## Conventions

- Plain JavaScript (ES2017+ style used in the file: `const`/`let`, arrow functions,
  template literals). No transpilation.
- Match the existing style: two-space indentation, single quotes in JS, and
  section-level comments only where they clarify intent.
- Prefer small, targeted edits. The file is large, so read the relevant section before
  changing it.

## Verifying changes

There are no automated tests. To check a change:

1. Open `index.html` in a browser (or serve the directory statically).
2. Play through at least one stage, including a boss fight, and check the HUD, score,
   and game-over overlay.
3. Test a difficulty change and a pause/resume.
4. On a touch device or touch emulation, check the joystick and buttons.
5. Confirm there are no console errors.

For headless checks, Playwright with the pre-installed Chromium works well. Load the
file over `file://` or a local static server.

## Git

- Development branch for this session: `claude/gifted-tesla-jqorqk`.
- Commit with clear messages that describe the gameplay or code change.
- Do not open pull requests unless the user asks.
