# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up written as a single-page HTML5 canvas game.

Files:

- `index.html` (~1,670 lines): the entire game. CSS is in one `<style>` block, markup is in `<body>`, and all JavaScript is in one IIFE (`(function () { 'use strict'; ... })();`) inside a single `<script>` block.
- `README.md`: a stub (title only).
- No package manager, build step, bundler, test suite, or linter is configured.

## Running the game

There is no build. Open `index.html` directly in a browser, or serve the folder with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

No dependencies need to be installed.

## Code layout inside `index.html`

The script is organized as one closure. Keep new code inside it, and do not add globals.

- **DOM references** (top of script): `document.getElementById(...)` lookups for every HUD/overlay/touch element. IDs in the markup are the contract. If you rename an element, update both the markup and the lookup.
- **Persistence keys**: `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED`. All are `skyfighter.*` in `localStorage`. Read and write them through these constants.
- **Config tables**:
  - `DIFFICULTIES` (`easy`/`normal`/`hard`): spawn rate, enemy speed, enemy shoot chance, starting `lives`, starting `bombs`, and `bossHpMul`.
  - `THEMES`: six sky palettes, cycled per stage.
  - `ENEMY_TYPES`: `grunt`, `interceptor` (weaving), `tank` (4 HP, stage 2+).
  - `BOSSES`: six bosses, with `hpMul` and colors. `BOSS_PATTERNS` holds their attack patterns.
  - `KILLS_PER_STAGE` (18) controls stage progression.
- **Audio**: `ensureAudio()` lazily creates the `AudioContext` on the first user gesture. Sound is synthesized with `beep()` and `noiseBurst()`, with a `sfx` object for named effects. Do not add audio assets.
- **Game loop**: `update(dt)` handles logic, `draw()` handles rendering, and `loop(now)` drives both through `requestAnimationFrame`. `trackPerf(dt)` tracks frame timing.
- **Input**: keyboard (`keys` map, arrows/WASD, Space to fire, X or Shift for bomb, P or Esc for pause), mouse (`canvasPointFromEvent`), and touch (joystick on the left, FIRE and BOMB buttons on the right). Touch controls are enabled only on touch devices.
- **Accessibility**: `announce()` writes to the `#srLive` live region. Reduced-motion mode disables screen shake, flashes, and the low-health pulse. It is toggled by `#motionBtn` and persisted.
- **Responsiveness**: `resize()` scales a fixed logical canvas of `BASE_W` x `BASE_H` (480 x 720) to the viewport.

## Conventions

- Plain ES2017+ JavaScript and CSS. No frameworks, no transpilation, no modules.
- Keep the single-file structure unless the user asks for a split. If you split it, use relative paths and keep the page working when opened from the filesystem.
- Use `const` and `let`, and keep the `'use strict'` closure.
- Constants that describe game balance go in the config tables near the top of the script, not inline in the logic.
- Use `UPPER_SNAKE_CASE` for module-level constants and `camelCase` for functions and variables. Keep existing naming.
- Preserve the mobile layout and touch handling when changing HUD or overlay markup. The viewport meta disables zoom, and `touch-action: none` is set on the page.
- Do not add external CDN scripts, fonts, or assets without a reason. The game currently loads nothing from the network and uses inline `data:` icons.

## Making changes

- Read the relevant section of `index.html` before editing. The file is large, so search for the function or config name first.
- After a change, load the page in a browser and check the affected path: title screen, a difficulty pick, shooting, a bomb, a power-up, a stage transition, a boss fight, and game over. Check mute, pause, and reduced-motion toggles if you touched them.
- If you change persisted state shape, handle existing `localStorage` values from earlier versions gracefully. Current reads already fall back to defaults when a key is missing.
- Do not commit generated or temporary files.

## Git

- Make changes on a feature branch, not the default branch. Push only to the branch the task names, and do not push to the default branch without explicit permission.
- Write commit messages in the imperative mood, with a short summary line and a body that explains why, when the change is not obvious.
- Do not open pull requests unless asked.
