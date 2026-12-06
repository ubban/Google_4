# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, dependency-free browser game: **Sky Fighter**, a Raiden-style vertical shoot-'em-up. The entire game lives in one file, `index.html` (~1,670 lines: inline `<style>`, markup, and a single inline `<script>`). There is no build step, package manager, test suite, or server requirement.

Files:

- `index.html` — the whole game (markup, CSS, JS).
- `README.md` — project title only.
- `CLAUDE.md` — this file.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000/
```

There is nothing to install or compile.

## Architecture (inside `index.html`)

The game is a single `<canvas id="gameCanvas">` with DOM overlays for HUD, boss bar, banners, and touch controls. Key parts of the inline script, roughly in file order:

- **Persistence constants** — `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED`, all under the `skyfighter.*` prefix in `localStorage`. Reads and writes are guarded by the game's own logic; keep that prefix stable so saved best scores and settings survive changes.
- **Difficulty** — `DIFFICULTIES` table, selectable from the UI and persisted.
- **Enemies** — `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`) with size, HP, speed multiplier, score, the `minStage` they first appear on, and optional behavior flags such as `weave`.
- **Bosses** — `BOSSES` array (VANGUARD, BEHEMOTH, SPECTER, DREADNOUGHT, WRAITH, TITAN) with colors and an `hpMul` HP multiplier. Each boss's attack pattern comes from `BOSS_PATTERNS` (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`), driven by `updateBoss(dt)`.
- **Input** — keyboard (`keys[e.code]`; `KeyP`/`Escape` pause, `KeyX`/`Shift` bomb, `Space` fire), mouse on the canvas, and touch controls (`moveZone` joystick, fire and bomb buttons).
- **Game state and loop** — `resetGame()` initializes state; `update(dt)` advances the simulation; `draw()` renders; `loop(now)` runs via `requestAnimationFrame`. Weapons are handled by `fireWeapon()`; bombs by `useBomb()`.
- **Rendering helpers** — `drawPlane`, `drawBossShip`, `drawClouds`, `spawnExplosion`.
- **Responsive sizing** — `resize()` scales the fixed logical canvas (`BASE_W` × `BASE_H`) to fit the viewport and handles orientation changes.

Things to be aware of when editing:

- The game uses a fixed logical resolution scaled to the window; coordinates in game logic are in logical pixels, not CSS pixels.
- Audio is started lazily via `ensureAudio()` in response to user input (browser autoplay rules). Don't move audio setup to page load.
- A `reducedMotion` preference exists and should be respected by any new visual effects (screen shake, flashes, heavy particle bursts).
- Touch input uses `preventDefault` with `{ passive: false }` on control elements; `html, body` set `touch-action: none` and `user-select: none`. Preserve this so the game doesn't scroll or select text on mobile.

## Development conventions

- **Keep it a single file.** Don't split `index.html` into modules, add a bundler, or introduce dependencies unless the user explicitly asks. The zero-build, open-and-play nature is a deliberate property of this project.
- **Vanilla JS only.** No frameworks or external CDN scripts/styles unless requested.
- **Preserve the `skyfighter.*` localStorage keys** so player data isn't lost.
- **Match the existing style:** two-space indentation, `const`/`let`, arrow functions for callbacks, concise comments that mark sections (e.g. `// ---------- Input ----------`).
- **Mobile must keep working.** Check any UI or layout change at phone width, and keep the HUD readable with `clamp()`-based sizing as it is now.

## Testing and verification

There is no automated test suite. To verify a change:

1. Open `index.html` in a browser (or run it via the static server above).
2. Play through at least one stage: movement, firing, bomb use, pause (`P`/`Esc`), and a stage transition.
3. Reach a boss fight (stage-based) and confirm the boss bar, attack patterns, and defeat flow.
4. Check game-over, restart, and that the best score persists after reload.
5. If the change touches layout or input, also test a narrow/mobile viewport and touch controls.

If you add tests later, record the command here so future sessions can find it.

## Git and workflow

- Default working branch for this repo's Claude sessions: `claude/gifted-tesla-nhedo4`. Commit and push there; don't push to other branches without explicit permission.
- Commit messages should be short and imperative, describing the gameplay or code change (see existing history: `Add Sky Fighter: ...`).
- Don't create pull requests unless the user explicitly asks for one.
- Don't commit secrets or local settings files; this repo has none at present.
