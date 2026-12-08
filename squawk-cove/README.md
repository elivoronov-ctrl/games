# Squawk Cove

A pirate ship's parrot guards the crew's buried treasure. Swoop into thieving crabs, monkeys, gulls and ghost pirates, win back the doubloons, and level up between six island watches. Other parrots can fly the same skies online.

**Play:** https://games.getsimpleinvoice.app/squawk-cove/

## Story
The crew has sailed off and left you, the ship's parrot, to watch the treasure chest buried on each island. Thieves creep in from the surf, the jungle, the sky and the fog to pry the chest open and run off with doubloons. Knock them out with a dash before they get away, grab the coins they drop (they fly back into the chest), and make sure enough gold is still there when the watch ends.

## Islands
| # | Island | Threats |
|---|--------|---------|
| 1 | Coconut Key | Crabs scuttle in from the surf |
| 2 | Monkey Jungle | Monkeys raid from the jungle and grab 2 coins each; falling coconuts |
| 3 | Gull Rocks | Fast seagulls that dive at you and knock you dizzy |
| 4 | Squall Reef | Storm wind pushes you around; lightning strikes inside red rings |
| 5 | Fog Lagoon | Night with limited vision; ghost pirates you can only hit while they look solid |
| 6 | Skull Isle | Everything at once, plus the Thief-King crab boss |

Each watch lasts 75 to 120 seconds. To clear it, keep at least the quota of doubloons in the chest. If every coin is carried off, the game ends. After Skull Isle you can keep going in **Endless watch**, where each loop gets harder.

## Progression
- Knockouts give XP. Each level-up lets you choose 1 of 3 upgrades, and each upgrade stacks up to 5 times: Quick Wings (dash cooldown), Power Dive (dash damage and reach), Tailwind (speed), Magnet Beak (coin pickup range), Shockwave Squawk (bigger squawk that also deals damage), Chest Lock (thieves pry the chest slower and steal less), Lucky Talons (bonus coins), Eagle Eye (more XP and wider night vision), Iron Feathers (shorter stuns).
- 8 feather colours unlock as your best player level rises. Pick one on the title screen.
- Chaining knockouts builds a combo multiplier. The high score is saved locally.

## Controls
| Action | Keyboard | Mouse | Touch |
|--------|----------|-------|-------|
| Fly | WASD / arrows | Parrot steers toward the cursor | Left-thumb joystick |
| Dash attack | Space / Shift | Left click (dashes toward the cursor) | DASH button, or tap the right side of the screen |
| Squawk blast (stun) | E / Q | Right click | SQUAWK button |
| Pause | P / Esc | ⏸ button | ⏸ button |
| Mute | M | ♪ button | ♪ button |
| Pick upgrade | 1 / 2 / 3 | Click a card | Tap a card |

## Multiplayer
Online play uses Supabase Realtime (broadcast and presence only, with no database) in the room `squawk-cove-room`. Enter a name on the title screen. Other parrots appear with their name and feather colour, and a small panel shows who is online, which island they are on and their score. When any player clears an island or levels up, everyone else gets a **treasure rain** of bonus doubloons around them. If the connection fails, the game shows "Offline - playing solo" and plays exactly the same.

Built with Canvas 2D, procedural graphics and Web Audio synth sound, all in one HTML file.
