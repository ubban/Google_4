# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is **Sky Fighter**, a single-file, Raiden-style vertical shoot-'em-up that runs in the browser. There is no build step, no package manager, and no framework.

- `index.html` — the entire game: inline `<style>`, markup for the HUD/overlays/touch controls, and one inline `<script>` IIFE that holds all game logic, rendering, audio, and input. (~1,670 lines.)
- `README.md` — placeholder; currently only a title.
- Git remote: `https://github.com/ubban/Google_4`. Development branch: `claude/gifted-tesla-eukr5i`.

## Running and testing

- Run it by opening `index.html` in a browser, or serve the directory with any static server (e.g. `python3 -m http.server` and visit `http://localhost:8000`).
- There is no test suite, linter, or build. Verify changes by loading the page and playing: check the affected code path in a real browser, including the overlay/start flow and pause.
- Browser testing: Chromium and Playwright are preinstalled in the cloud environment (`require('playwright')`, `chromium.launch()` with no options). Do not run `playwright install`.

## Code structure and conventions

Everything lives in the one `<script>` block. Keep that structure unless there is a clear reason to split it.

- **Config tables near the top of the script:** `DIFFICULTIES` (spawn rates, enemy speed/shoot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES`. Tune balance here rather than in the logic.
- **Game loop:** `update(dt)` advances state, `draw()` renders, and `loop(now)` drives both via `requestAnimationFrame`. Time-based movement uses `dt`; keep new motion frame-rate independent.
- **Boss attacks:** `BOSS_PATTERNS` is an array of attack functions built from the `fire*` helpers (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`). Reuse them for new patterns.
- **Persistence:** `localStorage` only, under keys prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Every read and write should tolerate storage being unavailable (private mode, blocked site data) — wrap in try/catch or fall back to the in-memory default.
- **Accessibility:** a `reduced-motion` body class suppresses screen shake, flashes, and pulses (see the matching CSS rules). Any new visual effect should respect it. Status changes are announced through the `#srLive` live region via `announce()`.
- **Audio:** Web Audio is created lazily via `ensureAudio()` (browsers require a user gesture). Sound effects use `beep()` and `noiseBurst()`. Don't create an `AudioContext` at load time.
- **Styling:** dark theme (`color-scheme: dark`). Keep the layout working at phone width and respect the safe-area insets already used in the HUD.

## Controls (keep docs and code in sync)

Keyboard: arrows/WASD move, Space fires, X or Shift bombs, P or Esc pauses. Mouse: move to steer, hold click to fire. Touch: drag left side to fly, FIRE and BOMB buttons. The on-screen hint in `#controlsHint` lists these — update it if bindings change.

## Working in this repo

- Make small, focused edits to `index.html`; avoid reformatting unrelated code, since the file is a single large diff target.
- Don't add dependencies, bundlers, or external scripts unless the user asks. The game is meant to stay a self-contained page.
- Keep the file loadable from `file://` — no fetches of local assets that would fail without a server.
- When changing gameplay numbers, prefer editing the config tables over hard-coding values in functions.
- Commit messages: short imperative subject; describe gameplay/UI impact in the body when non-trivial.
