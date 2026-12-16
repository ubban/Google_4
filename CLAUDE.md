# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a small static web project. It contains one game: **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs as a single self-contained HTML5 canvas page.

## Layout

- `index.html` (~1,670 lines) — the entire game. Inline `<style>` (lines ~10–360), HTML markup for the HUD/overlay/touch controls (lines ~362–421), and one inline `<script>` IIFE (lines ~422–1668) containing all game logic.
- `README.md` — minimal project title only.

There is no build system, package manager, test suite, or external asset. Do not add a bundler, framework, or dependencies unless the user asks for one.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- There are no automated tests or linters. Verify changes by running the game in a browser (the Playwright/Chromium setup in the cloud environment works) and checking for console errors. Previous changes were verified headlessly by exercising firing, collisions, pickups, boss patterns, and stage advance.

## Architecture of the game script

Everything lives in one IIFE in `index.html`. Key sections, roughly in order:

- **DOM refs and storage keys** — `STORAGE_*` constants use the `skyfighter.*` prefix (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Preserve these keys so saved settings and best score survive updates.
- **Adaptive performance** — `trackPerf` samples frame time and steps a `quality` level (0–2) up or down.
- **Config tables** — `DIFFICULTIES` (spawn rate, enemy speed, shoot chance, lives, bombs, boss HP multiplier), `THEMES` (background palettes, cycled per stage), `ENEMY_TYPES` (grunt / interceptor / tank, with `minStage` gating), `BOSSES` (six designs, cycled by `(stage - 1) % BOSSES.length`), `KILLS_PER_STAGE`.
- **Audio** — WebAudio synth (`beep`, `noiseBurst`, `sfx.*`). No audio files. Audio context is created lazily in `ensureAudio()` on first user gesture.
- **Input** — keyboard (`keys` map), mouse on canvas, touch joystick + fire/bomb buttons. `resize()` scales a 480×720 logical canvas to the viewport.
- **Game state and update** — `resetGame()`, `update(dt)`, weapon firing (`fireWeapon`), power-ups (`applyPowerUp`), bombs (`useBomb`), score/combo chain (`addScore`, `breakChain`), lives (`loseLife`), `endGame()`, `togglePause()`.
- **Bosses** — `spawnBoss`, `updateBoss`, `killBoss`, and the attack-pattern functions (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`) collected in `BOSS_PATTERNS`.
- **Rendering** — `draw()`, `drawPlane`, `drawBossShip`, `drawClouds`, plus DOM-based HUD updates (`renderHearts`, `renderBombs`, combo pops, stage banner, screen shake, hit/bomb flash).
- **Main loop** — `loop(now)` clamps `dt` to 50 ms, runs `update` + `draw` when running and not paused, and re-queues via `requestAnimationFrame`.

## Conventions

- Keep the single-file structure: new CSS goes in the `<style>` block, markup in the container, logic in the existing IIFE. Do not split into modules unless asked.
- Use `const`/`let`, the existing 2-space indentation, and single quotes in JS.
- Respect `reducedMotion`: any new screen shake, flash, or heavy animation should early-return or scale down when it is set, mirroring `screenShake` and `flashHit`.
- Accessibility: announce important state changes through `announce()` (the `#srLive` live region). Keep touch controls working alongside keyboard and mouse.
- Persist user-facing settings through `localStorage` with the `skyfighter.` prefix. Do not store other state there.
- Game balance lives in the config tables at the top of the script. Prefer tuning those over hard-coding numbers in update logic.

## Git

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-sey0n5`). Do not push to `main` without explicit permission.
- Do not open pull requests unless the user asks for one.
