# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

A small static web project. The only game code is **Sky Fighter**, a Raiden-style vertical shoot-em-up, implemented as a single self-contained HTML5 canvas page.

| File | Purpose |
| --- | --- |
| `index.html` | The whole game: inline `<style>`, markup, and one inline `<script>` (~1,670 lines). |
| `README.md` | Placeholder. Keep it accurate if you change how the project is run. |

There is no build step, package manager, bundler, test suite, or linter. Do not add one unless asked.

## Running it

Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`). No install step is needed.

## Architecture of `index.html`

All game code lives in one global `<script>` block (no modules). Keep to that structure unless asked to restructure.

- **Config constants** near the top of the script: `DIFFICULTIES` (spawn rates, enemy speed, shoot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky/cloud/sun palettes), `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`), and `BOSSES` (name, colors, HP multiplier). Tune gameplay here first.
- **Persistence** uses `localStorage` with the `skyfighter.*` keys (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Every access must tolerate storage being unavailable or throwing.
- **Audio** is generated with the Web Audio API (`beep`, `noiseBurst`, `EXPLODE_SFX`). Audio is created lazily through `ensureAudio()` on a user gesture; do not start it on page load.
- **Game loop**: `loop(now)` calls `update(dt)` then `draw()`. `dt` is clamped to 0.05 s to avoid large jumps after tab switches. Keep game logic in `update` and rendering in `draw`.
- **State** is held in module-level `let` variables and reset by `resetGame()`. Add new state there so restarts stay correct.
- **Input**: keyboard (`keys[e.code]`, with arrows/WASD to move, Space to fire, `X`/Shift for bomb, `P`/Escape to pause), a touch joystick and fire/bomb buttons for mobile, and mouse/pointer aiming on the canvas (`canvasPointFromEvent`).
- **Bosses**: `BOSS_PATTERNS` is a list of bullet-pattern functions (`fireRadial`, `fireAimedSpread`, `fireSpiralBurst`, etc.) driven by `updateBoss`. Add new patterns there and register them in the list.
- **Rendering** is plain canvas 2D: `drawPlane`, `drawBossShip`, `drawClouds`. Visual effects that can be disruptive (screen shake, flashes) respect the `reducedMotion` setting, which defaults to the `prefers-reduced-motion` media query. Preserve that when adding effects.
- **Adaptive quality**: `trackPerf(dt)` watches frame times and steps `quality` (0 full, 1 medium, 2 low) to reduce effect cost on slow devices. New expensive effects should check this level.
- **Responsive sizing**: the canvas uses a fixed logical size (`BASE_W` × `BASE_H` = 480 × 720) scaled by `resize()`. Gameplay coordinates should stay in logical units.
- **Accessibility**: `announce()` writes to a live region for screen readers. Use it for important state changes (stage clear, boss appears, game over).

## Conventions

- Keep the project a single file unless the user asks for a split. Don't introduce frameworks or dependencies.
- Match the existing style: 2-space indentation, `const` by default, `camelCase` for functions and variables, `UPPER_SNAKE_CASE` for tuning tables and storage keys.
- Gameplay changes that affect balance should be made through the config tables, not hard-coded numbers in `update`.
- Any new user-facing text should go through the existing HUD/overlay/announce mechanisms.

## Verification

No automated tests exist. After changing game logic or rendering:

1. Load `index.html` in a browser and check the console for errors.
2. Play through a start, a few kills, a stage transition, and a game over.
3. Check the pause toggle, bomb, and difficulty switch still work.
4. For touch-related changes, test with touch emulation.

If a browser is not available, say so explicitly and state which checks were not run.

## Git

- Development branch for this work: `claude/gifted-tesla-2epk5x`. Push there, not to other branches, unless told otherwise.
- Commit messages: a short imperative subject line, with a body when the change needs explanation.
- Do not open pull requests unless asked.
