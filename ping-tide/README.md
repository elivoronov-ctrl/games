# Ping Tide

You're a beachcombing crab with a metal detector on a tidal beach. Follow the beeps to buried treasure, dig it up, cash it in at the beach hut, and stay ahead of the tide while other online crabs hunt alongside you.

**Play:** https://games.getsimpleinvoice.app/ping-tide/

## Events and progression

Your detector beeps faster and its coil ring glows from blue to red as you get close to buried loot. Hold DIG to excavate a find (a progress bar shows how far along you are), then carry it to the beach hut to cash it in. Each event has a cash quota and a timer. Every so often a tide washes in from the sea. A dashed warning line shows how far it will reach. The water shoves you around, reburies some finds in new spots and leaves fresh glinting ones on the sand.

1. **Sunny Cove**: the tutorial beach, with gentle tides and step-by-step hints.
2. **Pier Shallows**: an old pier with pillars to scuttle around, and seagull thieves that dive at you to steal your top find. They drop it somewhere else as a glint.
3. **Kelp Flats**: sticky kelp beds slow you to half speed.
4. **Storm Surge**: huge, frequent waves plus a howling crosswind, rain and lightning.
5. **Lantern Night**: total darkness. Your detector ring is your light, along with a few lanterns and the hut.
6. **Old Sandjaw**: a burrowing sand leviathan whose humps chase you across the dunes and sometimes lunge. Dig up its 3 anchor-gems (they beep at a higher pitch) before time runs out. Each gem stuns the worm and makes it angrier. Each bite costs a heart and spills your bucket.
7. **Treasure Season** (unlocked after Sandjaw): endless rounds. The quota keeps rising, with more gulls, bigger tides, kelp, pier, wind and dark rounds mixed in, and Sandjaw roams from round 3. Your best round is saved.

- Treasure: bottle caps, old coins, silver rings, pearls, golden compasses and the rare **Pirate Skull**. Rare finds trigger a sparkling reveal and screen shake.
- Cashing in earns **XP**. Each level-up offers a **1-of-3 upgrade choice**: Wide Coil (range), Fast Claws (dig speed), Big Bucket (carry capacity), Quick Legs, Tide Boots (less push from waves, wind and kelp), Lucky Coil (more rare finds), Gull Guard, Hard Shell (an extra heart) and Dash Fins.
- Spend **shells** in the Shell Shop on **8 crab shell colours**, from Coral to Gold.
- Progress, upgrades, shell colours, high score and best season round are saved in localStorage.

## Controls

| Action | Keyboard | Mouse | Touch |
|---|---|---|---|
| Move | WASD or arrows | Hold to steer toward the pointer, or click to move | Virtual joystick (bottom-left) |
| Dig (hold) | Space or E | Hold right button | DIG button |
| Dash (scares gulls) | Q or Shift | | DASH button |
| Pause | P or Esc | | ⏸ button |
| Mute | M | | ♪ button |
| Pick an upgrade | 1 / 2 / 3 | Click a card | Tap a card |

## Multiplayer

- Uses Supabase Realtime only (broadcast plus presence on channel `ping-tide-room`). There are no database tables.
- Enter a name on the title screen. The online count appears on the title screen and in the HUD. The title screen also lists each player's name, event and score.
- Other players on the same beach show up as crabs in their shell colour with name tags. Positions are broadcast at about 8 Hz and interpolated. Remote crabs are not authoritative.
- **Treasure Rain**: when anyone digs up a rare Pirate Skull, every online player gets a shower of bonus coins to scoop up.
- If the connection fails, the game shows "Offline: digging solo" and stays fully playable.
