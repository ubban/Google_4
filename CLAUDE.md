# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this project is

Google_4 is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up played in the browser on a `<canvas>`.

## Repository layout

- `index.html` — the entire game: inline `<style>`, markup (HUD, menus, touch controls), and one inline `<script>` (~1,670 lines). There are no external assets or modules.
- `README.md` — a one-line title. Keep it short.
- `CLAUDE.md` — this file.

There is no `package.json`, build step, bundler, linter, or test suite. Do not add one unless asked.

## Running it

Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server` from the repo root) and visit `http://localhost:8000`. No install step is needed.

## Code structure inside `index.html`

The script is one `(function () { … })();` block of plain JavaScript (no framework, no globals). Key areas, roughly in file order:

- **Persistence keys** (`STORAGE_*`): best score, mute, difficulty, reduced motion. They are stored under the `skyfighter.*` prefix in `localStorage`. Any read or write must be wrapped so the game still works when storage is unavailable.
- **Audio** (`ensureAudio`, `beep`, `noiseBurst`): synthesized with the Web Audio API. No audio files. Audio is created lazily on the first user gesture.
- **Difficulty** (`DIFFICULTIES`): `easy` / `normal` / `hard`, controlling spawn rate, enemy speed, shot chance, lives, bombs, and boss HP multiplier.
- **Stages and bosses** (`KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`): a stage advances after a fixed number of kills. Each boss has its own attack-pattern functions (`fireRadial`, `fireCross`, `fireHomingSeeded`, etc.).
- **Layout and input**: `resize()` fits a fixed `BASE_W × BASE_H` (480 × 720) logical canvas into the viewport. Touch uses a virtual joystick plus fire and bomb buttons; desktop uses the keyboard.
- **Game state**: `resetGame()` initializes state; `update(dt)` advances the simulation; `draw()` renders; `loop(now)` drives the frame loop.

### Controls

| Action | Input |
| --- | --- |
| Move | Arrow keys or `A`/`D` (via `keys[e.code]`), or touch joystick |
| Fire | Hold `Space`, hold the on-screen fire button, or hold the mouse on the canvas |
| Bomb | `X` or Shift |
| Pause | `P` or `Escape` |

## Conventions

- **Keep it a single file** unless the user asks for a split. Don't introduce a framework, a bundler, or npm dependencies.
- **Keep the game loop allocation-light.** Reuse existing arrays and objects where the code already does so; avoid per-frame closures and `new` in `update`/`draw`.
- **Respect the reduced-motion setting.** It defaults to the OS `prefers-reduced-motion` value and can be overridden with the in-game toggle (persisted under `STORAGE_REDUCED`). New screen-moving effects should check `reducedMotion`.
- **Preserve the touch path.** `touch-action: none` and `user-select: none` are set deliberately. Any new control must work on touch as well as keyboard.
- **Match the existing style:** 2-space indentation, single quotes in JS, `const`/`let`, small named helper functions.
- Don't change the `BASE_W`/`BASE_H` logical size without checking how `resize()`, the HUD, and touch-zone geometry depend on it.

## Verifying changes

There are no automated tests. For any gameplay or UI change:

1. Open `index.html` in a browser (or use the Playwright/Chromium setup in the environment) and play a few stages.
2. Check the affected difficulty levels if you touched `DIFFICULTIES` or boss code.
3. Check the touch layout at phone width (the viewport meta disables zoom, so verify the HUD and buttons aren't clipped).
4. Confirm the browser console has no errors.

Be explicit in the final message about what you actually ran and what you only verified by reading the code.

## Git

- Development branch for this session: `claude/gifted-tesla-96xqs3`. Push there with `git push -u origin <branch>`.
- Don't push to other branches or open pull requests unless explicitly asked.
- Commit messages: short imperative summary line, then a body if the reason isn't obvious.
