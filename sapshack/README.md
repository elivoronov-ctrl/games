# Sap Shack

Spring thaw in the sugarbush: tap maple trees, haul buckets of sap to the sugar shack and boil it into syrup before sundown, alongside other tappers online.

**Play:** https://games.getsimpleinvoice.app/sapshack/

2D · Canvas · Supabase Realtime · Web Audio · online multiplayer (works solo too)

## Progression: 6 events + endless season
1. **Sugarbush Morning**: learn the route from tree to bucket, shack and boil
2. **Squirrel Thieves**: red squirrels drink full buckets dry. Snowball them
3. **Thaw Mud**: sticky mud slows you down and ice makes you slide
4. **Late Blizzard**: blowing snow hides the forest and the wind pushes you around
5. **Night Boil**: lantern light only, and raccoons snatch the sap from your buckets
6. **The Bear Wakes**: a starving bear raids the trees. Pelt it with snowballs until it lumbers off
7. **Sugaring Season (endless)**: every 10 syrup adds 45 seconds and more trouble

Each event has a syrup quota and a timer. Bringing back 4 or more buckets in one trip earns bonus points. Boiling syrup earns XP, and every level-up offers a choice of 1 of 3 upgrades (8 upgrades × 5 ranks: Bigger Yoke, Snow Boots, Sharp Taps, Hot Evaporator, Snowball Arm, Tubing Lines, Brass Lantern, Sweet Tooth). There are 8 jacket colours, and your name, colour, event progress and best score are saved.

## Controls
| Input | Action |
|---|---|
| WASD / arrows | walk |
| Space / J | throw a snowball (aims at the nearest critter) |
| Mouse | hold to walk toward the pointer, right-click to throw |
| Touch | joystick to walk, ❄ to throw |
| P / Esc, ⏸ | pause |
| M, ♪ | mute |

## Multiplayer
Enter a name and start. Everyone playing joins one sugarbush room (Supabase Realtime broadcast + presence, no database), and other tappers appear with their names and buckets. The corner shows how many tappers are online and their scores. Boiling 5 or more buckets at once starts a **Sap Rush**: for 10 seconds buckets fill twice as fast for every player online. If the connection fails, the game shows "Offline: playing solo" and plays normally.
