# Eliteoids roadmap

## Done

### Fixes and saving (887634c)

- Closed the trade money loop: selling always pays less than buying, and the trade
  pact gives 10%.
- PEACE and treaties can no longer be repeated for free; markets restock after a
  sortie.
- Keys no longer stick when the window loses focus, Space no longer re-presses
  buttons, and ABORT is safe during an explosion.
- Automatic saving, with CONTINUE CAREER and a two-tap START A NEW CAREER.

### Fuel and planet graphics (0a2757b)

- Low fuel warnings at 25%, 10% and 0%, using words and ⚠ and a beep.
- Planet graphics: glow, parallax hills, a planet in the sky, explosions, screen shake,
  smoke and engine flame.

### Station and hyperspace (ffedf5b)

- A live Coriolis station and planet behind glass panels.
- A hologram UPCOM screen, a galaxy map with shape markers, and a witchspace tunnel.

### Sound (01606f5)

- About 30 sound effects plus ambience (wind on planets, hum at the station).
- Sounds stop when silent; SFX OFF suspends audio.

### Gentler start (7a1b5c5)

- Difficulty setting: Relaxed (the default), Normal or Veteran.
- Peaceful patrols in the quiet systems, which turn hostile if provoked.
- The ceasefire covers patrols as well as turrets.
- Rescue pads refuel the lander.
- Auto-shield.

### Training flight (680e526)

- The first sortie has no enemies and gives six step-by-step tips with a guide arrow.
- Training can be skipped.

## Next

- **Rescue contracts.** The station offers a job, such as "Rescue 4 Oids on Diso
  within 2 jumps" or "Deliver 5 T of alloys to Leesti", for a bonus. This gives
  players a goal beyond the next sortie.

## Ideas (not decided)

- **Tests in the repo.** Commit the headless Chrome test scripts (gameplay, training
  flight, saving and layout checks) so anyone can run them before a push.
- **Works offline.** Keep copies of Tailwind and Tone.js in the repo instead of using
  CDNs, so the game loads without internet and keeps working if a CDN changes.
- **Better on phones.** Bigger touch buttons, a landscape hint, and checks on real
  phones.
- **More to do in each system.** Events such as meteor showers, an Oid crowd at a
  factory, or a stranded trader to escort.
- **Save backup.** Export and import a save as a file, so a career can move between
  browsers.
- **More settings.** Volume sliders, reduced screen shake and flashing, and a larger
  HUD font.
- **Original names.** Some system names, ranks and the UPCOM idea come from Elite and
  Captain Blood. Consider renaming before the game is promoted widely.
