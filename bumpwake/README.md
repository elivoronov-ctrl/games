# Bumpwake

Captain a round, rubber-ringed bumper boat at the seaside Harbour Fair: grab floating prize ducks and balloons, slam rival boats into the splash zone, and level up your boat between events while real players bob around the same harbour.

**Play:** https://games.getsimpleinvoice.app/bumpwake/

## The Harbour Fair
The pen is fenced by bouncy buoy ropes, with four striped **SPLASH chutes** in the gaps. Boats that drift or get shoved through a chute are splashed out: rivals give you combo points if you knocked them there, and you lose a few seconds if it happens to you. Each event has a quota and a clock. Miss the quota and you lose one of your 3 life rings, then retry the event.

1. **Duck Pond** (tutorial): collect 10 prize ducks while two easy-going rivals paddle about
2. **Fountain Plaza**: fountain jets pulse on and off and shove every boat away (14 ducks)
3. **Pirate Lagoon**: squirt or bump the cannon-balloon barrels and they explode, flinging boats and popping balloons (pop 10 balloons)
4. **Whirlpool Cove**: a central whirlpool drags boats in and spins them out (splash out 5 rivals)
5. **Lantern Night**: the harbour goes dark and only lanterns and boat lights cut through it; find the glowing ducks (12 ducks)
6. **Grand Regatta** (boss): **Captain Splash's** giant paddle-steamer bumper boat, with a health bar. It cruises, winds up and charges, sprays its water cannon and calls in deckhand minions. Bump it, soak it and blow up barrels next to it to sink it.

After that comes the **Endless Season**: random events that mix jets, barrels, whirlpools and darkness with rising quotas, more and faster rivals, and a Captain Splash rematch every fourth round, until you run out of life rings.

## Progression
- **Points** come from ducks (gold ducks are worth more), balloon pops and the tokens that spill out of them, splash-outs, hits on Captain Splash and a time bonus. Chain actions within 3 seconds for a **combo** of up to x5.
- **XP and levels:** finishing an event turns your event points into XP. Every level-up lets you pick 1 of 3 upgrades (5 ranks each): Turbo Outboard (engine), Keel Fins (grip), Spring Bumper (bump power), Super Soaker (cannon range and push), Duck Magnet, Bigger Ring, Quick Pump (cooldown and tank refill) and Fair Ticket (extra time).
- **8 boat colours** unlock by level: Cherry Red, Sky Blue, Sunny Yellow (Lv 2), Lime Fizz (3), Grape Soda (4), Tangerine (6), Bubblegum (8) and Champion Gold (10).
- Best score, best level, chosen colour and captain name are saved in your browser.

## Controls
| Action | Keyboard | Mouse | Touch |
|---|---|---|---|
| Steer | Arrow keys or WASD | hold left button (boat steers toward pointer) | joystick (left half of screen) |
| Bump dash | Space | right-click | BUMP |
| Squirt (hold) | E or F | | SQUIRT |
| Pick upgrade | 1 / 2 / 3 | click a card | tap a card |
| Pause | P / Esc | ⏸ | ⏸ |
| Mute | M | ♪ | ♪ |

The ring around your boat shows bump recharge, and the bar under it shows the water tank. Touch controls are multi-touch, so you can steer, bump and squirt at the same time. Works in portrait and landscape on phones.

## Multiplayer
Online play uses Supabase Realtime (broadcast and presence only, no database) in the room `bumpwake-room`. Enter a captain name and set sail: every other player appears as a translucent **ghost boat** with a name tag, smoothly interpolated from ~8 Hz updates. The HUD shows the online count and a live player list (name, score, current event). When **anyone** clears an event, a fireworks message goes out to everyone in the harbour, launching fireworks and a **prize-duck shower** around each player. If the connection fails, the game shows "Offline: playing solo" and plays as a complete solo fair.

Single file: Canvas 2D, procedural graphics, Web Audio synth fairground waltz and sound effects (boings, squirts, duck squeaks, fanfares), no external assets.
