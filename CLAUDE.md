# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, dependency-free web project. Its only application is **Sky Fighter**, a Raiden-style vertical shoot-em-up built as a single-page HTML5 canvas game.

| File | Purpose |
| --- | --- |
| `index.html` | The entire game: markup, CSS (`<style>`), and JavaScript (`<script>`) in one file (~1,670 lines). |
| `README.md` | Minimal project title. |
| `CLAUDE.md` | This file. |

There is no build step, package manager, test suite, or linter configured. Nothing needs to be installed.

## Running the game

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server` from the repo root, then visit `http://localhost:8000`).
- Verify changes by playing in a browser. Check the title overlay, gameplay, pause, game over, and the mobile touch controls when touching HUD or input code.

## Architecture of `index.html`

The file is organized top-down in three sections:

1. **`<style>`**: CSS for the HUD (pill-style stats, hearts, bombs), the boss bar, the glassmorphic overlay card, combo and stage banners, touch controls, and the reduced-motion and low-health visual effects.
2. **Markup**: a `#container` holding the `<canvas id="gameCanvas">`, HUD elements (`#score`, `#best`, `#mult`, `#weaponLvl`, `#hearts`, `#bombs`), the boss bar, `#topBar` icon buttons (`#muteBtn`, `#motionBtn`, `#pauseBtn`), `#touchControls`, and `#overlay` (title card, difficulty row, `#startBtn`).
3. **`<script>`**: a single inline script, no modules, no globals beyond what it declares.

Key constants and data in the script:

- `BASE_W = 480`, `BASE_H = 720`: the logical play-field size used for scaling.
- `DIFFICULTIES`: difficulty presets; the default is `normal`.
- `KILLS_PER_STAGE`: kills required to advance a stage.
- `THEMES`, `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`: stage visuals, enemy definitions, boss definitions, and boss attack patterns.
- `EXPLODE_SFX`: maps enemy types to sound effect names.

Core loop and systems:

- `loop(now)` drives the frame; it calls `update(dt)` then `draw()`.
- `spawnEnemy()`, `spawnBoss()`, `spawnExplosion()`: entity creation.
- `updateBoss(dt)`: boss movement and pattern scheduling.
- `drawPlane`, `drawBossShip`, `drawClouds`: rendering helpers.
- Audio is generated with the Web Audio API (`AudioContext`); mute state is shared with the UI.

### Persisted state

Player preferences and the high score are stored in `localStorage` under these keys. Keep the `skyfighter.` prefix and do not rename existing keys, or saved players will lose their data.

| Key | Holds |
| --- | --- |
| `skyfighter.bestScore` | Best score (number). |
| `skyfighter.muted` | `'1'` when muted. |
| `skyfighter.difficulty` | Selected difficulty name. |
| `skyfighter.reducedMotion` | `'1'` or `'0'`; when absent, the initial value comes from the user's system preference. |

All `localStorage` access should remain tolerant of failure (private mode, blocked storage), following the existing pattern.

## Conventions

- **Keep it a single file.** New game code, styles, and scripts belong in `index.html` unless the user asks for a split. Do not introduce a build tool, bundler, or framework without discussion.
- **No external dependencies.** The game currently loads nothing from a CDN. Avoid adding network requests or libraries; if one is truly needed, call it out first.
- **Match the existing style.** Use `const`/`let`, plain functions, ES2015+ syntax, two-space indentation, and the existing naming (`UPPER_SNAKE_CASE` for constants, `camelCase` for functions and variables, `STORAGE_*` for storage keys).
- **Respect accessibility settings.** Any new screen shake, flash, pulse, or animation must be gated by the reduced-motion setting. Keep the `aria-live` region (`#srLive`) updated for significant announcements.
- **Support both input methods.** Changes to controls must work with keyboard (arrows/WASD, Space, X/Shift for bomb, P/Esc for pause), mouse, and touch (`#touchControls`).
- **Keep the logical resolution in mind.** Game coordinates use the `480×720` base; scale rendering rather than hard-coding pixel positions tied to a specific screen size.

## Git workflow

- Development branch: `claude/gifted-tesla-xe5up7`. Commit and push there. Do not push to `main` without explicit permission.
- Push with `git push -u origin claude/gifted-tesla-xe5up7`.
- Do not create a pull request unless the user explicitly asks for one.
- Write commit messages that describe the gameplay or code change, as the existing history does (for example, the title line plus a short body).

## Testing and verification

There is no automated test suite. Before reporting a change as done:

1. Load `index.html` in a browser (or the Playwright setup available in the environment) and confirm there are no console errors on load.
2. Start a game, play through the affected feature, and confirm it behaves as intended.
3. Check pause (`P`/`Esc` and the pause button), mute, reduced-motion toggle, and game-over flow if they could be affected.
4. For layout or HUD changes, check both a desktop viewport and a phone-sized viewport.

If you cannot run the game in this environment, say so and describe which parts you verified by reading the code.

## Notes for future edits

- The file is large; when editing, read only the relevant range instead of the whole file.
- Keep the README minimal unless the user asks for more documentation. Project documentation for the game lives in this file.
