# Hillbomb

Race your home-built soapbox cart down the steepest streets in town: steer, brake, draft, jump ramps and guzzle lemonade boosts to win the Summer Soapbox Derby, with real players racing alongside you as ghost carts.

**Play:** https://games.getsimpleinvoice.app/hillbomb/

## The Derby
Gravity is your engine. Steep sections (marked with white chevrons) pull you faster, flats and dips slow you down. Each event is a race against the neighbourhood kids, and you have to reach a placement target. Beat the par time for bonus points. Miss the target and you lose one of your 3 spare wheels, then retry the hill.

1. **Maple Street Sprint**: a shady suburb street with cones, hay bales and your first ramps (top 3)
2. **Bakery Bends**: downtown bends, lawn sprinklers that shove you sideways, and dogs dashing across (top 3)
3. **Rainy Riverside**: wet tarmac, sliding puddles and trolley tracks (brake over them!) (top 2)
4. **Fairground Hairpins**: tight switchbacks lined with hay, more ramps and a garbage truck (top 2)
5. **Night Lantern Run**: festival lanterns and your headlamp are the only light; every hazard type (top 2)
6. **Big Hill Grand Final**: the steepest, longest hill, two garbage trucks, and the rival **"Bolt" Baxter** (1st only)

Then comes the **Endless Summer Season**: random hills with tougher kids, more trucks and bigger points, until you run out of spare wheels.

## Progression
- **Points** come from placement, par-time bonus, lemonade cups, big air off ramps, draft slingshots and Crowd Cheers.
- **XP and levels:** every level-up lets you bolt 1 of 3 random upgrades onto your cart (up to 3 stars each): Ball-Bearing Wheels, Sleek Nosecone (aero), Rubber Brake Pads, Rope Steering, Bigger Thermos (boost tank), Extra-Fizz Lemonade, Mattress Bumper, Mud Flaps, Draft Sail, Bedspring Shocks and Lucky Horseshoe.
- **9 cart paints** unlock by reaching levels or winning events: Fire Red, Sky Blue, Lime Fizz, Sunflower, Grape Soda, Tangerine, Midnight, Bubblegum and Champion Gold.
- High score, best level, events won and chosen paint are saved in your browser.

## Racecraft
- **Draft:** tuck right behind another cart (or the garbage truck) to cut drag. Fill the draft meter to get a slingshot burst.
- **Lemonade:** cups fill your boost tank. Hold boost on the straights.
- **Ramps:** launch over hazards and score big air.
- **Brake** into hairpins (and over trolley tracks), then boost out of them.

## Controls
| Action | Keyboard | Mouse | Touch |
|---|---|---|---|
| Steer | ← → or A / D | hold left button (steer toward pointer) | ◀ ▶ buttons |
| Brake | ↓ or S | hold right button | BRAKE |
| Boost | Space (or ↑ / W) | | BOOST |
| Pause | P / Esc | ⏸ | ⏸ |
| Mute | M | ♪ | ♪ |

Touch buttons are multi-touch, so you can steer and boost at the same time. Works in portrait and landscape on phones.

## Multiplayer
Online play uses Supabase Realtime (broadcast and presence only, no database). Enter a racer name and start: every other player on the same event shows up as a translucent **ghost cart** with a name tag, smoothly interpolated from ~8 Hz updates. The HUD shows the online count and a live scoreboard (name, score, status), and ghosts appear on the progress strip too. Every so often a **Crowd Cheer** erupts and is broadcast to everyone racing, giving all of them a boost. If the connection fails, the game says "offline/solo" and plays as a complete solo derby. The cheers still happen locally.

Single file: Canvas 2D, procedural graphics, Web Audio synth music and sound effects, no external assets.
