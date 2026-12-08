# AGENTS.md: working on Eliteoids

These are notes for coding agents and people changing the game. Read this file before
editing `index.html`.

## The basics

- **One file.** The whole game is `index.html`: markup, Tailwind classes, one
  `<script>` block, and a canvas 2D renderer. Do not split it up or add a build step
  unless the owner asks.
- **Live on push.** GitHub Pages serves `main`, so a push to `main` is live within
  about a minute. Commit and push only when the owner asks.
- **Dependencies** come from CDNs and nothing else:
  - Tailwind (`cdn.tailwindcss.com`)
  - Tone.js 14.8.49 (cdnjs)
  - Google Fonts (Orbitron, Share Tech Mono)
- **Run locally:** `python3 -m http.server 8765`, then open
  http://127.0.0.1:8765/index.html.

## Design rules (from the owner)

- **Calm, not a shoot-'em-up.** It is a rescue, trade and diplomacy game with a few
  easy battles.
  - New players start on Relaxed, and their first sortie is a training flight with
    no enemies.
  - Do not make the early game harder without asking.
- **Never use colour alone.** The owner is colour blind. Every colour-coded state also
  needs a word or a symbol, for example:
  - `⚠ HOSTILE` versus `PATROL`
  - `✔ LANDING OK`
  - `⛽ REFUELLING`
  - the station's **● RELAXED** selected marker
  - galaxy map markers with different shapes (◉ ● ○ ⚠)
- **Graphics and sound are part of the game.** Keep the glow, particle and parallax
  style. New events should get a sound through `SoundFX`.
- **Saves must survive updates.** Old saves have to keep loading (see below).

## Map of `index.html`

Line numbers drift, so search for the names.

| Area | Look for |
| --- | --- |
| Sound engine | `const SoundFX = (() => {`: `safe()`, `slot()` for start times, `fadeLayer()` for hums and ambience, `toggle()` suspends audio |
| Game data | `COMMODITIES`, `STAR_SYSTEMS`, `UPCOM_ICONS`, `ALIEN_ENVOYS`, `UPGRADES`, `DIFFICULTY` |
| State | `const state = {`, where `state.mode` is `'title' \| 'station' \| 'planet' \| 'hyperspace'`; `const input = {` |
| Helpers | `diff()`, `patrolsPeaceful(sys)`, `getDiplomacy(id)`, `getCommodityPrice()`, `getEliteRank()` |
| Save / load | `SAVE_KEY`, `SAVED_FIELDS`, `saveGame()`, `loadGame()`, `eraseSave()` |
| Planet world | `createPlanetWorld(sys)` builds terrain, pads (`outposts`), `factories`, `turrets`, `raiders` and `oids`. The world wraps at `WORLD_WIDTH`; use `wrapX()` / `deltaX()` |
| Flight logic | `updatePlanet(dt)`, `damageShip()`, `completeSortie()` |
| Training flight | `TUTORIAL_STEPS`, `updateTutorial()`, `tutorialTarget()`, `skipTraining()`, `drawTutorial()` |
| Drawing | `renderFrame()` covers the planet, station backdrop and hyperspace; `renderFlightHUD()`; glow helpers `drawGlow()`, `glowSprite()`, `rgba()`, `mixHex()` |
| Station UI | `renderStationUI()` (also saves the game), `renderMarketTab()`, `renderShipyardTab()`, `renderUpcomTab()`, `transmitUpcom()`, `drawGalaxyChart()` |
| Flow | `launchToPlanet()`, `returnToStation()`, `startHyperspaceJump()`, `gameLoop()` |
| Input | the `keydown` / `keyup` listeners, `bindHoldButton()` for touch buttons, `releaseAllControls()` on blur |

## Saving

- The game saves to localStorage under the key `eliteoids-save-v1`.
- Only fields listed in `SAVED_FIELDS` are saved. A sortie in progress is never saved.
- **Adding a saved field:**
  1. Add it to `state` with a sensible default.
  2. Add its name to `SAVED_FIELDS`.
- `loadGame()` handles old saves:
  - A field missing from an old save keeps its default.
  - A value of the wrong type is ignored.
  - Object fields are merged, so a new commodity or upgrade is filled in.
- If a new field needs a smarter default for old saves, set it in `loadGame()` after
  the loop. `tutorialDone` does this: an old save with rescues counts as trained.
- Do not change `SAVE_KEY` or `version: 1` unless you also migrate old saves.

## Gotchas

- **Space must never press a focused button.** The station buttons are rebuilt after
  every click, and the keydown handler calls `preventDefault()` on Space.
- **Tone.js start times.** Sounds that can fire several times in one frame need
  `slot()`; otherwise Tone throws "Start time must be strictly greater…".
- **The station screen redraws itself.** `renderStationUI()` rebuilds the tab content,
  so attach handlers to the new elements or use stable IDs.
- **Keep the economy closed.** Selling must always pay less than buying, trade pact
  included, or players get a money loop. Treaty and PEACE bonuses are limited to
  once per visit through `state.visitId`.
- **Performance.** Particles are capped at `MAX_PARTICLES`. Do not add a
  `backdrop-filter` blur larger than 3px to the station panels, because frame rate
  drops.

## Testing

There is no test suite in the repo yet. Before pushing:

1. Serve the folder locally, then open the browser console and keep it open.
2. Play a short loop: new career → training flight → land on a pad → dock → trade →
   UPCOM message → hyperjump → a sortie in a dangerous system (Riedquat).
3. Reload the page and check that CONTINUE brings back the same credits, cargo,
   upgrades, difficulty and auto-shield setting.
4. Check that the console shows no errors.
5. Check a narrow window (about 800×560) and a phone-sized one: the title card's ENTER
   button must be visible without scrolling.

The owner's machine has headless Chrome test scripts that drive the game with real key
and mouse events. They are not in the repo yet; see `ROADMAP.md`.

For quick checks in the console:

- `state.tutorialDone = true` skips training.
- `state.systemId = 'riedquat'; launchToPlanet()` starts a sortie in a dangerous system.
- `localStorage.removeItem('eliteoids-save-v1')` starts fresh.
