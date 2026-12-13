# CLAUDE.md

Guidance for Claude Code working in this repository.

## What this repo is

`Google_4` is a small static web project. Its only real content is **Sky Fighter**, a
Raiden-style vertical shoot-'em-up written as a single self-contained HTML5 canvas page.

## Layout

| Path | Purpose |
| --- | --- |
| `index.html` | The entire game: markup (~360 lines), inline `<style>`, and one inline `<script>` IIFE. No build step, no dependencies. |
| `README.md` | Minimal project readme. |

There is no package manager, test suite, linter, or CI configuration in the repo.

## Running it

Open `index.html` directly in a browser, or serve the folder with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

## How the game is structured (`index.html`)

- **Markup**: a `#container` holds the `<canvas id="gameCanvas">`, a HUD (`#hud`, `#topBar`),
  boss bar, combo/stage banners, touch controls, and the start/pause `#overlay`.
- **Script**: everything lives in one `(function () { 'use strict'; ... })();` block.
  Sections, in order, are roughly: DOM lookups → storage keys → adaptive performance →
  config tables (`DIFFICULTIES`, `THEMES`, `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`) →
  audio (`sfx`, `beep`, `noiseBurst`) → HUD helpers → canvas sizing → input →
  game state (`resetGame`, `update`) → drawing (`drawPlane`, `drawBossShip`, `draw`) →
  game flow (`loseLife`, `endGame`, `togglePause`) → `loop`.
- **Fixed logical resolution**: the canvas is always `480×720` (`BASE_W`/`BASE_H`) and is
  CSS-scaled to fit the window. Game coordinates should stay in that space.
- **Persistence**: `localStorage` keys are prefixed `skyfighter.` (`bestScore`, `muted`,
  `difficulty`, `reducedMotion`). Every access should tolerate storage being unavailable.
- **Difficulty**: `easy` / `normal` / `hard` in `DIFFICULTIES` control spawn rate, enemy
  speed, shooting chance, starting lives, bombs, and boss HP multiplier. Difficulty can
  only be changed from the overlay or while paused.
- **Progression**: `KILLS_PER_STAGE` (18) advances the stage; each stage picks a theme from
  `THEMES` and eventually triggers a boss from `BOSSES`, which fires patterns from
  `BOSS_PATTERNS`.
- **Adaptive quality**: `trackPerf` watches frame times and lowers visual quality
  (`quality` 0–2) when the frame rate drops.
- **Accessibility**: reduced-motion mode (screen shake, flash, and vignette pulse) defaults
  to the `prefers-reduced-motion` media query and can be toggled. Screen-reader
  announcements go through `announce()` into the `#srLive` region.

## Controls (keep the in-game hint in sync if these change)

- Desktop: mouse to steer and click to fire, or Arrows/WASD to move, Space to fire,
  X or Shift for a bomb, P or Esc to pause.
- Touch: drag on the left to fly, tap FIRE, tap BOMB.

## Conventions for changes

- Keep it a single file unless there is a clear reason to split it. Do not add a build step
  or framework without asking.
- Use vanilla JS and the existing style: 2-space indent, `const`/`let`, arrow functions,
  and the `// ---------- Section ----------` comment dividers.
- Add new tunable values to the existing config tables instead of hard-coding them in the
  update or draw code.
- Any new drawing code should respect `quality` and `reducedMotion`.
- Audio is created lazily through `ensureAudio()` after a user gesture. Do not start audio
  on page load.
- Test changes by running the page in a browser (desktop and a narrow/mobile viewport),
  since there is no automated test suite.

## Git

- Development branch for this session: `claude/gifted-tesla-8bm1gg`.
- Do not open pull requests unless explicitly asked.
