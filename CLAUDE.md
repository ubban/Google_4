# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser as a single-page HTML5 canvas app.

- `index.html` — the entire game: markup, CSS, and one inline `<script>` IIFE (~1,700 lines). No build step, no dependencies, no package manager.
- `README.md` — a bare title; it has no setup or run instructions.
- No tests, linter, or CI config exist yet.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`). There is nothing to install or compile.

## Code layout inside `index.html`

- **`<style>`** (top of file): dark color scheme, full-viewport canvas centered in `#container`, pill-style HUD in `#hud`, and the glassmorphic `#overlay` card for title, pause, and game-over screens.
- **`<body>`**: the `#gameCanvas` element, the HUD and overlay markup, and mobile touch controls.
- **`<script>`**: one `'use strict'` IIFE. Key parts, roughly in order:
  - DOM lookups and `STORAGE_*` key constants (lines ~422–470).
  - Persisted state loaded from `localStorage` (best score, mute, difficulty, reduced motion).
  - Input handling: `keys[e.code]` for keyboard, plus touch controls.
  - `resetGame()`, the spawners (`spawnEnemy`, `spawnBoss`, `spawnExplosion`), and draw helpers (`drawPlane`, `drawBossShip`, `drawClouds`).
  - `update(dt)` (game logic, `updateBoss`) and `draw()` (rendering), driven by a `requestAnimationFrame` `loop`.

Keep new code inside the existing IIFE and follow its conventions: `const` for DOM refs, `camelCase` identifiers, `STORAGE_*` constants for anything persisted.

## Controls (for reference when testing)

- Move: arrow keys or WASD. Fire: Space (hold for continuous fire).
- Bomb: X or either Shift. Pause: P or Escape.
- On touch devices, on-screen controls are provided.

## Persisted data

All persistence uses `localStorage` under the `skyfighter.*` prefix:

| Key | Purpose |
| --- | --- |
| `skyfighter.bestScore` | High score |
| `skyfighter.muted` | Audio mute flag (`'1'` / `'0'`) |
| `skyfighter.difficulty` | Selected difficulty (default `normal`) |
| `skyfighter.reducedMotion` | Reduced-motion flag (`'1'` / `'0'`) |

Renaming or removing a key silently resets a player's saved data, so change these only deliberately and mention it in the commit message.

## Conventions

- Keep the game a single self-contained file unless the user asks for a split. Do not add a bundler, framework, or npm dependencies without asking.
- Preserve the `'use strict'` IIFE; do not add globals beyond what already exists.
- Audio is created lazily through `AudioContext` on first user gesture. Keep that pattern so browsers do not block playback.
- Respect the reduced-motion setting when adding screen shake, flashes, or other motion effects.
- Verify gameplay changes by actually running the page (browser or Playwright) rather than relying only on reading the code, since the game is entirely visual and timing-based.

## Git

- Default development branch for this session: `claude/gifted-tesla-fe2lhs`. Push only there unless told otherwise.
- Commit messages in this repo use a short imperative subject line, optionally followed by a bulleted body describing the change.
