# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

**Sky Fighter** is a Raiden-style vertical shoot-'em-up that runs in the browser. The entire game is a single self-contained file, `index.html`, with inline `<style>` and one inline `<script>` block (roughly lines 422–1667). There is no build step, bundler, package manager, framework, or external dependency.

Other files:
- `README.md` — a one-line title only.
- `CLAUDE.md` — this file.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

There are no tests, linters, or CI configured. Verify changes by playing the game in a browser (desktop and, where relevant, a mobile or touch emulation).

## Code layout (`index.html`)

- **Markup (lines ~361–421):** `#container` holds the `<canvas id="gameCanvas">`, the HUD (`#hud`: score, best, multiplier, weapon, hearts, bombs), boss bar, combo/stage banners, top-bar buttons (mute, reduced-motion, pause), touch controls (joystick, FIRE, BOMB), and the start/game-over `#overlay`.
- **Script (lines ~422–1667):** wrapped in an IIFE. Major sections, in rough order:
  - DOM references and `STORAGE_*` keys.
  - Tunables: `DIFFICULTIES` (spawn rates, enemy speed, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES`.
  - Persisted settings: best score, mute, difficulty, reduced motion.
  - Audio: lazily created `AudioContext` (`ensureAudio`), with `beep`/`noiseBurst` helpers and an `sfx` table.
  - HUD and effects helpers: hearts/bombs rendering, hit/bomb flashes, combo pops, stage banners, screen shake.
  - Responsive scaling (`resize`, base canvas 480×720), input handling (keyboard, mouse, touch joystick, action buttons).
  - Game state and `resetGame()`.
  - Drawing: `drawPlane`, `drawBossShip`, and the main `draw()`.
  - Simulation: `update(dt)`, `updateBoss(dt)`, spawning (`spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`).
  - Flow: `endGame()`, `togglePause()`, and the `loop(now)` requestAnimationFrame loop, which ends the file.

## Conventions

- **Keep it a single file.** Do not split `index.html` into modules or add a build step unless the user asks for it.
- **No external dependencies.** Use vanilla JS and Canvas 2D. Do not add CDN scripts or fonts without an explicit request.
- **Style:** 2-space indentation, single quotes in JS, `const` by default, and the existing naming (`camelCase` for functions and variables, `UPPER_SNAKE` for constants and storage keys).
- **Persistence:** all `localStorage` access uses the `skyfighter.*` keys. Keep these names stable so saved best scores and settings survive updates. Reads should tolerate missing or invalid values, as the current code does with `|| default`.
- **Accessibility and motion:** respect the reduced-motion setting (screen shake, flashes, and pulses) and keep the live region (`#srLive`) updated via `announce()` for important events.
- **Input:** support keyboard, mouse, and touch. Any new control needs a mobile path (touch controls) as well as a desktop one.
- **Responsive layout:** the game scales to the viewport (`resize`). Check that HUD and overlay content still fit at narrow phone widths.
- **Don't break the game loop:** `update` and `draw` run only while `running && !paused`. Keep per-frame work cheap; the `quality` level and `trackPerf` adapt effects when frame times are poor.

## Gameplay tuning

Most balance changes are data edits in the tunables block: `DIFFICULTIES`, `KILLS_PER_STAGE`, `ENEMY_TYPES`, and `BOSSES`. Prefer changing those over changing logic. Boss HP scales with stage (`70 + stage * 35`) and the difficulty's `bossHpMul`.

## Git workflow

- Develop on the branch specified for this session (currently `claude/gifted-tesla-xflj6q`). Do not push to `main` without explicit permission.
- Keep commits focused, with a short imperative subject line describing the change.
- Do not open pull requests unless the user explicitly asks.

## Updating this file

Keep CLAUDE.md accurate when the code changes. In particular, update the line-number references in "Code layout" if the script moves significantly, and add any new conventions or commands the project adopts (for example, a test runner or linter).
