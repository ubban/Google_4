# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser on a single HTML5 canvas.

| File | Purpose |
| --- | --- |
| `index.html` | The entire game: inline CSS, markup, and one inline `<script>` (~1,670 lines). |
| `README.md` | Minimal project title. |

There is no build step, no package manager, no bundler, and no test suite. Do not introduce any of these without the user asking for them.

## Running the game

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- For UI or gameplay changes, verify in a real browser rather than relying on reading the code alone.

## Code structure of `index.html`

- **Styles** (`<style>`, top of file): CSS rules for the canvas, pill-style HUD, glassmorphic overlay card, boss bar, and touch controls. Keep the `prefers-reduced-motion` and `safe-area-inset` handling intact.
- **Markup** (`<body>`): `#container`, `<canvas id="gameCanvas">`, the HUD and overlay elements, and the mobile touch controls (`#touchControls`, joystick, fire and bomb buttons).
- **Script** (single IIFE-style block starting near line 422): holds all game state and logic.
  - Config constants: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (one per stage, cycled), `ENEMY_TYPES`, `BOSSES`.
  - Persistence: `localStorage` keys `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. Every access must be safe when storage is unavailable.
  - Audio: lazily created `AudioContext` (`ensureAudio`) with `beep` / `noiseBurst` helpers and an `sfx` table. Audio is created only after a user gesture.
  - Input: `keys` map fed by `keydown`/`keyup`, plus touch handlers for the joystick and buttons.

### Controls

- Move: arrow keys or WASD (via the keys map), or the on-screen joystick on touch devices.
- Fire: hold Space (touch: fire button).
- Smart bomb: `X` or either Shift key (touch: bomb button).
- Pause: `P` or `Escape`.
- Mute, reduced-motion, and difficulty are toggled from the UI and persisted.

## Conventions

- Keep the project as a single self-contained `index.html` unless the user asks for a split. Do not add external CDN scripts or fonts.
- Match the existing style: 2-space indentation, single quotes in JS, `const`/`let`, and comments in `// ---------- Section ----------` form.
- When adding gameplay numbers, put them in the existing config objects (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coding them in the loop.
- Any new persistent setting needs a `skyfighter.*` key and must handle `localStorage` throwing.
- Keep the layout usable at phone width and do not allow horizontal page scroll (`overflow: hidden` on `html, body` is intentional).
- Respect `prefers-reduced-motion`: new screen shake, flashes, or particle effects should honour the `reducedMotion` flag.

## Git workflow

- Develop on the branch assigned to the session (currently `claude/gifted-tesla-6068jw`). Do not push to other branches without explicit permission.
- Commit finished work on the session branch, then push with `git push -u origin <branch>`.
- Do not create a pull request unless the user explicitly asks for one.
- Do not force-push. If a push is rejected, fetch and merge the remote branch instead.
