# Capfloat

Pip, a tiny forest-sprite postal courier, glides through a rain-soaked woodland under a mushroom-cap umbrella to deliver the forest's letters and win back a mailbag stolen by a crow.

**Play:** https://games.getsimpleinvoice.app/capfloat/

Capfloat is a side-scrolling story platformer. Pip runs and jumps like any courier, but if you hold jump in the air, the red mushroom cap opens and Pip drifts down slowly. Glide into steam vents and warm stones to ride their updrafts up cliffs. Bounce off purple caps. Bop slugs, raindrop sprites and crows from above. Each chapter scatters letters along the path, and you need enough of them to post at the red mailbox at the end. Spores are points. Lantern mushrooms are checkpoints. You have 3 hearts per try and 3 tries.

## Story and chapters

Illustrated cutscenes with typewriter dialogue play between chapters. The cast is Pip, Bramble the toad postmaster, and Corvin the Crow Thief.

1. **Dewdrop Hollow** is the tutorial. It covers gliding, thorns, slugs and your first steam vents.
2. **Fernway Bridges** has rope bridges with rotten planks that crumble, leaf rafts, drippy caves and a light breeze.
3. **Toadstool Canopy** has giant toadstools, steam-vent and warm-stone updrafts, and bouncy purple caps.
4. **Flooded Roots** has a rising tide. When the TIDE warning sounds, climb onto the high roots before the surge.
5. **Thundercloud Ridge** has lightning that strikes where the ground glows, plus wind gusts that hit hardest when your cap is open. Crows dive at you.
6. **The Old Oak** is a climb up the great oak that ends in a boss fight with **Corvin the Crow Thief**. He has 6 hits. Dodge his feather volleys, and bop his head when he crashes to the ground after a dive.
7. **Epilogue: the Lantern Post at dawn.** Every letter gets delivered, and even Corvin gets one of his own.

Each chapter takes several screens' worth of scrolling (about 190–250 tiles). Clearing a chapter gives a courier bonus for your remaining hearts and the letters you collected.

## Controls

| Action | Keyboard | Touch |
|---|---|---|
| Move | ← → / A D | ◀ ▶ buttons |
| Jump | Space / W / ↑ | ⤒ button |
| Glide (open the cap) | hold jump in the air | hold ⤒ in the air |
| Pause | P / Esc | ⏸ |
| Mute | M | ♪ |
| Cutscenes | Space / Enter to advance, Esc to skip | tap, Next, Skip |

## Notes

- Single player only.
- Canvas 2D with procedural graphics: parallax forest layers, rain, splashes, steam and screen shake. Music and sound effects are a Web Audio synth, and the game uses no external assets.
- Works on desktop and on iPhone/iPad, in portrait and landscape. The high score is saved locally.
- Debug hook: `window.__cf` provides `state()`, `goto(n)` (1–6 jumps to a chapter, 7 plays the epilogue), `teleport(x, y)`, `toEnd()`, `letters(n)`, `god()`, `hitBoss(n)` and `map(x0, x1)`.
