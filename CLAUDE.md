# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this project is

Google_4 is a small, dependency-free web game: **Sky Fighter**, a Raiden-style
vertical shoot-'em-up. The entire game (markup, CSS, and JavaScript) lives in a
single file, `index.html`. `README.md` is a placeholder with only the title.

There is no build step, package manager, bundler, test suite, linter, or CI
configuration in the repo. Do not add any of these unless asked.

## Running it

- Open `index.html` directly in a browser, or serve the folder with any static
  server (for example `python3 -m http.server` from the repo root) and visit it.
- The game draws to a `<canvas id="gameCanvas">` at a base resolution of
  480 x 720 (`BASE_W`, `BASE_H`) and scales to fit the viewport.
- Browser automation is available in this environment (Playwright with the
  pre-installed Chromium). Use it to verify gameplay changes when practical.

## File layout of `index.html`

| Section | Contents |
| --- | --- |
| `<head>` | Meta tags, inline SVG favicon, and all CSS (HUD pills, hearts/bombs, vignette, overlay card, touch controls, reduced-motion styles) |
| `<body>` markup | `#hud`, `#overlay` (title/start/game-over card), `#touchControls` (joystick, FIRE, BOMB), `#pauseBtn`, `#bossName`, and the canvas |
| `<script>` | One IIFE containing all game logic, opened near line 423 |

All JavaScript sits inside a single `(function () { ... })();` IIFE. Nothing is
exported or attached to `window`, so keep new code inside that scope unless
there is a reason not to.

## Key constants and tuning (inside the script)

- `DIFFICULTIES` — `easy` / `normal` / `hard`. Each sets spawn timing, enemy
  speed, enemy fire chance, starting `lives`, starting `bombs`, and `bossHpMul`.
- `KILLS_PER_STAGE` — kills required before a stage's boss spawns (currently 18).
- `THEMES` — background palettes, cycled per stage.
- `ENEMY_TYPES` — `grunt`, `interceptor` (weaving), and `tank` (4 HP, from stage 2),
  with score values and `minStage`.
- `BOSSES` — six boss designs, used cyclically by stage, each with its own HP
  multiplier. `BOSS_PATTERNS` maps each boss index to its attack functions.
- Weapons: Vulcan and Laser, each with 3 power levels (`fireWeapon`).
- Power-ups are applied in `applyPowerUp` (weapon level, bomb, extra life).

## Persistence

Settings and scores are stored in `localStorage` under these keys. Keep the
prefix when adding new keys.

- `skyfighter.bestScore` — best score, written in `endGame`.
- `skyfighter.muted` — audio mute toggle.
- `skyfighter.difficulty` — selected difficulty.
- `skyfighter.reducedMotion` — reduced-motion toggle (adds the `reduced-motion`
  class on `<body>`). When unset, it falls back to the system preference.

Reads and writes to `localStorage` are not wrapped in try/catch. If you add
storage access, guard it so the game still runs when storage is blocked.

## Controls (keep the on-screen hint in sync)

- Desktop: mouse moves and fires on click; Arrows/WASD move; Space fires;
  X or Shift uses a bomb; P or Esc pauses.
- Touch: drag on the left side to fly, FIRE and BOMB buttons on the right.
- The hint text lives in `#controlsHint`. Update it whenever controls change.

## Working conventions

- Keep the game as one self-contained HTML file unless the user asks for a split.
- Prefer small, targeted edits. The file is roughly 1,670 lines, so search for
  the relevant function or constant before reading large ranges.
- Performance: the main loop caps `dt` at 0.05 s. `trackPerf` samples frame times
  and adjusts a `quality` level (0–2) when frame rate drifts. Avoid per-frame
  allocations in hot paths (`update`, `draw`, bullet loops), and check that any
  new effect still respects `quality`.
- Respect `reducedMotion` for any new screen shake, flashes, or pulsing effects.
- Keep mobile in mind: layout must work at phone width, and touch controls
  should remain usable when `isTouchDevice` is true.
- Git: develop on the branch the session specifies. Do not open pull requests
  unless the user asks for one.
