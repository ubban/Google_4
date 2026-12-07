# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static project containing **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser on a single `<canvas>`.

- `index.html` — the entire game: markup, CSS (inline `<style>`), and JavaScript (one inline `<script>` wrapped in an IIFE). About 1,670 lines.
- `README.md` — a stub. It has no real project documentation.

There is no build step, package manager, bundler, test suite, linter, or CI config. Do not add one unless asked.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000/
```

Verifying changes means loading the game in a browser and playing it. There are no automated tests to run.

## Code layout inside `index.html`

- **Markup**: `#container` holds the `<canvas id="gameCanvas">`, the HUD (`#hud`, `#topBar`), touch controls (`#touchControls`), and the start/pause overlay (`#overlay`).
- **Config tables** near the top of the script:
  - `DIFFICULTIES` — spawn rates, enemy speed and fire chance, lives, bombs, and boss HP multiplier per difficulty (`easy`, `normal`, `hard`).
  - `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`), and `BOSSES` (six bosses, cycled by stage).
- **Persistence**: `localStorage` keys are prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Read and write them through the existing constants. Do not add new unprefixed keys.
- **Game loop**: `loop(now)` runs on `requestAnimationFrame`, clamps `dt` to 0.05 s, calls `update(dt)` then `draw()` when running and not paused. `trackPerf` adapts a `quality` level (0–2) from frame timing.
- **Update / draw split**: `update(dt)` handles simulation (spawning, collisions, scoring, power-ups); `draw()` handles rendering. Keep logic out of `draw()`.
- **Bosses**: `BOSS_PATTERNS` holds the bullet-pattern functions (`fireRadial`, `fireAimedSpread`, `fireCross`, `fireHomingSeeded`, etc.). `updateBoss` and `killBoss` manage their state.
- **Audio**: WebAudio, created lazily by `ensureAudio()` on the first user gesture. Sound helpers are `beep` and `noiseBurst`. Respect the mute flag.
- **Accessibility**: `announce()` writes to the `#srLive` live region. Reduced-motion mode (`reducedMotion`, class `reduced-motion` on `<body>`) disables screen shake, flashes, and pulses. Keep both working when adding visual effects.
- **Input**: keyboard (`keys` map on `keydown`/`keyup`; arrows/WASD move, Space fires, X/Shift bomb, P/Esc pause), mouse (steer and click to fire), and touch (virtual joystick plus FIRE/BOMB buttons). Any new control must work on all three.

## Conventions

- Keep the game in a single self-contained `index.html` unless the user asks for a split. Do not introduce external dependencies or CDN scripts without a reason.
- The script is `'use strict'` and fully encapsulated in one IIFE. Do not leak globals.
- Match the existing style: `const`/`let`, arrow callbacks, 2-space indentation, and short section comments of the form `// ---------- Name ----------`.
- Tune gameplay through the config tables and the named constants instead of hard-coding magic numbers in update logic.
- Mobile must keep working. The layout scales through `resize()` and `BASE_W`/`BASE_H` (480×720). Check touch layout if you change the HUD or controls.

## Git

- Development branch: `claude/gifted-tesla-h4vkze`. Commit and push there.
- Do not open a pull request unless explicitly asked.
