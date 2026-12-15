# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small, dependency-free web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up written as a single HTML5 canvas page.

- `index.html` — the entire game: markup, CSS, and one inline `<script>` IIFE (~1,670 lines).
- `README.md` — placeholder title only.

There is no build system, package manager, bundler, test suite, or linter. Nothing needs to be installed. To run the game, open `index.html` in a browser (or serve the directory with any static file server).

## Repository layout and conventions

- Keep the game as a single self-contained `index.html` unless the user asks for a restructure. Do not introduce a framework, bundler, or npm dependencies without explicit approval.
- All styling lives in the `<style>` block in `<head>`; all logic lives in the single `<script>` at the bottom of the file, wrapped in an IIFE. Do not add globals.
- The page uses `data:` URI favicon and no external resources. Keep it that way (no CDN links) so it works offline.
- Use `const`/`let`, arrow functions, and the existing naming style (camelCase for functions and variables, `UPPER_SNAKE_CASE` for constants such as `STORAGE_BEST`, `KILLS_PER_STAGE`).

## Game architecture (`index.html`)

The script is organized roughly in this order:

1. **DOM references** — `document.getElementById(...)` lookups for HUD, overlay, touch controls, and boss bar.
2. **Persistence keys** — `localStorage` keys prefixed `skyfighter.`: `bestScore`, `muted`, `difficulty`, `reducedMotion`. Every read/write of `localStorage` should tolerate failure (private mode, blocked storage).
3. **Tuning data** — `DIFFICULTIES` (easy/normal/hard: spawn rates, enemy speed and fire chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES` (six stage skies, cycled per stage), `ENEMY_TYPES` (grunt, interceptor, tank), and `BOSSES` (six bosses, cycled per stage with an HP multiplier).
4. **Audio** — a lazily created `AudioContext` (`ensureAudio`) with a compressor and master gain. Sounds are synthesized with `beep` and `noiseBurst`; there are no audio files.
5. **Input** — keyboard, pointer/mouse, and touch (virtual joystick, fire and bomb buttons). Touch controls appear only on touch devices.
6. **Game state and loop** — `resetGame`, `update(dt)`, `draw()`, and `loop(now)` drive a `requestAnimationFrame` loop. `update` takes a delta-time step. Adaptive quality (`quality`, `trackPerf`) lowers visual detail when frame times are poor.
7. **Weapons and bosses** — `fireWeapon` (Vulcan spread or Laser, 3 power levels), `useBomb` (screen clear that damages bosses), `updateBoss` with several bullet-pattern helpers (`fireRadial`, `fireAimedSpread`, `fireSpiralBurst`, `fireHomingSeeded`, and others).
8. **Rendering** — `drawPlane`, `drawBossShip`, `drawClouds`, and `draw()`, all on the 2D context. Visual effects include screen shake, hit flash, vignette on low health, and combo pop-ups.

### Controls

| Action | Keyboard | Touch |
| --- | --- | --- |
| Move | Arrow keys or WASD | Virtual joystick |
| Fire | Space (hold) | Fire button (hold) |
| Bomb | X or Shift | Bomb button |
| Pause | P or Escape | Pause button |
| Mute / reduced motion | On-screen buttons | On-screen buttons |

### Power-ups

- `life` — +1 life, capped at the difficulty's max lives.
- `bomb` — +1 bomb, capped at the max.
- `weapon` — raises weapon level up to 3; past level 3 it toggles between Vulcan and Laser and resets the level to 1.

## Working on the game

- **Verify changes in a browser.** There are no automated tests, so open `index.html` (or run a local static server) and play through the affected path: start, fire, collect power-ups, bomb, stage transition, boss, game over, and the high-score save. Check both desktop and a narrow/touch viewport, since the layout and touch controls are responsive.
- **Keep the frame loop cheap.** `update` and `draw` run every frame. Avoid allocating large arrays or creating new `AudioNode`s more than a sound needs, and prefer reusing existing particle and bullet pools where they exist.
- **Respect the accessibility settings.** Anything that adds screen shake, flashing, or large motion should honor the `reducedMotion` flag, which defaults to the `prefers-reduced-motion` media query.
- **Keep audio user-gated.** Browsers block audio until a user gesture. Create or resume the `AudioContext` only inside `ensureAudio`, which is already called from input handlers.
- **Preserve persistence keys.** Renaming a `skyfighter.*` key silently resets players' saved best score, mute, difficulty, and motion preferences. Only change them with a migration.
- **Balance changes live in the tuning tables.** Prefer editing `DIFFICULTIES`, `ENEMY_TYPES`, and `BOSSES` over hard-coding numbers in the update logic.

## Git and delivery

- The default branch is `main`. Feature work for the current task is developed on the branch named in the session instructions (for example `claude/gifted-tesla-wk5ul9`). Do not push to other branches without explicit permission.
- Commit messages in this repo use an imperative summary line (for example "Add Sky Fighter: Raiden-style vertical shoot-em-up game") followed by a short body describing the change.
- Do not open a pull request unless the user asks for one.
- Do not commit local secrets or editor/OS files. The repo currently has none to ignore.

## Things to avoid

- Do not add a build step, package manager, or external CDN dependency for the game without the user's explicit request.
- Do not move game logic out of the IIFE into globals or split the file without being asked.
- Do not change storage keys, difficulty numbers, or the controls table silently — mention such changes in the commit message and in the summary to the user.
