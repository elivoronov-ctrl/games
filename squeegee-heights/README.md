# Squeegee Heights

Ride your gondola up and down the city's tallest buildings and scrub every window to a sparkle, dodging pigeons, gusts and falling flowerpots. Play alone or with other washers online.

**Play:** https://games.getsimpleinvoice.app/squeegee-heights/

## Progression
Six buildings, each with a window quota and a timer:
1. **Bakery Block**: learn the ropes
2. **Breezy Bank**: gusts shove your gondola sideways
3. **Pigeon Plaza Hotel**: pigeon splats re-dirty windows, and flowerpots fall from balconies
4. **Rainy Tower**: rain keeps streaking clean glass
5. **Neon Night Spire**: darkness, so you work by headlamp
6. **The Grime Gargoyle**: boss. A stone gargoyle crawls the facade spitting mud and roaring. Clean windows near it, or SWIPE it, to scrub it away

After that the seasons repeat forever, with taller buildings, bigger quotas and more hazards. Scrubbing uses soap: grab floating soap bubbles or ride up to the roof to refill. Quick cleaning chains build a combo of up to ×3. Some residents tip. Cleaning earns XP, and each level-up offers 1 of 3 upgrades between buildings (8 kinds, 5 ranks: Turbo Scrubber, Racing Winch, Wide Squeegee, Big Soap Tank, Charming Smile, Wind Grip, Pigeon Umbrella, Mega Swipe). There are 8 helmet colours.

## Multiplayer
Simple online play through Supabase Realtime (broadcast + presence only, no database). Washers on the same building see each other's gondolas with name tags, and every window a friend cleans is cleaned for you too. When anyone finishes a building, golden bubbles rain down for everyone. The HUD shows the online count. If the connection fails, the game shows "offline · solo" and plays normally.

## Controls
| Input | Action |
|---|---|
| WASD / arrows, or hold the mouse | move the gondola |
| (automatic) | scrub dirty glass in front of you |
| Space / X | SWIPE: big soapy blast (uses soap) |
| Touch | joystick on the left, SWIPE button |
| P / Esc · M | pause · mute |

Canvas 2D + Web Audio synth. High score, name and colour are saved in localStorage.
