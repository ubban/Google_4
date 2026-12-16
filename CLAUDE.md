# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small, single-page HTML5 canvas game called **Sky Fighter**, a Raiden-style vertical shoot-'em-up. The whole game lives in one file:

- `index.html` — markup, CSS (inline `<style>`), and game logic (inline `<script>`, wrapped in an IIFE).
- `README.md` — a placeholder title only.

There is no build step, no package manager, no bundler, no test suite, and no linter configured. Open `index.html` in a browser to run it.

## Repository layout

```
index.html   # The entire game: HTML, CSS, and JS
README.md    # Project title (minimal)
```

Tracked files are only the two above. Do not add `package.json`, a build system, or framework dependencies unless the user asks for them. The project is intentionally dependency-free.

## Running and verifying changes

- Run: open `index.html` directly in a modern browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- There are no automated tests. Verify changes by playing the game in a browser, checking the console for errors, and exercising the area you changed (controls, HUD, audio, boss patterns, etc.).
- For visual or layout changes, check both desktop and phone-sized viewports, since the game supports touch controls and safe-area insets.

## Architecture notes

The game script is a single IIFE. Key pieces, roughly in file order:

- **Config tables** — `DIFFICULTIES` (easy / normal / hard: spawn rates, enemy speed, shoot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky/cloud/sun palettes), `ENEMY_TYPES` (grunt, interceptor, tank), and `BOSSES` (six bosses with colors and HP multipliers) plus `BOSS_PATTERNS`.
- **Persistence** — `localStorage` keys prefixed `skyfighter.`: `bestScore`, `muted`, `difficulty`, `reducedMotion`. Keep this prefix for any new key, and wrap storage access so the game still works if storage is unavailable.
- **Audio** — Web Audio API, created lazily via `ensureAudio()` in response to a user gesture. Sound effects are synthesized (`beep`, `noiseBurst`); there are no audio files.
- **Game loop** — `update(dt)` for simulation, `draw()` for rendering, `loop(now)` driving both via `requestAnimationFrame`. Logical resolution is `BASE_W` × `BASE_H` (480 × 720), scaled by `resize()`.
- **Input** — keyboard (`keys[e.code]`), pointer/touch joystick and on-screen FIRE/BOMB buttons. Pause is `P` or `Escape`; bomb is `X` or `Shift`.
- **Weapons and power-ups** — Vulcan and Laser, each with levels 1–3. Collecting a power-up past level 3 toggles the weapon type and resets the level. `applyPowerUp` handles the effects.
- **Bosses** — staged waves; each boss fires patterns from `BOSS_PATTERNS` (radial, aimed spread, columns, spiral, cross, homing, double ring).
- **Scoring** — kill-chain multiplier managed by `addScore` and `breakChain`.

When changing game balance, keep the tables above as the single source of truth rather than hard-coding numbers in logic.

## Conventions

- Match the existing style: 2-space indentation, `const`/`let`, single quotes in JS, and small named functions.
- Keep everything in `index.html` unless there is a clear reason to split it. If you do split files, update this document.
- Preserve accessibility features: the screen-reader live region (`#srLive`), `aria` labels on controls, and the reduced-motion toggle that disables screen shake, flash, and pulse effects.
- Preserve mobile support: `touch-action: none`, the viewport meta, and the touch control layout.
- Do not introduce external CDN scripts or fonts without a specific request. The game currently loads nothing external.

## Git workflow

- Default branch: `main`.
- Development branch for this workspace: `claude/gifted-tesla-0npt4l`. Commit and push there. Do not push to other branches without explicit permission.
- Do not create a pull request unless the user asks for one.
- Write clear commit messages that describe the gameplay or code change, not just the file touched.

## Things to avoid

- Don't rewrite the game into a framework or add a build step without being asked.
- Don't change `localStorage` key names; existing players' saved best score, mute, difficulty, and motion settings depend on them.
- Don't remove the `prefers-reduced-motion` handling or the touch controls.
