# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small, dependency-free single-page web game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up rendered on an HTML5 `<canvas>`.

The entire app lives in one file, `index.html` (inline `<style>` and one inline `<script>`). There is no build step, no package manager, no test suite, and no external assets. `README.md` is a placeholder.

## Repository layout

- `index.html` — the whole game: markup, CSS, and JavaScript.
- `README.md` — minimal placeholder.
- `.git/` — history (currently two commits: `Initial commit` and `Add Sky Fighter...`).

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- There are no install, build, lint, or test commands. Verify changes by loading the page and playing it in a browser. The game must work at phone width as well as desktop, since it has touch controls.

## Code structure inside `index.html`

The script is a single IIFE-style block with top-level `const`/`let` state. Key areas, in file order (approximate line numbers):

- **Constants (~line 460–495):** `STORAGE_*` localStorage keys (`skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`), the `DIFFICULTIES` table, and `KILLS_PER_STAGE` (18).
- **Persistence (~line 515–540):** settings and best score are read from and written to `localStorage`. Every read and write is a plain call; wrap any new storage access in try/catch, since storage can be blocked.
- **Audio (~line 545–600):** Web Audio synth (`ensureAudio`, `beep`, `noiseBurst`, `sfx.*`). Audio is created lazily on first user gesture.
- **HUD and effects (~line 680–740):** hearts/bombs rendering, hit flash, combo pop, stage banner, screen shake, mute toggle.
- **Input (~line 765–860):** keyboard (`keys[e.code]`), virtual joystick and fire/bomb buttons for touch, and mouse-on-canvas aiming.
- **Game state and entities (~line 865–1150):** `resetGame`, spawning (enemies, bosses, power-ups), collisions (`rectsOverlap`), scoring and combo chain (`addScore`, `breakChain`), bombs (`useBomb`), and weapons (`fireWeapon`: `vulcan` and `laser`, three power levels).
- **Update (~line 1148–1410):** `update(dt)` advances the simulation; `applyPowerUp` and the boss bullet-pattern helpers (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`) live here, and `updateBoss` drives boss phases.
- **Lifecycle (~line 1441–1510):** `killBoss`, `loseLife`, `endGame`, `togglePause`.
- **Rendering (~line 913–1020 and ~line 1507–1640):** `drawPlane`, `drawBossShip`, `drawClouds` (parallax), and `draw()`.
- **Loop and start (~line 1640–end):** `loop(now)` runs the fixed-step update and draw; the start button wires up the game.

Stages advance every `KILLS_PER_STAGE` kills and end in a boss fight; each stage has its own boss design.

## Conventions

- Keep everything in `index.html` unless there is a clear reason to split files. Do not add a bundler, framework, or npm dependency without asking the user first.
- Match the existing style: 2-space indentation, single quotes in JS, `const`/`let` (no `var`), small named helper functions, and `SCREAMING_CASE` for constants and storage keys.
- Use `localStorage` keys with the `skyfighter.` prefix for any new persisted setting.
- Game timing uses `dt` from the loop; do not introduce wall-clock timing into the simulation.
- Keep touch and keyboard controls in parity when changing input. Any new action needs a keyboard binding and a touch/button path.
- Respect the `reducedMotion` setting when adding screen shake, flashes, or particle effects.
- Keep the page free of external network requests (CDNs, fonts, analytics) unless the user asks for them.

## Git and workflow

- Default development branch for this session: `claude/gifted-tesla-s40p8i`. Commit and push there with `git push -u origin <branch>`.
- Do not open pull requests unless the user explicitly asks.
- Commit messages should be short imperative summaries, with a body when the change needs context (the existing `Add Sky Fighter...` commit is the model).

## Known gaps

- No automated tests, linting, or CI. Behavior checks are manual.
- `README.md` has no real project description or run instructions; update it if the project's setup changes.
