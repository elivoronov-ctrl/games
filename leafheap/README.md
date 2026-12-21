# Leafheap

Blow autumn leaves into your compost heap with a leaf blower, alone or alongside neighbours online.

**Play:** https://games.getsimpleinvoice.app/leafheap/

## Progression
Six events, each with a leaf quota and a timer:
1. **Maple Lane**: gentle start
2. **Breezy Commons**: shifting wind scatters leaves
3. **Squirrel Park**: squirrels steal leaves from your heap; blow them away
4. **Puddle Plaza**: wet leaves are heavy and puddles slow you down
5. **Lantern Night**: darkness, headlamp and porch light only
6. **Mr. Mulch's Mega Mower**: boss. A mower shreds leaves and bonks gardeners

After the finale you can keep raking in an endless season with bigger quotas. You earn XP for every leaf binned. Each level-up offers 1 of 3 upgrades (8 kinds, 5 ranks each: Turbo Fan, Long Nozzle, Wide Spout, Garden Clogs, Compost Worms, Rich Mulch, Early Riser, Scarecrow Hat). There are 8 jacket colours, and the time bonus scales with how fast you finish.

## Multiplayer
Simple online play through Supabase Realtime (broadcast + presence, no database). Other gardeners appear in your yard with their names, and their blowers push your leaves too. The online count and a mini scoreboard sit in the HUD. When anyone finishes an event, golden leaves (worth 3) rain on everybody. If the connection fails, the game shows "offline: solo" and plays normally.

## Controls
| Input | Action |
|---|---|
| WASD / arrows | walk |
| Space or mouse button | blow (mouse aims) |
| Shift | dash |
| Touch | drag on the left half to walk, BLOW and DASH buttons |
| P / Esc · M | pause · mute |

Canvas 2D + Web Audio synth. High score saved in localStorage.
