# Molehill Mayhem

Dig tunnels under the farm as a hungry star-nosed mole. Gobble grubs and dig up lost trinkets while you dodge the farmer's spade, the garden cat, crows, sprinkler floods and a badger.

**Play:** https://games.getsimpleinvoice.app/molehill-mayhem/

## How it plays
You see the soil from above. Moving through fresh soil digs a tunnel, and you run much faster through tunnels you've already dug. Rocks block you until you upgrade your claws. Eat enough grubs to fill each field's quota before the timer runs out. Trinkets are worth +150 and a lot of XP, and carrot roots heal you.

## Fields
1. **Carrot Patch**: learn to dig. Crows watch the open furrows.
2. **Pumpkin Row**: the farmer's spade drops where you're heading. Watch for its shadow.
3. **Orchard Roots**: lots of rocks, and the garden cat pounces on fresh molehills. Stay in old tunnels to be safe.
4. **Rainy Meadow**: sprinklers flood any tunnels connected to them. Don't stay underwater.
5. **Vegetable Fair (night)**: you can only see within your lantern radius, but glow-grubs shine in the dark.
6. **Badger's Barn (boss)**: the Badger hunts you through the tunnels and charges. Make him crash into rocks, then dash into him while he's dazed (6 hits). Spade strikes hurt him too.
7. **Endless Wild Fields** come after that, with mixed hazards, a badger on the loose and bigger quotas.

**Progression:** grubs, roots and trinkets give XP. Each mole level lets you pick 1 of 3 upgrades: Quick Claws, Tunnel Sprint, Iron Claws (smash or grind rocks), Nose Radar, Extra Heart, Magnet Whiskers, Burrow Dash, Thick Fur, Grub Gourmet and Lucky Snout. Reaching higher levels unlocks 8 fur colours (at levels 1, 3, 5, 7, 9, 12, 15 and 18). Your high score and best level are saved in your browser.

## Controls
| Action | Keyboard | Touch / mouse |
|---|---|---|
| Move / dig | WASD or arrow keys | Left-thumb virtual joystick (or hold the mouse button and steer) |
| Burrow dash | Space | DASH button |
| Pause | P or Esc | ⏸ button |
| Mute | M | ♪ button |
| Pick upgrade | 1 / 2 / 3 | Tap a card |

## Multiplayer
Multiplayer uses Supabase Realtime broadcast and presence in the channel `molehill-mayhem-room`, with no database. You enter a name on the title screen. The HUD shows how many players are online and lists them with the field each one is on. Other moles appear in your field as interpolated ghosts with name tags. They update about 8 times per second.

**Worm Rain:** when anyone chains a 10-grub combo, bonus grubs rain down for every mole online.

If the connection fails, the game keeps running and shows "Offline: playing solo".

Built as a single HTML file with Canvas 2D, procedural graphics and Web Audio synth sound. It works on desktop and on mobile in portrait and landscape.
