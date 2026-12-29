# CLAUDE.md — Sky Fighter (Google_4)

Guidance for Claude Code when working in this repository.

## What this repo is

A single-page browser game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up.

- `index.html` — the entire game: markup, CSS (inline `<style>`), and JavaScript (one inline `<script>` IIFE). There is no build step, no bundler, no package manager, and no test suite.
- `README.md` — one-line project title only.

Open `index.html` directly in a browser to run it. Nothing needs to be installed.

## Layout of `index.html`

- **`<style>` (approx. lines 10–360):** dark color scheme; HUD pills (`#hud`, `.stat`), hearts/bombs, boss bar (`#bossBarWrap`), overlay card, touch controls, vignette/flash effects, `heartBeat` keyframes, reduced-motion styles (`body.reduced-motion`).
- **`<body>` markup (approx. lines 363–420):** `#gameCanvas`, HUD, boss bar, combo/stage banners, top-bar buttons (mute, reduced motion, pause), an `sr-only` live region for screen readers, touch controls (joystick + FIRE/BOMB), and the start/pause overlay with difficulty buttons.
- **`<script>` (from approx. line 422):** one IIFE with `'use strict'`. Sections, in order:
  1. DOM references and storage keys (`skyfighter.*`).
  2. Adaptive quality (`trackPerf`, `quality` 0–2) — lowers effects when frame time is high.
  3. Config tables: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES`.
  4. Audio (`ensureAudio`, `beep`, `noiseBurst`, `sfx.*`) — synthesized with Web Audio; no audio files.
  5. HUD/feedback helpers (`renderHearts`, `renderBombs`, `flashHit`, `showComboPop`, `showStageBanner`, `screenShake`).
  6. Input: keyboard (`keys[e.code]`), mouse/pointer steering and click-to-fire (`canvasPointFromEvent`), touch joystick (`joystickStart/Move/End`).
  7. Game state: `resetGame`, `resize` (canvas sized to a 480×720 base, `BASE_W`/`BASE_H`).
  8. Rendering: `drawPlane`, `drawBossShip`, `drawClouds`, `draw`.
  9. Simulation: `update(dt)`, `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `spawnExplosion`, `addScore`/`breakChain` (score multiplier), `useBomb`, `fireWeapon`, `applyPowerUp`.
  10. Bosses: `BOSS_PATTERNS` (radial, aimed spread, columns, spiral, cross, homing, double ring) driven by `updateBoss`; `killBoss`.
  11. Flow: `loseLife`, `endGame`, `togglePause`, and the `loop(now)` RAF loop.

## Game rules worth knowing before changing code

- **Difficulty** (`DIFFICULTIES`): Easy / Normal / Hard change spawn rate, enemy speed, enemy fire chance, starting lives, starting bombs, and boss HP multiplier. The choice persists in `localStorage`.
- **Stages:** after `KILLS_PER_STAGE` (18) kills a boss warning fires and `spawnBoss` brings a boss from `BOSSES`. Defeating it advances to the next stage. The stage's theme is `THEMES[(stage - 1) % THEMES.length]`.
- **Enemies:** `grunt`, `interceptor` (fast, weaving), `tank` (4 HP, appears from stage 2).
- **Weapons:** `vulcan` (spread shots) and `laser` (pierce). Power-up `weapon` raises level 1→3; past level 3 it toggles to the other weapon and resets to level 1.
- **Power-ups:** `life` (up to max lives), `bomb` (up to max bombs), `weapon`.
- **Bombs:** `useBomb` clears enemy bullets, destroys every on-screen enemy (+5 score each), and deals 24 damage to the boss. Triggered by X or Shift, or the BOMB button.
- **Score:** `addScore` multiplies by `1 + min(9, floor(chain / 5))` (up to ×10). The chain resets via `breakChain` when its timer (2.2 s) runs out.
- **Best score** is stored in `localStorage` under `skyfighter.bestScore`.

## Controls (keep the start-overlay hint in sync)

- Keyboard: Arrows / WASD move, Space fire, X or Shift bomb, P or Esc pause.
- Mouse: move to steer, click to fire.
- Touch: drag left zone to fly, FIRE and BOMB buttons.

`#controlsHint` in the overlay repeats these — update it whenever controls change.

## Persisted settings (`localStorage`)

| Key | Meaning |
| --- | --- |
| `skyfighter.bestScore` | Best score (number) |
| `skyfighter.muted` | `'1'` when muted |
| `skyfighter.difficulty` | `easy` / `normal` / `hard` |
| `skyfighter.reducedMotion` | `'1'` / `'0'`; defaults to the `prefers-reduced-motion` media query when unset |

Keep these keys stable; changing them silently resets players' saved data.

## Conventions

- Keep everything in `index.html` unless there is a clear reason to split files. Do not introduce a build tool or framework without an explicit request.
- Plain ES2015+ JavaScript, no dependencies, no external network requests at runtime.
- Use the existing config tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) for tuning rather than hard-coding numbers in the update loop.
- Respect reduced motion: effects that shake or flash should go through `reducedMotion` / `screenShake` / `flashHit`.
- Keep the `sr-only` live region (`#srLive`) updated via `announce()` for important game events, such as stage changes or game over.
- Keep the canvas logic at the 480×720 base resolution; `resize()` handles scaling.

## Verifying changes

There are no automated tests or linters. To verify:

1. Open `index.html` in a browser (desktop and, if touching input or layout, a narrow mobile viewport).
2. Play through at least one stage, including a boss, and check the HUD, boss bar, and game-over overlay.
3. Check all three difficulties and mute/reduced-motion toggles if relevant.
4. Confirm the browser console shows no errors.

## Git

- Default branch for PRs: `main`.
- Development branch for this work: `claude/gifted-tesla-12c0c4`.
- Commit messages should be short and imperative (for example, `Add Sky Fighter: ...`).
- Do not open pull requests unless asked.
