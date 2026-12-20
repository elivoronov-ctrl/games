# Sockflit

Laundry pixies flit around a magical midnight laundromat, snatching lost socks from spinning washers and dryers and carrying matched pairs home to their nest basket. Lint goblins try to steal the socks back, and other pixies play online with you.

**Play:** https://games.getsimpleinvoice.app/sockflit/

## How it plays
- Washers and dryers spit out tumbling socks. Fly over a sock to grab it (you start with a 2-sock bundle), then fly into the **nest basket** in the middle to bank it.
- Carried socks slow you down. Banking a **matching pair** (same colour and pattern) scores a big bonus, and banks within 12 s of each other build a combo multiplier.
- **Lint goblins** chase pixies that are carrying socks, snatch one and run back to their lint holes. **Dash** into a goblin to bonk it and win the sock back.
- Each shift has a sock quota and a timer. If the timer runs out first, the laundromat closes (game over). Leftover time is paid out as a bonus.

## Shifts (progression)
1. **Spin Cycle**: learn to grab, carry and bank
2. **Soap Spill**: slippery bubbly puddles you slide across
3. **Dryer Storm**: hot gusts blast across the floor (arrows warn you first)
4. **Static Night**: spark orbs zap socks out of your bundle; clingy blue socks weigh double and score double
5. **Lights-Out**: power cut, so you only see by your own pixie glow (goblin eyes still shine)
6. **The Lint King** (boss): bank socks to fire the Pair Beam from the basket (1 damage + 1 per pair), dash to bonk him. He coughs up goblins and uses a lint vacuum that pulls in socks and pixies.
7. **Endless season**: endless nights that mix two hazards each, with rising quotas and more goblins.

Banking earns XP. Each level lets you pick **1 of 3 upgrades**: Swift Wings, Bigger Bindle, Zippy Dash, Sock Magnet, Broad Wings, Pair Charm, Moon Clock, Goblin Shoo, Glow Dust. Clearing shifts unlocks **8 pixie colours** (Rose, Sky, Lime, Honey, Violet, Peach, Mint, Moonbeam). The high score, name, colour and unlocks are saved in localStorage.

## Controls
| Action | Keyboard | Mouse | Touch |
|---|---|---|---|
| Fly | WASD / arrow keys | hold left button, fly toward the pointer | drag the virtual joystick |
| Dash (bonk goblins and the King) | Space / Shift | right click | DASH button |
| Pause | P / Esc | ⏸ | ⏸ |
| Mute | M | ♪ | ♪ |

## Multiplayer
Online play uses Supabase Realtime (broadcast + presence on channel `sockflit-room`, no database). Enter a pixie name on the title screen. Other online pixies appear in your laundromat with their names and how many socks they carry, smoothed from ~8 Hz updates. The HUD shows the online count and a list of each player's name, score and shift.
**Laundry Avalanche:** when anyone banks a big haul (4+ socks with 2 pairs) or reaches a x4 combo, golden socks rain into every online player's arena. If the connection fails, the HUD shows "Offline: playing solo" and the game plays fully solo.

Canvas 2D · Web Audio synth music and sfx · all graphics procedural · no external assets.
