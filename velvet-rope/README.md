# Velvet Rope

A 3D stealth heist: you're a masked cat burglar slinking through ten museum galleries at night, stealing every glowing artifact without the guards, cameras or lasers catching you.

**Play:** https://games.getsimpleinvoice.app/velvet-rope/

## The 10 galleries
1. **The Grand Lobby**: one patrolling guard, potted plants to hide in (tutorial)
2. **Sculpture Hall**: statues block sight lines, plus a rotating guard
3. **The Egyptian Wing**: sarcophagi, sweeping security cameras
4. **The Laser Vault**: laser grids that pulse in waves
5. **The Dinosaur Atrium**: two guards circling a giant skeleton
6. **The Gem Room**: pressure plates (sneak across them or the alarm sounds)
7. **The Clock Tower Gallery**: clockwork doors on a timer
8. **The Blackout Wing**: power cut, only your torch and the guards' flashlights
9. **Rooftop Skylights**: glass that cracks under running paws, plus searchlights
10. **The Grand Diamond**: everything at once; taking the diamond starts a 45-second lockdown escape

The alarm meter fills while any guard or camera can see you. Fill it and you're caught (3 lives; a bonus life every 3 galleries). Score comes from artifacts, time, a Ghost bonus for never being seen, and unused coins. Your high score and unlocked galleries are saved.

## Controls
| Action | Keyboard | Mouse / Touch |
|---|---|---|
| Move | WASD / Arrow keys | Hold left mouse button toward a direction / drag anywhere on the left of the screen |
| Sneak (slow and silent) | Hold Shift | SNEAK button (toggle) |
| Throw a coin (distracts guards) | Space / E | COIN button |
| Pause | P / Esc | ⏸ |
| Mute | M | ♪ |

## Notes
- Single player.
- Three.js (r160), procedural graphics, Web Audio synth sounds and music. One self-contained `index.html`.
- Works on iPhone/iPad Safari in portrait and landscape.
- Debug hook: `window.__vr` (`goto(n)`, `teleport(x,z)`, `ghost()`, `collectAll()`, `finish()`, `state`, `loot`, `suspicion`).
