# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

**Google_4** is a small static web project. Its only game is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs as a single self-contained HTML5 canvas page.

Files:

- `index.html` (~1,670 lines): the entire game. Inline `<style>` (starts ~line 10), markup (HUD, overlays, mobile controls), and one inline `<script>` (starts ~line 422) containing all game logic.
- `README.md`: a one-line title. No build or setup docs exist yet.
- No package.json, bundler, test runner, or linter is configured.

## Running and testing

- There is no build step. Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- There is no automated test suite. Verify changes by loading the page and playing it. Headless Playwright is a good option. Chromium is preinstalled in the cloud environment; launch it with `require('playwright').chromium.launch()`.
- Check the browser console for errors after any gameplay change. Prior commits were verified this way.

## Architecture of `index.html`

Keep the game in this single file unless the user asks for a split. The script is organized roughly as:

- **DOM references and constants**: element lookups, then `STORAGE_*` keys (`skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`).
- **Persistence**: best score, mute, difficulty, and reduced-motion settings are stored in `localStorage`. Every read and write is a plain call with no fallback, so guard new storage access if it must work in private browsing.
- **Difficulty**: the `DIFFICULTIES` table sets spawn timing and related values. `normal` is the default.
- **Audio**: a lazily created `AudioContext` (`audioCtx`) backs a small `sfx` set of synthesized sounds. Respect the `muted` flag.
- **Input**: keyboard (`keys[e.code]`), mouse, pointer/touch joystick and buttons, and the pause and bomb actions.
- **Game loop**: updates and rendering on a canvas, with `frame` counting for timed waves and difficulty ramp.
- **Content**: three enemy archetypes (grunt, weaving interceptor, multi-hit tank), three boss designs (Vanguard, Behemoth, Specter) cycling by stage, weapons (Vulcan/Laser, 3 power levels), bombs, power-ups, and stage themes.

Controls, for reference when writing copy or tests:

- Mouse: move to steer, click to fire.
- Arrows or WASD: move. Space: fire.
- X or Shift: bomb. P or Esc: pause.
- Touch: drag left side to fly, tap FIRE and BOMB.

## Conventions

- Keep the file dependency-free: no frameworks, CDNs, or npm packages unless the user asks.
- Preserve the existing style: 2-space indentation, single quotes in JavaScript, `const`/`let`, and small named functions.
- Keep the page usable at phone width and with `touch-action: none` on the game surface. Do not add page scrolling.
- Keep the dark color scheme (`color-scheme: dark`) and existing palette unless a change is requested.
- Use `textContent` rather than `innerHTML` for any dynamic text.
- Add accessibility hooks (ARIA live regions, the existing `announce()` helper) for new player-facing messages.
- Respect the reduced-motion setting when adding screen shake, flashes, or other motion effects.

## Git workflow

- Develop on the branch assigned to the session (currently `claude/gifted-tesla-i6dscv`). Do not push to other branches without permission.
- Commit only when asked. Write clear commit messages that describe the gameplay or UI change.
- Do not open a pull request unless the user explicitly asks for one.
- Do not commit secrets or local settings files.
