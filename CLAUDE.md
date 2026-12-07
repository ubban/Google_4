# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a small static project. Its only real content is **Sky Fighter**, a
Raiden-style vertical shoot-'em-up written as a single HTML5 canvas page.

| File        | Purpose                                                         |
|-------------|-----------------------------------------------------------------|
| `index.html`| The entire game: markup, CSS (`<style>`), and JS (`<script>`).  |
| `README.md` | Placeholder title only.                                         |

There is no build step, no bundler, no `package.json`, no test suite, and no
linter configuration. Do not add a framework or toolchain unless the user asks.

## Running the game

- Open `index.html` directly in a browser, or serve the folder with any static
  server (for example `python3 -m http.server` from the repo root).
- Controls (also shown in the in-game hint):
  - Mouse: move to steer, click to fire.
  - Arrows / WASD: move. Space: fire. X or Shift: bomb. P or Esc: pause.
  - Touch: drag left to fly, tap FIRE, tap BOMB.

## Verifying changes

There are no automated tests. Before committing a change to the game:

1. Check that the inline script parses:
   ```bash
   OUT="${TMPDIR:-/tmp}/sf_check.js"
   awk '/^<script>$/{f=1;next}/^<\/script>$/{f=0}f' index.html > "$OUT" && node --check "$OUT" && echo SYNTAX_OK
   ```
   Keep the extracted file out of the repo.
2. For gameplay or visual changes, load the page in a browser (Playwright is
   preinstalled in the cloud environment) and confirm it starts, fires, and
   reaches the game-over overlay without console errors.

## Code structure of `index.html`

- **CSS** lives in one `<style>` block near the top. The HUD is a pill-style row
  of stats, hearts, and bombs. The overlay is a glassmorphic card. The
  `reduced-motion` body class disables screen shake, flashes, and pulses.
- **Markup** is a `#container` with a `<canvas id="gameCanvas">`, HUD elements,
  a boss bar, combo and stage banners, touch controls, and the start overlay.
- **JS** is one IIFE with `'use strict'`. It has no modules and no globals. Keep
  it that way. Main sections, roughly in file order:
  - DOM lookups and `STORAGE_*` keys.
  - Adaptive quality (`trackPerf`): drops visual quality when frame time is high.
  - Tuning tables: `DIFFICULTIES`, `THEMES` (stage backgrounds), `ENEMY_TYPES`,
    `BOSSES`, and `KILLS_PER_STAGE`. Balance changes usually belong here.
  - Audio: Web Audio helpers (`ensureAudio`, `beep`, `noiseBurst`). Audio is
    created lazily on the first user gesture, and mute is persisted.
  - Input: keyboard, pointer, and touch joystick handling.
  - Game state: `resetGame`, `update(dt)`, `draw()`, `loop(now)`. `dt` is clamped
    to 50 ms.
  - Weapons and power-ups: `fireWeapon`, `applyPowerUp`, `useBomb`.
  - Bosses: `BOSS_PATTERNS` (bullet-pattern functions), `updateBoss`, `killBoss`.
  - Game flow: `loseLife`, `endGame`, `togglePause`.

## Conventions

- **Persistence** uses `localStorage` with keys prefixed `skyfighter.`
  (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Wrap new storage access
  so the game still works when storage is blocked, for example in private
  windows.
- **Accessibility:** announce important state changes through `announce()`,
  which writes to the `aria-live` region `#srLive`. Respect the reduced-motion
  toggle for any new shake, flash, or pulse effect.
- **Responsiveness:** the canvas is sized from `BASE_W × BASE_H` (480×720) by
  `resize()`. Keep new UI usable on phone widths and keep touch targets large.
- **Style:** match the surrounding code (2-space indent, single quotes, `const`
  by default, comments as `// ---------- Section ----------` dividers).
- Keep changes scoped. Do not reformat unrelated parts of `index.html`, since
  the whole game lives in one file and noisy diffs are hard to review.

## Git

- Develop on `claude/gifted-tesla-yrf5ur` unless told otherwise. Push with
  `git push -u origin <branch>`.
- Do not open a pull request unless the user explicitly asks for one.
- Commit messages in this repo are short imperative subjects with a body that
  describes the gameplay or code change, as in the existing history.
