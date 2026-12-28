# Wraithvac

Strap on a backpack vacuum, tug wriggling ghosts into your canister and haul them back to the Ghost Van for ectoplasm cash, alone or alongside other ghost-cleaning crews online.

**Play:** https://games.getsimpleinvoice.app/wraithvac/

## How it plays
Aim the nozzle at a ghost and hold SUCK. While it is caught in the cone its wiggle meter fills, and bigger ghosts take longer. Ghosts struggle and dart sideways, so keep them in the cone. Each catch goes into your canister, which has limited space (Brutes take two slots). Walk into the Ghost Van's zone to bank the haul automatically. Bigger hauls pay a bonus. Ghosts drift around, lunge at you and throw ectoplasm. If you get slimed you are stunned for a moment and one ghost escapes from your canister.

## Jobs and progression
Six haunted jobs, each with a ghost quota and a timer:
1. **Creaky Cottage**: the basics, with Wisps and Spooks
2. **Portrait Gallery**: haunted paintings glow, then spit ghosts and slime
3. **Flickering Manor**: blackout. Your flashlight follows the nozzle, ghost eyes glow in the dark and the bulbs flicker
4. **Poltergeist Kitchen**: plates fly out of the cupboards along red warning lines
5. **Graveyard Chapel**: green Splitters burst into two quick Minis when you tug them halfway
6. **The Banshee Baron**: boss. Fill his wiggle meter three times. Between rounds he shrieks, shoves you back and summons minions, and he fires slime fans the whole time

After that comes the **endless Haunted Season**: random combinations of hazards, rising quotas, and the Baron returning every 4th night.

You earn XP when you bank ghosts. Each level-up pauses the game and offers 1 of 3 upgrades. There are 8 upgrades, each up to rank 5: Turbo Suction, Bigger Canister, Sprint Sneakers, Wide Nozzle, Slime Shield, Magnet Van, Iron Grip and Ecto Lamp. Eight jumpsuit colours unlock as you reach higher levels. Your best cash, name, colour and highest level are saved in localStorage.

## Multiplayer
Online play uses Supabase Realtime broadcast and presence only, with no database, in the room `wraithvac-room`.
- You type a crew name on the title screen. The HUD shows "Online: N", or "Offline: playing solo" if the connection fails, in which case the game plays normally on its own.
- Crews in the same house see each other as interpolated crew members with name tags and suction cones.
- A presence scoreboard (top right) ranks everyone online by cash.
- Every catch is broadcast to all players as a feed message. In the same house it also appears as floating text.
- **Midnight Rush**: every catch by any player fills the shared Rush meter. When it is full, the player who filled it triggers a 22-second ghost swarm with x2 cash for everyone online.

## Controls
| Input | Action |
|---|---|
| WASD / Arrows | Move |
| Mouse + hold left click | Aim and suck |
| Space / J (hold) | Suck in the direction you face |
| E | Bank at the van (it also banks automatically in the zone) |
| Touch | Left joystick to move, SUCK button (auto-aims at the nearest ghost), BANK button |
| P / Esc · M (or the ⏸ ♪ buttons) | Pause · Mute |
| 1 / 2 / 3 | Pick an upgrade |

Single HTML file with Canvas 2D graphics, synthesized Web Audio sound (vacuum whoosh, ghost wails, music loop) and supabase-js from a pinned CDN.
