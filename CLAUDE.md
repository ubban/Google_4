# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a small static project containing one game: **Sky Fighter**, a Raiden-style vertical shoot-'em-up.

| File        | Purpose |
|-------------|---------|
| `index.html` | The entire game: inline `<style>`, HTML overlay/HUD markup, and one inline `<script>` (~1,670 lines total). |
| `README.md`  | Placeholder; contains only the title and a stray timestamp. |
| `CLAUDE.md`  | This file. |

There is no framework, no bundler, no `package.json`, no test suite, and no linter configuration. Nothing needs to be installed or built.

## Running it

Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000/
```

There are no external network dependencies. The only URL in the file is the SVG namespace string; the favicon is an inline `data:` URI.

## Code layout inside `index.html`

- **Markup (lines ~361–421):** `#container` holds the `<canvas id="gameCanvas">`, a vignette and flash overlay, the HUD (`#hud`: score, best, multiplier, weapon, hearts, bombs), the boss health bar, the top-right buttons (`#muteBtn`, `#motionBtn`, `#pauseBtn`), touch controls (`#touchControls`), and the start/title overlay (`#overlay`).
- **Script (lines ~422–1669):** wrapped in a single IIFE with `'use strict'`. Nothing is exposed on `window`, so keep new code inside that IIFE.
- **Config constants (top of script):**
  - `DIFFICULTIES` — per-difficulty spawn rates, enemy speed and fire chance, lives, bombs, and boss HP multiplier (`easy` / `normal` / `hard`).
  - `KILLS_PER_STAGE` — kills needed to advance a stage.
  - `THEMES` — sky palettes cycled per stage.
  - `ENEMY_TYPES` — `grunt`, `interceptor` (weaving), `tank` (4 HP, appears from stage 2).
  - `BOSSES` — six boss designs with colors and an `hpMul`.
  - `BOSS_PATTERNS` — bullet-pattern functions (radial, aimed spread, columns, spiral, cross, homing, double ring).
- **Persistence:** `localStorage` keys prefixed `skyfighter.` — `bestScore`, `muted`, `difficulty`, `reducedMotion`.
- **Core loop:** `loop(now)` clamps `dt` to 0.05 s, then calls `update(dt)` followed by `draw()` while the game is running and not paused, via `requestAnimationFrame`.
- **Game state transitions:** `resetGame()` → `update()`/`draw()` → `loseLife()` / `killBoss()` → `endGame()`. `togglePause()` handles pause.
- **Input:** keyboard (`keydown`/`keyup` on `window`, keyed by `e.code`), mouse on the canvas (steer and fire), and touch (`#moveZone` joystick, `#fireBtn`, `#bombBtn`).
- **Audio:** `ensureAudio()` lazily creates the `AudioContext` on first user gesture. Sound effects are synthesized with `beep()` and `noiseBurst()`; there are no audio files.
- **Accessibility:** `announce()` writes to the `#srLive` live region. Reduced motion (screen shake, flash, pulse) follows the OS `prefers-reduced-motion` setting unless toggled.
- **Responsive sizing:** `BASE_W = 480`, `BASE_H = 720`; `resize()` scales the canvas to fit the viewport.

## Conventions to keep

- **Single file.** Keep HTML, CSS, and JS in `index.html` unless the user asks for a split. Do not introduce a build step or package manager without being asked.
- **No external assets or CDNs.** Keep the game runnable offline by opening the file directly. Use canvas drawing and synthesized audio rather than image or sound files.
- **Stay inside the IIFE.** Do not add globals.
- **Preserve the storage keys.** Renaming `skyfighter.*` keys resets players' saved best score, mute, difficulty, and motion preferences.
- **Keep the game loop frame-rate independent.** Scale movement and timers by `dt`; the existing 0.05 s clamp prevents tab-switch jumps.
- **Respect accessibility hooks.** New visual effects that shake or flash should check `reducedMotion`. New status messages should go through `announce()`.
- **Touch parity.** Any new control must work with both mouse/keyboard and the touch controls, and the on-screen `controlsHint` text should be updated to match.

## Verifying changes

No automated tests exist. To check a change:

1. Open `index.html` in a browser (or use the pre-installed Playwright Chromium if scripting a check).
2. Start a game on each difficulty and confirm the HUD updates (score, lives, bombs, weapon level).
3. Reach a boss (kill count per stage × stage progression) and confirm the boss bar appears and the boss patterns fire.
4. Check pause (`P`/`Esc` or the pause button), mute, and the reduced-motion toggle.
5. Check the layout at phone width with touch controls visible.
6. Confirm no console errors.

Use a browser check for any change to rendering, input, or the HUD; reading the code alone is not enough for those.

## Git

- Development branch for this session: `claude/gifted-tesla-bfltfs`. Push there; do not push to other branches without explicit permission.
- Do not open a pull request unless the user asks for one.
