# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a static, single-file browser game called **Sky Fighter**: a Raiden-style vertical shoot-'em-up. The entire game (markup, CSS, and JavaScript) lives in `index.html`.

- `index.html`: the whole game. Inline `<style>` (lines 10–359) and one inline `<script>` (starts at line 422).
- `README.md`: a one-line project title. Keep it short.
- No build step, no package manager, no dependencies, no external network calls.

## Running the game

There is no build or dev server. Open the file directly:

```bash
xdg-open index.html        # Linux
open index.html            # macOS
```

For a phone-width check, use browser devtools device emulation. Touch controls appear automatically on touch devices.

## Testing, linting, and building

The repo has **no** test suite, linter, formatter, or CI configuration. Do not invent commands for these. To verify a change, load `index.html` in a browser and play through the affected feature. For UI or gameplay changes, a headless Playwright check (Chromium at `/opt/pw-browsers/chromium` if needed) is a reasonable way to confirm there are no console errors.

## Code structure (`index.html`)

The script is a single IIFE (`(function () { ... })()`) with these main areas, in rough order:

1. **Config constants**: `STORAGE_*` keys, `DIFFICULTIES`, `KILLS_PER_STAGE = 18`, `THEMES`, `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses, VANGUARD through TITAN).
2. **Audio**: `ensureAudio`, `beep`, `noiseBurst`, and a `sfx` table. The audio context is created lazily on first user gesture.
3. **UI helpers**: HUD rendering (`renderHearts`, `renderBombs`), banners, combo pop, screen shake, hit and bomb flashes, `announce` for screen readers.
4. **Input**: keyboard (`keydown`/`keyup`), on-screen joystick and fire/bomb buttons (touch), and mouse/pointer handling on the canvas.
5. **Game state and loop**: `resetGame`, `update` (main simulation), `draw` and its helpers (`drawPlane`, `drawBossShip`, `drawClouds`), and `requestAnimationFrame` loop.
6. **Weapons and patterns**: `fireWeapon`, `applyPowerUp`, and boss attack patterns (`BOSS_PATTERNS`, `fireRadial`, `fireAimedSpread`, `fireHomingSeeded`, and others).
7. **Lifecycle**: `loseLife`, `killBoss`, `endGame`, `togglePause`.

### Controls

| Action | Keyboard | Touch |
|---|---|---|
| Move | Arrow keys or WASD | Left-side joystick |
| Fire | Space (hold) | Fire button |
| Bomb | X or Shift | Bomb button |
| Pause | P or Escape | Pause button |

Pressing Space prevents default page scrolling. Keep that behavior.

### Persistence

Settings and high score are stored in `localStorage` under these keys. Changing a key name breaks saved data for existing players, so treat them as a public contract:

- `skyfighter.bestScore`
- `skyfighter.muted`
- `skyfighter.difficulty`
- `skyfighter.reducedMotion`

All `localStorage` access should be expected to fail (private mode, blocked storage). Wrap reads and writes so the game still runs without them.

### Difficulty

Defined in `DIFFICULTIES`. Each level sets spawn timing, enemy speed, enemy fire chance, starting lives, starting bombs, and a boss HP multiplier. Current values:

| Level | Lives | Bombs | Boss HP × |
|---|---|---|---|
| easy | 4 | 3 | 0.8 |
| normal | 3 | 2 | 1.0 |
| hard | 3 | 2 | 1.3 |

### Rendering and layout

- Logical canvas size is `BASE_W = 480` × `BASE_H = 720`. `resize` scales it to the viewport. Keep game coordinates in this space.
- Layout must work at phone width with no horizontal page scroll. `html, body` use `overflow: hidden` by design.
- Reduced motion is honored via a `body.reduced-motion` class that disables the CSS animations listed at the end of the stylesheet (around lines 349–359). Any new animation should be added to that list.

## Conventions

- **Keep it a single file.** Do not split out CSS or JS, add a bundler, or add a dependency unless the user asks. The no-build setup is deliberate.
- **No external resources.** The only `http` string in the file is an SVG namespace. The favicon is an inline `data:` URI. Do not add CDN scripts or fonts without asking.
- **Preserve existing identifiers** the HUD and accessibility code depend on (element `id`s such as `hud`, `score`, `overlay`, `srLive`, `touchControls`). Renaming them requires updating every reference in the file.
- **Match the existing style**: 2-space indent, single quotes in JS, `const`/`let`, and small named functions.
- **Accessibility**: keep the `aria-live` region (`srLive`) and `announce()` calls in sync with new game events that a player should hear about.

## Git

- Default development branch for this task: `claude/gifted-tesla-xgn9xo`. Push there with `git push -u origin <branch>`.
- Commit messages in this repo are short imperative summaries (e.g. `Add Sky Fighter: Raiden-style vertical shoot-em-up game`).
- Do not create pull requests unless the user explicitly asks.
