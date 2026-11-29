# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up played in the browser on a single HTML5 canvas.

- `index.html` — the entire game: markup, inline CSS, and inline JavaScript (~1,670 lines, no external assets or dependencies).
- `README.md` — a one-line title stub.
- No `package.json`, build step, bundler, linter, or test suite exists. Nothing needs to be installed.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static file server (for example `python3 -m http.server` from the repo root) and visit it locally. There is no build output to regenerate.

## Code layout inside `index.html`

- **`<style>`** (top of file): dark-mode-only styling (`color-scheme: dark`). HUD, overlay, vignette, and touch controls are styled here. Layout uses `clamp()`/`vw`/`vh` and `env(safe-area-inset-*)` so the game works on phones.
- **`<body>`**: the `#container` wrapper holds `<canvas id="gameCanvas">`, the HUD (`#hud`, score/best/multiplier/weapon/hearts/bombs), `#overlay` (start, pause, and game-over screens), `#vignette`/`#flash` effects, and touch controls (`#touchControls`, joystick, fire and bomb buttons).
- **`<script>`**: a single IIFE (`(function () { ... })();`) that wires everything together. Key sections, in file order:
  - DOM references (`const xEl = document.getElementById(...)`).
  - Storage keys (`skyfighter.*` in `localStorage`): best score, mute, difficulty, reduced motion.
  - Audio: a lazily created `AudioContext` with `beep`, `noiseBurst`, and a `sfx` table. Audio is only started after a user gesture.
  - Config tables: `DIFFICULTIES` (easy/normal/hard), `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six designs, indexed by `(stage - 1) % BOSSES.length`, so they cycle), `KILLS_PER_STAGE = 18`.
  - Rendering helpers: HUD rendering (`renderHearts`, `renderBombs`), screen shake, flashes, stage banners, combo pops.
  - Viewport: `BASE_W = 480`, `BASE_H = 720` logical resolution, scaled by `resize()` (capped at 1.6×).
  - Input: keyboard (`keys` map keyed by `e.code`), touch joystick and buttons, and mouse on the canvas. Pause is `P`/`Escape`; bomb is `X`/`Shift`.
  - Performance: `trackPerf` adapts a `quality` level (0 full, 1 medium, 2 low) from average frame time.
  - Game loop, enemy/boss logic, collisions, and the game-over flow near the bottom of the script.

## Conventions

- **Keep it a single file.** New game logic, styles, and markup go in `index.html` unless the user asks for a split. Do not introduce a build tool, framework, or package manager without an explicit request.
- **No external dependencies or network calls.** The game is self-contained; don't add CDN scripts or fonts unless asked.
- **Use the existing config tables** (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) when adding or tuning content rather than hard-coding numbers in the loop.
- **Preserve mobile support.** Touch controls, `touch-action: none`, safe-area insets, and the scaled canvas must keep working on small screens.
- **Respect accessibility settings.** Reduced-motion is read from `prefers-reduced-motion` and a stored preference; new visual effects such as shake or flashes should honor it. Announcements go through `announce()` for screen readers.
- **Persist settings through the existing `STORAGE_*` keys** and keep `localStorage` access compatible with the current `Number(...) || 0` style of reads.
- Keep code comments sparse and only where the logic is non-obvious.

## Verifying changes

There are no automated tests or linters. To verify a change:

1. Open `index.html` in a browser (or serve the folder) and check the browser console for errors.
2. Play through the start, pause (`P`/`Escape`), bomb (`X`/`Shift`), game-over, and restart flows.
3. For layout changes, check both a desktop viewport and a phone-sized viewport, including touch controls.
4. For balance changes, test at least easy and hard difficulty, since each has separate spawn, speed, and HP multipliers.

For a quick syntax check without a browser, extract the inline `<script>` block to a temporary file outside the repo and run `node --check` on it.

## Git

- Keep commits focused. Describe gameplay or UI changes in the commit message in plain terms (for example, "Add Dreadnought boss pattern" or "Fix touch joystick dead zone").
