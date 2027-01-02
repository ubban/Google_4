# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

**Sky Fighter** is a Raiden-style vertical shoot-'em-up, delivered as a single self-contained `index.html` (inline CSS, inline JavaScript, HTML5 canvas). There is no build step, no bundler, no package manager, and no test suite.

Files:
- `index.html` — the entire game (markup, styles, and one IIFE-wrapped `<script>` block starting around line 422).
- `README.md` — minimal project stub.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- There are no automated tests or lint tools. Verify changes by playing the game in a browser, including both desktop (keyboard/mouse) and touch (mobile) controls, and by checking the browser console for errors.
- Keep it runnable as a single file. Do not introduce a build step or external dependencies unless the user explicitly asks for them.

## Architecture (inside `index.html`)

All game logic lives in one IIFE. Key parts, roughly in file order:

- **DOM references** — cached at the top of the script (`canvas`, HUD elements, overlay, touch controls, boss bar).
- **Persistence** — `localStorage` keys, all prefixed `skyfighter.`: `bestScore`, `muted`, `difficulty`, `reducedMotion`. Preserve these key names; changing them wipes players' saved data.
- **Adaptive quality** — `trackPerf()` samples frame times and steps a `quality` level (0 full / 1 medium / 2 low) up or down based on average frame time.
- **Difficulty** — `DIFFICULTIES` table (`easy` / `normal` / `hard`) controls spawn rates, enemy speed, enemy fire chance, starting lives and bombs, and boss HP multiplier.
- **Stages and themes** — `KILLS_PER_STAGE` kills advance the stage; `THEMES` supplies the sky palette per stage (cycles through six themes).
- **Enemies** — `ENEMY_TYPES`: `grunt`, `interceptor` (fast, weaving), `tank` (4 HP, slow). `spawnEnemy()` gates types by `minStage`.
- **Bosses** — `BOSSES` holds visual/HP data for six bosses; `BOSS_PATTERNS` holds bullet-pattern functions (radial, aimed spread, columns, spiral, cross, homing, double ring). `spawnBoss()`, `updateBoss()`, `killBoss()`.
- **Weapons and bombs** — `fireWeapon()` implements the Vulcan/Laser system with three power levels. `useBomb()` clears the screen and damages bosses; bombs are limited per difficulty.
- **Power-ups** — `maybeSpawnPowerUp()` / `applyPowerUp()`: `life`, `bomb`, `weapon`.
- **Scoring** — `addScore()` with a kill-chain multiplier; `breakChain()` resets it on damage.
- **Audio** — Web Audio synthesis (`ensureAudio()`, `beep()`, `noiseBurst()`, `sfx` map). Audio is created lazily on first user gesture; respect the mute toggle.
- **Game loop** — `update(dt)` → `draw()` → `loop(now)`. Pause via `togglePause()`.
- **Input** — keyboard (`keys` map on `keydown`/`keyup`), mouse/pointer steering and firing on the canvas (`canvasPointFromEvent`), and a virtual joystick plus FIRE/BOMB buttons for touch (`joystickStart/Move/End`).
- **Canvas sizing** — fixed logical resolution `BASE_W = 480`, `BASE_H = 720`, scaled to fit by `resize()`.

## Controls (keep the in-game hint in sync)

- Mouse: move to steer, click to fire.
- Arrows / WASD: move. Space: fire.
- X or Shift: bomb. P or Esc: pause.
- Mobile: drag left to fly, tap FIRE, tap BOMB.

The control hint lives in `#controlsHint` in the overlay markup. Update it whenever bindings change.

## Conventions

- Plain ES2017+ JavaScript and CSS in the single file. No frameworks, no transpilation.
- Keep constants in the named tables at the top of the script (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coding magic numbers in logic.
- Respect the accessibility features: `announce()` feeds the `aria-live` region; `reducedMotion` suppresses screen shake and heavy effects. New visual effects should honour the reduced-motion flag.
- Respect the adaptive `quality` level when adding expensive draw work.
- Keep `touch-action: none` and the `user-select: none` behaviour intact on the game container to avoid scroll/zoom interference during play.
- Keep the page usable on small screens (viewport meta, `safe-area-inset` handling in the HUD).

## Git

- Develop on the branch designated for the session; do not push to other branches without permission.
- Commit messages: imperative summary line, with a short body explaining the gameplay or technical change when non-trivial.
