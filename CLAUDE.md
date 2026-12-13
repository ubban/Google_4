# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, single-file web project: **Sky Fighter**, a Raiden-style
vertical shoot-'em-up built as one HTML5 canvas page.

- `index.html` — the entire game: markup, CSS (inline `<style>`), and JavaScript (inline `<script>`).
- `README.md` — minimal project readme.

There is no build step, package manager, bundler, or test suite. Nothing needs to be installed.

## Running the game

- Open `index.html` directly in a browser, or serve the directory with any static server
  (for example `python3 -m http.server` from the repo root) and visit it.
- Verify changes by playing them in a browser. There are no automated tests to run.

## Code layout inside `index.html`

The game script is a single IIFE (`(function () { ... })();`) inside one `<script>` tag. Key areas, roughly in file order:

- **Config constants** — `DIFFICULTIES` (easy / normal / hard: spawn rates, enemy speed,
  enemy fire chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES`,
  `ENEMY_TYPES`, `BOSSES`.
- **Persistence keys** — `localStorage` keys prefixed `skyfighter.`:
  `bestScore`, `muted`, `difficulty`, `reducedMotion`. Reads and writes go straight to
  `localStorage`, so guard new accesses with try/catch if storage may be blocked (private windows).
- **Audio** — Web Audio helpers (`ensureAudio`, `beep`, `noiseBurst`, `panFor`).
  Audio is created lazily on first user input.
- **Input** — keyboard (`keys[e.code]`), touch joystick and FIRE/BOMB buttons, and mouse
  (move to steer, click to fire). Canvas is scaled from a `BASE_W × BASE_H` (480 × 720)
  logical size in `resize()`.
- **Game state and loop** — `resetGame()`, `update(dt)`, `draw()`, and `loop(now)`.
  Updates are delta-time based.
- **Weapons, bombs, power-ups** — `fireWeapon()` (Vulcan / Laser, 3 power levels),
  `useBomb()`, `applyPowerUp()`, `maybeSpawnPowerUp()`.
- **Bosses** — `spawnBoss()`, `updateBoss()`, `killBoss()`, with attack patterns in
  `BOSS_PATTERNS` (one entry per boss design, indexed by `BOSSES`).
- **Rendering helpers** — `drawPlane`, `drawBossShip`, `drawClouds`, explosions, screen shake,
  hit/bomb flashes, combo popups, stage banners.
- **Game over** — `loseLife()`, `endGame()` (updates best score).

Controls (also shown in the in-game hint, `#controlsHint`):
- Mouse: move to steer, click to fire.
- Arrows / WASD: move. Space: fire. X or Shift: bomb. P or Esc: pause.
- Mobile: drag left to fly, tap FIRE, tap BOMB.

## Conventions

- Keep the project as a single self-contained HTML file unless the user asks for a restructure.
  Do not add a build system, framework, or dependencies without an explicit request.
- Use plain ES2015+ JavaScript and the existing style: 2-space indentation, `const`/`let`,
  arrow functions in callbacks, and short helper functions.
- Keep the game usable on phones: preserve the touch controls, `touch-action: none`,
  and the viewport-fit / safe-area handling in the `<meta>` and CSS.
- Respect the existing reduced-motion setting when adding new screen effects
  (shake, flashes, and similar).
- When changing gameplay numbers, prefer editing the config constants (`DIFFICULTIES`,
  `BOSSES`, `ENEMY_TYPES`, `KILLS_PER_STAGE`) over hard-coding values in logic.
- Do not commit secrets or external network dependencies. The game currently loads nothing external.

## Git workflow

- Develop on the branch the session was given (currently `claude/gifted-tesla-ljzk5k`).
  Do not push to other branches without explicit permission.
- Do not open pull requests unless the user explicitly asks for one.
- Keep commit messages descriptive: a short summary line, then bullets for notable changes.

## Notes for future changes

- The repository currently has two commits: `Initial commit` and
  `Add Sky Fighter: Raiden-style vertical shoot-em-up game`.
- `README.md` is a stub. Update it if the project gains setup or usage instructions.
