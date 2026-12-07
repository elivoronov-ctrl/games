# Regolith Rally

A bouncy 3D Mars rover rally: drive a little six-wheeled rover over craters and ridges, scoop up glowing sample cores, and race back to the lander beacon before your battery dies.

**Play:** https://games.getsimpleinvoice.app/regolith-rally/

## The 10 sectors
1. **Landing Plain**: gentle dunes, 4 cores (tutorial)
2. **Crater Field**: cores sit in crater bowls; hit the rims fast for big air
3. **Dust Devils**: wandering vortices spin and shove the rover
4. **Canyon Rim**: deep chasms; find a land bridge or boost-jump the narrows
5. **Ice Cap**: polar CO2 ice with almost no grip
6. **Night Sol**: darkness, headlights only, extra power drain
7. **Lava Tubes**: magma channels and pits, plus vents that erupt on a cycle
8. **Meteor Shower**: red warning rings mark incoming impacts
9. **Olympus Slopes**: steep volcanic flank; thrusters help you climb
10. **Great Dust Storm**: near-zero visibility, gale winds, vortices and meteors

Your battery drains as you drive (faster when boosting). Park on a yellow **solar pad** to recharge. Falling into a chasm, touching magma, vent eruptions and meteor hits cost battery. If the battery runs flat you lose a rover (3 to start, +1 every 3 sectors). Score: 100 per core, plus battery and time bonuses at the lander. High score and unlocked sectors are saved.

## Controls
| Action | Keyboard | Mouse / Touch |
|---|---|---|
| Drive / reverse | W / S or Up / Down | Drag (joystick appears where you press) up / down |
| Steer | A / D or Left / Right | Drag left / right |
| Boost hop + thrusters | Space (tap to hop, hold to thrust) | BOOST button / right mouse button |
| Pause | P / Esc | Pause button |
| Mute | M | Note button |

The radar (top right) shows cores (cyan), the lander (white, green once all cores are aboard), solar pads (yellow), vortices, vents and meteor warnings. A floating arrow above the rover points at the nearest target.

## Notes
- Single player.
- Three.js (r160) with procedural heightfield terrain, Web Audio synth sound and music. One self-contained `index.html`.
- Works on iPhone/iPad Safari in portrait and landscape.
- Debug hook: `window.__rr` (`state`, `level`, `score`, `battery`, `pos`, `goto(n)`, `teleport(x,z)`, `collectAll()`, `finish()`, `setBattery(n)`, `cores()`).
