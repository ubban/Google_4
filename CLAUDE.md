# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a single-page browser game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up. There is no build system, package manager, or test suite.

Files:

- `index.html` (~1,670 lines) — the entire game: inline `<style>`, markup, and one inline `<script>` (starts around line 422, ends around line 1667).
- `README.md` — project title only.

## Running it

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`) and visit it.
- No install step is needed.

## Architecture (inside `index.html`)

- **Canvas rendering:** a single `<canvas id="gameCanvas">` drawn with the 2D context; the main loop is `requestAnimationFrame(loop)` (around line 1640).
- **Config tables** near the top of the script:
  - `DIFFICULTIES` — `easy` / `normal` / `hard`: spawn rates, enemy speed and fire chance, starting lives and bombs, boss HP multiplier.
  - `KILLS_PER_STAGE` — kills needed to advance a stage.
  - `THEMES` — per-stage sky palettes and names (cycled by stage).
  - `ENEMY_TYPES` — `grunt`, `interceptor`, `tank`, with size, HP, speed, score, and the earliest stage each appears.
  - `BOSSES` — stage bosses (name, colors, HP multiplier).
- **Audio:** Web Audio API, lazily created by `ensureAudio()` on first user gesture. Sound effects are synthesized (`beep`, `noiseBurst`) — there are no audio asset files.
- **Persistence:** `localStorage` keys prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). All reads/writes are direct; keep that prefix for any new key.
- **Accessibility:** `prefers-reduced-motion` is respected at startup and can be toggled; `srLive` is used for screen-reader announcements via `announce()`.
- **Performance scaling:** `trackPerf()` averages frame times and sets `quality` (0 full, 1 medium, 2 low) to reduce effects on slow devices.

## Controls

- Keyboard: arrow keys / WASD for movement (via the `keys` map), Space to fire, `X` / Shift for smart bomb, `P` / Escape to pause.
- Touch: joystick in the move zone, fire button, bomb button (shown when a touch device is detected).

## Conventions

- Keep the game in the single `index.html` unless the user asks for a split. Don't introduce a build step, bundler, or framework without being asked.
- Use plain ES2015+ JavaScript and CSS; no external CDN dependencies are currently used.
- Keep the existing style: 2-space indentation, `const`/`let`, and config-as-object-literal tables for tunable numbers. Prefer adding to those tables over hard-coding new magic numbers.
- Preserve the `skyfighter.*` localStorage key names; changing them would reset players' saved best scores and settings.
- Preserve the mobile layout: the viewport meta disables zoom, and `touch-action: none` is set on the game. Check phone-width layout after CSS changes.
- Don't remove the `aria`/`srLive` announcements or the reduced-motion handling when refactoring HUD or effects code.

## Verification

There are no automated tests or linters. To verify a change:

1. Open `index.html` in a browser (or serve it locally) and check the browser console for errors.
2. Play through at least one stage, a boss fight, and a game-over/restart cycle on the affected difficulty.
3. For touch changes, test with device emulation or a real touch device.

## Git

- Development branch: `claude/gifted-tesla-bjpe8j`. Push there; don't push to other branches without explicit permission.
- Don't open a pull request unless the user asks for one.
