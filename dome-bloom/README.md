# Dome Bloom

Fly a tiny pollinator drone through ten Mars greenhouse domes, pollinating glowing blooms before the battery runs dry.

**Play:** https://games.getsimpleinvoice.app/dome-bloom/

## How it plays
A 3D flight and collection game with a third-person chase camera. Fly **through** glowing flowers to pollinate them, and chain them quickly (within 3 seconds) for combo multipliers of up to x5. The drone's **battery** drains all the time, and faster when you boost. Each bloom gives back a little charge, and hovering over a **cyan charging pad** refills it. Pollinate enough blooms to open the **vent hatch**, then follow the gold guide arrow through it to reach the next dome. If the battery runs out, a spare drone launches from the start pad. Lose all your spares and the game is over.

Each dome awards up to 3 stars: one for clearing it, one for pollinating every bloom, and one for finishing under par time without losing a drone. A 3-star clear earns a spare drone. A radar in the corner shows blooms, pads, the hatch and hazards.

## Domes
| # | Dome | Twist |
|---|------|-------|
| 1 | Seedling Dome | Tutorial: a few blooms and two charging pads |
| 2 | Tomato Trellis | Weave through vine trellis rows (bumps cost battery) |
| 3 | Sprinkler Hall | Rotating water jets shove you and short out the battery |
| 4 | Hydroponic Towers | Tall grow towers. Blooms climb them and pads sit on the tops |
| 5 | Dust Leak | A cracked panel. Thick haze and timed Martian dust gusts |
| 6 | Night Cycle | Darkness. The flowers glow and your headlight shows the way |
| 7 | Harvester Bay | Sweeping, bobbing robotic arms |
| 8 | Solar Flare | Flare alarms. Get under a shade panel before the flare fries your battery |
| 9 | Pest Swarm | Aphid-bot swarms drain the battery. Boost into them to pop them |
| 10 | Great Atrium | Every hazard at once, plus the rogue Mower-bot finale with targeted ground strikes |

Dome size, bloom quota and battery drain all rise from dome to dome. Your high score, stars and unlocked domes are saved locally, and you can start from any dome you have unlocked.

## Controls
| Action | Keyboard / mouse | Touch |
|--------|------------------|-------|
| Fly forward / back, turn | W/S, A/D or arrow keys (or drag the mouse) | Left joystick |
| Rise / descend | Space or E / Shift, Q or C | ▲ / ▼ buttons |
| Boost (pops pest-bots) | F or X | BOOST button |
| Pause | P / Esc | ⏸ button |
| Mute | M | ♪ button |

## Notes
- Single player.
- One self-contained `index.html` using Three.js (pinned CDN) and Web Audio synth sound effects and music. All art is procedural.
- Works on desktop and on iPhone/iPad in portrait and landscape.
- Debug hook: `window.__dome` (`state`, `level`, `battery`, `score`, `pos`, `goto(n)`, `teleport(x,y,z)`, `pollinateAll()`, `toFlower()`, `toHatch()`, `god()`).
