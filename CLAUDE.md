# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, dependency-free static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up rendered on an HTML5 `<canvas>`.

## Repository layout

| Path | Purpose |
| --- | --- |
| `index.html` | The entire game: markup, CSS (`<style>`), and JavaScript (`<script>`) in one self-contained file (~1,650 lines). |
| `README.md` | Minimal project readme. |
| `CLAUDE.md` | This file. |

There is no build system, package manager, test suite, linter, or CI configuration. Do not invent one unless asked.

## Running the game

No build step is needed. Open `index.html` directly in a browser, or serve the directory with any static server, e.g.:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Architecture of `index.html`

- **Single IIFE.** All game code lives inside `(function () { 'use strict'; ... })();` in the final `<script>` block. Nothing is exposed on `window`, so keep new code inside that scope.
- **Rendering.** A single `<canvas id="gameCanvas">` drawn with the 2D context. Logical resolution is `BASE_W = 480` × `BASE_H = 720`; `resize()` scales it to the viewport. Coordinates in game logic use these logical units.
- **Main loop.** `loop(now)` runs via `requestAnimationFrame`, clamps `dt` to 50 ms, then calls `update(dt)` and `draw()` while `running && !paused`.
- **Adaptive quality.** `trackPerf(dt)` watches a rolling 45-frame average and adjusts `quality` (0–2) to shed work on slow devices.
- **Game state.** Reset by `resetGame()`. Ends via `loseLife()` → `endGame()`. Pause is `togglePause()`.
- **Content tables** (top of the script, near `DIFFICULTIES`): `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (sky palettes per stage), `ENEMY_TYPES`, `BOSSES`, and `BOSS_PATTERNS` (bullet patterns, e.g. `fireRadial`, `fireCross`, `fireHomingSeeded`). Prefer adding or tuning content here rather than hard-coding values in logic.
- **Weapons and power-ups.** `fireWeapon()` handles the Vulcan/Laser system with three power levels; `applyPowerUp(type)` grants weapon level, bombs, and extra lives; `useBomb()` clears the screen and damages bosses.
- **Scoring.** `addScore()` applies the kill-chain multiplier; `breakChain()` resets it.
- **Audio.** Web Audio API, created lazily by `ensureAudio()` (browsers require a user gesture). Sound effects are synthesized (`beep`, `noiseBurst`, `sfx.*`); no audio files are shipped.
- **Persistence.** `localStorage` keys are prefixed `skyfighter.`: `bestScore`, `muted`, `difficulty`, `reducedMotion`. Reads and writes are not wrapped in try/catch today; if you add more, consider doing so because storage can throw in private mode or when blocked.
- **Input.** Keyboard (arrows/WASD move, Space fires, X/Shift bomb, P/Esc pause), mouse (move to steer, click to fire), and touch (left-side joystick drag, FIRE and BOMB buttons). Touch handlers use `{ passive: false }` where `preventDefault` is needed.
- **Accessibility.** `prefers-reduced-motion` is honored by default and can be toggled; `announce()` writes to a live region (`#srLive`) for screen readers.

## Conventions

- Keep the game as a single self-contained HTML file unless the user asks to split it. Do not add external CDN scripts, fonts, or frameworks without asking.
- Match the existing style: 2-space indentation, single quotes in JS, `const` by default, section comments in the form `// ---------- Name ----------`.
- Preserve the `'use strict'` IIFE and avoid new globals.
- Keep touch and mouse behavior working when changing input code; test both paths.
- Respect `reducedMotion` for any new screen-shake, flash, or particle effect.
- Do not change `localStorage` key names without a migration plan, since they hold players' saved best scores and settings.

## Working in this repo

- Default development branch: `claude/gifted-tesla-ai0vps`. Do not push to other branches without explicit permission.
- Do not create pull requests unless the user explicitly asks.
- Commit messages: short imperative subject line, optional bullet-point body describing the change (match the style of the existing history).
- Because there are no automated tests, verify gameplay changes by loading `index.html` in a browser (a headless Chromium works) and exercising the affected path: start, fire, bomb, pause, game over, and a stage transition if relevant.

## Things to avoid

- Do not reformat the whole file; keep diffs focused on the requested change.
- Do not introduce a build tool, bundler, or package.json for this single-file game without being asked.
- Do not commit secrets or personal data; the project stores only local, per-browser scores.
