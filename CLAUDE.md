# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, single-page HTML5 game called **Sky Fighter**: a Raiden-style vertical shoot-em-up rendered on a `<canvas>`. Everything lives in one file:

- `index.html` (~1,670 lines): inline `<style>`, the HUD/overlay markup, and one inline `<script>` IIFE containing all game logic, rendering, audio, and input.
- `README.md`: a placeholder title only.

There is no build step, no bundler, no package manager, no test suite, and no linter configured. Open `index.html` in a browser to run it.

## Working in this repo

- **Keep it a single file.** Do not split the game into modules or add a build step unless the user asks. New CSS goes in the existing `<style>` block; new logic goes inside the existing IIFE.
- **No external dependencies.** The game uses only browser APIs (Canvas 2D, Web Audio, `localStorage`, `matchMedia`, pointer/touch/keyboard events). Do not add CDN scripts or npm packages without asking.
- **Verify in a browser.** There are no automated tests. For gameplay or UI changes, load `index.html` in a real browser (for example with Playwright, which is pre-installed in the cloud environment) and check the change visually and by playing a few seconds.
- **Preserve persisted keys.** Changing these `localStorage` keys resets players' saved data:
  - `skyfighter.bestScore`
  - `skyfighter.muted`
  - `skyfighter.difficulty`
  - `skyfighter.reducedMotion`

## Code map (`index.html`)

All of these are inside the main `<script>` IIFE.

| Area | Where to look |
| --- | --- |
| DOM references and storage keys | Top of the IIFE (`STORAGE_*` constants) |
| Adaptive performance (`quality` 0–2) | `trackPerf` |
| Difficulty presets (`easy` / `normal` / `hard`) | `DIFFICULTIES`: spawn rates, enemy speed and fire chance, starting lives and bombs, boss HP multiplier |
| Stage themes (sky gradients, clouds, sun) | `THEMES`, one entry per stage, cycled |
| Enemies | `ENEMY_TYPES`: `grunt`, `interceptor` (weaving), `tank` (4 HP, appears from stage 2) |
| Bosses | `BOSSES` (names, palettes, HP multiplier) and `BOSS_PATTERNS` (bullet patterns) |
| Audio | `ensureAudio`, `beep`, `noiseBurst`, and the `sfx` object. Audio is created lazily on first user gesture |
| Input | Keyboard handlers, touch joystick (`joystick*`), fire and bomb buttons, mouse aiming on the canvas |
| Game state and loop | `resetGame`, `update(dt)`, `draw()`, `loop(now)`. Pause via `togglePause` |
| Weapons and power-ups | `fireWeapon`, `applyPowerUp`, and the `fire*` pattern helpers |
| Scoring | `addScore` and the kill-chain multiplier (`breakChain`) |
| Game over | `loseLife`, `endGame` |

## Gameplay reference

- **Controls:** arrow keys or WASD to move, Space to fire, `X`, `Shift` or the bomb button to bomb, `P` or `Esc` to pause. Touch uses a left-side joystick, a fire button, and a bomb button. Mouse aims on the canvas.
- **Stages:** after `KILLS_PER_STAGE` (18) kills, a boss spawns (`spawnBoss`). Defeating the boss increments `stage`. Theme and boss are picked by `(stage - 1) % length` from `THEMES` and `BOSSES`.
- **Weapons:** Vulcan (default) and Laser. The weapon powerup raises the level from 1 to 3; the next pickup switches to the other weapon and resets to level 1.
- **Bombs:** limited per difficulty. A bomb clears enemy bullets and enemies on screen (5 points each) and deals 24 damage to a boss.
- **Power-ups:** `life`, `bomb`, and `weapon`.
- **Coordinate space:** logical size is `BASE_W` × `BASE_H` (480 × 720). `resize()` scales the canvas to fit the window.

## Conventions

- Match the existing style: 2-space indentation, `const`/`let`, single quotes, semicolons, and short section comments with `// ---------- Name ----------`.
- Keep the game loop allocation-light. Avoid creating new objects or closures every frame in `update` or `draw`.
- Use `announce(text)` for screen-reader messages and respect `reducedMotion` (`body.reduced-motion`) for new visual effects such as shake or flashes.
- Stay mobile-friendly. Any new control must work with touch as well as keyboard and mouse.

## Git

- Develop on the branch assigned to the session (currently `claude/gifted-tesla-yxfngx`). Do not push to other branches without permission.
- Commit messages are imperative and descriptive. Look at `git log` for the existing style.
- Do not open pull requests unless the user asks for one.
