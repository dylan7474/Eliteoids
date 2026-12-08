# Eliteoids

**Play it:** https://dylan7474.github.io/Eliteoids

A browser game that mixes space trading and alien diplomacy with a Defender-style
lander. Dock at a Coriolis station, trade goods, talk to alien envoys with picture
messages, then fly down to the planet to rescue stranded stick-men Oids and bring them
back to orbit for a bounty.

It is meant to be a calm rescue-and-trade game with a few easy battles, not a
shoot-'em-up. The default difficulty is gentle, and your first sortie is a training
flight with no enemies.

The whole game is one file, `index.html`. There is no build step and no server code.

## How to play

1. **Station:** sell, buy and upgrade, then press **▼ DESCEND TO PLANET**.
2. **Planet:** find rescue pads (shown as **H**, green marks on the scanner), land
   gently, and wait while the Oids run aboard. Shooting an **Oid factory** frees
   more Oids.
3. **Orbit:** climb above the dashed **ORBITAL ESCAPE LINE** and stay there to dock.
   You are paid a bounty for each Oid.
4. **Jump:** pick a system on the **GALAXY MAP** and hyperjump there. Jumps use
   witchspace fuel, measured in light years (LY).

### Controls

| Key | Action |
| --- | --- |
| A / D or ◀ ▶ | Rotate |
| W or ▲ | Thrust |
| Space | Fire the pulse laser |
| S / ▼ / Shift | Shield; also levels the ship |
| Q | Auto-shield on or off |
| P | Pause |
| T | Skip the training flight |

Phones and tablets get on-screen buttons: ROT, THRUST, SHIELD, FIRE, ABORT and PAUSE.

### Things to know

- **Difficulty** can be Relaxed (the default), Normal or Veteran. Pick it on the
  title screen, or change it at the station.
  - Relaxed: enemies hit half as hard, fire half as often, and their shots are slower.
  - Veteran: enemies hit harder, and every patrol is hostile.
- **Patrols:** in the quiet starting systems, alien patrols are tagged **PATROL** and
  leave you alone. A patrol turns **⚠ HOSTILE** if you shoot it, or if you fly right
  next to it for 2 seconds. In dangerous systems patrols are hostile from the start.
- **Auto-shield** is on by default.
  - It switches the shield on by itself when an enemy shot is about to hit, and
    uses shield energy to do so.
  - It does not steer the ship and does not protect a hard landing.
  - To level the ship for landing, hold the shield key yourself.
- **Rescue pads refuel the lander** while you sit on them (⛽).
- **Low fuel warnings** sound at 25%, 10% and 0%.
- **Saving is automatic** (in the browser's localStorage) every time the station
  screen updates.
  - The title screen offers **CONTINUE CAREER** or **START A NEW CAREER**. A new
    career needs a second tap, because it erases the save.
  - A sortie in progress is not saved: reloading the page returns you to the station.

### UPCOM: talking to aliens

Each system has an alien envoy. Build a message from picture glyphs and transmit it.
Each envoy has a mood, and some requests only work once the mood is friendly:

| Message | Effect |
| --- | --- |
| PEACE or FRIEND | Warms the mood. This works once per visit; after that, bring a GIFT. |
| GIFT 40CR | Costs 40 credits and raises the mood. |
| PEACE + TURRETS | Needs a friendly envoy. Ceasefire: turrets and patrols hold fire unless you fire first. |
| TRADE + FRIEND | Needs a friendly envoy. Trade pact: 10% better buy and sell prices. |
| HELP + OIDS + CREDITS | Needs a friendly envoy. +30% Oid bounty in that system. |
| DANGER or NO | Offends the envoy. |

### Trading and upgrades

- **Goods:** five commodities (Synth Food, Raw Minerals, Hull Alloys, Nav Computers,
  Salvage Droids).
  - Prices differ from system to system, and selling always pays less than buying.
  - Each market's stock is limited and restocks after a sortie.
- **Upgrades:** the shipyard sells five, each up to level 4:
  - Ion Thrusters
  - Shield Stabilizer
  - Pulse Laser Mk-II
  - Cargo & Oid Bay
  - Witchspace Tank

### Systems and ranks

- **Systems:** there are ten. They differ in gravity, threat level, numbers of
  factories, pads and turrets, Oid bounty, prices and alien species.
  - Lave, Leesti, Diso and Qubeen are the quiet starting systems.
  - Riedquat and Uszaa are the most dangerous.
- **Ranks:** your rank rises with rescues and kills, from HARMLESS through MOSTLY
  HARMLESS, COMPETENT, DANGEROUS and DEADLY up to ELITE.

## Running it locally

Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8765
# then open http://127.0.0.1:8765/index.html
```

It needs an internet connection the first time, because Tailwind CSS and Tone.js
(the sound library) load from CDNs.

## Project files

- `index.html`: the game (HTML, CSS and JavaScript in one file)
- `AGENTS.md`: notes for anyone, human or AI, working on the code
- `ROADMAP.md`: what has been done and what might come next

Pushing to `main` publishes the game on GitHub Pages straight away.
