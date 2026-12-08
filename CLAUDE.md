# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

**Sky Fighter** is a Raiden-style vertical shoot-'em-up that runs in the browser. The whole game lives in a single self-contained file, `index.html` (CSS, markup, and JavaScript together, roughly 1,670 lines). `README.md` is a placeholder.

There is no build step, package manager, bundler, linter, or test suite. Do not add tooling unless the user asks for it.

## Running and verifying

- Run it by opening `index.html` in a browser. A static file server also works, for example `python3 -m http.server` from the repo root.
- No automated tests exist. Verify behavior by playing the game in a browser, or with a Playwright script if one is needed. Check gameplay, HUD, and audio changes in a real browser, not only by reading the code.
- Test at phone width as well as desktop. The game has touch controls and resizes its canvas.

## Code layout inside `index.html`

- **`<style>`**: HUD, overlays, stage banner, boss bar, vignette, and reduced-motion rules. Colors and sizing are inline.
- **`<body>`**: the `#container` holding the `<canvas id="gameCanvas">`, the HUD (`#hud`), the boss bar (`#bossBarWrap`), the stage banner (`#stageBanner`), the touch controls, and the overlay menus.
- **`<script>`**, in order of appearance:
  1. DOM element lookups and `STORAGE_*` localStorage keys.
  2. Tunables: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES` (with `minStage` gating), and `BOSSES`. Balance changes usually belong here.
  3. Audio: a Web Audio synth (`beep`, `noiseBurst`, and the `sfx` table). Audio starts only after a user gesture via `ensureAudio()`.
  4. HUD helpers and effects: hearts, bombs, screen shake, and the combo pop.
  5. Input: keyboard handlers (`keys[e.code]`), a touch joystick, fire and bomb buttons, and mouse on the canvas.
  6. Game state and logic: `resetGame`, `update(dt)`, `fireWeapon`, `spawnEnemy`, `spawnBoss`, `updateBoss`, `applyPowerUp`, and collision via `rectsOverlap`.
  7. Rendering: `drawPlane`, `drawBossShip`, and the rest of the draw routines.
  8. Main loop: `loop(now)` runs on `requestAnimationFrame`. `togglePause()` controls pause.

Everything is plain global-scope JavaScript inside one script tag. Keep it that way unless the user asks for a restructure.

## Conventions

- **Keep the single-file design.** Put new CSS in `<style>`, new markup in `<body>`, and new logic in the existing `<script>`. Do not split out files or add external dependencies unless asked.
- **Put tunables in constants.** Enemy stats, difficulty values, boss HP, and stage pacing go in the existing constant objects, not as magic numbers in logic.
- **Keep the fixed logical resolution.** The canvas uses `BASE_W = 480` and `BASE_H = 720`, and `resize()` scales it to fit. Positions and speeds are in these logical units.
- **Persist settings only through the existing keys.** Use `skyfighter.*` localStorage keys (best score, mute, difficulty, reduced motion). Wrap new storage access so the game still works when storage is blocked.
- **Respect reduced motion.** Animations and shake need to honor the `reducedMotion` flag and the `body.reduced-motion` class.
- **Support both input methods.** Any new control needs keyboard and touch paths. Touch targets must work on phones.
- **Keep the existing visual style.** Match the dark-blue palette, the HUD pill styling, and the font stack already in use.

## Keyboard and touch controls

| Action | Keyboard | Touch |
| --- | --- | --- |
| Move | Arrow keys or WASD | Left-side joystick |
| Fire | Space (hold) | Fire button (hold) |
| Smart bomb | X or Shift | Bomb button |
| Pause | P or Escape | Pause button |
| Aim | Mouse on the canvas | Not applicable |

## Git workflow

- Develop on the branch `claude/gifted-tesla-qzfazy`. Do not push to other branches without explicit permission.
- Commit with clear, focused messages. Push with `git push -u origin claude/gifted-tesla-qzfazy`.
- Do not open a pull request unless the user explicitly asks for one.
- Do not commit secrets or local settings files.
