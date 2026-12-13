# Otter Curl

River otters go curling at the Frozen Lake Winter Fair. Aim, add curl and sweep like mad to slide polished river stones onto the lanterns frozen in the ice, while other otters cheer you on live from the bank.

**Play:** https://games.getsimpleinvoice.app/otter-curl/

## The Fair (progression)
Six fair events against AI otter teams. Each event is a match of **ends** (rounds). In each end both teams throw 4 stones, and collisions really knock stones out. Win the match to move on. If you lose, you lose a mitten and retry the event. Run out of mittens and the fair is over.

1. **Willow Pond**: calm, glassy ice for learning (vs Willow Pond Paddlers)
2. **Reed Bend**: frozen reed clumps stick up around the house, so curl around them (vs Reed Bend Rascals)
3. **Crack Lake**: cracked patches slow your stone and nudge it sideways (vs Crackwater Crew)
4. **Snowfall Sheet**: snow drifts grow with every throw. Sweep through them to clear the ice (vs Snowdrift Sliders)
5. **Moonlit Rink**: darkness, with only the lanterns and your stone giving light (vs Moonbeam Mudslides)
6. **Grand Glacier Final**: a tilted glacier with reeds and cracks, against the champion **Old Whiskers** (4 ends)

After the final comes the **Endless Season**: a run of random bonspiels that mix every hazard, with sharper rivals and higher ribbon targets.

- **Fair points**: points you score in an end (+100 each), stones in the house, button shots and knock-outs. Each event has a **ribbon target**. Hitting it earns bonus XP and wins a tied match.
- **Otter XP and levels** are saved between runs. Levels 1–8 each unlock a fur/scarf colour: River Brown, Cocoa, Honey, Frost Grey, Midnight, Cinnamon, Snowy and Golden Lantern.
- **Upgrades**: after each event you win, pick 1 of 3. The options are Bristle Brooms (stronger sweep), Otter Lungs (stamina), Lantern Sight (better aim guide), Granite Heart (heavier stone), Steady Paws (slower power meter), Twirly Whiskers (more curl), Fair Fame (more points) and Spare Mitten.

## How to play
Aim at a spot in the house, set the curl, then start the power meter and stop it. Once the stone is moving, **sweep**: sweeping makes it slide farther and curl less. Throwing a little light and sweeping it home is the safest shot. Your stone has to cross the far hog line. If it touches the side boards or slides past the back line, it's out. After all 8 stones, the team closest to the button lantern scores 1 point for every stone closer than the rival's best.

## Controls
| Action | Keyboard | Mouse | Touch |
|---|---|---|---|
| Aim | ← → / A D | drag sideways | drag, or ◀ ▶ |
| Curl | ↑ ↓ / W S | mouse wheel | ↺ ↻ |
| Throw (start / lock power) | Space / Enter | click | THROW / LOCK button or tap |
| Sweep | mash or hold Space | hold or rub the mouse button | mash SWEEP or rub the screen |
| Pause | P / Esc | ⏸ | ⏸ |
| Mute | M | ♪ | ♪ |

## Multiplayer
Multiplayer uses Supabase Realtime (broadcast and presence only, with no database). Enter your otter's name when you start. Other online otters show up as spectators on the snowy bank with name tags, and they walk along the ice to follow their own stones. The HUD shows how many otters are online, and a live ticker reports everyone's latest shots. When someone lands a **House Shot** (a stone resting on the button lantern), they broadcast a **Fair Cheer**, which gives every online player a 15-second sweep boost. If the connection fails, the game carries on as a normal solo game.

Single file, made with Canvas 2D and a Web Audio synth. No external assets.
