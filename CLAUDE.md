# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small, dependency-free browser game: **Sky Fighter**, a Raiden-style vertical shoot-'em-up.

- The entire game lives in a single file, `index.html` (inline `<style>` and one inline `<script>`, roughly lines 422 onward). There is no bundler, framework, package manager, or build step.
- `README.md` is a one-line placeholder.
- The repo has no test suite and no linter configured.

## Running and verifying changes

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- There is no automated test or build command. Verify changes by playing the game in a browser: start a run, move, fire, drop a bomb, pause, and check the HUD and game-over screen.
- Mobile/touch behavior matters: the layout uses a 480×720 base canvas scaled to the viewport. Check touch controls when changing input or layout code.

## Code layout (inside `index.html`)

- **DOM references**: grabbed at the top of the script (`canvas`, `overlay`, HUD elements, touch controls, etc.).
- **Storage keys**: `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. Changing a key name resets saved values for players, so keep them stable or add migration.
- **Config tables**: `DIFFICULTIES` (easy/normal/hard), `KILLS_PER_STAGE` (18), `THEMES` (background palettes cycled per stage), `ENEMY_TYPES` (grunt, interceptor, tank), and `BOSSES` (six bosses, cycled by stage).
- **Audio**: Web Audio API synthesis (`beep`, `noiseBurst`, the `sfx` table). No audio files are loaded. Audio context is created lazily via `ensureAudio()` on user gesture.
- **Input**: keyboard (arrows/WASD move, Space fires, X or Shift bombs, P or Escape pauses), mouse (aim and fire), and touch (joystick in `moveZone`, `fireBtn`, `bombBtn`).
- **Game state**: module-level `let` variables (`player`, `bullets`, `enemies`, `boss`, `score`, `lives`, `bombCount`, `stage`, etc.). `resetGame()` initializes a run; `update(dt)` advances the simulation; drawing functions render each frame.
- **Progression**: after `KILLS_PER_STAGE` kills, a boss warning banner shows and `spawnBoss()` runs shortly after. Defeating the boss increments `stage` and shows the next stage banner.
- **Weapons**: `vulcan` and `laser`. Weapon power-ups raise the level up to 3; past that they switch weapon type and reset the level.
- **Persistence**: only the best score and settings are saved, via `localStorage`. All reads and writes are plain calls with no try/catch, so keep that in mind if you add storage that could fail in private browsing.

## Conventions

- Keep the game in one file unless there is a clear reason to split it. Adding a build step or dependencies would change how the project runs, so ask first.
- Follow the existing style: 2-space indentation, single quotes in JS, `const` for config objects, and concise comments only where the logic is not obvious.
- Gameplay numbers live in the config tables above. Tune them there rather than hard-coding values in the update loop.
- Respect the reduced-motion setting (`reducedMotion`) when adding screen effects such as shake, flashes, or particles.
- Keep the UI usable at phone width: the HUD wraps, and controls must work with touch as well as keyboard and mouse.

## Git

- Develop on the branch assigned to this session (currently `claude/gifted-tesla-06b3hp`). Do not push to other branches without explicit permission.
- Do not open pull requests unless asked.
