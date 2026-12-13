# Papercrest

Ride a folded-paper origami dragon over a papercraft kingdom and blast back the ink-blot swarm in ten on-rails 3D flight levels, ending with the Ink Leviathan.

**Play:** https://games.getsimpleinvoice.app/papercrest/

## Story
The Ink Leviathan has spilled out of the Inkwell Throne. Its ink blots stain the folded hills and its scissor-drones cut the lantern towns to ribbons. You fold your wings, breathe paper stars and fly the long road to the Throne.

## Levels (10, rising difficulty)
1. **Crane Meadows**: folded green hills and paper cranes. The first blot lines. Captain: Blot King
2. **Lantern Town**: night flight over pagodas and glowing lanterns. Scissor-drones show up
3. **Rice-Paper River**: blots rise out of the river and ink-bottle spitters start shooting. Captain: Scissor Queen
4. **Fan Canyon**: folding-fan screens wall the canyon, so you fly through the open gold-framed gaps
5. **Ink Marsh**: thick ink fog, and ink geysers erupt from dark pools
6. **Scissor Works**: giant spinning shears guard the factory
7. **Kite Storm**: gale gusts (with a warning arrow first) shove you sideways
8. **Pinwheel Peaks**: huge rotating pinwheels between snowy folded peaks. Shredder tanks. Captain: Shredder Golem
9. **Shredder Fortress**: rolling shredder bars; pick the lane without rollers
10. **Inkwell Throne**: the Ink Leviathan, a three-phase serpent boss. It spits ink fans, then lunges (barrel roll!) and summons drones, then throws ink rings and ink rain

Every level ends with a captain fight (except 10, which ends with the boss) and a results card: kills, accuracy, folds lost, plus clear, accuracy and flawless bonuses.

**Systems:** combo multiplier (up to x8, reset when you are hit or after a pause in kills), 5 health folds (+2 back between levels), and pickups: ★ triple stars, ◆ paper shield, ♥ mend a fold. Passing a hazard gate gives +100. Your high score and unlocked levels are saved locally.

## Controls
| Action | Keyboard / mouse | Touch |
|---|---|---|
| Fly | WASD / arrows, or move the mouse | Drag anywhere (relative) |
| Breathe stars | Space / J / hold left click | Finger down while dragging, or FIRE |
| Barrel roll (dodges ink and bodies, not walls or blades) | Shift / K / right click | ROLL |
| Pause | P / Esc | ⏸ |
| Mute | M | ♪ |

## Notes
Single player. Built with Three.js (pinned CDN). Flat-shaded low-poly papercraft with crease lines, fog, an instanced confetti particle system and no shadow maps. Sound is a Web Audio synth with a pentatonic music sequencer for each level. Works in portrait and landscape on iPhone/iPad Safari. Debug hook: `window.__pc` (state, level, score, hp, enemies, phase, goto(n), toBoss(), god()).
