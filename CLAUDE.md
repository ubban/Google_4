# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, single-file web game: **Sky Fighter**, a Raiden-style vertical shoot-'em-up.

- The entire game is one file: `index.html` (inline `<style>` and one inline `<script>`, HTML5 canvas, no external dependencies).
- `README.md` is a placeholder with only a title. Keep it accurate if you change how the project is described.
- There is no package manager, build step, bundler, linter, or test suite. Do not invent `npm` or test commands.

## Running and verifying changes

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server` from the repo root) and visit it.
- Verification is manual. After a gameplay change, play through the affected path in a browser: start, fire, bomb, pause, take damage, stage transition, boss fight, and game over, as relevant to the change.
- For UI-visible changes, check both desktop (keyboard and mouse) and narrow/touch layouts. The game sets `touch-action: none` and `user-select: none` and uses an on-screen joystick, fire button and bomb button on touch devices.

## Code structure (inside `index.html`)

The script is organized by comment banners. Keep new code in the matching section:

- **Persistence**: `STORAGE_*` keys in `localStorage`, all prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Reads and writes are direct; if you add a key, use the same prefix.
- **Adaptive performance**: `quality` (0 full, 1 medium, 2 low) is adjusted by `trackPerf` from a 45-frame rolling average. Visual effects should respect this level and `reducedMotion`.
- **Difficulty**: the `DIFFICULTIES` table (`easy`, `normal`, `hard`) controls spawn timing, enemy speed, enemy fire chance, starting lives and bombs, and boss HP multiplier. Tune balance there rather than hard-coding numbers elsewhere.
- **Stages and themes**: `KILLS_PER_STAGE` sets how many kills advance a stage. `THEMES` is a list of sky palettes that cycle per stage.
- **Input**: keyboard handlers are on `window` (`keydown`/`keyup`, using `KeyboardEvent.code`); touch joystick and buttons are wired in the touch section; mouse aims via the canvas. Current bindings:
  - Move: Arrow keys or WASD
  - Fire: Space (held) or the fire button
  - Bomb: X or Shift, or the bomb button
  - Pause: P or Escape
- **Weapons and power-ups**: fire patterns (`fireWeapon`, `fireRadial`, `fireCross`, `fireSpiralBurst`, etc.), `applyPowerUp`, and `maybeSpawnPowerUp`.
- **Bosses**: `spawnBoss`, `updateBoss`, `killBoss`, with the on-screen boss bar.
- **Audio**: a lazily created `AudioContext` (`ensureAudio`). Audio must start from a user gesture; keep that rule for any new sound. The mute toggle is persisted.
- **Rendering**: `draw` and helpers (`drawPlane`, `drawBossShip`, `drawClouds`, `renderHearts`, `renderBombs`). The HUD is HTML/CSS layered over the canvas.

## Conventions

- Keep the game as a single self-contained HTML file unless the user asks for a split. Do not add external CDN scripts or fonts without asking.
- Match the existing style: plain JavaScript, no transpilation, `const`/`let`, small named functions, section banners written as `// ---------- Name ----------`.
- Keep accessibility hooks working when you touch the UI: the `srLive` live region (`announce()`), `aria-*` attributes, and reduced-motion handling (the `prefers-reduced-motion` media query plus the in-game toggle).
- Do not add features, dependencies, or refactors beyond what the task asks for.

## Git workflow

- Develop on the branch `claude/gifted-tesla-r4sjq1`. Push with `git push -u origin claude/gifted-tesla-r4sjq1`. Do not push to other branches without explicit permission.
- Do not open a pull request unless the user explicitly asks for one.
- Do not force-push. If a push is rejected, fetch and merge the remote branch as described in the session instructions.
- Commit messages: a short imperative subject line, then a body that explains the why when it isn't obvious from the diff.
- Never commit secrets or local settings files such as `.env` or `.claude/settings.local.json`.
