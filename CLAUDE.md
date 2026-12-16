# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a single-page HTML5 canvas game, **Sky Fighter** — a Raiden-style vertical shoot-'em-up.

- `index.html` — the entire game: markup, CSS (`<style>`, ~lines 10–362), and one inline script (`<script>`, ~line 422 onward) wrapped in an IIFE.
- `README.md` — minimal project readme.

There is no build step, package manager, bundler, test suite, or external dependency. Do not introduce one unless the user asks for it.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server` and visit `http://localhost:8000`). No install step is needed.

## Code layout inside `index.html`

The script is organized as a single IIFE with `'use strict'`. Sections appear in this order, marked by `// ---------- … ----------` comments:

1. **DOM references** — `document.getElementById(...)` lookups at the top. Element IDs in the markup must stay in sync with these lookups.
2. **Storage keys** — `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED`. All are prefixed `skyfighter.`.
3. **Accessibility helpers** — `announce()` writes to the `#srLive` live region. Use it for status changes that screen-reader users should hear.
4. **Adaptive performance** — `trackPerf()` samples frame times and steps a `quality` level (0 full, 1 medium, 2 low).
5. **Tuning data** — these tables are the main levers for game balance; prefer editing them over hard-coding numbers:
   - `DIFFICULTIES` — `easy` / `normal` / `hard`: spawn timing, enemy speed, enemy shoot chance, starting `lives`, starting `bombs`, and `bossHpMul`.
   - `KILLS_PER_STAGE` — kills needed to advance a stage (currently 18).
   - `THEMES` — sky/cloud/sun palettes cycled per stage.
   - `ENEMY_TYPES` — `grunt`, `interceptor` (weaves), and `tank` (multi-hit, `minStage: 2`).
   - `BOSSES` — boss colour schemes and `hpMul`.
   - `BOSS_PATTERNS` (defined near `fireRadial`) — bullet patterns each boss design uses.
6. **Audio** — a Web Audio synth (`ensureAudio`, `beep`, `noiseBurst`, and the `sfx` object). Audio is created lazily on the first user gesture, so keep calls to `ensureAudio()` on input handlers.
7. **Input** — keyboard (arrows/WASD move, `Space` fire, `X`/`Shift` bomb, `P`/`Escape` pause; movement is read from `keys[e.code]` inside `update()`), touch joystick plus FIRE/BOMB buttons (`#touchControls`, shown only on touch devices), and mouse on the canvas (move to steer, click to fire).
8. **Game state and logic** — `resetGame()`, `update(dt)`, spawning (`spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`), weapons (`fireWeapon`), bombs (`useBomb`), power-ups (`applyPowerUp`), boss behaviour (`updateBoss`, `killBoss`), and `loseLife` / `endGame` / `togglePause`.
9. **Rendering** — `draw()`, `drawPlane`, `drawBossShip`, `drawClouds`. Drawing is separate from `update()`; keep it that way.
10. **Main loop** — `loop(now)` clamps `dt` to 0.05 s, then calls `update` and `draw` only while `running && !paused`.

The logical play field is `BASE_W × BASE_H` = **480 × 720**. `resize()` scales the canvas to fit the window, so write game coordinates in base units.

## Conventions

- **Single file.** Keep HTML, CSS, and JS together in `index.html` unless the user asks for a split.
- **No external network dependencies.** Do not add CDN scripts or fonts without asking.
- **Persist user settings** only through the `skyfighter.*` localStorage keys, and wrap any new storage access in try/catch in case storage is blocked.
- **Respect reduced motion.** Check `reducedMotion` before adding screen shake, flashes, or other motion effects.
- **Keep tuning in the data tables** (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than scattering magic numbers through logic.
- **Match the existing style:** 2-space indentation, single quotes, `const`/`let`, arrow functions for callbacks, and short `// ----------` section headers.
- **Mobile first.** Any new control needs a touch path as well as keyboard and mouse. Use `e.preventDefault()` with `{ passive: false }` on touch handlers that must block scrolling.

## Testing

There is no automated test suite. Verify changes by opening `index.html` in a browser and checking, at minimum:

- Start, pause (`P`/`Escape`), and game-over flows; the best score persists across reloads.
- Each difficulty button, and that the choice persists.
- Mute and reduced-motion toggles, and that they persist.
- Stage advancement and the boss fight (health bar appears, boss defeat advances the stage).
- Bomb use (`X`/`Shift`) and power-up pickup.
- Layout and touch controls at a phone-sized viewport.

If you add non-trivial logic, consider factoring it into a pure function so it can be checked quickly from the browser console.

## Git workflow

- Develop on the branch **`claude/gifted-tesla-cug1xq`** and push there with `git push -u origin claude/gifted-tesla-cug1xq`.
- Do not push to other branches without explicit permission.
- Do not open a pull request unless the user explicitly asks for one.
- Write commit messages in the imperative mood with a short summary line, followed by a body explaining the why when it is not obvious.
