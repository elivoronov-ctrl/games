# Crowfall Patch

A living scarecrow flings corn cobs to defend a moonlit pumpkin patch from crows, mice, ravens, bats and the Murder-Cloud, live alongside other scarecrows.

**Play:** https://games.getsimpleinvoice.app/crowfall-patch/

## Story & progression
On harvest-moon nights the scarecrow wakes up. Each night lasts until dawn, and you must still have the quota of pumpkins (out of 12) when the sun rises. Crows and ravens carry pumpkins off the edge of the field. Shoot a carrier and it drops the pumpkin, which rolls home on its own. Walk over it to send it home right away.

| Night | Moon | New threat | Quota |
|---|---|---|---|
| 1 | Frost Moon | Crows that snatch pumpkins | 7/12 |
| 2 | Burrow Moon | Field mice tunnel underground and surface to gnaw | 8/12 |
| 3 | Fog Moon | Fog limits vision; ravens circle, then dive | 8/12 |
| 4 | Storm Moon | Thunderstorm with lightning; bats hunt the scarecrow | 9/12 |
| 5 | Blood Moon | Frenzy: everything is faster and spawns more often | 9/12 |
| 6 | Harvest Moon | Boss: the **Murder-Cloud**, a swirling crow swarm that spawns birds and fires feather volleys | 8/12 |

- **XP & upgrades:** foes drop seeds. Each level-up offers 1 of 3 upgrades: Quick Fling (fire rate), Wide Toss (spread), Sharp Kernels (pierce), Straw Armor, Lantern Aura (damage glow), Long Legs (speed), Hard Cobs (damage), Scent of Hay (magnet), Scare Pulse (shockwave), Fresh Stuffing (heal).
- **Combo multiplier** for quick kills, plus a dawn bonus for every pumpkin saved.
- **8 hat & patch colours** unlock permanently: one for each night cleared, plus Harvest Rainbow for scoring 6000+ in one run. They are saved in localStorage along with your high score and furthest night. Use Continue to restart from the furthest night you reached, with catch-up upgrades.

## Controls
| Action | Keyboard / mouse | Touch |
|---|---|---|
| Move | WASD | Left joystick |
| Aim + fling | Mouse aim, click/hold to fire · Arrow keys (aim + fire) · Space fires | Right joystick (aims and fires) |
| Auto-fire | F toggles | – |
| Pick upgrade | 1 / 2 / 3 or click | Tap |
| Pause / Mute | P or Esc / M | ⏸ / ♪ buttons |

## Multiplayer
Uses Supabase Realtime only (broadcast + presence, room `crowfall-patch-room`). It needs no database tables.
- You enter a name on the title screen. Other scarecrows show up live in your field as ghostly allies with their names above them. Positions are sent at about 8 Hz and smoothed with interpolation.
- The HUD shows the online count and a shared "Field tonight" ticker that adds up everyone's surviving pumpkins.
- When someone clears a night, a crow flock flies over to every other player's field, and each of them gets +3 XP.
- If the connection fails, the game runs fully solo and shows "Offline · solo".

Debug hook: `window.__crow` exposes state, night, level, score, goto(n), teleport(x,y), connected, online and remotes().
