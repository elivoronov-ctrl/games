# Reefwright

A young sea turtle replants a bleached coral reef, polyp by polyp, while other turtles restore their reefs live alongside you.

**Play:** https://games.getsimpleinvoice.app/reefwright/

## Progression: 6 reefs
Each reef has a coral-planting quota and new threats. Earn XP from polyps, plantings and defending, then pick 1 of 3 upgrades at every level-up.

1. **Sunlit Shallows**: learn to gather polyps and replant bleached coral.
2. **Kelp Edge**: currents tug you around and jellyfish sting.
3. **Twilight Shelf**: a darker reef where crown-of-thorns starfish crawl in to eat living coral. Dash into them to flip them away.
4. **Plastic Drift**: drifting bags, bottles and rings smother coral. Dash through them to break them up.
5. **Storm Reef**: surge waves sweep across the reef and knock polyps loose.
6. **Abyss Rim**: the giant **Thorn Crown** starfish boss fires spine rings and devours coral. Dash it while its spines are dark.

**Upgrades** (up to 5 stars each): Swift Flippers, Deep Pockets, Green Fins, Riptide Dash, Thick Shell, Glow Pull, Guardian Glow, Fertile Bloom.
**Shell colours:** start with 2. Each reef you restore unlocks another (8 in total, saved in your browser). Your high score and progress are saved too.

## Controls
| Action | Keyboard / mouse | Touch |
|---|---|---|
| Swim | WASD / Arrow keys, or hold the mouse button | Drag anywhere (floating joystick) |
| Dash | Space / Shift | DASH button |
| Plant | Stay over a bleached coral while carrying polyps | same |
| Pick upgrade | Click a card or press 1 / 2 / 3 | Tap a card |
| Pause / Mute | P or Esc / M | ⏸ / ♪ buttons |

## Single player and multiplayer
- Fully playable solo. If the connection fails, the game says "Offline: playing solo".
- **Online co-op** (Supabase Realtime broadcast + presence, no database): pick a name and the other turtles online swim in your sea with name tags. A panel shows who is online and which reef they are on.
- **Plankton bloom:** when any player restores a reef, everyone online gets a shower of golden polyps and bonus XP.

Single HTML file · Canvas 2D · Web Audio synth · Supabase Realtime. Debug hook: `window.__rw`.
