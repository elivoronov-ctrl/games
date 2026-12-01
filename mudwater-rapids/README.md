# Mudwater Rapids

Steer an inflatable raft and its paddling crew down ten wild jungle rivers. Dodge rocks, logs, crocs and whirlpools, ride the fast current lines, grab golden idols and beat the par time.

**Play:** https://games.getsimpleinvoice.app/mudwater-rapids/

3D (Three.js r160) · single player · 10 rivers · procedural low-poly jungle, shader water and Web Audio synth music and sound.

## Story
A crew of four river guides sets out after the lost golden idols of the jungle temples. The only road in is the river, and it gets angrier at every bend.

## The 10 rivers
| # | River | New twist |
|---|-------|-----------|
| 1 | Lazy Bend | Tutorial: steering, paddle boost, hopping logs, current lines, ramps |
| 2 | Rock Garden | Dense boulders and rock walls with a single gap |
| 3 | Log Jam | Drifting logs, small logs to hop, big jams with one opening |
| 4 | Croc Creek | Crocodiles lurk on the banks and lunge across as you pass |
| 5 | Whirlpool Gorge | Narrow canyon with whirlpools that drag you toward the dark eye |
| 6 | Monsoon | Rain, faster current and lightning strikes marked by red rings |
| 7 | Hippo Shallows | Wide shallow river, hippos that surface where bubbles boil, sandbars |
| 8 | Firefly Night | Pitch dark: lantern light, fireflies and glowing croc eyes |
| 9 | Temple Falls | Waterfall drops, launch ramps, ruined arches and stone heads |
| 10 | Thunder Cascade | Everything at once, a flood surge chasing you, and a giant waterfall finale |

Each river has a hull (HP) bar, a timer against par and two checkpoints. If the raft is wrecked you can retry from the last checkpoint (+5 s) or restart the river. You earn up to 3 stars per river: finish it, beat par, and collect all 5 golden idols. Finishing a river unlocks the next one. Unlocked rivers, stars and your best score are saved in localStorage.

Scoring: fruit +50 (also refills stamina), golden idol +500, hopping a log +100, ramp air +150, dodging a croc +150, big drop +250, plus river, time and hull bonuses at the finish.

## Controls
| Action | Keyboard | Mouse / touch |
|---|---|---|
| Steer | A / D or ← → | ◀ ▶ buttons, or hold the left / right side of the screen |
| Paddle boost (uses stamina) | W / ↑ (hold) | BOOST button (hold) |
| Hop (small logs, croc snaps) | Space | HOP button, or click the middle of the screen |
| Pause | P or Esc | ⏸ button |
| Mute | M | ♪ button |
| Start / next river | Enter | buttons |

Touch controls show up on phones and tablets (or after the first touch). The game works in portrait and landscape.

## Notes
Single player. All graphics are procedural (no image files) and all audio is synthesized live with the Web Audio API.

Debug hook: `window.__mud` (`state`, `level`, `score`, `hp`, `d`, `time`, `idols`, `surgeGap`, `goto(n)`, `teleport(z)`, `next(type)`, `god()`, `finish()`, `unlockAll()`).
