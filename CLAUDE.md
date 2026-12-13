# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a single-page HTML5 canvas game called **Sky Fighter**, a Raiden-style vertical shoot-'em-up.

- The entire game lives in `index.html`: markup, CSS (`<style>`, ~lines 10–362), canvas/overlay markup (~363–421), and one IIFE-wrapped `<script>` (~422–1669).
- There is no build step, package manager, bundler, framework, or external asset. Audio is synthesized with WebAudio.
- `README.md` is a placeholder and contains no setup instructions.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- There is no test suite, linter, or CI configured. Verify changes by loading the page and playing: check the title overlay, a full run, pause, bomb, boss fight, and game over.
- For mobile-layout changes, check at phone width. The HUD, touch joystick, and FIRE/BOMB buttons are part of the layout.

## Code layout inside `index.html`

The script is organized into commented sections. Keep new code in the matching section:

| Section (comment header) | Contents |
| --- | --- |
| DOM refs and constants | Element lookups, `STORAGE_*` keys, `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES` |
| Adaptive performance | `trackPerf(dt)` |
| Audio | WebAudio synth: `ensureAudio`, `beep`, `noiseBurst`, `EXPLODE_SFX` |
| Canvas sizing | `BASE_W = 480`, `BASE_H = 720`, `resize()` |
| Input | Keyboard, mouse, and touch joystick handlers |
| Game state | `resetGame`, `update(dt)`, spawning, weapons, bombs, power-ups, boss patterns (`BOSS_PATTERNS`), `loseLife`, `endGame`, `togglePause` |
| Rendering | `drawPlane`, `drawBossShip`, `drawClouds`, `draw()` |
| Main loop | `loop(now)` (fixed-step `dt` clamped to 0.05s), start button wiring |

## Game facts to keep in mind

- **Controls:** Mouse move steers and click fires. Arrows/WASD move. Space fires. X or Shift bombs. P or Esc pauses. On touch, drag left to fly, tap FIRE and BOMB.
- **Difficulties** (`DIFFICULTIES`): `easy`, `normal` (default), `hard`. Each sets spawn rates, enemy speed, enemy shoot chance, starting lives, starting bombs, and a boss HP multiplier.
- **Stages:** Advance every `KILLS_PER_STAGE` (18) kills. Each stage cycles through `THEMES`, and a stage ends in a boss from `BOSSES`.
- **Weapons:** Vulcan and Laser, each with 3 power levels. Power-ups include weapon level, bomb, and extra life.
- **Persistence:** `localStorage` keys `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. Reads must tolerate missing or invalid values, as the existing code does with `|| default`.
- **Accessibility:** There is a live region (`srLive`) for announcements and a reduced-motion toggle that disables screen shake and related effects. Keep both working when adding new effects or announcements.

## Conventions

- Keep the game self-contained in `index.html`. Do not add external scripts, fonts, or assets unless the user asks. Keep it runnable by opening the file.
- Match the existing style: 2-space indentation, `const`/`let`, arrow functions for callbacks, and short section comments that use the `// ---------- Name ----------` format.
- Use the existing `STORAGE_*` constants for any new persisted setting. Do not add raw localStorage key strings.
- When adding a boss pattern, add it to `BOSS_PATTERNS` and reuse the existing `fire*` helpers where possible.
- Keep HUD and overlay changes consistent with the existing pill-style HUD and glassmorphic overlay card.
- Preserve the `(function () { 'use strict'; ... })();` wrapper. The game does not expose globals.

## Git workflow

- Develop on the branch assigned for this session (currently `claude/gifted-tesla-sjlu1o`). Do not push to other branches without explicit permission.
- Do not open a pull request unless the user asks for one.
- Commit messages should describe the gameplay or code change in plain words, following the style of the existing commit (short summary line, then bullet points for details).
