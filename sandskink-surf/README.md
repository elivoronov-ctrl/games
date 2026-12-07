# Sandskink Surf

Desert skinks sand-surf giant sunset dunes on leaf-boards. Dig into the downslopes, launch off the crests, flip through the dusk sky and reach the oasis before the sun goes down, while other players surf beside you as ghost lizards.

**Play:** https://games.getsimpleinvoice.app/sandskink-surf/

## Progression: 6 dune regions
Each region is a race to its oasis (a distance quota) before the sun sets. Earn XP from distance, tricks, dew and beetles. Every oasis gives you 1 upgrade pick, plus 1 more for each level gained (pick 1 of 3 cards each time).

1. **Amber Dunes** (2200 m): gentle hills to learn the rhythm of hold and release.
2. **Cactus Flats** (2600 m): cacti in every valley. Fly over them or bonk. Tumbleweeds arrive late.
3. **Wind Ridges** (3000 m): sharp ridges, rolling tumbleweeds and tail or head winds that push you in the air.
4. **Quicksand Basin** (3200 m): dark sinking sand in the valleys drags you to a crawl. Jump it.
5. **Hawk Canyon** (3500 m): hawks dive at where you are heading (a red "!" warns you). Change speed to dodge.
6. **Great Star Dune** (4000 m): the finale. A sandstorm rises, with the biggest dunes and every hazard at once.

**Scoring:** distance, dew-drops (also your currency), beetles (+150 and +3 s of sunlight), flips (Sun Flip, Double Dune, Triple Skink…) multiplied by a combo for clean landings in a row, Big Air and Perfect landings (speed burst). A bad landing is a wipeout, and a head-first landing or a hazard hit costs a heart.

**Upgrades** (stackable): Grippy Leaf, Tail Rudder, Belly Slide, Sun Burst, Dew Magnet, Thick Scales, Long Dusk, Flip Fever, Spiny Shield. You can spend 25 dew to reroll the cards.
**Skin colours:** Sand and Jade are free. Buy Ember, Azure, Rose, Dusk, Gold and Moonlight with dew. Your progress (continue from the next region), dew, skins and high score are saved in your browser.

## Controls
| Action | Keyboard / mouse | Touch |
|---|---|---|
| Press into the sand (speed on downslopes) / dive | Hold Space, ↓ or S, or hold the mouse button | Hold anywhere, or hold the HOLD button |
| Launch | Release at a crest | Release |
| Spin (flips) | ← → or A D, or drag sideways while holding | Drag sideways, or the ⟲ ⟳ buttons |
| Pick upgrade | Click a card or press 1 / 2 / 3 | Tap a card |
| Pause / Mute | P or Esc / M | ⏸ / ♪ buttons |

## Single player and multiplayer
- Fully playable solo. If the connection fails, the panel says "offline · playing solo".
- **Online** (Supabase Realtime broadcast + presence, no database): enter a name and other surfers appear as translucent ghost lizards with name tags at their own distance on your dunes. When they are off-screen, an edge marker shows how far ahead or behind they are. A presence leaderboard shows who is online with their best scores and regions.
- **Dew shower:** when anyone lands a triple flip (or a perfect double), dew-drops rain from the sky for everyone online.

Single HTML file · Canvas 2D · Web Audio synth · Supabase Realtime. Debug hook: `window.__ss` (state, run, goto(n), teleport(m), finish(), connected, online, remotes()).
