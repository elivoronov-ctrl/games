# Fleece Rail

A sky-shepherd on a grind-board races across rainbow rails strung between floating pastures, shearing cloud-sheep for wool and chasing down the Wool Wolf.

**Play:** https://games.getsimpleinvoice.app/fleece-rail/

3D (Three.js + Web Audio), single player. Everything is procedural: no image or audio files.

## How to play
- Ride across 3 parallel rainbow rails. Hop between them, jump, and duck.
- Touch a fluffy cloud-sheep to shear it for wool. Gold sheep give 3 wool, and shearing in a row builds a combo of up to x5.
- Reach each level's wool quota before the finish arch. You get 3 hearts per level.
- Stars depend on how much of the level's wool you collect. The grade runs C/B/A, with S for a hitless 3-star run.

## Levels
1. **Dawn Meadow**: gentle sunrise rails with picket fences.
2. **Windmill Isles**: floating windmills sweep their sails across the rails.
3. **Thunder Flock**: lightning-charged black sheep and lightning strikes, in the rain.
4. **Rainbow Loops**: big rolling rail swells, hanging logs, and bonus rings to jump through.
5. **Hailstorm Hollow**: hailstones drop where their shadows grow and leave icy lumps on the rails.
6. **Night Pasture**: lantern-lit rails under the stars, with broken sections.
7. **Crow Gusts**: crows swoop across the lanes, and gusts shove you onto another rail.
8. **Broken Rails**: frequent gaps, sometimes across all three rails.
9. **Aurora Heights**: every hazard at once, faster, under the aurora.
10. **The Wool Wolf**: chase the fleece thief. It drops burr balls behind it, and each sheep you shear closes the distance.

## Controls
| Action | Keyboard | Touch / mouse |
|---|---|---|
| Hop to left/right rail | ← → / A D | ◀ ▶ buttons or swipe |
| Jump (fences, gaps, high sheep, rings) | ↑ / W / Space | JUMP button, swipe up, or tap |
| Duck (logs, crows); dive while in the air | ↓ / S (hold) | DUCK button or swipe down |
| Pause | P / Esc | ⏸ |
| Mute | M | ♪ |

The high score and level progress (unlocks and stars) are saved in localStorage. Debug hook: `window.__fleece` (`state`, `level`, `score`, `wool`, `goto(n)`, `god`).
