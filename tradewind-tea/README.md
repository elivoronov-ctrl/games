# Tradewind Tea

Race a 19th-century tea clipper from Canton to London: read the wind, trim your sails, tack past reefs, pirates and storms, and sail live alongside other captains.

**Play:** https://games.getsimpleinvoice.app/tradewind-tea/

## Progression
Six trade routes. On each one you round every numbered buoy and reach port before the clock runs out:

1. **Canton Harbour**: learn the wind, with fishing junks drifting about
2. **Monsoon Strait**: squalls that swing the wind, plus sudden monsoon wind shifts
3. **Coral Shoals**: narrow channels between reefs that crack your hull
4. **Pirate Archipelago**: black-sailed brigs chase you and fire their cannons
5. **Cape of Storms**: big rollers (take them bow-on, never broadside), lightning and rocks
6. **The Great Tea Race**: beat the rival clipper *Ariadne* to London

After that comes the **endless trading season**: procedurally generated voyages with more pirates, tighter clocks and a score multiplier.

- **Tea chests** float along each route and pay out score and XP.
- **Captain XP and levels** are saved between voyages. Each of the first eight levels unlocks a new hull/sail colour (Teak, Ebony, Crimson, Jade, Royal, Saffron, Plum, Gilded).
- **Refits:** after each port you pick 1 of 3 upgrades: Copper Sheathing, Extra Canvas, Old Salt Helmsman, Bosun's Whistle (auto-trim), Oak Bulwarks, Tea Broker, Lucky Compass, Ship Carpenter or Bow Chaser (an auto-cannon). Each can be taken up to 5 times.

## Sailing
You can't sail straight into the wind (the red wedge on the compass). Zig-zag (tack) to go upwind. Keep the white trim marker inside the green zone of the gauge for full speed: haul the sails in when close-hauled and ease them out when running.

## Controls
| Action | Keyboard | Mouse | Touch |
|---|---|---|---|
| Steer | A / D or ← → | hold the button to steer toward the pointer | joystick (points the bow) |
| Trim sails | W ease / S haul | mouse wheel | EASE / HAUL buttons |
| Horn | Space | | |
| Pause | P / Esc | ⏸ | ⏸ |
| Mute | M | ♪ | ♪ |

## Multiplayer
Online play uses Supabase Realtime (broadcast + presence only, no database). Enter a captain's name and set sail: you'll see other captains on the same route as live clippers with name tags, plus an online count and a scoreboard. Picking up a golden **trade horn** sends a tailwind gust to every captain online. If the connection fails, the game carries on as a full solo voyage.

Single file: Canvas 2D, Web Audio synth, no external assets.
