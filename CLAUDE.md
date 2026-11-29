# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser. The entire game lives in one file, `index.html`: markup, CSS, and JavaScript inline. `README.md` is a placeholder with no setup instructions.

There is no build step, package manager, bundler, test suite, or linter. To run the game, open `index.html` in a browser or serve the directory with any static server.

## Repository layout

```
index.html   # The whole game: <style> (~lines 10-362), HTML/UI (~363-421), <script> (~422-1668)
README.md    # Placeholder
```

Inside the main `<script>` IIFE (`index.html`), the code is grouped roughly like this:

| Section | Approx. location | Purpose |
|---|---|---|
| DOM refs and `STORAGE_*` keys | ~424-466 | Cached element handles; `localStorage` keys prefixed `skyfighter.` |
| Adaptive performance | ~473-482 | `trackPerf` drops `quality` (0/1/2) when frame time is poor |
| Config tables | ~485-527 | `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES` |
| Audio | ~545-680 | Web Audio `beep` / `noiseBurst` and `sfx` helpers; lazily created via `ensureAudio()` |
| HUD and effects | ~680-752 | Hearts/bombs rendering, flashes, combo pops, stage banner, screen shake, difficulty |
| Input | ~753-865 | Keyboard, touch joystick and buttons, mouse on the canvas |
| Game state and logic | ~870-1505 | `resetGame`, `update(dt)`, weapons, power-ups, boss patterns, `loseLife`, `endGame`, pause |
| Rendering | ~907-1639 | `draw()` and helpers (`drawPlane`, `drawBossShip`, `drawClouds`) |
| Main loop and start | ~1640-1668 | `loop(now)` via `requestAnimationFrame`; start button handler |

## Architecture notes

- **Fixed logical resolution.** The canvas is always `480x720` (`BASE_W`, `BASE_H`). `resize()` only scales the CSS size, so game logic and drawing coordinates never depend on the window size.
- **Frame-rate-independent updates.** `loop` clamps `dt` to 50 ms, and `update(dt)` and `draw()` run only while `running && !paused`.
- **State is module-level `let` variables** inside the IIFE. There are no classes or modules. Reset everything in `resetGame()` when adding new state, or the value will leak between runs.
- **Difficulty** is selected from `DIFFICULTIES` (`easy`, `normal`, `hard`). It sets spawn rates, enemy shot chance, lives, bombs, and boss HP multiplier. `setDifficulty` persists the choice.
- **Stages** advance every `KILLS_PER_STAGE` (18) kills. The theme cycles through `THEMES`, and bosses come from `BOSSES`. Each boss attack is one of the functions in `BOSS_PATTERNS`.
- **Persistence** uses `localStorage` with these keys: `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`.
- **Accessibility.** `announce()` writes to the `#srLive` live region. `reducedMotion` (user toggle, defaulting to the `prefers-reduced-motion` media query) disables screen shake and flashes. Keep both in mind for new visual effects.

## Conventions

- Keep the game in a single self-contained `index.html` unless the user asks for a split. Do not add a bundler, framework, or npm dependencies without a clear reason.
- Match the existing style: 2-space indent, `const` by default, arrow functions for callbacks, and section banners like `// ---------- Name ----------`.
- Put tunable numbers in the config tables near the top of the script, not inline in the logic.
- Use the existing helpers (`beep`, `noiseBurst`, `spawnExplosion`, `screenShake`, `announce`) instead of duplicating them.
- Gate any new flashing or shaking effect behind `reducedMotion`.

## Verification

No automated tests exist. After a change, verify manually:

1. Open `index.html` in a browser, or serve the folder with a static server.
2. Play through a few stages on each difficulty. Check the HUD, weapon upgrades, bombs, and boss fights.
3. Check the touch controls with browser device emulation, and the window-resize behavior.
4. Confirm the best score, mute, difficulty, and reduced-motion settings persist across a reload.
5. Check the browser console for errors.

If you add a test harness, document how to run it here.

## Known issues

- The `localStorage.getItem` calls near the top of the script (around lines 517-523) are not wrapped in `try/catch`. Browsers can throw when storage is blocked, such as in some private-browsing or sandboxed-iframe setups, which would stop the script before the game starts. Wrap these reads and the writes at lines ~537, ~737, ~743, and ~1477 if this comes up.

## Git

- The development branch for this work is `claude/gifted-tesla-vx5ff2`. Push there, not to other branches, unless the user says otherwise.
- Do not open a pull request unless the user asks for one.
