# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its only game is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs as a single-page HTML5 canvas app.

- `index.html` — the entire game: markup, CSS (inline `<style>`), and JavaScript (one inline `<script>` wrapped in an IIFE). About 1,670 lines.
- `README.md` — a one-line project title.

There is no build step, package manager, bundler, framework, or test suite. Do not add one unless asked.

## Running the game

Open `index.html` directly in a browser. No server is required. For a quick local server, use `python3 -m http.server` from the repo root and visit `http://localhost:8000`.

There are no automated tests or lint commands. Verify changes by playing the game in a browser, including the mobile/touch layout when UI changes are involved.

## Code layout inside `index.html`

The script is organized into commented sections. Keep new code in the matching section:

- **DOM references** — `const xxxEl = document.getElementById(...)` at the top of the IIFE.
- **Storage keys** — `STORAGE_*` constants (`skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`).
- **Tuning tables** — `DIFFICULTIES`, `THEMES` (stage backgrounds), `ENEMY_TYPES`, and `BOSSES`. Balance changes usually belong here, not in logic.
- **Audio** — a Web Audio synth (`ensureAudio`, `beep`, `noiseBurst`, the `sfx` object). Audio is created lazily on the first user gesture.
- **Input** — keyboard (`keys` map), touch joystick and fire/bomb buttons, and mouse via the canvas.
- **Game state and update** — `resetGame`, `update(dt)`, `spawnEnemy`, `spawnBoss`, `updateBoss`, power-ups, bombs, and the kill-chain score multiplier.
- **Boss patterns** — `BOSS_PATTERNS` and the `fire*` helpers.
- **Rendering** — `draw()` and its helpers (`drawPlane`, `drawBossShip`, `drawClouds`). The main loop is `loop(now)` on `requestAnimationFrame`.

The game uses a fixed logical resolution (`BASE_W = 480`, `BASE_H = 720`) that is scaled to fit the window in `resize()`.

## Conventions

- Keep the single-file structure. Put new CSS in the existing `<style>` block and new JS in the existing IIFE, unless a separate file is clearly warranted.
- Use `const`/`let`, arrow functions, and `'use strict'` as the existing code does. Do not introduce modules, `var`, or external dependencies.
- Do not load scripts, fonts, or styles from third-party CDNs. The game currently has no external requests, and the only `data:` URI is the favicon.
- Time-based logic uses the `dt` passed to `update(dt)`. Do not tie movement to frame count.
- Respect the existing accessibility and persistence features when touching UI:
  - Reduced motion (`reducedMotion`, which defaults from `prefers-reduced-motion`) dampens screen shake and skips the hit/bomb flash effects. Respect it in any new effect.
  - Screen-reader announcements go through `announce()` and the `srLive` region.
  - Mute, difficulty, best score, and the reduced-motion setting persist via `localStorage`. The current code does not guard these calls, but storage can throw in private windows, so wrap new reads and writes in try/catch.
- Keep the adaptive quality system in mind when adding visual effects. `quality` (0–2) reduces rendering cost when frame times slip.

## Making changes

- Read the relevant section of `index.html` before editing. The file is large, so prefer targeted edits over rewrites.
- After gameplay or balance changes, play through at least one full run on each difficulty you touched, and check that the stage banner, boss fight, pause/resume, and game-over screen still work.
- When changing tuning values, update the table entry rather than adding magic numbers in the logic.
- Keep commits focused. Describe gameplay changes in the commit message in plain language.

## Git and branches

- Development happens on `claude/gifted-tesla-yy8pjj`. Push there unless told otherwise.
- Do not open a pull request unless explicitly asked.
- Do not commit local secrets or editor/IDE settings.
