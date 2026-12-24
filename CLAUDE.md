# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its only game is **Sky Fighter**, a
Raiden-style vertical shoot-em-up built as a single-file HTML5 canvas app.

- `index.html` — the entire game: markup, CSS (inline `<style>`), and JavaScript (inline `<script>`, wrapped in an IIFE).
- `README.md` — minimal project title only.

There is no build step, no package manager, no bundler, and no test suite.
Open `index.html` directly in a browser to run it.

## Repository layout

```
index.html   # Sky Fighter: all HTML, CSS and JS
README.md    # project title
CLAUDE.md    # this file
```

Keep the game as a single self-contained file unless the user asks for a split.
Do not add a build system or dependencies without explicit approval.

## Game architecture (index.html)

The script is one IIFE. Major sections, in source order:

- **Persistence** — `localStorage` keys under the `skyfighter.` prefix:
  `bestScore`, `muted`, `difficulty`, `reducedMotion`. Keep these names stable so saved player data keeps working.
- **Difficulty** — `DIFFICULTIES` table (`easy`, `normal`, `hard`) controls spawn rate, enemy speed, enemy fire chance, lives, bombs, and boss HP multiplier. `KILLS_PER_STAGE` sets stage pacing.
- **Stage content** — `THEMES` (background palettes), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (boss designs cycled by stage).
- **Audio** — a synthesized engine (`ensureAudio`, `beep`, `noiseBurst`) routed through a compressor. Audio starts only after a user gesture; `ensureAudio()` is called from the start button.
- **Responsiveness** — `resize()` fits a fixed logical canvas of `BASE_W` × `BASE_H` (480 × 720) to the window.
- **Input** — keyboard (`keys[e.code]`), mouse steering and fire on the canvas, and a touch joystick.
- **Game state** — `resetGame()` initializes `player`, enemies, bullets, power-ups, and boss state.
- **Update / draw** — `update(dt)` handles simulation and collisions; `draw()` renders. `loop(now)` clamps `dt` to 0.05 s.
- **Bosses** — `BOSS_PATTERNS` and the `fire*` helpers define bullet patterns; `updateBoss` and `killBoss` manage phases and defeat.
- **Adaptive performance** — `trackPerf(dt)` steps through three quality tiers (particle counts, shadow-blur glow) based on a rolling frame-time average.
- **Accessibility** — a reduced-motion toggle (defaults to the OS `prefers-reduced-motion` setting) dampens screen shake and disables flash/pulse effects. Game events are announced through an `aria-live` region via `announce()`.

### Controls

| Action        | Keyboard                    | Mouse / touch                                   |
|---------------|-----------------------------|-------------------------------------------------|
| Move          | Arrow keys / WASD           | Mouse: move pointer to steer. Touch: drag left side to fly |
| Fire          | Hold Space                  | Mouse: hold button. Touch: FIRE button          |
| Bomb          | `X` or either Shift         | BOMB button                                     |
| Pause         | `P` or `Escape`             | Top-bar pause button (`#pauseBtn`)              |

Keyboard and joystick input take priority over mouse steering when active.

## Working conventions

- **Edit in place, minimal diffs.** This is a single large file; avoid reformatting or moving unrelated code.
- **Keep the 2D canvas approach.** Do not introduce frameworks or external assets without asking.
- **Preserve the game loop contract.** Game logic goes in `update(dt)` and rendering in `draw()`; keep `dt` in seconds.
- **Respect the performance tiers.** New particle or glow effects should honor the current quality tier rather than always running at full cost.
- **Respect accessibility settings.** Any new screen shake, flash, or pulse must check the reduced-motion setting. New player-facing events should use `announce()` where it fits.
- **Preserve storage keys.** Renaming a `skyfighter.*` key resets players' saved best score, mute, difficulty, and motion settings.

## Verification

No automated tests exist. Previous changes were verified with a headless
Playwright run in the pre-installed Chromium (`require('playwright')`, launched
with no extra options). For gameplay changes, check at least:

- the game loads with no console errors,
- firing, collisions, and power-up pickups work,
- the affected stage, boss, or difficulty path behaves correctly,
- pause, mute, and reduced-motion toggles still function.

Do not install a new Playwright or browser binary; use the existing one.

## Git

- Development branch for Claude Code work: `claude/gifted-tesla-gdspbw`.
- Write commit messages in the imperative mood with a short summary line and a body explaining the change and how it was verified, following the style of the existing history.
- Do not open pull requests unless explicitly asked.
