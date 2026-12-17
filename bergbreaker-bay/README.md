# Bergbreaker Bay

Polar bears in round tub-boats blast drifting ice floes with snowball cannons and scoop up the fish that spill out, while other players sail the same bay online.

**Play:** https://games.getsimpleinvoice.app/bergbreaker-bay/

## How it plays
The bay wraps around at the edges. Your boat drifts with momentum: turn, thrust and brake. Big floes crack into medium and then small ones, and the small ones release fish. Sail over fish to scoop them up (gold fish count triple). Freeing a seal from a floe earns a reward. Ramming floes too hard costs hull hearts, and if your hull hits zero you lose one of your 3 life rings and retry the event. Do something worth points within 3 seconds of the last one to build a **combo** of up to x5.

## Events
1. **Cub Cove**: 12 fish
2. **Gull Point**: gulls snatch loose fish; shoot them to make them drop it (15 fish)
3. **Blizzard Strait**: strong shifting winds push everything (16 fish)
4. **Orca Narrows**: orcas stalk and charge your boat; hit them 3 times to drive them off (18 fish)
5. **Aurora Night**: dark water, glowing fish, aurora overhead, gulls (18 fish)
6. **Old Grumbleberg** (boss): a giant grumpy iceberg with four glowing seams. Crack all four while it slams shockwaves and spawns floes.

After that comes the **Endless Season**: random events with bigger quotas and more hazards.

## Progression
Event points turn into XP. Each level-up lets you pick 1 of 3 upgrades (5 ranks each): Outboard Paddle, Rapid Paws, Twin Cannon, Packed Snow, Sturdy Hull, Fish Net, Icebreaker Bow and Warm Cocoa. There are 8 boat colours, unlocked by bear level (Lifebuoy Red and Fjord Blue from the start, up to Aurora Gold at level 10). Your level, upgrades, best score, colour and name are saved in your browser.

## Controls
| Action | Keyboard | Mouse | Touch |
|---|---|---|---|
| Turn / thrust / brake | ← → / ↑ / ↓ (A D W S) | hold button: sail toward the pointer | joystick on the left |
| Fire snowballs (hold) | Space | firing is automatic while the button is held | FIRE |
| Pick upgrade | 1 / 2 / 3 | click a card | tap a card |
| Pause | P / Esc | ⏸ | ⏸ |
| Mute | M | ♪ | ♪ |

## Multiplayer
Online play uses Supabase Realtime (broadcast and presence only, no database) in the room `bergbreaker-bay-room`. Enter a bear name and set sail. Other players show up as translucent boats with name tags, smoothly interpolated from ~8 Hz updates. The HUD shows the online count and a live leaderboard. Whenever **anyone** clears an event, a **Salmon Run** sends a shower of fish around every player in the bay. If the connection fails, the game shows "Offline: playing solo" and is fully playable alone.

Canvas 2D with procedural graphics and Web Audio synth music and sound effects. No external assets.
