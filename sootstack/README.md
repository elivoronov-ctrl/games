# Sootstack

Chimney sweeps race across Smokebridge's rooftops, trailing a snake of soot sacks to the Soot Cart, alone or with other sweeps online.

**Play:** https://games.getsimpleinvoice.app/sootstack/

## Progression
Six events, each with a quota and a timer:
1. **Morning Chimneys**: learn the ropes
2. **Pigeon Parade**: pigeon flocks snap your rope and spill the sacks
3. **Gusty Gables**: shifting wind, and chimneys start flaring
4. **Rainy Slates**: slippery tiles and slow puddles
5. **Lamplighter Night**: darkness, lamps and your lantern only
6. **The Smog Baron**: boss. Dash into him while hauling 3+ sacks to scrub him (8 scrubs)

After that comes an endless season with bigger quotas. Longer trains earn a bigger bank multiplier. Banking earns XP, and each level-up offers 1 of 3 upgrades (8 kinds, 5 ranks: Quick Boots, Long Rope, Wide Brush, Strong Knots, Dash Bellows, Cart Tips, Soot Magnet, Lucky Cap). There are 8 cap colours.

## Multiplayer
Simple online play through Supabase Realtime (broadcast + presence, no database). Other sweeps appear on the roofs with their names and soot trains. The HUD shows the online count and a mini scoreboard. When anyone finishes an event, a Golden Soot Storm rains on everybody. If the connection fails, the HUD shows "offline: solo" and the game plays normally.

## Controls
| Input | Action |
|---|---|
| WASD / arrows, or hold mouse | move |
| Space / Shift / right-click | dash |
| Touch | drag on the left side to move, DASH button |
| P / Esc · M | pause · mute |

Canvas 2D + Web Audio synth. High score saved in localStorage.
