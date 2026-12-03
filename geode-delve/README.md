# Geode Delve

A lantern-carrying crystal miner smashes glowing geodes and fights cave critters on the way down ten caverns, while the lantern that lights the way is also the miner's life.

**Play:** https://games.getsimpleinvoice.app/geode-delve/

## How it plays
A three-quarter-view 3D dungeon crawl through procedurally generated cave rooms and tunnels. Swing your pickaxe to shatter crystal clusters for gems and score. Break enough of them to unseal the **descent shaft**, then follow the golden arrow and jump in. Your **lantern oil** is your health *and* your light radius. It burns down over time and every hit drains it, so grab **glowworm jars** to refill it.

## Caverns
| # | Cavern | Twist |
|---|--------|-------|
| 1 | Amethyst Grotto | Tutorial: move, swing, open the shaft |
| 2 | Glowworm Hollows | Glowworm-lit walls, more crawlers, plenty of jars |
| 3 | Flooded Tunnels | Deep water patches slow you down |
| 4 | Bat Roost | Bats circle, flash, then swoop. Dash through them |
| 5 | Magma Seams | Lava cracks burn your oil. Dash over them |
| 6 | Frost Veins | Slippery ice: momentum carries you |
| 7 | Spider Crystal Web | Sticky webs and leaping crystal spiders |
| 8 | Collapsing Shafts | Falling rocks with shadow warnings, plus a collapse timer |
| 9 | Echo Dark | A tiny light radius. PING to echo-locate |
| 10 | Heart Geode | Boss: the Crystal Golem (slams, then shard volleys and summons, then charges in its enraged phase) |

Each cavern has its own palette, fog, crystal colour and ambient drone. Difficulty, map size and oil burn all rise as you go deeper. Your high score and deepest cavern are saved, so you can continue from the deepest cavern you reached.

## Controls
| Action | Keyboard / mouse | Touch |
|--------|------------------|-------|
| Move | WASD / arrow keys | Left joystick |
| Swing pickaxe | Space / J / left-click (aims at cursor) | ⛏ button (hold to keep swinging) |
| Dash (brief invulnerability) | Shift / right-click | DASH button |
| Echo ping (cavern 9) | E / K | PING button |
| Pause | P / Esc | ⏸ button |
| Mute | M | ♪ button |

## Notes
- Single player.
- One self-contained `index.html` using Three.js (pinned CDN) and Web Audio synth sound effects and music. All art is procedural.
- Works on desktop and on iPhone/iPad Safari in portrait and landscape.
- Debug hook: `window.__gd` (`state`, `level`, `score`, `player`, `goto(n)`, `teleport(x,z)`, `godmode()`).
