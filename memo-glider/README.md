# Memo Glider

Fly a paper-plane thank-you note up a night-time office tower, from the basement mailroom to the rooftop at dawn, riding warm updrafts and dodging office hazards.

**Play:** https://games.getsimpleinvoice.app/memo-glider/

## Story
Pip, a shy night-shift intern at Halverson Tower, never thanked Mrs. Odell, the janitor who left the lights on every night. She retires at dawn and watches one last sunrise from the roof. The elevators are locked, so Pip folds a note into a paper plane and lets it fly.

## Chapters
Each chapter opens with an illustrated cutscene (tap / Space to advance, Skip to jump ahead). Clearing a chapter unlocks the next one in the title-screen chapter select.

1. **Mailroom** (basement, tutorial): sorting chutes, parcel stacks, conveyor belts, hanging mail bags, heater vents.
2. **Open-Plan Floor** (floor 12): desk fans that blow upward in pulses, rolling swivel chairs, cubicle walls, rubber-band snipers that aim at you.
3. **Server Hall** (floor 23): hot-air updrafts off the racks, blinking server racks, cable bundles, cooling vents that flicker and then blast cold air down.
4. **Break Room** (floor 31): coffee-steam lifts, fridges and vending machines, sprinkler drips that soak the paper (soggy notes sink, and full soak = a crease).
5. **Boardroom** (floor 40): a shredder whose intake pulls you in, flapping blinds, and the Big Boss's pacing shadow (stay in it too long and he notices).
6. **Shaft & Storm Roof**: moving elevator cars in the service shaft, then rain, telegraphed lightning strikes with gusts, rooftop antennas, and a final chimney updraft.
7. **Epilogue**: the note reaches Mrs. Odell at sunrise.

## How it plays
The plane always glides forward. Pitching up climbs but bleeds speed (stall below the red line), and diving builds speed back up. Ride updrafts to gain height. Paperclips add score and a little fold energy. Staples mend a crease, or give you a shield if the plane has none. Three creases and the note crashes, and you retry the chapter with fresh paper. Your best score and unlocked chapters are saved in the browser.

## Controls
| Action | Keyboard | Mouse / Touch |
|---|---|---|
| Pitch up (climb) | Up / W | Hold the top half of the screen, or the ▲ button |
| Pitch down (dive) | Down / S | Hold the bottom half of the screen, or the ▼ button |
| Flap boost (uses FOLD energy) | Space | FLAP button |
| Advance cutscene | Space / Enter | Tap / click (Skip button to skip) |
| Pause | P / Esc | ⏸ button |
| Mute | M | ♪ button |

## Notes
- Single player only.
- One self-contained `index.html` using Canvas 2D graphics, synthesized Web Audio sound effects and a procedural music loop that changes per chapter. It uses no external assets.
- Works on desktop and on iPhone/iPad Safari in portrait and landscape. Touch controls appear automatically on touch devices.
- Debug hook: `window.__mg` (`state`, `chapter`, `score`, `plane`, `goto(n)`, `cutscene(n)`, `teleport(x,y)`, `god()`).
