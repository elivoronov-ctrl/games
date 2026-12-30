# Ferrylight

Pole a lantern-lit raft down a misty spirit river at dusk, gather lost glowing wisps into a trail behind you, and guide them home to the lantern docks before the night fog swallows them.

**Play:** https://games.getsimpleinvoice.app/ferrylight/

2D (Canvas) · single player · story chapters · top-down river navigation / lantern-light steering

## Story
Wren, an apprentice ferryman, and Fennel, a talkative lantern-moth, take Grandma Oona's ferry out alone for the first time. Six chapters (two stages each) with drawn-portrait cutscenes, plus an epilogue:

1. **Willow Landing**: the tutorial. Learn steering, the current, gathering wisps and docking.
   - 1 Willow Landing · 2 Lantern Bend (lantern flare, side docks)
2. **The Reed Maze**: narrow channels between islands, with reed beds that slow you down.
   - 3 The Reed Maze · 4 Heron's Tangle
3. **Whirlpool Narrows**: whirlpools pull the raft in. Never touch the swirling centre.
   - 5 Whirlpool Narrows · 6 The Spinning Gate
4. **The Lantern Market**: Bramble the toad's market boats crowd the river. Stalls only accept wisps while their lamp is lit, and they pay a 50% bonus.
   - 7 Lantern Market · 8 Night Market Rush
5. **The Drowned Bell Tower**: deep darkness and a lantern-oil timer (fish oil flasks from the water), sunken bell pillars, and eels that lunge at light.
   - 9 Drowned Bell Tower · 10 The Belfry Deeps
6. **The Gloam Weir**: fog waves roll upriver. Steer into the clear gap or flare through them. Then comes the boss, **the Fog Warden**, a grumpy-but-gentle fog giant. Calm him by lighting 4 shrine lanterns while you dodge his fog rings, puffs and sweeps.
   - 11 The Gloam Weir · 12 The Fog Warden
7. **Epilogue: Ferrylight**

Each stage needs a quota of wisps delivered to the far dock before dusk runs out. You have 3 hearts per stage (4 in the final chapter, thanks to Grandma Oona's charm). Banks and rocks shake wisps loose, and boats, eels, whirlpool cores and fog cost a heart. Loose wisps fade if you don't gather them again. Stages award 1 to 3 stars (more wisps home means more stars; for the boss, hearts left). Score comes from wisp chains, time left, hearts and no-bump runs. Unlocked chapters, stars and the best score are saved in localStorage.

## Controls
| Action | Keyboard | Mouse / Touch |
|---|---|---|
| Steer (raft has inertia, current pushes) | WASD / Arrow keys | Hold mouse button and point · drag anywhere for touch joystick |
| Pole boost | Space | Quick click · **POLE** button |
| Lantern flare (see far, pull wisps, scare eels, punch through fog) | Shift / E | **FLARE** button |
| Advance / skip cutscene | Space or Enter / Esc or S | Tap / **Skip** button |
| Pause | P or Esc | ⏸ |
| Mute | M | ♪ |

Works in portrait and landscape on phones and tablets, with safe-area insets respected.

## Notes
Single player only. Everything is procedural: Canvas graphics (water streaks, fog-of-light, glow, particles) and Web Audio synth music and sound effects. There are no external assets.
