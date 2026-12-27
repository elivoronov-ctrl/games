# Bamboo Ascent

Momo the red-panda novice swings up a mountain temple hidden in a giant bamboo forest on a prayer-bead grappling rope, to ring the Dawn Bell that Old Gusto the storm-tengu has silenced.

**Play:** https://games.getsimpleinvoice.app/bamboo-ascent/

## Story
A vertical grapple-swing climber told in six chapters (two stages each) plus an epilogue. Illustrated cutscenes with typewriter dialogue (skippable) open each chapter. The cast: Momo, wise old Grandmother Ume the tortoise abbess, Captain Pocket the macaque and Old Gusto, a crow-masked wind spirit.

1. **The Mossy Gate**: the tutorial. Brass rings to grapple, mossy stone ledges, bamboo stalks to cling to and leap off.
2. **The Lantern Groves**: paper-lantern hooks burn out and pop if you hang on too long, then relight a few seconds later.
3. **The Waterfall Terraces**: waterfalls push you down, wet ledges are slippery, and Gusto's mist starts rising from below.
4. **The Monkey Rooftops**: thieving macaques leap at you and knock you off your rope. Bonk them from above to win back the 3 stolen prayer scrolls in each stage.
5. **The Thunder Pagoda**: lightning flickers in a column for a moment before it strikes, and pulsing gust zones shove you sideways.
6. **The Storm Crown**: Stormstair mixes every hazard while Gusto throws wind blades from above. Then the boss: swing hard into Gusto's 3 storm drums while dodging his blades (and, after the second drum, his gusts).
7. **Epilogue**: the storm breaks and the Dawn Bell rings at sunrise.

Each stage is a tall climb to a red torii gate. Collect golden leaves (big leaves are worth more) and light stone lanterns, which are checkpoints. You have 3 hearts per life and 3 lives. Lose all your hearts (or get swallowed by the mist, or fall far below your checkpoint) and you go back to the last lantern. Clearing a stage gives bonuses for time, hearts left, collecting every leaf and recovering every scroll. Clearing a chapter gives an extra life.

## Controls
| Input | Action |
|---|---|
| Mouse click / hold | grapple the ring or lantern nearest the cursor, release to let go |
| K or J (hold) | grapple the best ring above you (auto-aim), release to let go. Press again while hanging to switch hooks |
| W / ↑ | climb up the rope (jump when not on a rope) |
| S / ↓ | let out rope, drop through a ledge |
| A D / ← → | walk, swing and pump on the rope, cling to bamboo walls in mid-air |
| Space | jump, wall-leap, or jump off the rope with a fling |
| P / Esc · M | pause · mute |
| Touch | tap a ring (or tap in its direction) to grapple, lift your finger to let go. ◀ ▶ swing/walk, ▲ climb rope, JUMP, plus ⏸ and ♪ buttons |
| Cutscenes | tap, Space or Enter to advance. Skip button or Esc to skip |

Single player. Canvas 2D with procedural art (parallax misty bamboo layers, particles, screen shake) and a Web Audio synth (pentatonic koto-style music, bells, gongs, thunder). Works in portrait and landscape: the camera zoom adapts so the climbing column fits. High score and unlocked chapters are saved in localStorage, and chapters can be replayed from Chapter Select. Debug hook: `window.__ba` (`state`, `chapter`, `stage`, `score`, `lives`, `goto(stageIndex | "c3" | {chapter, stage})`, `gotoChapter(n)`, `teleport(x, y)`, `skipCutscene()`, `cutscene(n)`, `info()`, `reach()`, `bot(on)`, `speed(k)`).
