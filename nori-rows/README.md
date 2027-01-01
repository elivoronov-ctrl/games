# Nori Rows

Row a little skiff through a seaweed farm where rope lines and buoys make a maze. Harvest golden nori and bring full baskets back to the drying racks, together with other farmers online.

**Play:** https://games.getsimpleinvoice.app/nori-rows/

2D · Canvas 2D · Web Audio · Supabase Realtime (online multiplayer)

## Progression
There are six farm events, each with a harvest quota and a timer, then an endless season. Every stage is a maze generated from the stage number, so all online farmers share the same layout.

1. **Calm Cove**: tutorial. Seaweed ripens from sprout to gold; harvest it and bring it to the dock
2. **Crab Rows**: crabs patrol the corridors and snip half your basket
3. **Tide Turn**: tide gates open and close maze passages on a 9-second cycle
4. **Fog Bank**: fog of war. Only your lantern, lantern buoys, the dock and other farmers light the channels
5. **Storm Swell**: currents push you along the rows, and driftwood and barrels float across the farm
6. **The Kraken's Tangle**: boss. Tentacles sweep whole rows and columns after a red warning. Harvest purple stinging kelp from the far corners and deliver it to the Kraken's lair to drive it off
7. **Endless season**: quotas keep rising, each stage mixes two modifiers (crabs, tide, fog, storm), and the Kraken returns every 4th stage

Delivered bundles earn score (bigger deliveries get a multiplier) and XP. Each level-up offers 1 of 3 upgrades (8 upgrades x 5 tiers): Bigger Basket, Faster Oars, Sharp Sickle, Crab Guard, Tide Sense, Lantern, Net Throw, Lucky Pearl. You can pick from 8 boat colours. Leftover time becomes a bonus.

## Controls
| Input | Action |
|---|---|
| WASD / Arrows | row |
| Space / E / J | harvest ripe seaweed in reach (throws a net once you have Net Throw) |
| Mouse | hold to row toward the cursor, click to harvest |
| Touch | drag on the left to row, tap **HARVEST** |
| P / Esc, ⏸ | pause |
| M, ♪ | mute |

## Multiplayer
Enter a name on the title screen. Everyone joins one room through Supabase Realtime (broadcast + presence only, no database). Farmers on the same stage see each other's skiffs with name tags, and when one farmer harvests a patch it clears for everyone there. A live scoreboard and an online count are shown. Now and then a farmer sets off a **Golden Tide**: every patch ripens at once and is worth double for everyone on that stage. In the Kraken fight, every sting anyone delivers hurts the shared Kraken. If the connection fails, the game carries on solo ("Offline: playing solo").
