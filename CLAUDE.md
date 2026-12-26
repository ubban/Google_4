# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

**Sky Fighter** is a Raiden-style vertical shoot-'em-up that runs entirely in the browser as a single static page. There is no build step, no package manager, and no server-side code.

- `index.html` — the whole game: inline `<style>`, markup, and one IIFE `<script>` (~1,670 lines).
- `README.md` — minimal project stub.

To run it, open `index.html` in a browser, or serve the directory with any static file server.

## Architecture

The game is a single `<canvas id="gameCanvas">` (logical size `BASE_W = 480`, `BASE_H = 720`, scaled to fit via `resize()`), with DOM overlays for the HUD, start/pause overlay, boss bar, vignette, flash, and touch controls.

Everything lives in one closure in the inline script. Key pieces, roughly in file order:

| Area | Notes |
| --- | --- |
| DOM refs and storage keys | `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED` (all `skyfighter.*` in `localStorage`) |
| Adaptive quality | `trackPerf()` steps a `quality` level (0–2) based on a 45-frame average of frame time |
| `DIFFICULTIES` | `easy` / `normal` / `hard`: spawn rate, enemy speed, enemy fire chance, starting lives and bombs, boss HP multiplier |
| `THEMES` | Six sky palettes; the theme changes per stage |
| `ENEMY_TYPES` | `grunt`, `interceptor` (weaving), `tank` (4 HP, unlocked at stage 2) |
| `BOSSES` | Six stage bosses with per-boss colors and `hpMul`; patterns live in `BOSS_PATTERNS` |
| Audio | Lazily created `AudioContext` (`ensureAudio()`); sounds are synthesized with `beep()` and `noiseBurst()`, with no audio assets |
| Input | Keyboard, mouse (canvas aim), and touch (joystick, fire and bomb buttons) |
| Game state | `resetGame()` initializes `player`, `bullets`, `enemies`, `enemyBullets`, `particles`, `powerUps`, `boss` |
| Simulation | `update(dt)` advances state; `updateBoss(dt)`, `applyPowerUp()`, `useBomb()`, `fireWeapon()` |
| Rendering | `draw()` and helpers (`drawPlane`, `drawBossShip`, `drawClouds`) |
| Main loop | `loop(now)` clamps `dt` to 50 ms, calls `trackPerf`, then `update` and `draw` while running and not paused |

### Controls

- **Keyboard:** arrows / WASD-style movement via `keys[e.code]`; `Space` fires; `X`, `Shift` drop a bomb; `P` or `Escape` pauses.
- **Mouse:** move over the canvas to aim; mouse-down on the canvas fires.
- **Touch:** left-side joystick (`moveZone`), fire and bomb buttons.

### Gameplay constants

- `KILLS_PER_STAGE = 18` — kills needed to advance a stage and trigger a boss.
- Power-ups (`powerUps` with `type` `life`, `bomb`, or `weapon`) drop from enemies and are collected by touching the player.
- Score uses a kill-chain multiplier (`addScore`, `breakChain`).
- Best score persists in `localStorage`.

## Conventions

- **Single file.** Keep all game code in `index.html` unless the user asks for a split. Do not introduce a bundler, framework, or npm dependencies without asking.
- **No external assets.** Graphics are drawn with the Canvas 2D API and sounds with the Web Audio API. Keep it that way; the icon is an inline SVG data URI.
- **Style.** Follow the existing style: 2-space indentation, `const`/`let`, arrow functions for callbacks, and section comments with `// ---------- Name ----------`.
- **Tuning values live in the constant tables** (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`). Prefer editing those over hard-coding new numbers in logic.
- **Accessibility.** Preserve the `prefers-reduced-motion` handling (`reducedMotion`, `body.reduced-motion`), the `srLive` announcements, and the mute toggle.
- **Mobile.** Keep touch handling working (`touch-action: none`, passive: false where `preventDefault` is called) and the safe-area insets in the HUD CSS.

## Testing and verification

There is no test suite, linter, or build configured in this repo. Verify changes by:

1. Opening `index.html` in a browser (or a static server) and checking the console for errors.
2. Playing through start → stage clear → boss → game over, on at least one difficulty.
3. Checking the touch layout with a mobile viewport when touching HUD, controls, or `resize()`.

If you add a test or tooling setup, document the commands here.

## Git workflow

- Development branch for this work: `claude/gifted-tesla-pvjmjj`. Push there; do not push to `main` without explicit permission.
- Keep commits focused. Use imperative, descriptive subject lines (the existing history uses messages like `Add Sky Fighter: ...`).
- Do not create pull requests unless the user explicitly asks for one.
