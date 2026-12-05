# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, dependency-free static web project. It currently contains one game:

- **Sky Fighter** — a Raiden-style vertical shoot-'em-up, implemented entirely in `index.html` (~1,670 lines): inline CSS, inline JavaScript, and a `<canvas>`-based game loop. There is no build step, no package manager, and no test suite.

Files:

| Path | Purpose |
| --- | --- |
| `index.html` | The whole game: markup, styles, and game logic. |
| `README.md` | One-line project title. |

## Running the project

No build or install is needed. Open the file directly, or serve the directory with any static server:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000/index.html
```

There are no tests, linters, or CI configured. Verify changes by loading the page and playing it (keyboard, mouse, and touch controls below).

## Architecture notes (`index.html`)

- **Single file by design.** Keep CSS and JS inline unless the user asks for a split. Do not introduce a bundler, framework, or npm dependencies without asking.
- **Game loop** uses `requestAnimationFrame`; `trackPerf(dt)` tracks frame timing.
- **Persistence** uses `localStorage` with keys prefixed `skyfighter.`:
  - `skyfighter.bestScore`
  - `skyfighter.muted`
  - `skyfighter.difficulty`
  - `skyfighter.reducedMotion`
  
  Reads and writes can throw in private browsing or when storage is blocked. Wrap new storage access in `try/catch` and keep the game working without it.
- **Audio** is generated with the Web Audio API (`beep`, `noiseBurst`, `panFor`). Audio is initialized lazily via `ensureAudio()` on the first user gesture, which browsers require.
- **Controls:**
  - Keyboard: Arrows/WASD move, Space fires, X or Shift uses a bomb, P or Esc pauses.
  - Mouse: move to steer, click to fire.
  - Touch: left-side drag is a virtual joystick, FIRE and BOMB buttons on the right.
  
  Any change to input handling must keep all three paths working. The on-screen hint in `#controlsHint` must be updated if bindings change.
- **Weapons:** `player.weapon` is `'vulcan'` or `'laser'`, shown in the HUD (`weaponName`, `weaponLvl`).
- **Accessibility:** a reduced-motion setting exists and gates screen shake and similar effects. New visual effects that move the screen should respect it.
- **Rendering and sizing:** the canvas scales via `resize()` and handles `orientationchange`. Phone layout matters: keep `touch-action: none` on the game surface and respect `env(safe-area-inset-*)`.

## Conventions

- Plain HTML, CSS, and vanilla JavaScript targeting modern evergreen browsers. Match the existing style: 2-space indentation, single quotes in JS, `const`/`let`, semicolons at statement ends.
- Keep changes minimal and local. Do not reformat unrelated sections of `index.html`, since the file is large and diffs should stay readable.
- Use `const STORAGE_*` constants for new persisted keys, following the `skyfighter.*` naming pattern.
- Do not add external CDN scripts, fonts, or assets unless the user asks for them.

## Git workflow

- Development branch: `claude/gifted-tesla-7clsau`. Commit and push there. Do not push to other branches without explicit permission.
- Push with `git push -u origin <branch>`.
- Do not create pull requests unless the user explicitly asks.
- Commit messages: short imperative subject line describing the change (e.g. `Add Sky Fighter: ...`).

## Updating this file

Keep this CLAUDE.md accurate when the project changes. In particular, update it when:

- new files, pages, or games are added;
- controls, storage keys, or the run/test process change;
- a build step, dependency, or test framework is introduced.
