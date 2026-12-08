# Tickmoon

The Moon is secretly a giant clockwork, and it is winding down. Fly Pip, a tiny wind-up brass moth-ornithopter, through ten chambers of the hollow clockwork Moon and restart its heart.

**Play:** https://games.getsimpleinvoice.app/tickmoon/

3D (Three.js), single player, flight / ring-runner. Everything is procedural: geometry, textures, particles, and Web Audio synth ticks, chimes and bells.

## How it plays

Pip flies forward on its own through each chamber. You steer up, down, left and right to:
- fly through glowing **wind-key rings**. They rewind your mainspring, which runs down over time and is both your fuel and your health.
- collect **golden cogs** for score. The cog trails usually lead to the safe openings.
- dodge the machinery. Each hit costs wind, shakes the camera and throws sparks.
- reach the **escapement gate** at the end of the chamber.

Boosting is faster but burns extra wind. When the spring runs out, Pip winds down and you retry the chamber.

Each chamber awards 1 to 3 stars: 1 for clearing it, 2 for 60% of its cogs, and 3 for 85% of its cogs with no more than one hit. Leftover wind, stars and a flawless (no-hit) run add bonus points. Your best score, best stars per chamber and unlocked chambers are saved in localStorage.

## The 10 chambers

| # | Chamber | What's new |
|---|---------|------------|
| 1 | Silver Crater Hatch | Tutorial: plates with big holes, static pillars, tips on screen |
| 2 | Gear Gallery | Rotating gears grinding out of the walls, spinning bars |
| 3 | Pendulum Hall | Swinging pendulum bobs, often in staggered pairs |
| 4 | Piston Forest | Rows of pumping pistons from the floor, ceiling and walls, plus crushers |
| 5 | Spark Foundry | Electric arcs that switch on and off; the pylons flicker just before they fire |
| 6 | Dust Tides | Thick moondust fog and a tide that pushes you sideways |
| 7 | Lantern Dark | Almost no light: only Pip's headlamp and the hazards' warning lights |
| 8 | Chime Tower | A round shaft: swinging bells send out shockwaves, and gravity tugs you down |
| 9 | Mainspring Coil | The fastest chamber: a spiral spring tunnel with rotating windows and gears |
| 10 | The Heart Escapement | Escapement shutters that snap shut in rhythm, mixed with every earlier hazard. Clearing it restarts the Moon |

The chambers get steadily harder: faster flight, denser hazards, faster moving parts, smaller openings and a quicker wind drain. A full run takes about 10 to 11 minutes of flying, plus any retries.

## Controls

| Action | Keyboard | Mouse / touch |
|--------|----------|---------------|
| Steer | WASD / arrow keys | Drag anywhere (virtual joystick) |
| Boost | Shift or Space | BOOST button (hold) |
| Pause | P or Esc | ⏸ button |
| Mute | M | ♪ button |
| Continue on menus | Enter / Space | Tap the button |

## Notes

- Single player only.
- Works on iPhone and iPad in portrait or landscape, with safe-area aware HUD, on-screen joystick and boost button, and no zoom or scroll.
- Debug hook for testing: `window.__tick` (`info()`, `goto(n)`, `tp(fraction)`, `move(x,y)`, `god()`, `fill()`, `finish()`, `kill()`).
