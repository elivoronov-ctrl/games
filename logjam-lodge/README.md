# Logjam Lodge

Swim, snag floating logs into a long wobbly chain behind your beaver, and haul them home to build the Great Dam, with beavers from around the world paddling beside you.

**Play:** https://games.getsimpleinvoice.app/logjam-lodge/

## Progression
Six ponds, each with a log quota and a timer:
1. **Willow Creek**: rocks
2. **Lily Marsh**: a pike that nips the end of your chain
3. **Mill Race**: strong current + whirlpool
4. **Otter Bend**: log-stealing otters, two pike
5. **Frostmere**: slippery ice, two whirlpools
6. **Thunder Falls**: lightning strikes, current, three pike, otters

- Bank logs at the dam: a chain of n logs scores 10·n², so long chains pay off.
- After each pond pick 1 of 3 upgrades (Swift Paddle, Big Haul, Sticky Whiskers, Tough Tail, Turbo Tail, Steady Hull; 5 levels each).
- Beaver XP levels unlock six fur colours. Progress and best score are saved.

## Controls
| Action | Keyboard | Mouse / touch |
|---|---|---|
| Steer | arrows / WASD | hold mouse toward a spot / drag a virtual joystick |
| Dash (scares pike) | Space | DASH button |
| Pause / mute | P or Esc / M | ⏸ / ♪ |

## Multiplayer
Online via Supabase Realtime (broadcast + presence, no database). You see other beavers and their log chains swimming in your pond, plus a live leaderboard with name, score and pond. Banking 8+ logs at once sends an "upstream gift" flood of logs to everyone online. If the connection fails, the game shows "Offline: playing solo" and plays normally.
