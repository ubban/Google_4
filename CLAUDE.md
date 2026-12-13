# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, dependency-free static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up written as a single-page HTML5 canvas app.

| File | Purpose |
| --- | --- |
| `index.html` | The entire game: inline CSS, markup, and one IIFE-wrapped `<script>`. (~58 KB) |
| `README.md` | Placeholder; currently just the repo title and a stray timestamp. |

There is no build step, package manager, test suite, linter, or CI configuration in the repo.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000/
```

No install or compile step is needed.

## Architecture of `index.html`

Everything lives in one file, in this order:

1. **`<head>`**: meta tags, an inline SVG favicon, and a `<style>` block. Colors and layout are set inline; the HUD is a flex row of "pill" stats, and the canvas is letterboxed with `max-width/max-height: 100%`.
2. **`<body>` markup**: `#container` wrapping `<canvas id="gameCanvas">`, the `#hud`, the `#overlay` card (title, difficulty buttons, start button, stats row), touch controls (`#touchControls`, `#moveZone`, `#fireBtn`, `#bombBtn`), and a visually hidden (`.sr-only`) `#srLive` `aria-live` region for screen readers.
3. **Single `<script>`**: an IIFE with `'use strict'`. Sections, in order of appearance:
   - DOM references and `STORAGE_*` localStorage keys (`skyfighter.*`).
   - Adaptive performance (`trackPerf` drops render `quality` from 0 to 2 when frame times slip).
   - Tuning tables: `DIFFICULTIES` (easy/normal/hard), `KILLS_PER_STAGE`, `THEMES` (six stage skies), `ENEMY_TYPES` (grunt, interceptor, tank), and `BOSSES` (six bosses with names, colors, and HP multipliers).
   - Audio: `ensureAudio`, `beep`, `noiseBurst`, and `EXPLODE_SFX`. Audio is Web Audio synthesized, with no audio files.
   - HUD and FX helpers: hearts, bombs, hit flash, combo pop, stage banner, screen shake.
   - Layout: `BASE_W = 480`, `BASE_H = 720` logical resolution, with `resize()` scaling to the viewport.
   - Input: joystick and pointer handling, plus `keys` map populated from `keydown`/`keyup`.
   - Game state: `resetGame`, `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `addScore` and the kill-chain multiplier (`breakChain`), `useBomb`, `fireWeapon`.
   - Update and draw: `update(dt)`, `updateBoss`, `draw()`, and the per-kind plane/boss drawing functions. `BOSS_PATTERNS` holds the bullet patterns (radial, spread, spiral, cross, homing, and so on).
   - Lifecycle: `loseLife`, `killBoss`, `endGame`, `togglePause`.
   - Main loop: `loop(now)` is a `requestAnimationFrame` loop. `dt` is clamped to 50 ms. Update and draw run only while `running && !paused`.

Conventions visible in the code:

- Game objects are plain arrays/objects mutated in place each frame; there are no classes.
- All user-visible state changes that should reach assistive tech go through `announce()`.
- Persistent settings (best score, mute, difficulty, reduced motion) are read from and written to `localStorage` with the `skyfighter.` prefix. Reads use `Number(...) || 0` or string comparison, so a missing key falls back to a default.

## Controls (for reference when testing)

- Desktop: mouse to steer and click to fire; Arrow keys or WASD to move; Space to fire; X or Shift for a bomb; P or Esc to pause.
- Touch: drag the left zone to fly, tap FIRE, tap BOMB. Touch controls are shown only when `ontouchstart` or `maxTouchPoints` indicates a touch device.

## Making changes

- Keep the game a single self-contained HTML file unless the user asks for a restructure. Do not add a bundler, framework, or npm dependencies without an explicit request.
- Put new tuning values in the existing tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) instead of hard-coding magic numbers in update logic.
- Preserve the `skyfighter.*` localStorage keys. Renaming one silently resets players' saved best score, mute, difficulty, or motion settings.
- Keep the logic in the IIFE. Do not add globals.
- Anything that changes the HUD or overlay should keep the `#srLive` announcements and the `prefers-reduced-motion` handling (`body.reduced-motion`) working.
- Verify by opening the game in a browser and playing through at least one stage, since there are no automated tests. For UI or visual changes, take a screenshot before claiming they work.

## Git and branches

- Default branch: `main`. Development for this session happens on `claude/gifted-tesla-yj0jl0`.
- Commit messages should be short and imperative, and describe the gameplay or code change (see the existing `Add Sky Fighter: ...` commit).
- Do not open pull requests unless the user explicitly asks for one.
