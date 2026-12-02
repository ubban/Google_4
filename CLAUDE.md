# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser as a single HTML5 canvas page. `README.md` is only a title stub.

- The entire game lives in `index.html`: inline `<style>`, the markup/HUD/overlay, and one inline `<script>` IIFE.
- There is no build step, no bundler, no `package.json`, no test suite, and no external dependencies.
- Rendering is a 480×720 base canvas (`BASE_W`, `BASE_H`) scaled to fit the viewport via `resize()`.

## Running and verifying

- Open `index.html` directly in a browser, or serve the folder with any static server (for example `python3 -m http.server`).
- There are no automated tests or linters. Verify changes by playing the game in a browser. For UI or gameplay work, the `run` skill or a headless Chromium via Playwright is a good option.
- Check the browser console for errors after every change, since a single syntax error breaks the whole game.

## Code layout inside `index.html`

Within the main IIFE, code is grouped by `// ---------- Section ----------` comments. Keep new code in the matching section.

| Area | Key identifiers |
|---|---|
| DOM refs | `canvas`, `overlay`, `scoreEl`, `touchControls`, etc., grabbed by `getElementById` at the top |
| Persistence | `STORAGE_*` keys (`skyfighter.bestScore`, `.muted`, `.difficulty`, `.reducedMotion`) |
| Tuning data | `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES` |
| Audio | `ensureAudio()`, `beep()`, `noiseBurst()`, `EXPLODE_SFX`, `panFor()`; WebAudio, muted via `muted` |
| Input | `keys` map (keyboard by `e.code`), joystick (`joystick*`), `fireBtn`/`bombBtn`, mouse on canvas |
| Game state | `resetGame()`, `update(dt)`, `running` / `paused` / `gameOver` flags |
| Spawning & combat | `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `applyPowerUp`, `fireWeapon`, `useBomb`, `addScore`, `breakChain` |
| Boss patterns | `BOSS_PATTERNS` and the `fire*` helpers (`fireRadial`, `fireCross`, `fireHomingSeeded`, …); `updateBoss(dt)` |
| Rendering | `drawPlane`, `drawBossShip`, and the frame drawing that runs inside `loop(now)` |
| Feedback | `flashHit`, `flashBomb`, `showComboPop`, `showStageBanner`, `screenShake`, `announce` (screen-reader live region) |
| Perf | `trackPerf(dt)` adjusts `quality` (0 full / 1 medium / 2 low) based on a rolling frame-time average |

The main loop is `loop(now)` driven by `requestAnimationFrame`. It calls `update(dt)` and then draws.

## Conventions

- **Single file.** Don't split `index.html` into modules or add a build step unless the user asks. Keep CSS and JS inline.
- **Plain JavaScript, ES2017+ features are fine** (`const`/`let`, arrow functions, template literals, `Array.prototype` helpers). No TypeScript and no frameworks.
- **Data-driven tuning.** Add or adjust enemies, bosses, difficulty, and themes by editing the constant tables at the top of the script rather than hard-coding numbers in logic.
- **Keep the controls in sync.** If you change a key binding, update the `controlsHint` text in the markup and the mobile hint together.
- **Persistence keys are a contract.** Don't rename `skyfighter.*` localStorage keys without a migration, or players lose their saved best score and settings.
- **Respect accessibility settings.** When `reducedMotion` is on, `screenShake()` scales the shake down and shortens it. Any new motion-heavy effect should honor the same flag.
- **Wrap browser storage access if you add new keys**, since `localStorage` can throw in private or restricted contexts.
- **Preserve the adaptive quality system.** New per-frame effects should be considered against `quality` so the game still runs on low-end devices.
- **Mobile first.** Touch controls use `touch-action: none` and `preventDefault` on the control buttons. Keep the layout working at phone width.

## Git workflow

- Develop on the branch assigned to the session (currently `claude/gifted-tesla-supspg`). Don't push to other branches without explicit permission.
- Commit messages should be short and imperative, with a body for anything non-trivial. Match the style of the existing history (`Add Sky Fighter: …`).
- Don't open a pull request unless the user asks for one.

## Things to avoid

- Don't add dependencies, a package manager, or a build pipeline without being asked.
- Don't rewrite the game's structure wholesale. Make focused changes that fit the existing sections.
- Don't commit secrets or external service keys. The game has no backend and shouldn't need any.
