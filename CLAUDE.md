# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is a single-file browser game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up.

- `index.html` (~1,670 lines) contains all HTML, CSS, and JavaScript inline. There are no external assets, no bundler, no `package.json`, and no test suite.
- `README.md` is a stub (title only).
- The git remote is `origin` → `https://github.com/ubban/Google_4`.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- There is no build, lint, or test command. Verify changes by loading the page and playing it. For automated checks, use the pre-installed Playwright/Chromium (do not reinstall Playwright).

## Code layout inside `index.html`

The script is organized by `// ----------` section comments. Key areas, in file order:

- **Settings and persistence** (~line 463): `localStorage` keys prefixed `skyfighter.` for best score, mute, difficulty, and reduced motion. Every read and write should tolerate storage being unavailable.
- **Perf scaling** (`quality`, `trackPerf`): drops rendering quality (0 full / 1 medium / 2 low) when frame time is high.
- **Config tables**: `DIFFICULTIES`, `THEMES`, `ENEMY_TYPES`, `BOSSES`, plus `KILLS_PER_STAGE`. Tune gameplay here rather than hard-coding numbers in logic.
- **Audio**: a WebAudio synth (`ensureAudio`, `beep`, `noiseBurst`). There are no audio files; keep it that way unless asked.
- **HUD**: `renderHearts`, `renderBombs`, combo pop, stage banner, screen shake, and an `announce()` helper for screen readers.
- **Layout**: `BASE_W = 480`, `BASE_H = 720`, scaled to the viewport by `resize()`.
- **Input**: keyboard (`keys[e.code]`), touch joystick plus fire button, and mouse/pointer aiming via `canvasPointFromEvent`.
- **Game state and loop**: `resetGame()`, `update(dt)`, and the draw functions (`drawPlane`, `drawBossShip`). Weapons and boss patterns are `fire*` helpers (`fireRadial`, `fireAimedSpread`, `fireHomingSeeded`, etc.).

## Controls (for reference when testing)

- Move: arrow keys or WASD; touch joystick on touch devices.
- Fire: Space (or the fire button on touch).
- Bomb: X or either Shift.
- Pause: P or Escape.

## Conventions

- Keep the game dependency-free: no frameworks, CDN scripts, or external assets unless the user asks for them.
- Keep everything in `index.html` unless the user asks for a split into multiple files. If you do split it, update this file.
- Preserve the mobile-friendly behavior: `touch-action: none`, safe-area insets, and layout that works at phone width.
- Respect the reduced-motion setting when adding new animation or screen-shake effects.
- Use the existing `STORAGE_*` constants for any new persisted setting, with the `skyfighter.` prefix.
- Prefer small, focused edits to the existing functions over restructuring the single file.

## Git

- Develop on the branch `claude/gifted-tesla-36m63d` and push with `git push -u origin <branch>`.
- Do not open a pull request unless explicitly asked.
