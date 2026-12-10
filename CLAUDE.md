# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-em-up built as a single self-contained HTML5 canvas page.

- `index.html` — the entire game: markup, CSS (`<style>`, ~lines 10–362), and JavaScript (`<script>`, starting ~line 422). There is no build step, bundler, or package manager.
- `README.md` — placeholder; contains no setup instructions.

There are no tests, linters, or CI configured in the repo.

## Running the game

Open `index.html` directly in a browser. No server or install is required. Playwright/Chromium is available in the cloud environment if a headless check is needed.

## Code layout (inside `index.html`)

The script is one IIFE in strict mode. Key sections, roughly in file order:

- **Config constants**: `DIFFICULTIES` (easy/normal/hard: spawn rate, enemy speed, shoot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses, cycled by stage).
- **Persistence**: `localStorage` keys prefixed `skyfighter.` — `bestScore`, `muted`, `difficulty`, `reducedMotion`. Reads/writes are not wrapped in try/catch; keep that in mind if you change them.
- **Audio**: Web Audio helpers (`ensureAudio`, `beep`, `noiseBurst`). Audio is created lazily on first user gesture.
- **Input**: keyboard (`keys[e.code]`), mouse (canvas move/click), and touch (joystick on left, FIRE and BOMB buttons).
- **Game state & loop**: `resetGame`, `update(dt)`, `draw()`, `loop(now)`. Fixed logical resolution `BASE_W × BASE_H` = 480×720, scaled by `resize()`.
- **Weapons & power-ups**: `fireWeapon`, `applyPowerUp`, `maybeSpawnPowerUp` (types: `life`, `bomb`, `weapon`).
- **Bosses**: `BOSS_PATTERNS` (bullet-pattern functions), `updateBoss`, `killBoss`.
- **Scoring**: `addScore` with a kill-chain multiplier (`breakChain` resets it).
- **Accessibility**: `announce()` writes to a live region; `reducedMotion` disables screen shake/flash effects.

## Controls (for reference when changing input code)

- Keyboard: arrows/WASD move, Space fire, X or Shift bomb, P or Esc pause.
- Mouse: move to steer, click to fire.
- Touch: drag left zone to fly, tap FIRE, tap BOMB.

## Conventions

- Keep the game as a single `index.html` unless the user asks for a split. Don't introduce a build system or external dependencies without asking.
- Match the existing style: 2-space indentation, `const`/`let`, arrow functions for callbacks, descriptive constant names in `UPPER_SNAKE_CASE`.
- Preserve the `skyfighter.*` localStorage key names; changing them silently resets players' saved best score, mute, difficulty, and motion settings.
- When adding visual effects, respect the `reducedMotion` flag.
- When adding UI text, keep the `announce()` live-region behavior in mind for screen readers.
- Test gameplay changes in a real browser (open the file, or use Playwright) rather than relying on reading the code alone.

## Git

- Development branch for this session: `claude/gifted-tesla-aggkhs`.
- Don't open a pull request unless the user asks for one.
