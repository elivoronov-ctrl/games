# Brothfall

A neon-city noodle courier skydives from a hovering ramen airship through a cyberpunk megacity's skyscraper canyons, threading glowing rings and dodging drones, then pops a paper-umbrella chute to land a steaming bowl on a tiny rooftop drop-pad.

**Play:** https://games.getsimpleinvoice.app/brothfall/

## How it works

Each level is one delivery. You leap off the ramen airship and freefall down a skyscraper canyon, seen from above and behind the courier. Fly through neon rings and grab floating ingredients to score points and keep the broth hot. The order's temperature drops every second. Open the paper-umbrella chute in the green altitude zone, then steer onto the glowing drop-pad. The closer you land to the centre, the bigger the bonus.

You lose a bowl if you hit the ground without a chute, land too fast, miss the pad or let the broth go cold. You start with 3 bowls, and a bullseye landing earns a spare one.

## Levels

| # | District | New threat |
|---|----------|-----------|
| 1 | Lantern Alley | Tutorial: neon signs and paper-lantern strings |
| 2 | Billboard Canyon | Giant billboards sliding across the canyon |
| 3 | Rain District | Rain and shifting wind drift |
| 4 | Drone Hive | Patrol drones on circuits and sweeps |
| 5 | Monorail Crossing | Trains crossing on blinking horizontal tracks |
| 6 | Steam Vents | Updrafts that slow and shove you (but warm the broth) |
| 7 | Fog Market | Thick fog that hides the hazards until late |
| 8 | Laser Spires | Spinning and sweeping laser fences |
| 9 | Lightning Storm | Lightning strikes that flash a warning column first |
| 10 | Typhoon Tower | Everything mixed, and the pad sits on a moving hover-platform |

Each level drops from higher up than the last, falls faster and has more hazards.

## Controls

| Action | Keyboard | Mouse | Touch |
|--------|----------|-------|-------|
| Steer | WASD / arrow keys | Hold left button; the courier steers toward the cursor | Joystick (drag on the left side) |
| Dive (faster, more points) | Hold Shift | – | Hold DIVE |
| Open chute | Space | Right-click | CHUTE |
| Pause | P / Esc | ⏸ button | ⏸ button |
| Mute | M | ♪ button | ♪ button |

## Notes

- Single player.
- Your high score and unlocked levels are saved in localStorage.
- Built with Three.js 0.160.0. All graphics are procedural: neon window shader, instanced buildings, particles. All sound is a Web Audio synth.
- Works on iPhone/iPad Safari in portrait and landscape.
