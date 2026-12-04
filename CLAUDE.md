# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser. The whole game is a single self-contained file, `index.html` (~1,700 lines): inline `<style>`, markup, and one inline `<script>` that draws everything on a `<canvas>`. `README.md` is a placeholder with only a title.

There is no build step, no bundler, no package manager, no test suite, and no linter configuration. Do not add tooling unless asked.

## Running and verifying

- Open `index.html` directly in a browser, or serve the folder with any static server (for example `python3 -m http.server` from the repo root, then visit `http://localhost:8000`).
- Verify changes by playing the game in a browser. Check desktop (keyboard and mouse) and a narrow/touch viewport, because the layout and controls adapt to both.
- There are no automated tests. If you add any, say so in the PR description and keep them out of `index.html` unless the user asks otherwise.

## Architecture of `index.html`

Keep the single-file structure. Within the script, the code is organized roughly as follows (names are current as of this writing; search for them rather than trusting line numbers):

- **Persistence**: `localStorage` keys are defined as `STORAGE_*` constants (`skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`). Reuse these keys and keep reads/writes guarded so the game still works if storage is unavailable.
- **Tuning data**: `DIFFICULTIES`, `THEMES`, `ENEMY_TYPES`, `BOSSES`, and `BOSS_PATTERNS` hold balance and content. Prefer changing these tables over hard-coding numbers in logic.
- **Audio**: a lazily created `AudioContext` (`ensureAudio`), with synthesized sound via `beep()` and `noiseBurst()`. Audio starts only after a user gesture.
- **Input**: keyboard listeners on `window`, a touch joystick on the left move zone, a fire button, a bomb button, and mouse steering on the canvas.
- **Game loop**: `update(dt)` advances state and `requestAnimationFrame(loop)` drives rendering. Pause is handled by `togglePause()`.
- **Weapons and bosses**: `fireWeapon()` and the `fire*` pattern helpers implement boss bullet patterns; `updateBoss()` and `killBoss()` manage boss phases.
- **Rendering**: `drawPlane()` and `drawBossShip()` draw the ships procedurally. There are no image or sprite assets.
- **Responsive sizing**: `resize()` scales a fixed `BASE_W × BASE_H` (480 × 720) play area to the viewport.

## Controls (keep the in-game hint in sync)

- Keyboard: Arrows/WASD move, Space fires, X or Shift bombs, P or Esc pauses.
- Mouse: move to steer, click to fire.
- Touch: drag in the left zone to fly, tap FIRE, tap BOMB.

The on-screen text lives in `#controlsHint`. If you change a binding, update that text in the same change.

## Conventions

- Plain HTML, CSS, and JavaScript. No frameworks, no external runtime dependencies, and no CDN links. Keep it that way so the file runs offline.
- Use the existing style: `const` and `let`, small named functions, and `SCREAMING_SNAKE_CASE` for tuning constants.
- Respect the reduced-motion setting (`reducedMotion`) for screen shake, flashes, and similar effects when you add new visual effects.
- Keep the mobile layout working: controls must remain usable with touch, and the HUD must wrap within `96vw`.
- Keep `touch-action` and `user-select` rules intact. They prevent accidental scrolling and text selection during play.

## Git workflow

- Develop on the branch assigned for this session (currently `claude/gifted-tesla-bozw7v`). Do not push to other branches without explicit permission.
- Do not create a pull request unless the user asks for one.
- Keep commits focused. Describe gameplay changes in the commit message (for example, "Tune interceptor speed on Hard").
