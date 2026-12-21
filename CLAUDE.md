# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a small static project. Its only real content is **Sky Fighter**, a
Raiden-style vertical shoot-'em-up written as a single-file HTML5 canvas game.

| File | Purpose |
| --- | --- |
| `index.html` | The entire game: markup, CSS, and one inline `<script>` IIFE (~1,670 lines). |
| `README.md` | Placeholder title only. |
| `CLAUDE.md` | This file. |

There is no build system, no package manager, no bundler, no tests, and no
dependencies. Nothing is fetched from a CDN.

## Running and checking changes

- Open `index.html` directly in a browser, or serve the directory with any static
  server (e.g. `python3 -m http.server` and visit `/index.html`).
- There is no automated test or lint setup. Verify changes by playing the game in a
  browser: start a run, check the HUD, shoot, use a bomb, pause/unpause, and reach
  a boss.
- For headless verification, Playwright with the pre-installed Chromium works
  (see the environment notes). Launch with `chromium.launch()` and load the file
  via `file://` or a local server.

## Code layout inside `index.html`

The file has three sections, in order:

1. **`<style>`** (around lines 10–362): CSS for the page, HUD pills, overlay card,
   touch controls, boss bar, and the `reduced-motion` body class. Colors and layout
   are inline. Keep styles in this block; do not add external stylesheets.
2. **Markup** (around lines 363–421): `#gameCanvas`, `#hud`, `#overlay`, the
   touch controls (`#touchControls`, joystick, fire/bomb buttons), and the
   `#srLive` aria-live region.
3. **`<script>`** (from line 422): one IIFE with `'use strict'`. Everything is
   scoped inside it; nothing is exposed on `window`. Major sections, in rough file
   order:
   - DOM lookups and `STORAGE_*` keys
   - `announce()` (screen-reader text) and `trackPerf()` (adaptive quality 0–2)
   - Config tables: `DIFFICULTIES`, `THEMES` (stage backgrounds), `ENEMY_TYPES`,
     `BOSSES`, and `KILLS_PER_STAGE`
   - Audio: `ensureAudio()`, `beep()`, `noiseBurst()` (Web Audio, no asset files)
   - Layout: `resize()` (fits a 480×720 base canvas to the viewport)
   - Input: keyboard, mouse, touch joystick, and on-screen buttons
   - Game state and loop: `resetGame()`, `update(dt)`, `draw()`, `loop(now)`
   - Weapons and bombs: `fireWeapon()`, `useBomb()`, `applyPowerUp()`
   - Bosses: `spawnBoss()`, `updateBoss()`, `killBoss()`, and the bullet-pattern
     helpers `fire*()` used by `BOSS_PATTERNS`
   - Flow: `loseLife()`, `endGame()`, `togglePause()`

## Conventions to follow

- **Stay in one file.** New game logic, styles, and markup go in `index.html`
  unless the user asks for a split. Don't introduce a build step or npm dependencies
  without asking.
- **Keep the IIFE.** Don't leak globals. Use the existing `const`/`let` style and
  `'use strict'`.
- **Tune through the config tables.** Balance changes belong in `DIFFICULTIES`,
  `ENEMY_TYPES`, `BOSSES`, `THEMES`, and `KILLS_PER_STAGE` rather than in scattered
  magic numbers.
- **Fixed logical resolution.** Game coordinates use `BASE_W = 480`, `BASE_H = 720`.
  Scale only at the canvas/CSS layer in `resize()`.
- **Time-based updates.** `update(dt)` takes a delta time; keep new movement and
  timers frame-rate independent.
- **Respect the adaptive quality and reduced-motion settings.** Visual effects like
  screen shake, particles, and flashes should check `quality` and `reducedMotion`
  before adding cost or motion.
- **Accessibility and mobile.** Preserve the `#srLive` announcements for key events,
  `touch-action: none` on the play area, the safe-area insets on the HUD, and
  phone-friendly layout (no horizontal scroll at phone widths). Test with touch input as well as keyboard
  and mouse.
- **Persistence keys.** The game stores four `localStorage` values under the
  `skyfighter.*` prefix (best score, mute, difficulty, reduced motion). Keep those
  names stable; wrap new storage access so the game still works when storage is
  unavailable.
- **Audio starts on user gesture.** Create or resume the `AudioContext` via
  `ensureAudio()` from a user event, not on page load.

## Controls (for manual testing)

- Move: keyboard, mouse (canvas position), or touch joystick.
- Fire: hold fire (Space / mouse or touch fire button).
- Bomb: `X` or Shift, or the bomb button. Limited per run (see difficulty table).
- Pause: `P` or `Escape`, or the pause button.
- Mute, difficulty, and reduced-motion toggles live in the HUD/overlay.

## Git workflow

- Develop on the branch assigned for this session (currently
  `claude/gifted-tesla-ldvgas`). Don't push to other branches without permission.
- Don't open a pull request unless the user asks for one.
- Commit messages should describe the gameplay or code change in the imperative mood,
  matching the style of the existing history (e.g. "Add Sky Fighter: ...").

## Keeping this file current

Update this file when you change something it describes: new sections or files,
renamed config tables, changed controls, new `localStorage` keys, or a change to how
the project is run or tested. Keep it short and factual; it should describe what is in
the repo now, not plans.
