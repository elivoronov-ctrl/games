# Canopy Keep

A kids' jungle tree-house is under siege. Play a nimble monkey builder who races along the branch trails to build and repair slingshot, coconut-catapult and honey-trap towers while termite columns, fruit-bat raids and a rampaging jungle boar try to reach the tree-house trunk.

**Play:** https://games.getsimpleinvoice.app/canopy-keep/

## How it plays
Action tower defense in a top-down jungle clearing. You control the monkey directly: grab the fruit that critters drop (that's your currency), stand on a glowing build spot to build, upgrade (3 levels) or repair towers, and throw bananas to help out. Enemies follow the dirt trails toward the trunk, which has HP. If the trunk falls, the night is lost.

- **Slingshot**: fast pebbles that also hit flying bats.
- **Coco-pult**: lobbed coconuts with splash damage. Ground enemies only.
- **Honey Trap**: a sticky area that slows ground critters and slowly damages them.

## Nights
1. **Mango Grove**: tutorial night with ants on one trail.
2. **Termite Mounds**: termites stop to chew on towers, so keep them repaired.
3. **Monsoon Night**: rain slows every projectile.
4. **Bat Cliff**: fruit-bats ignore the paths and dive straight at your towers.
5. **Firefly Swamp**: darkness. Only the monkey, towers, fireflies and the tree-house glow.
6. **Boar King**: boss night. The crowned boar stomps towers and summons termites.

After that comes **Endless mode** (∞), with scaling waves and rotating rain and darkness.

## Progression
- XP from kills, waves and nights. Your player level is saved in localStorage.
- Each level-up lets you pick 1 of 3 upgrades. There are 8 upgrades with 5 ranks each: Swift Paws, Thrifty Builder, Banana Arm, Eagle Eye, Heartwood, Fruit Magnet, Quick Hands and Sturdy Timber.
- 8 fur colours unlock at levels 1, 2, 3, 5, 7, 9, 12 and 15.
- Nights you have reached can be picked again from the title screen. Your high score is saved.

## Controls
| Action | Keyboard / mouse | Touch |
|---|---|---|
| Move | WASD / arrow keys | On-screen joystick |
| Throw banana | Space (hold to keep throwing), or click on the ground | THROW button, or tap the ground |
| Build / upgrade | B on a glowing spot, then 1 / 2 / 3 (B on a tower upgrades it) | BUILD button, or tap a spot (the monkey runs there) |
| Repair | R by a tower | REPAIR button, or the Repair option in the build menu |
| Pause | P / Esc | ⏸ button |
| Mute | M | ♪ button |

## Single / multiplayer
- The game is fully playable solo. If the connection fails, the HUD shows "Offline: playing solo" and the game keeps retrying in the background.
- Online play uses Supabase Realtime broadcast and presence only, in room `canopy-keep-room`. It uses no database. Other players appear as ghosted monkeys in their fur colour with a name tag, along with an online count and a small player list (name, level, score).
- **Fruit Rain**: when any player clears a wave, bonus fruit rains down for everyone online (for example, "Mia sent a Fruit Rain!").

## Tech
Single HTML file: Canvas 2D procedural graphics, a Web Audio synth for sound effects and the jungle-drum music, and supabase-js 2.49.4 from jsDelivr. Supports iPhone and iPad (safe-area insets, DPR capped at 2, portrait and landscape).
