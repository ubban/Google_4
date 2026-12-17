# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, dependency-free front-end project. Its only substantial content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up implemented as a single self-contained HTML5 canvas page.

## Repository layout

| Path        | Purpose                                                                 |
|-------------|-------------------------------------------------------------------------|
| `index.html`| The whole game: markup, CSS (`<style>`) and JavaScript (`<script>`) in one file (~1,700 lines). |
| `README.md` | Currently a bare title. Keep it accurate if you expand it.              |
| `CLAUDE.md` | This file.                                                              |

There is no build system, package manager, test suite, linter, or CI configuration. Do not add tooling unless asked.

## Running the game

No build step is needed. Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```sh
python3 -m http.server 8000   # then visit http://localhost:8000/index.html
```

## Architecture of `index.html`

The game script is one IIFE (`(function () { 'use strict'; ... })();`) with no globals. Key sections, in file order:

- **DOM references and storage keys**: `STORAGE_*` constants are `skyfighter.*` in `localStorage` (best score, mute, difficulty, reduced motion).
- **Adaptive performance**: `trackPerf` samples frame times and steps a `quality` level (0 full, 1 medium, 2 low).
- **Tuning tables**: `DIFFICULTIES` (easy/normal/hard), `THEMES` (stage backgrounds), `ENEMY_TYPES`, `BOSSES`, plus `KILLS_PER_STAGE`. Balance changes usually belong here.
- **Audio**: Web Audio helpers (`ensureAudio`, `beep`, `noiseBurst`). Audio is created lazily on first user gesture.
- **Input**: keyboard (`keys` map keyed by `e.code`), mouse/touch on the canvas, and an on-screen joystick plus fire and bomb buttons.
- **Game state and update**: `resetGame`, `update(dt)`, spawn functions, power-ups, bomb, weapon firing, and collision via `rectsOverlap`.
- **Boss system**: `BOSS_PATTERNS` are bullet-pattern generators (radial, spread, spiral, cross, homing, and so on) selected per boss. `updateBoss` and `killBoss` drive them.
- **Rendering**: `draw()` renders everything onto the canvas each frame. `drawPlane`, `drawBossShip`, and `drawClouds` are the primitives.
- **Loop**: `loop(now)` is the `requestAnimationFrame` driver. Pausing is via `togglePause`.

### Controls

- Move: arrow keys or WASD, or the touch joystick.
- Fire: Space (held) or the fire button.
- Bomb: `X` or Shift, or the bomb button.
- Pause: `P` or Escape.

## Conventions

- **Keep it a single file.** The project is deliberately self-contained, with no external libraries, frameworks, or CDN links. Preserve that unless the user asks otherwise.
- **Keep the existing style.** Use 2-space indentation, single quotes in JavaScript, `const` and `let` (no `var`), and the IIFE wrapper with `'use strict'`.
- **Don't leak globals.** New code goes inside the IIFE.
- **Persist only through the existing `skyfighter.*` keys.** Wrap new `localStorage` reads and writes so the game still works if storage is unavailable (private mode, blocked site data).
- **Preserve accessibility hooks.** Keep the `srLive` announcements, the reduced-motion handling, and the `aria` and `role` attributes when you change UI.
- **Mobile first.** The layout uses `viewport-fit=cover`, safe-area insets, and `touch-action: none`. Check phone-width layouts after UI changes.
- **Frame-rate independence.** Game logic takes `dt`. Scale movement and timers by it rather than assuming 60 fps.

## Verifying changes

There are no automated tests. For any gameplay or rendering change:

1. Open `index.html` in a browser (or use a headless browser) and confirm there are no console errors.
2. Play through the start screen, a few stages, a boss fight, a bomb, a pause and resume, and a game over.
3. Check difficulty switching, mute, and reduced-motion toggles, and that the best score persists across reloads.
4. For layout changes, check at a desktop size and a phone-width viewport.

State in your summary what you actually verified and what you could not.

## Git workflow

- Develop on the branch named by the session. Do not push to `main` without explicit permission.
- Write clear, imperative commit subjects. Keep the body to what changed and why.
- Do not open a pull request unless the user asks for one.
