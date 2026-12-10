# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser. It is a single self-contained file:

- `index.html` (~1,670 lines): all markup, CSS (inline `<style>`), and JavaScript (one inline `<script>` wrapped in an IIFE). Rendering is done on a `<canvas id="gameCanvas">` with the 2D context. Audio is synthesized with the Web Audio API; there are no audio files.
- `README.md`: a placeholder title only.

There is no build step, no package manager, no bundler, no test suite, and no linter configuration. Do not add tooling unless asked.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`) and visit it.
- There are no automated tests. Verify changes by playing the game in a browser: start a run, check movement and firing, a stage progression (a boss is warned after `KILLS_PER_STAGE` = 18 kills), a boss fight, bombs, pause, game over, and the touch layout at phone width.
- Keep the game working as a single file. Do not split it into modules or add external dependencies without a clear reason.

## Code layout inside `index.html`

The main script is organized by section comments. Key pieces, roughly in file order:

- **DOM references and constants**: `STORAGE_*` localStorage keys, `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`), `BOSSES` (six bosses, cycled by stage).
- **Adaptive performance** (`trackPerf`, `quality` 0–2): averages frame time over 45 frames and lowers draw quality when frames run slow.
- **Audio** (`ensureAudio`, `beep`, `noiseBurst`): created lazily on first user gesture; respects the mute toggle.
- **HUD helpers**: `renderHearts`, `renderBombs`, `showComboPop`, `showStageBanner`, `screenShake`, `announce` (screen-reader live region).
- **Layout and input**: `resize` (fixed logical size `BASE_W` × `BASE_H` = 480 × 720, scaled to fit), keyboard (`keys[e.code]`), mouse steering on the canvas, and touch joystick plus FIRE/BOMB buttons.
- **Game state**: `resetGame`, `update(dt)` (player, bullets, enemies, power-ups, collisions, stage progression), `applyPowerUp`, `useBomb`, `fireWeapon`.
- **Bosses**: `spawnBoss`, `updateBoss`, `killBoss`, and the bullet-pattern functions (`fireRadial`, `fireAimedSpread`, `fireSpiralBurst`, `fireHomingSeeded`, etc.) referenced by `BOSS_PATTERNS`.
- **Rendering**: `draw()` with helpers `drawPlane`, `drawBossShip`, `drawClouds`.
- **Loop and state transitions**: `loop(now)` (requestAnimationFrame, delta-time capped), `loseLife`, `endGame`, `togglePause`.

Keep new code inside the existing IIFE and follow the existing naming style: camelCase for functions and variables, UPPER_CASE for constants, and an `El` suffix for cached DOM nodes (e.g. `scoreEl`).

## Conventions

- **Game balance** lives in the constant tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`). Prefer tuning those values over adding special cases in `update()` or `draw()`.
- **Persistence** uses `localStorage` under the `skyfighter.*` keys (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Wrap any new storage access so the game still works when storage is unavailable (private windows, blocked site data).
- **Accessibility**: respect `prefers-reduced-motion` (the `reducedMotion` flag and `reduced-motion` body class). Announce important state changes through `announce()`. Keep the on-screen controls usable on touch devices.
- **Input**: keep the existing key bindings (Arrows/WASD move, Space fire, X or Shift bomb, P or Esc pause) and the controls hint text in the overlay in sync if they change.
- **Styling**: CSS is inline in the `<style>` block. Reuse existing classes and the layout that works at phone width before adding new ones.
- **Dependencies**: none. Do not add `<script src>` or `<link>` to third-party CDNs without an explicit request. The only external resource is an inline SVG favicon data URI.

## Git workflow

- Develop on the branch assigned to the session (currently `claude/gifted-tesla-d74m7r`). Do not push to other branches without explicit permission.
- Do not open a pull request unless explicitly asked.
- Keep commits focused. Write commit messages in the imperative mood and describe the gameplay or code effect, not the file edited.
