# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small repo containing **Sky Fighter**, a single-page HTML5 canvas game: a Raiden-style vertical shoot-'em-up.

- `index.html` — the entire game: inline `<style>`, markup, and one inline `<script>` (an IIFE). No external assets, no frameworks, no network calls.
- `README.md` — a bare title; no real docs yet.

There is no package manager, build step, bundler, or test suite. Nothing needs to be installed.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- There are no automated tests or linters configured. Verify changes by loading the page and playing: check the title/overlay, a stage, a boss fight, and the game-over screen.
- Check mobile layout as well as desktop when touching HUD, controls, or sizing. The page uses `touch-action: none` and a fixed 480×720 logical canvas (`BASE_W`, `BASE_H`) scaled by `resize()`.

## Code layout inside `index.html`

The script is organized by section; keep new code in the matching section:

- **Constants and config** — `STORAGE_*` keys, `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`), `BOSSES` (six bosses, one per stage cycle).
- **Persistence** — best score, mute, difficulty, and reduced-motion preference are stored in `localStorage` under `skyfighter.*` keys. Keep reads and writes defensive: `localStorage` can throw in private or blocked contexts.
- **Audio** — Web Audio synthesis only (`ensureAudio`, `beep`, `noiseBurst`). No audio files.
- **Input** — keyboard (`keys[e.code]`), mouse (`canvasPointFromEvent`), and touch (virtual joystick in the left zone, FIRE and BOMB buttons).
- **Game state and loop** — `resetGame()`, `update(dt)`, and the `loop` driven by `requestAnimationFrame`. `update` handles spawning, collisions, power-ups, and stage progression.
- **Rendering** — `drawPlane`, `drawBossShip`, plus parallax clouds, sun glow, explosions, and HUD helpers (`renderHearts`, `renderBombs`, `showComboPop`, `showStageBanner`, `screenShake`).
- **Weapons and boss patterns** — `fireWeapon` (Vulcan/Laser, 3 power levels), `BOSS_PATTERNS` with helpers such as `fireRadial`, `fireAimedSpread`, `fireSpiralBurst`, `fireHomingSeeded`, and `updateBoss`.

## Game rules worth knowing

- Controls: mouse move/click, or Arrows/WASD to move, Space to fire, X or Shift for a smart bomb, P or Esc to pause.
- Stages advance after `KILLS_PER_STAGE` (18) kills and end in a boss fight. Stage banners and themes change per stage.
- Score uses a kill-chain multiplier (`addScore`, `breakChain`).
- Power-ups: `life`, `bomb`, and `weapon` (`applyPowerUp`).
- Difficulty (`easy` / `normal` / `hard`) changes spawn rates, enemy speed, enemy fire chance, starting lives and bombs, and boss HP multiplier. Tune numbers in `DIFFICULTIES` rather than hard-coding them elsewhere.

## Conventions

- Keep it a single self-contained HTML file unless the user asks for a split. Do not add a build step or dependencies to satisfy a small change.
- Use the existing naming style: `camelCase` for functions and variables, `UPPER_SNAKE_CASE` for config constants, `STORAGE_*` for storage keys.
- Prefer editing the relevant constant or section over adding parallel code paths.
- Keep changes scoped. Do not reformat unrelated parts of `index.html`.
- Respect `reducedMotion` for any new screen shake, flash, or motion effect.

## Git

- Default development branch for this session: `claude/gifted-tesla-0uaa44`. Do not push to other branches without explicit permission.
- Do not open pull requests unless the user asks.
