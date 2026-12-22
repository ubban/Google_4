# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small static web project. Its only real content is **Sky Fighter**, a
Raiden-style vertical shoot-'em-up that runs as a single self-contained HTML5 canvas page.

| File        | Purpose                                                              |
|-------------|----------------------------------------------------------------------|
| `index.html` | The entire game: inline `<style>`, markup, and one IIFE `<script>` (~1,700 lines). |
| `README.md` | Placeholder title only.                                              |

There is no build step, package manager, bundler, test suite, linter, or CI config.
Do not invent `npm` / build / test commands; none exist. To verify a change, open
`index.html` in a browser (or serve the directory with any static server) and play it.

## Running the game

- Open `index.html` directly in a browser, or serve the folder statically
  (e.g. `python3 -m http.server` from the repo root, then visit `/index.html`).
- No network access or external assets are required.

## Architecture of `index.html`

- **Layout / styling**: a fixed full-viewport `#container` centers a `<canvas id="gameCanvas">`
  sized to a 480×720 base (`BASE_W`, `BASE_H`) and scaled by `resize()`. HUD, overlay card,
  touch controls, and flash/vignette effects are absolutely positioned DOM elements over the canvas.
- **Script**: everything lives in one `(function () { 'use strict'; ... })()` IIFE. Nothing is
  exported to `window`; keep new code inside that scope unless there is a reason not to.
- **Game loop**: `requestAnimationFrame(loop)` → `update(dt)` → `draw()`. `dt` is clamped to 50 ms.
  `trackPerf(dt)` runs every frame.
- **Tunables** are constants near the top of the script:
  - `DIFFICULTIES` (spawn rates, enemy speed, shot chance, starting lives/bombs, boss HP multiplier)
  - `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES`
  - `BOSS_PATTERNS` (bullet-pattern functions for bosses)
- **Persistence**: `localStorage` keys prefixed `skyfighter.` — `bestScore`, `muted`,
  `difficulty`, `reducedMotion`. Every access is a plain call with no try/catch, so keep
  that in mind if you add storage (private-mode browsers can throw).
- **Audio**: Web Audio API, created lazily in `ensureAudio()` on the first user gesture.
  SFX are procedural (`beep`, `noiseBurst`, and the `sfx` object); no audio files.
- **Input**:
  - Keyboard: arrows or WASD to move, Space to fire, X / Shift to bomb, P / Escape to pause.
  - Touch: on-screen joystick (`moveZone`), fire and bomb buttons, shown when a touch device is detected.
  - Pointer: `canvasPointFromEvent` maps client coordinates into canvas space.
- **Gameplay state**: the player has `weapon` (`vulcan` or laser), `level` (1–3), lives, and bombs.
  Enemies come from `spawnEnemy`, bosses from `spawnBoss` once `stageKills` reaches `KILLS_PER_STAGE`.
  Power-ups are applied in `applyPowerUp`. Score uses a kill-chain multiplier (`addScore`, `breakChain`).
- **Rendering**: canvas 2D only. Shapes are drawn procedurally (`drawPlane`, `drawBossShip`,
  `drawClouds`). Respect the `reducedMotion` flag (`body.reduced-motion` class) when adding
  shake, flash, or pulse effects.
- **Accessibility**: a polite live region (`srLive`) is updated through `announce(text)`. Use it for
  any new status change that matters to screen-reader users.

## Conventions

- Keep the project as a single self-contained HTML file unless the user asks to split it.
  Don't add external CDN scripts or fonts without being asked.
- Match the existing style: 2-space indentation, single quotes in JS, `const` by default,
  section comments such as `// ---------- Input ----------`.
- Preserve the `'use strict'` IIFE and the `skyfighter.*` storage key names. Changing a key
  silently resets players' saved best score, mute, difficulty, or motion settings.
- When changing difficulty or balance, edit the constant tables rather than hard-coding numbers in logic.
- Keep mobile support in mind: the page uses `touch-action: none` and `viewport-fit=cover`, and
  HUD positions use `env(safe-area-inset-*)`.

## Git workflow

- Development branch for this session: `claude/gifted-tesla-u2x2pt`. Commit and push there
  with `git push -u origin <branch>`. Do not push to other branches without explicit permission.
- Do not create pull requests unless the user explicitly asks for one.
- Commit messages are short imperative subjects with an optional bulleted body explaining the change
  (see `git log`).

## Verifying changes

Since there is no automated test suite:

1. Load `index.html` in a browser and check the console for errors.
2. Start a run, and exercise the area you changed: movement, firing, bombs, pause, a stage
   transition, a boss fight, and game over.
3. Check both desktop (keyboard) and narrow/mobile viewport layouts when touching CSS or HUD.
4. Confirm the best score, mute, difficulty, and reduced-motion settings still persist after a reload.
