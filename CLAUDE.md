# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser.

- The entire game lives in a single file: `index.html` (about 1,670 lines). CSS is in a `<style>` block and JavaScript is in a `<script>` block, both inline.
- Rendering uses a 2D `<canvas>`. Sound is synthesized at runtime with the WebAudio API. There are no external assets, images, fonts or network calls.
- `README.md` is a stub. Treat `index.html` as the source of truth.

There is no build step, no package manager (`package.json`), no bundler, no linter configuration and no test suite. Do not add these unless asked.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- There are no automated tests. Verify changes by loading the game, playing through a stage, and checking the console for errors. For changes to layout or input, check both desktop (keyboard and mouse) and a narrow touch viewport.

## Code layout (inside `index.html`)

Roughly in file order:

- **Styles**: HUD, touch controls, overlay and boss bar. The body is `overflow: hidden` with `touch-action: none`, so the game fills the viewport.
- **Constants**: `BASE_W = 480`, `BASE_H = 720` (logical canvas size, scaled by `resize()`), `KILLS_PER_STAGE`, `DIFFICULTIES`, `THEMES`, `ENEMY_TYPES`, `BOSSES`, and `BOSS_PATTERNS` (bullet patterns).
- **Persistence**: `localStorage` keys prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Every access is a direct call with no try/catch, so keep it that way unless you add guarding for all of them.
- **Audio**: `ensureAudio()`, `beep()`, `noiseBurst()`, and the `sfx` object. Audio is created lazily on the first user gesture.
- **Input**: keyboard handlers, a virtual joystick and fire/bomb buttons for touch, and mouse/pointer handling on the canvas.
- **Game state and loop**: `resetGame()`, `update(dt)`, `draw()` and `loop(now)` driven by `requestAnimationFrame`. `trackPerf()` adapts a `quality` level (full, medium, low) when frames are slow.
- **Weapons, power-ups and bosses**: `fireWeapon()`, `applyPowerUp()`, `updateBoss()`, and the `fire*` pattern helpers.

## Controls (for reference when testing)

- Move: arrow keys or WASD (keyboard), mouse on the canvas, or the touch joystick.
- Fire: hold Space or the FIRE button.
- Bomb: `X` or Shift, or the BOMB button.
- Pause: `P` or Escape.
- Mute, reduced motion and pause also have on-screen buttons in `#topBar`.

## Conventions

- Keep the game as one self-contained file that opens directly from disk. Do not introduce a build step, modules that require a server, or external CDN dependencies without asking first.
- Use the existing naming: `camelCase` for functions and variables, `UPPER_SNAKE_CASE` for constants, and the `STORAGE_*` prefix for `localStorage` keys.
- Preserve the existing 2-space indentation and the `// ---------- Section ----------` comment dividers.
- Keep `pointer-events`, `touch-action` and `safe-area-inset` handling intact; they keep the game playable on phones.
- When adding a sound, use the WebAudio helpers instead of loading audio files.
- Respect the reduced-motion setting for any new screen shake, flashes or pulsing effects (`reducedMotion`).

## Git

- Development branch: `claude/gifted-tesla-hjem1f`. Commit and push there. Do not push to other branches without permission.
- Commit messages should be short and imperative, describing the gameplay or code change.
