# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small static web project. Its only game is **Sky Fighter**, a
Raiden-style vertical shoot-'em-up rendered on a single HTML5 `<canvas>`.

Files:

- `index.html` — the entire game: markup, CSS (`<style>`), and JavaScript
  (`<script>`), all inline. No build step, no dependencies, no package manager.
- `README.md` — placeholder title only.

There is no test suite, linter, or CI configured.

## Running it

Open `index.html` directly in a browser, or serve the directory with any static
server (e.g. `python3 -m http.server`). Nothing needs to be installed.

## Code structure (`index.html`)

- **Markup/CSS** (lines ~1–421): HUD pills, overlay card, touch controls, and
  theme-independent styling. Colors and layout live here; the canvas is sized
  by `resize()` to a fixed logical resolution of `BASE_W × BASE_H` (480×720)
  and scaled to fit the viewport.
- **Script** (starts ~line 422): wrapped in an IIFE with `'use strict'`. Nothing
  is exposed on `window`.
  - Config tables: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky
    palettes), `ENEMY_TYPES`, `BOSSES`, and `BOSS_PATTERNS`.
  - Systems: adaptive quality (`trackPerf`), WebAudio SFX (`beep`,
    `noiseBurst`), input (keyboard, mouse on canvas, touch joystick + buttons),
    `resetGame`, `update(dt)`, bullet pattern helpers, `updateBoss`, and the
    render loop (`requestAnimationFrame(loop)`).

When changing game balance, edit the config tables rather than hard-coding
numbers in the update/draw functions.

## Controls (for reference when testing)

- Move: arrow keys or WASD; touch joystick on mobile; mouse moves the ship
  toward the cursor on the canvas.
- Fire: hold Space, hold the fire button, or hold the mouse button on the canvas.
- Bomb: `X` or Shift; bomb button on touch devices.
- Pause: `P` or Escape.

## Persistence

`localStorage` keys, all prefixed `skyfighter.`:

- `bestScore`, `muted`, `difficulty`, `reducedMotion`.

Every read and write should stay defensive about storage being unavailable
(private mode, blocked site data). The current code reads these without
try/catch; if you add new keys, wrap them, and consider doing the same for the
existing ones.

## Conventions

- Keep the project dependency-free and single-file unless the user asks
  otherwise.
- Keep the game usable on phones: touch controls must keep working, the
  layout must not scroll, and `touch-action` stays `none` on the game surface.
- Respect reduced motion. The `reducedMotion` flag (initialized from
  `prefers-reduced-motion`, toggled by the motion button) scales down
  `screenShake()` and sets the `reduced-motion` body class for CSS effects.
- Preserve the `aria-live` announcements (`announce()`) for state changes that
  matter to screen-reader users.
- Use `dt`-based movement in `update(dt)` so gameplay speed is frame-rate
  independent.
- Match the existing style: 2-space indentation, single quotes in JS, short
  section comments with `// ---------- Name ----------`.

## Verifying changes

Nothing is automated. After editing gameplay or UI:

1. Open `index.html` in a browser (or a static server) with no console errors.
2. Play through at least one stage start to boss, and check all three
   difficulties if balance changed.
3. Check the HUD and overlays at a narrow phone-sized viewport as well as desktop.

If you add tooling (tests, lint, a build), document the commands here.

## Git

- Default branch work: create feature branches and commit with clear messages.
- Do not create pull requests unless asked.
