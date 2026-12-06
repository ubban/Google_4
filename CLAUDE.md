# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is a small, self-contained browser game, **Sky Fighter**: a Raiden-style vertical shoot-em-up built as a single HTML5 canvas page.

- `index.html` — the entire game: markup, CSS (`<style>`, lines 10–359), DOM overlay/HUD (`<body>`, lines 361–421), and the game script (`<script>`, lines 422–1667).
- `README.md` — minimal placeholder; not a source of truth for game behavior.

There is no build step, no package manager, no bundler, no test suite, and no external dependencies. The only external-looking reference is an inline SVG favicon (`data:` URI). Keep it that way unless the user asks for a change in tooling.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- There are no automated tests or linters configured. Verify changes by loading the page and playing it. For headless checks, Playwright/Chromium is preinstalled in the cloud environment (use the `run` skill if you need to launch the app).
- Check the browser console for errors after any change to the script.

## Code structure (inside the `<script>` IIFE)

The script is wrapped in an IIFE with `'use strict'`. Everything is private; nothing is exposed on `window`. Keep new code inside that wrapper.

Major sections, in file order (search for the `// ----------` comment headers):

1. **DOM refs and constants** — cached element lookups, `STORAGE_*` keys, `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES`.
2. **Persistence** — `localStorage` for best score, mute, difficulty, and reduced-motion. Always wrap these reads/writes so the game still works when storage is unavailable.
3. **Adaptive performance** — `trackPerf` lowers/raises a `quality` level (0–2) from frame timings.
4. **Audio** — `ensureAudio`, `beep`, `noiseBurst`, and the `sfx` object. Audio must be initialized from a user gesture (`ensureAudio()` is called on start).
5. **HUD and effects** — hearts/bombs rendering, flashes, combo pops, stage banner, screen shake.
6. **Input** — keyboard (`keydown`/`keyup` on `window`, keyed by `e.code`), mouse/touch drag, and the on-screen joystick and fire/bomb buttons.
7. **Canvas sizing** — `resize()` scales a fixed 480×720 logical canvas to fit the viewport (capped at 1.6×).
8. **Game state** — `resetGame()`, spawning (`spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`), `update(dt)`, weapons (`fireWeapon`), bombs (`useBomb`), scoring and kill chains (`addScore`, `breakChain`).
9. **Bosses** — `BOSS_PATTERNS` (bullet-pattern functions) driven by `updateBoss`; `killBoss` advances the stage.
10. **Rendering** — `draw()`, `drawPlane`, `drawBossShip`, `drawClouds`. All rendering is immediate-mode canvas 2D.
11. **Loop and lifecycle** — `loop(now)` with a clamped `dt` (max 0.05 s), `loseLife`, `endGame`, `togglePause`, and the start-button handler.

Game logic is driven by a variable step `dt` in seconds, clamped to 0.05 s in `loop()`. Use `dt`-scaled movement for anything new; don't assume a frame rate.

## Conventions

- **Single file.** Add new game code to `index.html` in the matching section. Don't split the script into modules or add a build step unless explicitly requested.
- **No new dependencies.** Use vanilla JS and Canvas 2D APIs. Don't add CDN scripts or npm packages without asking.
- **Naming:** `camelCase` for functions and variables, `UPPER_SNAKE_CASE` for constants and config tables, `STORAGE_*` for `localStorage` keys, prefixed with `skyfighter.`.
- **Config over magic numbers.** Tunable values belong in the relevant table (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than inline in logic.
- **Accessibility:** respect `reducedMotion` (screen shake and flashes are gated on it). Announce important state changes through `announce()` into the `srLive` live region. Keep buttons labeled and keyboard-operable.
- **Touch and desktop parity:** any new control should work with both the keyboard and the touch UI.
- Keep the existing comment style: short section headers like `// ---------- Name ----------`.

## Controls (for reference when testing)

- Move: Arrow keys or WASD
- Fire: Space, or hold the on-screen fire button (touch and mouse), or hold the mouse on the canvas
- Bomb: X or Shift
- Pause: P or Escape

## Persisted state keys

| Key | Meaning |
| --- | --- |
| `skyfighter.bestScore` | Highest score |
| `skyfighter.muted` | `'1'` when audio is muted |
| `skyfighter.difficulty` | `easy` / `normal` / `hard` |
| `skyfighter.reducedMotion` | `'1'` / `'0'`; defaults to the OS `prefers-reduced-motion` setting if unset |

If you add a new key, use the `skyfighter.` prefix and document it in this table.

## Git and workflow

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-gg4ddo`). Don't push to other branches without explicit permission.
- Commit messages should describe the gameplay or code change in the imperative mood, with a short body for anything non-obvious.
- Don't open a pull request unless the user asks for one.
