# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a small single-page game, **Sky Fighter**: a Raiden-style vertical shoot-em-up built as one HTML5 canvas app.

| File | Purpose |
| --- | --- |
| `index.html` | The entire game: markup (~lines 1–420), CSS (inline `<style>`), and JavaScript (inline `<script>`, an IIFE starting ~line 422). |
| `README.md` | Placeholder. Contains only the repo name and a timestamp. |

There is no build step, package manager, bundler, test suite, linter, or CI config. Do not add one unless asked.

## Running it

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- For a quick visual check in a headless browser, Playwright is pre-installed. See the environment notes for how to launch it.

## Code layout inside `index.html`

The script is one IIFE. Top to bottom it contains:

1. **Storage keys** (`STORAGE_*`): `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. These are read with `localStorage` at startup.
2. **Config tables**
   - `DIFFICULTIES` (easy / normal / hard): spawn rates, enemy speed and fire chance, starting lives and bombs, and boss HP multiplier.
   - `KILLS_PER_STAGE` (18): kills needed to advance a stage.
   - `THEMES`: sky gradients, cloud and sun colors, and names. One theme is used per stage.
   - `ENEMY_TYPES`: `grunt`, `interceptor` (weaves), and `tank` (4 HP, unlocks at stage 2).
   - `BOSSES`: six bosses with colors and HP multipliers.
3. **Audio**: a lazily created `AudioContext` (`ensureAudio`) with synthesized `beep` and `noiseBurst` effects. Nothing is loaded from disk.
4. **UI helpers**: hearts and bombs HUD, hit flash, combo pops, stage banner, and screen shake.
5. **Input**: keyboard (`keys[e.code]`), touch joystick and fire/bomb buttons, and mouse steering and fire on the canvas.
6. **Game state and logic**: `resetGame`, `update(dt)`, spawning (`spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`), weapons (`fireWeapon`, power levels), bombs (`useBomb`), scoring with a kill-chain multiplier (`addScore`, `breakChain`), `loseLife`, `endGame`, and pause (`togglePause`).
7. **Boss patterns**: `BOSS_PATTERNS` and the `fire*` helpers (radial, aimed spread, columns, spiral, cross, homing, double ring).
8. **Rendering**: `draw()` and helpers `drawPlane`, `drawBossShip`, `drawClouds`. Drawing is plain 2D canvas.
9. **Main loop**: `loop(now)` uses `requestAnimationFrame`. `resize()` scales a fixed 480×720 logical canvas to the window.

The script looks up DOM elements by id near its top (for example `startBtn`, `pauseBtn`, `muteBtn`, `motionBtn`, `bestEl`, `diffButtons`). Renaming an element id in the markup means updating the lookup too. `#controlsHint` is a markup id that is only displayed text.

## Controls (keep in sync with `#controlsHint` in the markup)

- Mouse: move to steer, click to fire.
- Arrows or WASD: move. Space: fire.
- X or Shift: bomb. P or Esc: pause.
- Touch: drag left to fly, tap FIRE, tap BOMB.

If you change a binding, update the `keydown` handler and the `#controlsHint` text together.

## Conventions

- **Keep it a single file.** Styles, markup, and script all stay in `index.html` unless the user asks for a split.
- **No external dependencies.** The game uses no CDN scripts, fonts, or images. Keep it that way. Keep audio synthesized.
- **Preserve persistence keys.** Changing a `skyfighter.*` key resets players' saved best score, mute, difficulty, and motion settings. Only change one on purpose, and mention it in the commit.
- **Respect reduced motion.** The `reducedMotion` setting and the `prefers-reduced-motion` media query gate screen shake and other motion effects. New effects should honor that flag.
- **Mobile must still work.** The game targets phones as well as desktops. Test touch changes, not just keyboard ones.
- **Keep the game loop frame-rate independent.** Movement and timers use the `dt` passed into `update(dt)`. Do not hard-code per-frame steps.
- **Match the existing style.** Two-space indentation, `const` and `let`, arrow callbacks, and short helper functions.

## Verifying changes

There are no automated tests. Before saying a change works:

1. Load `index.html` in a browser and check the browser console for errors.
2. Start a game, then exercise the area you changed: firing, a bomb, a stage transition, a boss, pause, game over, and difficulty switching.
3. For layout or touch changes, check a narrow viewport as well as a desktop one.

If you cannot run a browser, say so, and describe only what you verified by reading the code.

## Git

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-ws8qn6`). Do not push to `main` unless explicitly told to.
- Commit messages describe the gameplay or visual change in the imperative mood, with a short body where useful.
- Do not open a pull request unless the user asks for one.
