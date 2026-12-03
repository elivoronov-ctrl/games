# Ribbit Ripple

Hop across drifting moonlit lily pads, snap glowing bugs with your tongue, and out-croak the Bullfrog King, alongside other frogs who are online at the same time.

**Play:** https://games.getsimpleinvoice.app/ribbit-ripple/

## How it plays
A top-down hop-and-tongue arcade game. Aim your frog, charge a hop and leap to the next lily pad. Miss and you splash into the water, lose your combo and have to swim slowly back to the nearest pad. Flick your tongue to snap flies, fireflies, dragonflies and rare golden moths. Catch bugs quickly in a row to build a score multiplier. Pads drift with the current, some of them sink a few seconds after you land, and every splash sends out ripples that push pads and bugs around. If you land on a lotus pad, the flower blooms and releases bonus fireflies.

## Ponds (6 nights)
| # | Pond | Quota | New threat |
|---|------|-------|-----------|
| 1 | Reed Shallows | 12 bugs | No hazards: learn to hop and snap |
| 2 | Lotus Lagoon | 16 | Pike: bubbles, then a lunge from below (hop to dodge) |
| 3 | Mossy Mill Pond | 20 | Strong mill current, snapping turtles that bite in front of them |
| 4 | Heron Marsh | 24 | Herons: a shadow tracks you, locks on, then stabs |
| 5 | Storm Bog | 26 | Rain, wind gusts, lightning strikes (shown by glowing rings), a whirlpool |
| 6 | Moon Lake | 24 + boss | The **Bullfrog King** steals bugs, licks bugs out of your count, and belly-flops onto you. Tongue him 8 times while he is dazed to win |

Each night has a timer and 3 hearts. Clearing a night unlocks the next one and gives a time bonus and a heart bonus.

## Progression
- **Frog XP and levels** come from every bug you eat and every night you clear.
- **8 frog skins** unlock as you level up (Meadow, Reed, Buttercup, Poison Dart, Coral, Orchid, Ember, Moonsilver).
- **Lily Shop**: spend the bugs you have banked on 5 upgrades with 5 tiers each: Sticky Tongue (reach), Spring Legs (hop range), Quick Croak (charge speed), Webbed Toes (swim speed) and Rhythm Ribbit (combo window).
- Progress, upgrades and your high score are saved in localStorage.

## Controls
| Action | Keyboard | Mouse / touch |
|--------|----------|---------------|
| Aim | WASD / Arrow keys | Drag from your frog, or the on-screen joystick |
| Hop | Hold Space to charge, release to jump | Drag from your frog and release, or hold HOP |
| Tongue | J, K or Shift (snaps to nearby bugs automatically) | Tap a bug, or the TONGUE button |
| Pause | P / Esc | ⏸ button |
| Mute | M | ♪ button |

## Multiplayer
- Uses Supabase Realtime only (broadcast and presence on the channel `ribbit-ripple-room`). There are no database tables.
- When you start, you enter a frog name. Your name, score, status and skin are shared through presence, which also drives the online count and the live pond leaderboard.
- Your frog's position is broadcast about 8 times a second. Other frogs in the same pond appear as translucent frogs, with name tags in their skin colour and smooth interpolation.
- **Firefly swarm:** each time you reach a combo of 5, 10, 15 and so on, golden bonus fireflies spawn in every connected player's pond.
- If the connection fails, the game shows "Offline · playing solo" and stays fully playable on your own.

Built with Canvas 2D, Supabase Realtime and Web Audio synth sound effects and music. Everything is in one self-contained `index.html`.
