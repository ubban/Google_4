# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this project is

**Sky Fighter** is a Raiden-style vertical shoot-'em-up played in the browser, built as a single-page HTML5 canvas app. There is no framework, no bundler, no package manager, and no network dependency.

## Repository layout

| Path | Purpose |
| --- | --- |
| `index.html` | The entire game: markup, CSS (`<style>`, ~lines 10–360), canvas/HUD/overlay DOM, and all JavaScript (`<script>`, ~line 422 to end). |
| `README.md` | Minimal project readme. |
| `CLAUDE.md` | This file. |

There is no `package.json`, build step, linter config, or test suite. Do not add one unless asked.

## Running the game

- Open `index.html` directly in a browser. No server is required.
- For a quick check from the shell, `python3 -m http.server` in the repo root, then visit `http://localhost:8000`.
- Verify gameplay changes in a real browser (the `run` skill or Playwright's pre-installed Chromium), not just by reading the code. Check the title overlay, a stage's waves, a boss fight, game over, and the pause overlay.

## Architecture of `index.html`

The script is one IIFE (`(function () { 'use strict'; ... })();`). Keep new code inside it; do not add globals.

Major sections, in the order they appear in the script:

1. **DOM references**: every element is looked up once at the top via `getElementById`. Add new HUD/overlay elements there.
2. **Storage keys**: `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. All `localStorage` access must tolerate missing or blocked storage, as it does today. Renaming a key silently resets that player setting.
3. **Adaptive performance** (`trackPerf`): averages the last 45 frame times and steps a `quality` level (0 full, 1 medium, 2 low) that drawing code uses to reduce effects.
4. **Tuning data**:
   - `DIFFICULTIES`: spawn rates, enemy speed and shoot chance, starting `lives`, `bombs`, and `bossHpMul` for `easy`, `normal`, `hard`.
   - `KILLS_PER_STAGE` (18): kills needed to advance a stage.
   - `THEMES`: six sky palettes that cycle per stage.
   - `ENEMY_TYPES`: `grunt`, `interceptor` (weaves), `tank` (4 HP, appears from stage 2).
   - `BOSSES`: six bosses (VANGUARD through TITAN), each with colors, a `hpMul`, and a fire pattern.
5. **Audio**: a Web Audio synth (`ensureAudio`, `beep`, `noiseBurst`, the `sfx` table). Audio is created lazily on first user gesture. Do not add audio files.
6. **UI helpers**: hearts, bombs, flash effects, combo pop, stage banner, screen shake, and `announce` for screen readers (`srLive`).
7. **Layout**: `BASE_W = 480`, `BASE_H = 720` is the logical playfield. `resize()` scales the canvas to fit the viewport, and the logical coordinates stay fixed.
8. **Input**: keyboard (below), mouse/touch pointer, and an on-screen joystick plus fire and bomb buttons that appear on touch devices.
9. **Game state and loop**: `resetGame()` initializes `player`, `bullets`, `enemies`, `enemyBullets`, `particles`, `powerUps`, `boss`, `score`, `lives`, and bombs. `update(dt)` runs game logic, `draw()` renders, and `loop(now)` drives both via `requestAnimationFrame`. `dt` is clamped to 50 ms.
10. **Weapons and power-ups**: `fireWeapon()` implements the Vulcan and Laser weapons. A `weapon` power-up raises `player.level` up to 3, then switches to the other weapon at level 1. `applyPowerUp()` also handles `bomb` and `life` pickups (capped at `maxBombs` and `maxLives`). `useBomb()` clears the screen and damages bosses.
11. **Bosses**: `BOSS_PATTERNS` holds the bullet-pattern functions (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`). `updateBoss`, `killBoss`.
12. **Lifecycle**: `loseLife()`, `endGame()`, `togglePause()`. Best score is written to storage in `endGame`.
13. **Rendering**: `drawPlane`, `drawBossShip`, `drawClouds` (parallax layers), then `draw()`.

### Controls

- Move: arrow keys or WASD (also mouse/touch).
- Fire: hold `Space`. Fire is also available on the touch fire button.
- Bomb: `X` or either `Shift`.
- Pause: `P` or `Escape`.
- Mute and reduced-motion toggles are in the HUD.

## Conventions

- **Single file.** Keep HTML, CSS, and JS in `index.html` unless the user asks for a split.
- **No external dependencies.** No CDN scripts, fonts, or npm packages. The page must work offline from a file URL.
- **Match the existing style:** two-space indentation, `const`/`let`, arrow functions for callbacks, `'use strict'`, and short section headers in the form `// ---------- Name ----------`.
- **Tune through the data tables** (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coding numbers in logic.
- **Respect reduced motion.** Effects such as screen shake, flashes, and parallax should be gated by `reducedMotion` or `quality`.
- **Keep it accessible.** Announce important state changes through `announce()`, and keep the on-screen controls usable with touch.
- **Keep the touch layout working** at phone width with `viewport-fit=cover` and safe-area insets. Do not introduce horizontal page scroll.

## Making changes

1. Read the relevant section of `index.html` before editing. The file is long, so use Grep for function names.
2. Make the smallest change that does the job. Do not refactor unrelated code.
3. Test in a browser, including at least one touch-sized viewport if the change touches layout or input.
4. Check that the browser console shows no errors.

## Git

- Development branch for this session: `claude/gifted-tesla-3ddlj0`. Push there with `git push -u origin <branch>`. Do not push to other branches without explicit permission.
- Do not create a pull request unless the user explicitly asks for one.
- Do not commit secrets or local config files.
