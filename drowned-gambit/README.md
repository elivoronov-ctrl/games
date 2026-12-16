# Drowned Gambit

Sir Brinewick, the ghostly knight-piece of a drowned queen's chessboard, hops in L-shaped knight moves through a sunken castle to recover the scattered gems of her crown, while crab-rooks, eel-bishops and pufferfish-pawns guard every square.

**Play:** https://games.getsimpleinvoice.app/drowned-gambit/

Drowned Gambit is a turn-based grid puzzle told as a story. You can only move like a chess knight: two squares one way, then one square to the side. Collect every crown gem on the board, then reach the glowing stair. After each hop, every guard moves in a fixed, predictable way. Crab-rooks scuttle along their track and strike their whole row and column. Eel-bishops glide and strike along diagonals. Pufferfish step toward you and sting the four squares beside them. If you end a turn on a square a guard strikes, you are caught: you lose a life and the board rewinds one hop. Land on a guard to capture it for points, unless another guard protects that square. Hover over a target, or select it with the keyboard, to preview where the guards will move and which squares turn red. Each puzzle has a par, the fewest hops that solve it, and you earn 1 to 3 stars based on how close you get to it. You have 5 lives, and clearing a chapter gives one back.

## Story and chapters

Illustrated cutscenes with typewriter dialogue open each chapter. The cast is Sir Brinewick, Queen Maristel and the Leviathan King. There are 17 hand-designed puzzles, and a breadth-first solver confirmed that every one can be solved and checked its par.

1. **The Flooded Courtyard** is the tutorial. You learn knight hops, gems and the stair, then meet pufferfish and a crab sentry (3 puzzles).
2. **The Kelp Library** adds currents. Land on an arrow tile and the current pushes you one more square. Eel-bishops appear here (3 puzzles).
3. **The Cracked Ballroom** adds cracked tiles that collapse into the abyss after you hop off them (3 puzzles).
4. **The Barnacle Armoury** adds keys and portcullis gates. Each key raises one gate (3 puzzles).
5. **The Tide Vaults** adds a rising tide that sets a hop limit, and dark vaults that you can only see near lanterns or your own glow (3 puzzles).
6. **The Throne of the Leviathan King** starts with the Royal Guard. Then comes the boss: the King flees one king-step every second turn and summons pufferfish every third. Corner him and land on him while no guard protects his square (2 puzzles).
7. **Epilogue: The Crown Restored.** The crown is whole again, and Castle Coralmere rises into the morning sun.

## Controls

| Action | Keyboard | Mouse / Touch |
|---|---|---|
| Hop | Arrows / WASD pick a target, then Enter / Space; or press 1-8 | Click or tap a glowing square |
| Preview danger | Select a target with the arrow keys | Hover with the mouse. On touch, a risky hop needs a second tap |
| Undo | U / Z | ↶ Undo button |
| Restart puzzle | R | ⟲ Restart button |
| Pause | P / Esc | ⏸ |
| Mute | M | ♪ |
| Cutscenes | Space / Enter to advance, Esc to skip | Tap, Next, Skip |

## Notes

- Single player only.
- Canvas 2D with procedural graphics: caustic light on the flagstones, god rays, drifting bubbles, swaying kelp, a translucent ghost knight with trailing wisps, hop arcs with splashes, screen shake and gem sparkles. Music and sound effects are a Web Audio synth, and the game uses no external assets.
- Works on desktop and on iPhone/iPad, in portrait and landscape. The high score, unlocked chapters and best stars are saved locally. You can replay any unlocked chapter from Chapters.
- Debug hook: `window.__gambit` provides `state`, `chapter`, `puzzle`, `score`, `moves`, `lives`, `knight`, `enemies`, `goto(chapter, puzzle)`, `cutscene(n)` (7 is the epilogue), `legal()`, `move(x, y)`, `hover(x, y)`, `tapCell(x, y)` and `solve()`, which plays the optimal solution from the current position.
