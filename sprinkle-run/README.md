# Sprinkle Run

Drive the town's cutest ice-cream truck, serve every waving kid before they give up, and see other players' trucks live on the same streets.

**Play:** https://games.getsimpleinvoice.app/sprinkle-run/

2D (Canvas) · online multiplayer · top-down driving / delivery · progression

## Progression
Six neighbourhood shifts, each with a quota of kids to serve:
1. **Maple Street**: the basics, refilling at the Creamery
2. **Seaside Boardwalk**: cone-stealing seagulls and sand
3. **Festival Park**: bouncing footballs and spin-out puddles
4. **Downtown Rush**: rush-hour traffic
5. **Heatwave Hills**: melting cones and impatient kids
6. **Carnival Night**: dark streets, traffic and a rival Popsicle Van stealing customers

- Coins become XP, and levelling up unlocks 8 truck colours (up to Rainbow).
- Clearing a shift lets you pick 1 of 3 upgrades (7 upgrades, 5 levels each): Bigger Freezer, Turbo Engine, Louder Jingle, Free Sprinkles, Grippy Tyres, Sun Shade and Tip Jar.
- Progress is saved in localStorage.

## Controls
| Action | Keyboard | Mouse | Touch |
|---|---|---|---|
| Drive | arrows / WASD | hold button, truck drives toward cursor | drag anywhere (virtual joystick) |
| Jingle (call kids, scare gulls) | Space | right-click | 🔔 button |
| Serve | slow down next to a kid | | |
| Pause / Mute | P or Esc / M | ⏸ / ♪ | ⏸ / ♪ |

## Multiplayer
Enter a name and start a shift to join the shared room (Supabase Realtime broadcast + presence, no database). Players in the same neighbourhood see each other's trucks and name tags live. Everyone gets an online count and a coin scoreboard. A 4x or 8x serving combo sends a 🌈 Sprinkle Shower of bonus pickups to every player online. If the connection fails, the game stays fully playable solo.
