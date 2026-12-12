# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a small static project. Its only real content is **Sky Fighter**, a
Raiden-style vertical shoot-'em-up that runs as a single self-contained HTML5
canvas page.

| File        | Purpose                                                        |
|-------------|----------------------------------------------------------------|
| `index.html`| The entire game: inline CSS, markup, and one inline `<script>` |
| `README.md` | One-line title placeholder                                     |

There is no build step, no package manager, no test suite, and no linter
configuration. Do not add tooling unless asked.

## Running it

Open `index.html` directly in a browser, or serve the folder with any static
server (for example `python3 -m http.server`). Nothing needs to be installed.

## Architecture of `index.html`

- **Single file.** CSS lives in one `<style>` block, markup in the `<body>`, and
  all logic in one IIFE `<script>` at the bottom. Keep it that way unless the
  user asks for a split.
- **Rendering.** One `<canvas id="gameCanvas">` drawn with the 2D context. The
  main loop is `loop(now)` → `update(dt)` → `draw()` via `requestAnimationFrame`.
  `dt` is clamped to 50 ms so tab switches do not teleport entities.
- **Game state.** Plain module-scoped `let`/`const` variables inside the IIFE
  (player, enemy/bullet/power-up arrays, boss state, score, stage, etc.). There
  are no classes or frameworks.
- **Tuning data** is declared as constants near the top of the script:
  - `DIFFICULTIES` (spawn rates, enemy fire chance, lives, bombs, boss HP multiplier)
  - `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES`
- **Weapons and bosses.** `fireWeapon()` implements the Vulcan/Laser system with
  three power levels. Boss attack patterns are the `fire*` helpers
  (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`,
  `fireCross`, `fireHomingSeeded`, `fireDoubleRing`) driven by `updateBoss(dt)`.
- **Audio.** Web Audio API, created lazily by `ensureAudio()` (browsers require a
  user gesture first). Sound effects go through `beep(...)`, which honors mute.
- **Accessibility.** `announce()` writes to a live region (`#srLive`). Reduced
  motion is respected from `prefers-reduced-motion` and can be toggled in-game.

## Persistence

`localStorage` keys, all prefixed `skyfighter.`:

- `skyfighter.bestScore`: high score
- `skyfighter.muted`: mute flag (`'1'` = muted)
- `skyfighter.difficulty`: `easy` | `normal` | `hard`
- `skyfighter.reducedMotion`: reduced-motion preference

Always wrap storage access so the game still works when storage is unavailable
(private windows, blocked site data).

## Controls (for reference when editing input code)

- **Keyboard:** Arrow keys or WASD to move; Space to fire; X, Shift to use a
  bomb; P or Escape to pause.
- **Mouse:** move the pointer over the canvas to steer; hold the button to fire.
- **Touch:** virtual joystick on the left, fire and bomb buttons on the right.
  The page sets `touch-action: none` and disables user selection, so keep those
  intact.

## Conventions

- Keep changes minimal and local. Match the existing style: 2-space indent,
  single quotes in JS, `const` by default, short descriptive function names.
- Preserve the mobile layout: the viewport meta disables zoom and the canvas
  scales with `max-width/max-height: 100%`. Check phone-sized layouts after
  changing HUD or overlay CSS.
- Do not introduce external network dependencies, CDNs, or build steps. The
  game is meant to work from a single file.
- Visual changes should keep the existing dark, glassmorphic HUD style and must
  not break the reduced-motion path.

## Verifying changes

There are no automated tests. For gameplay or rendering changes, open the page
in a browser (or use a headless Chromium with Playwright) and confirm:

1. The title overlay appears and Start begins a run.
2. Movement, firing, bombs, and pause all respond on keyboard and touch.
3. Stage transitions and the boss fight still render and end correctly.
4. Score and high score persist across a reload.
5. The browser console shows no errors.

## Git workflow

- Develop on the branch specified for the session (currently
  `claude/gifted-tesla-oaq5ej`). Do not push to other branches without permission.
- Do not open a pull request unless explicitly asked.
