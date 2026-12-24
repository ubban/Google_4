# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

A small, dependency-free browser game, **Sky Fighter** (a Raiden-style vertical shoot-em-up). The entire game lives in one file:

- `index.html` (~1,670 lines): inline `<style>`, markup, and one inline `<script>` wrapped in an IIFE with `'use strict'`.
- `README.md`: minimal placeholder. The file currently contains a stray timestamp line; leave it alone unless asked.

There is no build step, no package manager, no bundler, no test suite, and no linter configured. Do not add any of these unless the user asks.

## Running it

Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000/index.html
```

## Architecture of `index.html`

Everything is plain JavaScript on a single `<canvas id="gameCanvas">` at a fixed logical resolution of **480 × 720** (`BASE_W`, `BASE_H`). `resize()` scales the canvas CSS size to fit the window (capped at 1.6×); game logic always works in logical pixels.

Major sections, in file order (search for the comment banners `// ----------`):

1. **DOM references**: every `getElementById` lookup is grabbed once at the top of the IIFE.
2. **Persistence**: `localStorage` keys prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Keep this prefix for any new keys.
3. **Adaptive performance**: `trackPerf()` samples frame times and steps a `quality` level (0 full, 1 medium, 2 low).
4. **Config tables**:
   - `DIFFICULTIES` (`easy` / `normal` / `hard`): spawn rate, enemy speed, enemy fire chance, lives, bombs, boss HP multiplier.
   - `THEMES`: background palettes; the stage number selects one.
   - `ENEMY_TYPES`: `grunt`, `interceptor` (weaving), `tank` (4 HP, appears from stage 2).
   - `BOSSES`: six bosses (VANGUARD → TITAN), each with colors and an `hpMul`. `BOSS_PATTERNS` holds each boss's attack functions (`fireRadial`, `fireAimedSpread`, `fireSpiralBurst`, etc.).
   - `KILLS_PER_STAGE` = 18.
5. **Audio**: a Web Audio synth (`ensureAudio`, `beep`, `noiseBurst`) plus a named-effects table `sfx`. There are no audio files. `muted` gates output.
6. **Input**: keyboard (arrows/WASD move, Space fire, X/Shift bomb, P/Esc pause), mouse (move to steer, click to fire), and touch (left-side joystick, FIRE and BOMB buttons). `keys` holds key state; `joyVec` holds joystick output.
7. **Game state and loop**: `resetGame()`, `update(dt)` (movement, firing, collisions, spawning, power-ups, bosses), `draw()`, and `loop(now)`, which caps `dt` at 0.05 s and runs only while `running && !paused`.
8. **Accessibility**: `announce()` writes to the `aria-live` region; `reducedMotion` (also honours `prefers-reduced-motion`) toggles screen shake, flashes, and pulses via the `reduced-motion` body class.

Game-rule summary (for reference when changing balance):
- Lives and bombs depend on difficulty. Losing a life triggers `loseLife()`; zero lives calls `endGame()`, which saves the best score.
- Power-ups: `life`, `bomb`, `weapon` (raises the weapon level, shown in the HUD as VULCAN etc.). They are rendered green/yellow/red respectively.
- Score uses a chain multiplier (`addScore`, `breakChain`).

## Conventions

- **Keep it a single self-contained file** unless the user asks for a split. No external CDNs, fonts, or network calls. The favicon is an inline SVG data URI.
- **Match the existing style**: 2-space indentation, single quotes in JS, `const` by default, `let` for mutable state, and `// ---------- Section ----------` banners.
- **Keep the IIFE and `'use strict'`.** Do not leak globals.
- **Preserve accessibility hooks** when touching UI: keep `aria-live` announcements, `title`/labels on icon buttons, and the reduced-motion path.
- **Respect the frame-time model.** Game speeds are in pixels per second and multiplied by `dt`; do not introduce per-frame movement that ignores `dt`.
- **Performance:** avoid allocating per-frame objects in hot paths, and honour the adaptive `quality` level when adding visual effects.

## Verifying changes

There are no automated tests. For any gameplay or UI change:

1. Open `index.html` in a browser (or use the Playwright/Chromium setup described in the environment) and play through at least one stage.
2. Check the console for errors.
3. Exercise the paths you touched: pause (P/Esc), bomb (X/Shift), difficulty switching, mute, reduced-motion toggle, game over, and best-score persistence across reloads.
4. For touch changes, test with touch emulation.

If you cannot run it, say so explicitly rather than claiming it works.

## Git and delivery

- Default development branch for this workspace: `claude/gifted-tesla-f0uwe2`. Commit and push there; do not push to `main` without explicit permission.
- Do **not** open a pull request unless the user asks for one.
- Keep commits focused. Use imperative, descriptive subject lines.
