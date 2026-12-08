# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small, dependency-free browser game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up. The entire game lives in a single self-contained file, `index.html` (inline `<style>` and `<script>`, no build step, no external assets). `README.md` is a placeholder.

Git history: `4efdad1` Initial commit, `c4dc8f6` Add Sky Fighter game.

## Repository layout

- `index.html` — the whole game: markup, CSS, and JavaScript (~1,670 lines).
- `README.md` — minimal project readme.
- `CLAUDE.md` — this file.

There is no `package.json`, no test suite, no linter config, and no CI.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- There is no build, install, or test command. Verify changes by loading the page and playing: check the affected code path in the browser, including the mobile layout if the change touches HUD, controls, or sizing.
- If you add tooling (tests, a linter, a build step), document the commands here.

## Code structure inside `index.html`

The script is plain JavaScript with no modules. Key areas, roughly in file order:

- **Storage keys** (`STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED`): best score, mute, difficulty, and reduced-motion preferences are persisted in `localStorage` under the `skyfighter.*` prefix. Wrap storage access in try/catch, since it can throw in private or restricted browsing.
- **Tunables**: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES`. Balance changes usually belong here rather than in the update logic.
- **Audio**: `ensureAudio`, `beep`, `noiseBurst`, and the `EXPLODE_SFX` map. Audio is built with the Web Audio API and is created lazily on the first user gesture (`ensureAudio()`), so keep that call on input handlers that start audio.
- **Layout**: `BASE_W = 480`, `BASE_H = 720` define the logical play field; `resize()` scales the canvas to fit the viewport.
- **Input**: keyboard (`keydown`/`keyup` into a `keys` map), mouse (steer and click to fire), a virtual joystick on touch (`joystickStart/Move/End`), and on-screen FIRE and BOMB buttons.
- **Game state**: `resetGame()` initializes state; `update(dt)` advances the simulation each frame; `draw()` renders; `loop(now)` drives both via `requestAnimationFrame`.
- **Weapons and power-ups**: `fireWeapon()`, `applyPowerUp()`, `maybeSpawnPowerUp()`.
- **Bosses**: `spawnBoss()`, `updateBoss(dt)`, `killBoss()`, and the `BOSS_PATTERNS` bullet-pattern functions (`fireRadial`, `fireCross`, `fireHomingSeeded`, etc.). Patterns are data-driven through `BOSS_PATTERNS`.
- **Lives and bombs**: `loseLife()`, `useBomb()`, `endGame()`, and pause via `togglePause()`.
- **Accessibility**: a reduced-motion toggle (`body.reduced-motion` disables stage banner and bomb flash animations) and `announce()` for screen-reader text.
- **Performance**: `trackPerf(dt)` monitors frame timing.

## Conventions

- Keep the game as a single file unless the user asks for a restructure. Do not introduce a bundler, framework, or npm dependencies without asking.
- Match the existing style: `const` for constants with `UPPER_SNAKE_CASE`, `camelCase` functions, two-space indentation, single quotes in JS.
- Game logic should stay frame-rate independent by using the `dt` value passed into `update`.
- Preserve the mobile behavior: the viewport meta disables zoom, `touch-action: none` is set on the game, and controls must remain reachable on small screens.
- Preserve the existing `localStorage` keys so saved scores and settings survive updates.
- Any new user-facing text should also be considered for `announce()` and the on-screen control hint (`#controlsHint`) if it describes controls.

## Git workflow

- Develop on the branch assigned to this session (currently `claude/gifted-tesla-6vug4t`). Do not push to other branches without explicit permission.
- Do not create pull requests unless the user explicitly asks.
- Commit messages should be short and imperative, describing the gameplay or code change.
