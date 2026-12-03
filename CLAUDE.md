# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, dependency-free web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs as a single-page HTML5 canvas app.

- `index.html` — the entire game: markup, CSS (`<style>`, ~lines 10–362), canvas element (`#gameCanvas`), and one inline IIFE `<script>` (~lines 422–end) containing all game logic.
- `README.md` — placeholder (no real docs yet).

There is no build step, package manager, test suite, or linter configured. Do not add one unless asked.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- There are no automated tests. Verify gameplay changes by running the page in a browser and playing through the affected path (menu → play → the changed feature → game over / pause).
- Mobile layout matters: the page uses a touch joystick, a fire button, and a bomb button. Check touch behaviour when changing input code.

## Code layout inside `index.html`

The script is one IIFE. Major sections, roughly in file order:

- **Storage keys** (`STORAGE_*`) — `localStorage` keys prefixed `skyfighter.`: best score, mute, difficulty, reduced motion.
- **Adaptive performance** (`trackPerf`) — frame-time tracking.
- **Config tables** — `DIFFICULTIES` (spawn rate, enemy speed, shoot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES`.
- **Audio** — `ensureAudio`, `beep`, `noiseBurst`, and named SFX (`EXPLODE_SFX`). Audio is created lazily on first user gesture.
- **HUD helpers** — hearts, bombs, hit flash, combo popups, stage banner, screen shake.
- **Layout/input** — `resize` (fixed `BASE_W = 480`, `BASE_H = 720` logical canvas), joystick, pointer/touch handlers, keyboard handlers.
- **Game state** — `resetGame`, `update(dt)`, `spawnEnemy`, `spawnBoss`, power-ups, `useBomb`, `fireWeapon`.
- **Bosses** — `BOSS_PATTERNS` (each a bullet-pattern function such as `fireRadial`, `fireCross`, `fireHomingSeeded`), `updateBoss`, `killBoss`.
- **Rendering** — `drawPlane`, `drawBossShip`, `drawClouds`, `draw()`.
- **Loop** — `loop(now)` driven by `requestAnimationFrame`, fixed-logic `update(dt)` followed by `draw()`.

Keep these conventions when editing:

- Tune gameplay through the config tables (`DIFFICULTIES`, `BOSSES`, `ENEMY_TYPES`, `THEMES`) rather than hard-coding magic numbers in update logic.
- Game logic lives in `update`/`updateBoss`; drawing lives in `draw` and its helpers. Don't mix state changes into draw functions.
- Respect the `reducedMotion` setting when adding screen shake, flashes, or other motion effects.
- Keep the game inside the single file unless the user asks for a split. Don't introduce frameworks, bundlers, or CDN dependencies.

## Controls (for testing)

- Keyboard: `Space` fires (default prevented); `KeyP` / `Escape` pause; `KeyX` / `Shift` use a smart bomb.
- Touch: joystick in the move zone, fire button, bomb button.
- Difficulty, mute, and reduced-motion are toggled in the UI and persisted to `localStorage`.

## Git and branching

- Development branch for this repo: `claude/gifted-tesla-1ft3em`. Commit and push there; do not push to `main` without explicit permission.
- Push with `git push -u origin <branch>`.
- Do not create pull requests unless the user explicitly asks.
- Commit messages should describe the gameplay or code change in the imperative mood, with a short body when the change is non-trivial.

## Working style

- Make the smallest change that satisfies the request. This is a single-file game; avoid broad refactors or reformatting of unrelated code.
- Don't commit secrets or local config files.
- When a change affects game balance (difficulty numbers, boss HP, spawn rates), say so explicitly in the summary so the user can review the tuning.
