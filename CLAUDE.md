# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up written as a single-page HTML5 canvas game.

| File | Purpose |
| --- | --- |
| `index.html` | The whole game: markup, inline CSS (`<style>`), and inline JavaScript (`<script>`, wrapped in an IIFE). |
| `README.md` | Minimal project readme. |

There is no build step, no bundler, no `package.json`, no framework, and no test suite. Open `index.html` directly in a browser, or serve the directory with any static file server.

## Repository layout and conventions

- Keep the game self-contained in `index.html`. Do not add external CDN scripts or fonts unless the user asks; the game currently depends on nothing outside the browser.
- Keep CSS in the `<style>` block and JavaScript in the single `<script>` block, inside the existing `(function () { ... })()` wrapper. Avoid leaking globals.
- Use the existing naming patterns: `UPPER_SNAKE_CASE` for constants and storage keys, `camelCase` for functions and variables, and `ENEMY_TYPES` / `BOSSES` / `BOSS_PATTERNS` / `THEMES` / `DIFFICULTIES` style tables for data-driven content.
- Storage keys are namespaced under `skyfighter.*` (`skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`). Keep that prefix for any new persisted value.

## Game architecture (inside `index.html`)

- **Canvas and scaling:** logical resolution is `BASE_W = 480` × `BASE_H = 720`. `resize()` scales the canvas to fit the viewport; gameplay code should work in logical coordinates.
- **Main loop:** `loop(now)` drives `update(dt)` and `draw()` via `requestAnimationFrame`. Gameplay speeds are per-frame-time (`dt`) based; keep new movement timing consistent with that.
- **Difficulty:** `DIFFICULTIES` (`easy` / `normal` / `hard`) controls spawn rate, enemy speed, enemy fire chance, starting lives, starting bombs, and boss HP multiplier. Add new tunables there rather than hard-coding them.
- **Stages:** `KILLS_PER_STAGE` kills advance the stage; each stage picks a theme from `THEMES` and ends in a boss from `BOSSES`. Boss attacks are defined as functions in `BOSS_PATTERNS`.
- **Weapons and power-ups:** `fireWeapon()` implements the Vulcan/Laser system with three power levels; `applyPowerUp(type)` handles pickups (weapon level, bomb, extra life).
- **Bombs:** `useBomb()` clears the screen of enemy bullets and damages bosses. The starting bomb count comes from the difficulty table.
- **Scoring:** `addScore()` applies a kill-chain multiplier; `breakChain()` resets it.
- **Audio:** WebAudio via `ensureAudio()`, `beep()`, and `noiseBurst()`. Audio is created lazily after a user gesture; keep it that way to satisfy browser autoplay policies.
- **Accessibility and motion:** a reduced-motion setting (`skyfighter.reducedMotion`, defaulting to the OS `prefers-reduced-motion` preference) gates screen shake and similar effects. Any new motion effect should respect it.
- **Feedback:** `announce()` writes to a live region for screen readers. Use it for important state changes (boss defeated / next stage, lives lost, game over, reduced-motion toggle).
- **Performance tracking:** `trackPerf(dt)` exists for frame-time monitoring; do not remove it without a reason.

## Input

- **Keyboard:** arrow keys / WASD move; `Space` fires; `X` or `Shift` triggers a bomb; `P` or `Escape` toggles pause.
- **Touch:** a joystick in the left move zone, a fire button, and a bomb button. Controls call `preventDefault` where needed to stop page scrolling.
- **Mouse:** the plane follows the cursor on the canvas; mouse-down fires.

Preserve all three input paths when changing controls. Touch layout must keep working on phone-sized viewports.

## Development workflow

- **Run it:** open `index.html` in a browser, or run `python3 -m http.server` in the repo root and visit `http://localhost:8000`.
- **Verify changes:** there are no automated tests. After any gameplay change, play through at least one full stage and one boss fight on desktop and in a mobile-sized viewport (for example, Chrome DevTools device mode). Check that the HUD, pause, bombs, and game-over overlay still behave.
- **Syntax check:** if Node is available, extract the `<script>` block and run `node --check` on it before committing, since a broken script silently breaks the whole game.
- **Keep changes focused:** this is a single file, so prefer small, targeted edits over large rewrites. Do not reformat unrelated code.

## Git

- Default development branch for this session: `claude/gifted-tesla-3ynsgq`. Push with `git push -u origin <branch>`.
- Write commit messages in the imperative mood with a short summary line, followed by a body explaining the why when it is not obvious.
- Do not commit local scratch files or screenshots into the repo.

## Things to avoid

- Do not introduce a build system, package manager, or framework unless the user asks for one.
- Do not add external network calls, analytics, or tracking to the game.
- Do not remove or rename existing `skyfighter.*` storage keys; doing so would reset players' saved best scores, mute state, and settings.
