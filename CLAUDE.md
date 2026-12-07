# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up browser game. The entire game is a single self-contained file, `index.html`, with inline CSS and JavaScript. There is no build step, bundler, package manager, or external dependency.

| File | Purpose |
| --- | --- |
| `index.html` | The whole game: markup (~lines 1–420), CSS (inline `<style>`), and JavaScript (inline `<script>` starting ~line 422). |
| `README.md` | Minimal placeholder. Keep it short. |
| `CLAUDE.md` | This file. |

## Running and verifying

- **Run:** open `index.html` directly in a browser. No server is required. For a local server, use any static file server (e.g. `python3 -m http.server` from the repo root) and visit `http://localhost:8000`.
- **Tests:** none exist. There is no test runner, linter, or CI config. Verify changes by loading the game in a browser and playing through the affected behavior.
- **Browser checks:** a pre-installed Chromium with Playwright is available in the cloud environment (`require('playwright')`, `chromium.launch()` with no options). Do not run `playwright install`.

## Code structure (inside `index.html`)

The inline script is organized roughly as follows. Search for these names before editing:

- **Config constants:** `DIFFICULTIES` (spawn rates, enemy speed, shot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`, with `minStage` gating), `BOSSES` (six boss designs, cycled by stage).
- **Persistence:** `localStorage` keys `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. Every read must tolerate missing or invalid values.
- **Audio:** `ensureAudio()` lazily creates the `AudioContext` on first user gesture. `beep()` and `noiseBurst()` are the primitives; `sfx` holds named sound effects.
- **Game state:** `resetGame()` initializes the module-level state (`player`, `bullets`, `enemies`, `enemyBullets`, `particles`, `powerUps`, `boss`, `stage`, `kills`, etc.).
- **Loop:** `update(dt)` runs game logic each frame; a `loop` function calls `requestAnimationFrame`. Rendering is separate from update logic.
- **Bosses:** `spawnBoss()`, `updateBoss(dt)`, `BOSS_PATTERNS` (radial, aimed spread, columns, spiral, cross, homing, double ring), `killBoss()`. Boss HP is `(70 + stage × 35) × difficulty.bossHpMul × design.hpMul`.
- **Power-ups:** `maybeSpawnPowerUp()` and `applyPowerUp()`.
- **Input:** keyboard handlers on `window`, pointer handlers on `canvas`, and touch controls (virtual joystick in `moveZone`, `fireBtn`, `bombBtn`).
- **Accessibility:** `announce()` writes to a live region; When reduced motion is on (user toggle, or `prefers-reduced-motion` by default), `screenShake()` is dampened and hit/bomb flashes are suppressed.

## Controls

- **Move:** Arrow keys or WASD. Mouse move over the canvas also steers. Touch uses the on-screen joystick.
- **Fire:** Space (hold) or hold the fire button.
- **Smart bomb:** `X` or Shift, or the bomb button.
- **Pause:** `P` or Escape.

## Conventions

- **Keep it a single file.** Do not split `index.html` into modules or add a build step unless the user explicitly asks. Keep CSS and JS inline.
- **Use existing patterns.** New enemies, bosses, or themes should be added to the existing config tables (`ENEMY_TYPES`, `BOSSES`, `THEMES`, `BOSS_PATTERNS`) rather than hard-coded in logic.
- **Use `const` for config and `let` for mutable state**, matching the surrounding code.
- **No new dependencies or CDN links** without asking. The game currently works fully offline.
- **Preserve mobile support.** The layout uses `touch-action: none`, safe-area insets, and a `resize()` that scales a 480×720 base canvas. Check phone-width layout after UI changes.
- **Preserve accessibility hooks:** keep `announce()` calls for important state changes and respect the reduced-motion setting.
- **Guard browser APIs.** Wrap `localStorage` access in try/catch if you add new reads or writes, since storage can be blocked (e.g., private windows).

## Git workflow

- Develop on the branch assigned for this session (currently `claude/gifted-tesla-bmpaai`). Do not push to other branches without explicit permission.
- Do not create pull requests unless the user asks.
- Keep commits focused. Describe the gameplay or code change in the commit message.
