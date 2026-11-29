# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its only app is **Sky Fighter**, a Raiden-style vertical shoot-'em-up rendered on a `<canvas>`, delivered as a single self-contained file: `index.html`.

- `index.html` (~58 KB): all markup, CSS, and JavaScript, with the game logic in one inline `<script>` block (starts around line 422).
- `README.md`: a one-line title. It has no build or run instructions.
- No package manager, bundler, test suite, or build step exists. Do not add one unless asked.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, for example `python3 -m http.server`. No install step is needed.

## Code layout inside `index.html`

The inline script is organized by section comments. Keep new code in the matching section:

- **Setup / DOM refs**: `const canvas`, `ctx`, and the element handles for the HUD, overlay, and touch controls.
- **Accessibility / perf**: `announce()` (screen-reader live region), `trackPerf()` and `quality` (adaptive quality based on frame times).
- **Config tables**:
  - `DIFFICULTIES` (easy / normal / hard): spawn rates, enemy speed and fire chance, lives, bombs, and boss HP multiplier.
  - `KILLS_PER_STAGE`: kills needed to advance a stage.
  - `THEMES`: six stage sky palettes, cycled per stage.
  - `ENEMY_TYPES`: `grunt`, `interceptor` (weaving), `tank` (high HP). Each has a `minStage` gate.
  - `BOSSES`: six bosses (VANGUARD through TITAN), each with colors and an `hpMul`.
- **Audio**: `ensureAudio()` lazily creates the Web Audio context. It must run from a user gesture.
- **Input**: keyboard `keydown` / `keyup` handlers, plus touch joystick and fire/bomb buttons shown only on touch devices.

Tuning values (spawn rates, HP, scores, colors) live in these config tables. Prefer changing a table entry over adding a special case in the logic.

## Persistence

Player settings use `localStorage` with the `skyfighter.` prefix. Keep these keys stable, since changing them resets saved player data:

| Key | Meaning |
| --- | --- |
| `skyfighter.bestScore` | Best score |
| `skyfighter.muted` | Mute flag (`'1'` / `'0'`) |
| `skyfighter.difficulty` | `easy`, `normal`, or `hard` |
| `skyfighter.reducedMotion` | Reduced-motion override. If absent, the OS preference applies. |

Reads and writes should tolerate storage being unavailable (private mode, blocked storage). Wrap them in try/catch if you add new ones.

## Controls

- **Move**: arrow keys or WASD (touch: joystick).
- **Fire**: hold Space (touch: fire button).
- **Bomb**: `X` or Shift (touch: bomb button).
- **Pause**: `P` or `Esc`.

`Space` default behavior is suppressed on keydown to avoid page scrolling.

## Conventions

- Keep the game in a single file unless the user asks for a split. Cross-file structure would change how the project is served and deployed.
- Do not introduce external dependencies or CDN links. The game works offline as a single file.
- Support phone-width layouts. The canvas scales to the viewport, and the page sets `touch-action: none` and `overflow: hidden`.
- Respect reduced motion (`reducedMotion`) and mute state when adding effects or sounds.
- Match the existing style: 2-space indentation, single quotes in JS, `const` by default, and section banner comments (`// ---------- Name ----------`).
- Keep the `<meta name="description">`, `<title>`, and `theme-color` consistent with the game name "Sky Fighter" if the game is renamed.

## Verification

There are no automated tests. To check a change:

1. Open `index.html` in a browser and confirm there are no console errors on load.
2. Start a run, then exercise movement, firing, bombs, pause, and game over.
3. Check each difficulty, and confirm best score and settings persist across a reload.
4. For layout changes, check a narrow (phone-width) viewport as well as desktop.

Browser-based checks can use the pre-installed Playwright/Chromium in the cloud environment.

## Git

- Development branch: `claude/gifted-tesla-3y45kj`. Commit and push there.
- Do not open a pull request unless the user asks for one.
