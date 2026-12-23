# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

A single-page HTML5 canvas game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up.

- `index.html` — the entire game: markup, CSS, and one inline `<script>` IIFE. There is no build step, no bundler, no package manager, and no external assets. Audio is synthesized with the Web Audio API.
- `README.md` — a stub. Keep it short if you touch it.

There are no tests, linters, or CI configured. Verify changes by loading `index.html` in a browser (or with the Playwright setup described in the environment notes) and playing through the affected behavior.

## Working conventions

- **Keep it one file.** Don't split the game into modules or add a build step unless the user asks. Everything lives in `index.html`.
- **Stay dependency-free.** No frameworks or CDN libraries. Plain DOM, canvas 2D, and Web Audio.
- **Preserve the IIFE and `'use strict'`.** Game code is scoped inside `(function () { ... })()`; nothing should leak to `window` except what already does.
- **Edit surgically.** The script is ~1,650 lines of tightly coupled state. Prefer small, targeted edits over restructuring, and re-read the surrounding function before changing it.
- **Don't break the persisted keys.** See "Persistence" below; renaming them silently resets players' best scores and settings.

## Code map (`index.html`)

Approximate line ranges will drift; search by name.

| Area | Where to look |
|---|---|
| CSS / HUD / overlay / touch controls | `<style>` block (top of file) |
| DOM refs (`getElementById`) | start of IIFE |
| Storage keys (`STORAGE_*`) | start of IIFE |
| Adaptive quality (`trackPerf`, `quality` 0–2) | `// ---------- Adaptive performance` |
| Difficulty table (`DIFFICULTIES`) | `easy` / `normal` / `hard` |
| Themes per stage (`THEMES`) | six sky palettes, cycled by stage |
| Enemy types (`ENEMY_TYPES`) | `grunt`, `interceptor` (weaves), `tank` (4 HP, from stage 2) |
| Bosses (`BOSSES`) + attack patterns (`BOSS_PATTERNS`) | six bosses, each with three cycling patterns |
| Audio (`ensureAudio`, `beep`, `noiseBurst`, `sfx`) | Web Audio synthesis |
| Input (`keys`, joystick, mouse steering, `firing`) | `// ---------- Input` |
| Game state and `resetGame()` | `// ---------- Game state` |
| Simulation (`update(dt)`) | per-frame logic: movement, firing, spawns, collisions, stage progression |
| Rendering (`draw()`, `drawPlane`, `drawBossShip`, clouds) | canvas drawing only; should not mutate game state |
| Main loop (`loop(now)`) | `dt` clamped to 50 ms; update then draw, skipped when paused or not running |

Fixed logical resolution is **480 × 720**. The canvas is scaled to fit the viewport via `resize()`, capped at 1.6×.

## Game rules (current behavior)

- **Controls:** mouse hover steers, click or hold to fire; arrows/WASD move; Space fires; X or Shift bombs; P or Esc pauses. Touch uses a left-side joystick plus FIRE and BOMB buttons. Keyboard and joystick input take priority over mouse steering.
- **Lives and bombs** depend on difficulty (`lives` and `bombs` in `DIFFICULTIES`). Bombs clear enemy bullets and enemies, and deal 24 damage to a boss.
- **Weapons:** Vulcan and Laser, each with 3 power levels. A weapon power-up raises the level; past level 3 it swaps weapon and resets the level to 1.
- **Power-ups:** extra life, bomb, and weapon.
- **Stages:** 18 kills per stage (`KILLS_PER_STAGE`) trigger a boss. Each new stage switches theme and unlocks enemy types by `minStage`.
- **Kill chain:** kills within the chain window (2.2 s) build the score multiplier; the chain breaks when the timer runs out.
- **Invulnerability:** losing a life grants 1.5 s of invulnerability (`loseLife`). Losing a life also breaks the kill chain.
- **Best score** is saved to `localStorage` when a game ends.

## Persistence

`localStorage` keys. Changing a name resets the value for existing players.

- `skyfighter.bestScore`
- `skyfighter.muted` (`'1'` / `'0'`)
- `skyfighter.difficulty` (`easy` / `normal` / `hard`)
- `skyfighter.reducedMotion` (`'1'` / `'0'`). When unset, defaults to the `prefers-reduced-motion` media query.

Reads and writes are not wrapped in `try/catch`. Be careful if you add storage that could throw in private-mode browsers.

## Accessibility and UX

- Reduced motion (`body.reduced-motion`) disables screen shake, the hit flash, and the low-health vignette pulse. Keep new animations behind that class.
- Game status announcements go through `announce()`, which writes to the `#srLive` live region. Use it for important state changes.
- Pointer, touch, and keyboard input should all keep working. Don't add a control that only works on one of them.

## Performance

- The main loop targets 60 fps. `trackPerf` moves `quality` between 0 (full), 1 (medium), and 2 (low) based on the average frame time over 45 frames. Respect `quality` when adding expensive draw work, such as extra particles, gradients, or blur.
- Entities are plain objects in arrays, filtered each frame. Keep per-frame allocations small in hot paths (`update`, `draw`).

## Making changes

1. Read the function you're changing, plus its callers, with Grep before editing.
2. Keep gameplay constants in their existing tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`) rather than hardcoding new numbers.
3. Test in a browser: start a game, check the HUD, play through a stage transition, and if relevant, trigger a boss and a game over. On touch-related changes, check the mobile layout as well as desktop.
4. Commit on the branch you were asked to use. Don't push to other branches without explicit permission.

## Out of scope unless asked

- Adding a build system, package manager, tests framework, or framework dependencies.
- Changing `localStorage` key names.
- Opening pull requests. Only create a PR when the user explicitly asks.
