# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small, dependency-free front-end project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up implemented as a single-page HTML5 canvas game in `index.html`.

- `index.html` — the entire game: inline `<style>`, markup, and one inline `<script>` (~1,670 lines). No build step, no package manager, no external assets (the favicon is an inline SVG data URI, and audio is synthesized with the Web Audio API).
- `README.md` — a one-line title placeholder. Keep it accurate if you expand it.

## Running and testing

- There is nothing to install or build. Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- There is no test suite or linter configured. Verify gameplay changes by running the page in a browser and playing through the affected path (keyboard, touch joystick, fire/bomb buttons, pause, game over, stage transitions, boss fight).

## Architecture of `index.html`

The game loop is a single `requestAnimationFrame` loop driven by `update()` and `draw()`. Key areas of the inline script, roughly in file order:

- **Persistence keys** — `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED`, all prefixed `skyfighter.`. Reads and writes go straight to `localStorage` without try/catch; keep new keys under the same prefix.
- **Tuning tables** — `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES`, and `BOSS_PATTERNS`. Prefer adjusting these constants over hard-coding numbers in logic.
- **Fixed play field** — `BASE_W = 480`, `BASE_H = 720`; the canvas scales to fit the viewport.
- **Weapons and bombs** — `fireWeapon` dispatches to pattern helpers (`fireRadial`, `fireCross`, `fireSpiralBurst`, `fireHomingSeeded`, etc.). Weapon level, bombs, and extra lives are granted through `applyPowerUp` / `maybeSpawnPowerUp`.
- **Stages and bosses** — waves progress every `KILLS_PER_STAGE` kills; `spawnBoss`, `updateBoss`, and `killBoss` handle the boss encounter and its health bar.
- **Scoring** — `addScore` and `breakChain` implement the kill-chain multiplier and `showComboPop` renders feedback.
- **Audio** — `ensureAudio`, `beep`, `noiseBurst`, and `panFor`. Audio must be initialized from a user gesture (`ensureAudio()` is called on first input); mute state is persisted.
- **Input** — keyboard handlers on `window` (`keydown`/`keyup`, tracked in `keys[e.code]`), a touch joystick (`joystickStart/Move/End`), and touch fire/bomb buttons. Pointer and touch handlers use `preventDefault` with `{ passive: false }`.
- **Rendering** — `draw`, `drawPlane`, `drawBossShip`, `drawClouds`, plus HUD helpers `renderHearts` and `renderBombs`. Hit feedback uses `screenShake`, `flashHit`, and the `#vignette` overlay; `reducedMotion` should disable or soften these effects.
- **Game state** — `resetGame`, `loseLife`, `endGame`, `togglePause`, and `showStageBanner` manage transitions.

## Conventions

- Keep everything in `index.html` unless there is a clear reason to split it. Do not introduce a bundler, framework, or package manager without asking.
- Match the existing style: plain ES2015+ JavaScript, `const`/`let`, no semicolon-less code, and two-space indentation in the style block.
- Respect the `reducedMotion` and `muted` settings when adding new effects or sounds.
- Keep the game usable on phones: preserve the viewport meta, `touch-action: none` on the canvas, and the mobile joystick/button controls when changing input code.
- Do not add external CDN scripts or fonts without a reason; the game currently works fully offline.

## Git workflow

- Develop on the branch specified for the session (currently `claude/gifted-tesla-pf214t`). Do not push to other branches without explicit permission.
- Do not open a pull request unless the user explicitly asks for one.
- Commit messages should describe the gameplay or code change in the imperative mood, matching the existing history (e.g. "Add Sky Fighter: ...").
