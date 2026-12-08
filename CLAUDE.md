# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this project is

`Google_4` is a single-page browser game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up with stage bosses, weapon upgrades, smart bombs, and touch controls. The whole game lives in one file, `index.html`, with inline CSS and JavaScript. `README.md` is a placeholder and has no project documentation.

## Layout

| Path | Purpose |
| --- | --- |
| `index.html` | The entire game: markup (~line 1–420), CSS (~line 10–359), canvas, and one inline `<script>` IIFE (~line 422–end). |
| `README.md` | Minimal placeholder. Update it if you add real setup or usage docs. |

There is no `package.json`, bundler, linter, test suite, or CI configuration. Do not add one unless the user asks.

## Running it

Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`). No install step is needed.

## Code structure inside the script

The script is one `(function () { 'use strict'; ... })()` IIFE. Keep new code inside it so it doesn't leak globals.

- **Config constants** near the top of the script: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (stage backdrops), `ENEMY_TYPES`, `BOSSES`, and the `STORAGE_*` keys.
- **Persistence** uses `localStorage` under the `skyfighter.*` prefix: best score, mute, difficulty, and reduced motion. Keep the prefix when adding keys.
- **Audio** is synthesized with the Web Audio API (`beep`, `noiseBurst`, `ensureAudio`). There are no audio asset files.
- **Game loop**: `update(dt)` advances state, `draw()` renders to the canvas, and `loop(now)` drives both. `resetGame()` restores initial state.
- **Boss attacks** are pattern functions (`fireRadial`, `fireAimedSpread`, `fireSpiralBurst`, and so on) collected in `BOSS_PATTERNS`.
- **Input**: keyboard (arrows/WASD, Space to fire, X or Shift for bomb, P or Esc to pause), mouse, and touch (joystick in `moveZone`, plus fire and bomb buttons). Mouse and touch controls are handled separately, so check both when you change input.
- **Layout**: the canvas is a fixed logical size (`BASE_W` 480 × `BASE_H` 720) scaled by `resize()`. Coordinates in game logic use that logical space.

## Conventions

- Stay in vanilla JavaScript and plain HTML/CSS. Don't introduce frameworks, a build step, or external dependencies unless the user asks.
- Match the existing style: two-space indent, `const`/`let`, single quotes, and short helper functions.
- Respect the reduced-motion setting. Screen shake and flashes should be skipped or reduced when `reducedMotion` is on.
- Keep the page usable on phones. The viewport meta and touch controls are deliberate.
- Accessibility: announcements go through `announce()` to the `srLive` live region. Use it for important state changes instead of adding new ARIA regions.

## Verifying changes

There are no automated tests. After changing game logic or rendering:

1. Open `index.html` in a browser and start a game.
2. Check the affected path: firing, enemy spawns, boss fights, bombs, pause, game over, and persistence across a reload.
3. For layout or input changes, check a narrow mobile viewport and touch controls as well as desktop.

Browser automation (Playwright) is available in the cloud environment if you need a scripted check. Use `chromium.launch()` without installing Playwright again.

## Git

- Develop on the branch the environment specifies, currently `claude/gifted-tesla-mvmxeu`.
- Don't open a pull request unless the user asks for one.
- Commit only when asked, unless the task clearly calls for it.
