# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small, dependency-free browser game: **Sky Fighter**, a Raiden-style vertical shoot-'em-up. The entire game lives in one file, `index.html`, which contains inline CSS (`<style>`, roughly lines 10–359), markup, and a single IIFE-wrapped inline script (`<script>`, roughly lines 422–1667). `README.md` is a placeholder.

There is no build step, no package manager, no bundler, no test suite, and no linter configured. Do not add one unless asked.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- There are no automated tests. Verify changes by playing the game in a browser (keyboard and, if relevant, touch layout) and checking the console for errors.
- Keep the game working at the fixed logical resolution `BASE_W = 480`, `BASE_H = 720`; `resize()` scales the canvas to the viewport.

## Code layout (inside `index.html`)

- **Constants** near the top of the script: storage keys (`skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`), `DIFFICULTIES`, `KILLS_PER_STAGE` (18), `THEMES` (six stage palettes, cycled per stage), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses, indexed by `(stage - 1) % BOSSES.length`). Themes use the same stage cycling.
- **Audio**: `ensureAudio()`, `beep()`, `noiseBurst()`, and the `sfx` helpers use the Web Audio API. Audio is created lazily on the first user gesture; respect the mute toggle.
- **Game state and loop**: `resetGame()`, `update(dt)`, `draw()`, and `loop(now)` driven by `requestAnimationFrame`. `update` takes a delta time in seconds.
- **Weapons and power-ups**: `fireWeapon()` (vulcan and laser), `applyPowerUp()` (life, bomb, weapon swap), `useBomb()`.
- **Bosses**: `spawnBoss()`, `updateBoss()`, `killBoss()`, and `BOSS_PATTERNS` (radial, aimed spread, columns, spiral, cross, homing, double ring).
- **Lifecycle**: `loseLife()`, `endGame()`, `togglePause()`.
- **Accessibility**: `announce()` writes to the `srLive` live region; a reduced-motion toggle controls screen shake and similar effects; `prefers-reduced-motion` is used as the default.
- **Performance**: `trackPerf(dt)` monitors frame time.

## Controls

- Move: arrow keys / WASD, mouse (steer over the canvas), or touch joystick (`moveZone`).
- Fire: hold Space, hold the mouse button on the canvas, or hold the fire button (`fireBtn`).
- Bomb: `X` or Shift, or the bomb button.
- Pause: `P` or Escape.
- Difficulty is chosen from the `.diffBtn` buttons (easy, normal, hard) and persisted in localStorage.

## Conventions

- Keep everything in the single HTML file unless the user asks for a split. No external dependencies or CDN links.
- Match the existing style: 2-space indentation, `const`/`let`, single quotes in JS, named constants for tunable numbers (put new tuning values in the existing constant objects rather than hard-coding them).
- Persist player settings only through the existing `skyfighter.*` localStorage keys; add a new key with the same prefix if one is needed.
- Do not introduce new global variables; keep new code inside the IIFE.
- Preserve the `prefers-reduced-motion` and mute behaviour when adding visual or audio effects.
- Touch and keyboard input must both keep working when changing controls.

## Git

- Development branch for this work: `claude/gifted-tesla-0xbzzu`. Push there; do not push to other branches without explicit permission.
- Do not open a pull request unless the user asks for one.
