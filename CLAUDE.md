# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

**Sky Fighter** is a Raiden-style vertical shoot-'em-up, delivered as a single self-contained page:

- `index.html` — all markup, CSS (`<style>`), and game logic (one IIFE in `<script>`). Rendering is HTML5 Canvas 2D; audio is Web Audio (synthesized, no asset files).
- `README.md` — minimal project title only.

There is no build step, no package manager, no bundler, and no test suite. Open `index.html` in a browser to run it.

## Repository layout

```
.
├── index.html   # the entire game
├── README.md
└── CLAUDE.md    # this file
```

Keep it a single-file app unless the user asks for a restructure. Do not add a build system, framework, or dependencies without an explicit request.

## Running and verifying changes

- Run locally with any static server (e.g. `python3 -m http.server` in the repo root) or by opening `index.html` directly.
- There are no automated tests or linters configured. Verify changes by:
  1. Loading the page and confirming there are no console errors.
  2. Playing through the start screen, a stage, and a boss, and checking the affected behaviour.
  3. Checking both desktop controls and the touch overlay when changing input code.
- For headless checks, Playwright/Chromium is available in the cloud environment; launch without extra options or pass `executablePath` as needed.

## Code structure (inside `index.html`)

Order within the main `<script>` IIFE:

1. **DOM references** — `document.getElementById(...)` lookups at the top. IDs in the markup must match these.
2. **Storage keys** — `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED` (all prefixed `skyfighter.`).
3. **Adaptive performance** — `trackPerf` lowers/raises a `quality` level (0–2) based on frame time.
4. **Tuning tables**
   - `DIFFICULTIES` — `easy` / `normal` / `hard`: spawn timing, enemy speed, shoot chance, lives, starting bombs, boss HP multiplier.
   - `KILLS_PER_STAGE` — kills required before a stage boss warning.
   - `THEMES` — six sky palettes cycled by stage.
   - `ENEMY_TYPES` — `grunt`, `interceptor`, `tank` (with `minStage` gating).
   - `BOSSES` — six bosses, one per stage cycle, with `hpMul`.
5. **Audio** — `ensureAudio`, `beep`, `noiseBurst`, and a `sfx` object. Audio is created lazily on first user gesture.
6. **UI helpers** — hearts/bombs rendering, flashes, combo pop, stage banner, screen shake, `announce` (screen-reader live region).
7. **Input** — keyboard (`keys[e.code]`), touch joystick and buttons, mouse steering/firing on the canvas.
8. **Game state and loop** — `resetGame`, `update(dt)`, `draw()`, `loop(now)` driven by `requestAnimationFrame`.
9. **Weapons and bosses** — `fireWeapon`, `applyPowerUp`, boss pattern functions (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`), `updateBoss`, `killBoss`.
10. **Lifecycle** — `loseLife`, `endGame`, `togglePause`, and the start button handler.

Persisted state lives only in `localStorage` under the `skyfighter.*` keys. Changing a key name will reset players' saved best score, mute, difficulty, and motion settings, so treat key names as a stable interface.

## Controls (keep the hint text in sync)

- Mouse: move to steer, click to fire.
- Keyboard: Arrows / WASD to move, Space to fire, X or Shift for bomb, P or Esc to pause.
- Touch: drag left zone to fly, FIRE and BOMB buttons on the right.

If you change a binding, update both the handler in the `<script>` and the `#controlsHint` text in the markup.

## Conventions

- **Plain JavaScript, ES2017+ style** consistent with the existing file: `const`/`let`, arrow functions, template literals. No transpilation.
- **Keep the IIFE.** Game internals are not global; do not leak new top-level variables onto `window`.
- **Accessibility:** respect the reduced-motion toggle (`reducedMotion`) for any new screen shake, flashes, or pulsing. Announce significant state changes through `announce()`.
- **Frame-rate independence:** game updates take `dt`; express speeds per second or scale by `dt` rather than hard-coding per-frame movement.
- **Performance:** the game adapts `quality` under load. New per-frame effects should respect that level (fewer particles/clouds at higher quality levels) rather than adding unconditional cost.
- **Styling:** keep CSS in the `<style>` block using the existing palette (navy/blue sky, yellow `#ffd54f` values, pill-shaped HUD stats). Prefer CSS over new JS for purely visual states.
- **Comments:** section headers use `// ---------- Name ----------`. Add comments only where intent is not obvious from the code.

## Git workflow

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-qvikp2`). Do not push to other branches without explicit permission.
- Commit messages: short imperative summary line, then a body describing what changed and why, in bullet points when there are several changes. Match the style of existing commits.
- Do not create pull requests unless the user asks.
- Do not commit secrets or local settings files.

## When making changes

- Keep diffs focused. Avoid reformatting unrelated sections of `index.html`, since the file is large and a whitespace-only diff hides real changes.
- Re-check that every `getElementById` target still exists in the markup after editing the HTML.
- Balance gameplay changes through the `DIFFICULTIES`, `ENEMY_TYPES`, and `BOSSES` tables where possible rather than scattering magic numbers.
