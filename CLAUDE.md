# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small, dependency-free web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-em-up built as a single-page HTML5 canvas app.

| File | Purpose |
| --- | --- |
| `index.html` | The entire game: markup, CSS (`<style>`, ~lines 10–362), canvas element, and all game logic (one IIFE in `<script>`, ~line 422 onward). |
| `README.md` | Placeholder README (title only). |

There is no build step, package manager, test suite, or linter configured.

## Running and testing

- Open `index.html` directly in a browser, or serve the folder with any static server (for example `python3 -m http.server`) and visit it.
- There are no automated tests. Verify changes by playing the game in a browser, ideally in both desktop and mobile-width viewports (the touch controls only appear on touch-capable devices).
- Use the browser's console to check for errors after any change; the game has no error handling for missing DOM ids, so a renamed element will break startup.

## Architecture of `index.html`

- **Single file.** Keep everything in `index.html` unless the user asks for a split. Do not introduce a bundler or framework.
- **Rendering:** a single `<canvas id="gameCanvas">` with a fixed logical size (`BASE_W = 480`, `BASE_H = 720`) scaled by `resize()`.
- **Loop:** `loop(now)` runs on `requestAnimationFrame`, clamps `dt` to 0.05 s, then calls `update(dt)` and `draw()` only while the game is running and not paused.
- **Difficulty:** the `DIFFICULTIES` table (`easy` / `normal` / `hard`) controls spawn rate, enemy speed, shot chance, starting lives, starting bombs, and boss HP multiplier. Change balance there rather than in scattered code.
- **Stages and bosses:** `KILLS_PER_STAGE` sets how many kills advance a stage; `THEMES`, `ENEMY_TYPES`, and `BOSSES` hold the per-stage and per-enemy data; `BOSS_PATTERNS` holds the boss bullet patterns.
- **Audio:** Web Audio via `ensureAudio()`, `beep()`, `noiseBurst()`, and a named `sfx` set. Audio is created lazily on the first user gesture; keep it that way to satisfy browser autoplay rules.
- **Accessibility:** an ARIA live region (`srLive`) is updated through `announce()`. Reduced-motion support is a user setting that disables screen shake and similar effects. Preserve both when adding features.
- **HUD and overlays:** hearts, bombs, score, multiplier, weapon label, and boss bar are DOM elements updated from game code, not drawn on the canvas.

## Persistence

The game stores four keys in `localStorage`. Keep these names stable, since changing them resets players' saved data:

- `skyfighter.bestScore`
- `skyfighter.muted`
- `skyfighter.difficulty`
- `skyfighter.reducedMotion`

Reads and writes are not wrapped in `try/catch`. If you touch them, consider adding guards for browsers where storage is blocked (for example private windows or disabled site data).

## Input

- **Keyboard:** arrows or WASD to move; Space to fire; `X` or either Shift to use a bomb; `P` or Escape to pause.
- **Mouse/pointer:** mouse move steers the ship on the canvas; mouse down on the fire button fires.
- **Touch:** a virtual joystick (`moveZone`), a fire button, and a bomb button, shown only on touch devices.

## Conventions

- Plain ES2017+ JavaScript and CSS inside the HTML file. No external dependencies or CDNs unless the user asks for them.
- Keep the code style already in use: 2-space indentation, `const`/`let`, arrow functions for callbacks, and descriptive section comments such as `// ---------- Input ----------`.
- Prefer small, targeted edits to existing functions over large rewrites of the file.
- When changing game balance, update the relevant table (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`) and note the change in the commit message.

## Git workflow

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-fd0dy3`). Do not push to `main` without explicit permission.
- Do not create pull requests unless the user explicitly asks for one.
- Commit messages describe the gameplay or file change in the imperative mood, with a short body when the change touches several systems.
