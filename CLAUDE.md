# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser. The whole game is a single self-contained file:

- `index.html` (~1,670 lines): inline CSS in `<style>`, markup, and one inline `<script>` IIFE that holds all game logic, rendering (2D canvas), input, audio (Web Audio API), and persistence (`localStorage`).
- `README.md`: a one-line title. Keep it accurate if you touch it.

There is no build system, package manager, bundler, test suite, or linter. Nothing is compiled or installed.

## Repository layout

```
index.html   # The entire game: markup, CSS, JS
README.md    # Minimal project readme
CLAUDE.md    # This file
```

## Running the game

Open `index.html` directly in a modern browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000/
```

No install step is needed.

## Verifying changes

There are no automated tests. After changing game code, verify by:

1. Loading `index.html` in a browser and checking the browser console for errors.
2. Playing a few stages: movement, firing, bombs, power-ups, enemies, bosses, stage transitions, pause, and game over.
3. Checking the HUD and overlays at both desktop and phone-sized viewports. The page uses `user-scalable=no` and `viewport-fit=cover`, and should not scroll horizontally on a phone.
4. Checking touch controls (joystick, FIRE, BOMB) when touch input is touched.

For UI or visual changes, a headless browser (Playwright with the pre-installed Chromium) can take screenshots for comparison.

## Architecture notes (inside `index.html`)

The script is wrapped in a single IIFE with `'use strict'`. Key sections, in file order:

- **DOM references**: `document.getElementById` lookups at the top of the script. IDs in the markup must match these lookups.
- **Storage keys**: `STORAGE_BEST` (`skyfighter.bestScore`), `STORAGE_MUTE` (`skyfighter.muted`), `STORAGE_DIFF` (`skyfighter.difficulty`), `STORAGE_REDUCED` (`skyfighter.reducedMotion`). Renaming a key orphans existing players' saved data, so change them only deliberately.
- **Adaptive performance**: `trackPerf` samples the last 45 frame times and steps a `quality` level (0 full, 1 medium, 2 low) up or down to hold frame rate.
- **Tuning tables**:
  - `DIFFICULTIES` (easy / normal / hard): spawn rates, enemy speed, enemy fire chance, starting lives and bombs, boss HP multiplier.
  - `KILLS_PER_STAGE` (18): kills needed to advance a stage.
  - `THEMES`: six sky palettes cycled by stage, `(stage - 1) % THEMES.length`.
  - `ENEMY_TYPES`: `grunt`, `interceptor` (weaves), and `tank` (4 HP, from stage 2).
  - `BOSSES`: six bosses (VANGUARD, BEHEMOTH, SPECTER, DREADNOUGHT, WRAITH, TITAN) with colors and an `hpMul`.
- **Input**: keyboard (`keys` map on `e.code`), mouse on the canvas (steer and click to fire), and touch joystick plus FIRE and BOMB buttons. `isTouchDevice` shows the touch controls.
- **Game loop**: `update(dt)` handles movement, firing, collisions, spawning, and scoring. `drawPlane`, `drawBossShip`, and related helpers render. `resetGame()` restores initial state.
- **Power-ups**: spawned by `maybeSpawnPowerUp` with type `life`, `bomb`, or `weapon`. `applyPowerUp` handles pickup. Weapon upgrades go level 1 → 2 → 3, then swap between `vulcan` and `laser`.
- **Boss patterns**: `fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, and `fireDoubleRing`, driven by `updateBoss`. `killBoss` and `loseLife` handle boss death and player damage. `endGame` writes the best score.
- **Audio**: `ensureAudio` lazily creates the `AudioContext` (browsers require a user gesture first). `beep` and `noiseBurst` are the primitives for sound effects, and `sfx` groups them. The mute state is persisted.
- **Accessibility**: `announce()` writes to the `#srLive` live region. Reduced-motion mode disables screen shake, screen flash, and pulses. The initial value respects `prefers-reduced-motion`.
- **Pause**: `togglePause()` is bound to `P` and `Esc` and to the pause button.

## Conventions

- Keep everything in `index.html` unless there is a clear reason to split it. If you do split it, update the layout section above and make sure paths are relative, with no leading slash.
- Use the existing style: two-space indentation, single quotes in JS, `const` by default, and `let` only for values that change.
- Keep tuning values in the existing tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than scattering magic numbers through the logic.
- Don't add external scripts or stylesheets unless they are needed. The game currently has no external dependencies.
- Preserve the `#` ids and class names that the script queries. Check with `grep getElementById index.html` before renaming anything in the markup.
- Preserve touch support. Every new input must work with both keyboard and touch, or have a clear fallback.
- Keep the mobile layout working: check `#hud`, `#topBar`, `#touchControls`, and the overlay at phone widths.
- For a quick syntax check without a browser, extract the `<script>` body from `index.html` into a scratch file and run `node --check` on it. There is no other build step.

## Git workflow

- Development branch: `claude/gifted-tesla-9pq33f`. Commit and push there. Push with `git push -u origin <branch>`, retrying network failures with backoff.
- Do not push to other branches without explicit permission.
- Do not create a pull request unless the user explicitly asks for one.
- Commit messages should be short and imperative, describing the change (for example, "Add boss telegraph flash", "Fix stage counter reset on restart").
- Do not commit secrets or local settings files (for example `.env` or `.claude/settings.local.json`).

## Notes for future changes

- Gameplay balance changes should be made in the tuning tables first. Avoid hard-coding values in update logic.
- When adding a new enemy, boss, theme, or power-up type, update every place that switches on the type, including spawn, update, draw, and pickup logic.
- Test on at least one touch-capable setup before shipping input changes, because mouse and keyboard handling is separate from the touch path.
