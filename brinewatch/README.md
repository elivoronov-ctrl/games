# Brinewatch

A top-down lantern roguelite. Climb a haunted lighthouse room by room and burn back the drowned with your lamp's beam.

**Play:** https://games.getsimpleinvoice.app/brinewatch/

## Story (6 chapters + epilogue)
Brinewatch Light has been dark for nine nights. Old Keeper Amos went down with the supply boat, and the tide has been climbing the stairs ever since. Wren, his fourteen-year-old apprentice, climbs the tower with a hand lantern to relight the great lamp. Each chapter opens with short illustrated story panels.

| Floor | Name | Twist |
|---|---|---|
| 1 | The Flooded Cellar | Wisps and crab-ghosts; puddles slow you down |
| 2 | Rope & Net Store | Gull spirits dive at you; wet nets cling to your feet |
| 3 | Keeper's Quarters | Kelp wraiths fire orb spreads; drowned sailors burst bubble rings |
| 4 | The Clockwork Gallery | Spinning brass lens arms sweep the rooms; cog spirits ricochet off the walls |
| 5 | Storm Stair | It is darker. Specters can only be seen in light or a lightning flash; telegraphed lightning strikes |
| 6 | The Lamp Room | Two hard landings, then the boss: **The Drowned Captain** (harpoon volleys, a spinning anchor, tide rings with a gap, summoned wisps, and a second phase) |
| Epilogue | The Light Shines Again | The ships come home |

**Roguelite structure:** each floor is a new random layout of 3–4 combat rooms plus the stair (or the boss) room, and the minimap shows it as you explore. Doors seal until a room's waves are cleared. Between floors you pick **1 of 3 relics** from a pool of 14, for example Prism Lens, Wide Reflector, Thrifty Burner, Storm Glass, Kindling Ember, Fog Bell and Heart of Brine. Enemies get tougher and waves get larger with every floor.

**Oil:** the beam burns lantern oil. Ghosts drop flasks, cleared rooms leave a reward, and the wick slowly re-kindles to a small reserve when it is nearly dry.

**Falling:** you can retry the current floor with your relics kept, but your score drops back to what it was at the start of the floor, minus a 15% toll. Or you can restart the whole run.

## Controls
| Action | Keyboard / mouse | Gamepad | Touch |
|---|---|---|---|
| Move | WASD | Left stick | Left half of the screen (virtual stick) |
| Aim + burn beam | Mouse (hold click) or Arrow keys | Right stick / RT | Right half of the screen (virtual stick) |
| Flare burst | Space | A / LB | FLARE button |
| Dash (brief invulnerability) | Shift | B / LT | DASH button |
| Advance story | Space / Enter / click | A | Tap |
| Pause | P / Esc | Start | ⏸ button |
| Mute | M | | ♪ button |

Single player. Best score and the furthest floor reached (Continue) are saved in localStorage. Canvas 2D with radial-gradient lighting and compositing, plus Web Audio synth sound and music. No external assets.

Debug hook: `window.__bw` (`state`, `chapter`, `room`, `hp`, `oil`, `score`, `relics`, `boss`, `goto(chapter)`, `gotoExit()`, `killAll()`, `addRelic(id)`, `god()`).
