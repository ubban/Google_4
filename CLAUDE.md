# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small static web project. Its only real content is **Sky Fighter**, a
Raiden-style vertical shoot-em-up written as a single-page HTML5 canvas app.

- `index.html` — the entire game: markup, CSS (`<style>`, ~lines 10–359), canvas and
  HUD/overlay DOM (~lines 363–421), and all JavaScript (`<script>` starting ~line 422).
- `README.md` — currently a one-line title. Keep it accurate if you expand it.

There is no build step, package manager, test runner, or bundler. Nothing is compiled
or transpiled. Open `index.html` directly in a browser, or serve the directory with any
static server.

## Repository layout

```
.
├── index.html   # Sky Fighter (self-contained game)
├── README.md
└── CLAUDE.md    # this file
```

Keep the game as a single self-contained file unless there is a clear reason to split it.
Do not add external CDN dependencies, fonts, or assets without asking first; the game is
meant to work offline from one file.

## Game architecture (inside `index.html`)

The script is one IIFE (`(function () { 'use strict'; ... })();`). Everything is
module-private; nothing is exposed on `window`. Keep it that way.

Main sections, in the order they appear in the script:

1. **DOM references and storage keys** — `getElementById` lookups, and the
   `skyfighter.*` `localStorage` keys (`bestScore`, `muted`, `difficulty`,
   `reducedMotion`).
2. **Config tables** — `DIFFICULTIES` (spawn rate, enemy speed, shoot chance, lives,
   bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage palettes),
   `ENEMY_TYPES` (grunt / interceptor / tank), `BOSSES` (Vanguard / Behemoth / Specter,
   cycled by stage).
3. **Audio** — `ensureAudio()` lazily creates the `AudioContext` on first user gesture.
   Sound is synthesized with `beep()` and `noiseBurst()`; there are no audio files.
4. **HUD helpers** — hearts, bombs, combo pops, stage banner, screen shake, flash, and
   the vignette for low health.
5. **Input** — keyboard (`keys[e.code]`), mouse and touch via `canvasPointFromEvent`,
   and a virtual joystick plus FIRE and BOMB buttons for mobile.
6. **Game state and entities** — `resetGame()`, `spawnEnemy()`, `spawnBoss()`,
   `maybeSpawnPowerUp()`, `fireWeapon()` (Vulcan / Laser, 3 levels), `useBomb()`,
   `addScore()` and the kill-chain multiplier (`breakChain()`).
7. **Boss logic** — `BOSS_PATTERNS` is a list of attack functions (radial, aimed
   spread, columns, spiral, cross, homing, double ring); `updateBoss()` drives them.
8. **Update / draw** — `update(dt)` for simulation, `draw()` for rendering, and helpers
   such as `drawPlane`, `drawBossShip`, `drawClouds` (parallax layers).
9. **Loop** — `loop(now)` runs on `requestAnimationFrame`. `dt` is clamped to 50 ms.
   Pausing skips both `update` and `draw`.

### Conventions to follow

- **Fixed logical resolution.** Gameplay coordinates use `BASE_W = 480` by `BASE_H = 720`.
  `resize()` scales the canvas to fit the window. Do not hard-code device pixel sizes.
- **Time-based movement.** Multiply per-frame motion by `dt`. Do not assume a 60 fps
  frame rate.
- **Adaptive quality.** `trackPerf()` moves a `quality` level up or down based on average
  frame time. Respect this when adding expensive effects. Reduced-motion mode also
  affects visuals (screen shake and similar).
- **Accessibility.** Announce important state changes through the `srLive` live region
  with `announce()`. Keep `prefers-reduced-motion` honored, and keep keyboard and touch
  controls working.
- **Persistence.** Read and write `localStorage` only through the `STORAGE_*` constants.
  Wrap access in care: storage can be unavailable (private mode, blocked site data), so
  the game must still run without it.
- **Audio is gated.** Call `ensureAudio()` from a user gesture. Browsers block an
  `AudioContext` created before one.
- **Style.** Match the existing code: 2-space indent, single quotes, `const` and `let`,
  arrow functions for callbacks, and section banners in the form
  `// ---------- Name ----------`.

## Controls (for reference when changing input)

| Action          | Desktop                          | Mobile                 |
|-----------------|----------------------------------|------------------------|
| Move            | Mouse, Arrow keys, WASD          | Drag left (joystick)   |
| Fire            | Click, or Space                  | Tap FIRE               |
| Bomb            | X or Shift                       | Tap BOMB               |
| Pause           | P or Esc                         | —                      |

The same text appears in `#controlsHint` in the HTML. Update both when controls change.

## Working in this repo

- **Verify in a browser.** There are no automated tests. For gameplay changes, load the
  page in a headless browser and check the console for errors. A Playwright run is a
  good option: Chromium is pre-installed in the cloud environment. Exercise firing,
  collisions, pickups, boss phases, and stage advance as relevant.
- **Keep edits surgical.** The file is large (~1,670 lines). Prefer targeted edits to
  rewrites, and do not reformat unrelated code.
- **Do not commit secrets or personal data.** The game stores only score and settings,
  and nothing should be sent off the page.
- **Git.** Develop on the branch the session specifies. Commit messages should describe
  the gameplay or code change in the imperative mood.

## Things to avoid

- Adding a build system, framework, or package manager without an explicit request.
- Splitting the game into multiple files, or adding network calls, analytics, or
  third-party scripts.
- Removing the `'use strict'` IIFE wrapper or exposing internals on `window`.
- Changing `localStorage` key names. Existing players' saved best score and settings
  depend on them.
