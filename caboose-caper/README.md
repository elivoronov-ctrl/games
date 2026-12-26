# Caboose Caper

Pip the masked possum sneaks car by car along the Golden Comet express to steal back Dusty Junction's savings and music box from the greedy Baron Bramblecoat.

**Play:** https://games.getsimpleinvoice.app/caboose-caper/

## Story
A side-view stealth platformer told in six chapters (two stages each) plus an epilogue. Illustrated cutscenes with typewriter dialogue (skippable) introduce each chapter, with Pip's crew: Mags the magpie lookout, Tex the armadillo and Mayor Hattie the hare.

1. **Boarding at Dusty Junction**: the tutorial. Lantern-carrying bulldog and weasel guards, curtains and barrels to hide in, luggage racks to perch on, and a first roof run.
2. **The Dining Car**: waiter guards, runaway serving carts to hop over, and tablecloths to duck under.
3. **Canyon Bridge**: roof runs across the Hollow Canyon trestle with wind, gaps between cars, low bridges, water towers, tunnels and engine smoke.
4. **The Mail Car**: stamping presses, conveyor belts and Sheriff Snuffles, a hound who can smell you nearby. Hide in the mail sacks.
5. **Night Run**: darkness and rain, lit only by lanterns. Thunder rumbles before each lightning flash, and the flash lets guards see twice as far.
6. **The Baron's Private Car**: velvet cars full of guards and the Vault Key. Then a boss chase: outrun the Baron riding his steam-powered Steam-Safe II (steam blasts, thrown coins, low chandeliers) and pull the coupling pin.
7. **Epilogue**: the uncoupled car rolls to a stop in the desert, and the music box comes home.

Each stage is a run of train cars. Collect loot bags, find the stage's ★ key item to unlock the exit door, and stay out of the guards' vision cones. Being seen fills the alarm meter. When it is full (or a guard collars you, or you fall off the train) you lose a life and go back to the last checkpoint (each new car). Bonuses for clearing a stage, keeping the alarm low (ghost bonus) and grabbing all the loot. Clearing a chapter gives an extra life.

## Controls
| Input | Action |
|---|---|
| ← → / A D | move |
| Space / W / ↑ | jump, hold on ladders to climb |
| S / ↓ | crouch (sneak, duck under bridges and tunnels), hide beside a hiding spot, drop through racks |
| E / Shift | hide / leave a hiding spot, pull the coupling pin |
| P / Esc · M | pause · mute |
| Touch | ◀ ▶, JUMP, HIDE (crouch/hide/interact), plus ⏸ and ♪ buttons |
| Cutscenes | tap, Space or Enter to advance; Skip button or Esc to skip |

Single player. Canvas 2D with procedural art and a Web Audio synth (banjo-style chiptune, train chug, whistle, alarm). High score and unlocked chapters are saved in localStorage, and chapters can be replayed from Chapter Select. Debug hook: `window.__caper` (`info()`, `goto(chapter, stage)`, `teleport(x)`, `cutscene(n)`, ...).
