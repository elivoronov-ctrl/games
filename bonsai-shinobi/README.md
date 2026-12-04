# Bonsai Shinobi

A thumb-sized ninja guards an old gardener's tea-tray bonsai garden and chases the beetle bandits who stole the Seed of the First Pine.

**Play:** https://games.getsimpleinvoice.app/bonsai-shinobi/

## Story
Grandfather Ume has tended his miniature garden for sixty springs. One moonless night the Husk Gang, a band of beetle bandits in lacquered shells, pries the glowing Seed of the First Pine from beneath the old white pine. Tsubomi, a ninja no taller than a thumb, follows their trail across the garden. Each chapter opens with an illustrated cutscene (tap / Space to advance, Skip to jump ahead), and an epilogue closes the story.

## Chapters
1. **Moss Stones** (tutorial): pebble hops, first beetles, a bark cliff for learning the wall-jump, a dash gap and a thorn pit.
2. **Koi Basin**: lily pads that sink under you, leaping koi, stepping-stone pillars and an arched bridge with koi jumping through it.
3. **Maple Canopy**: no ground below. Red leaves fall a moment after you land on them, gusts of wind push you (with an on-screen warning before each one), and tall trunks to climb.
4. **Wind-Chime Pavilion**: giant swinging chimes, bell plates that ring on a beat, armoured beetles that deflect shuriken from the front, and a pagoda chimney climb.
5. **Monsoon Night**: darkness with a small light around you, lightning that lights up the whole level, slippery bark and ground, and deep puddles.
6. **The Gardener's Shed**: snipping shears, rolling flower pots, a broom-handle climb, a nail field and a **Beetle Warlord** boss fight. The Warlord charges into walls and gets stunned, leaps to send out shockwaves, throws horns, and calls in help at half health.
7. **Epilogue**: planting the seed.

Collect dewdrops for score, light stone lanterns as checkpoints and keep your 3 hearts. Each chapter ends with a rank (S/A/B/C) based on dewdrops collected, hits taken and time, plus score bonuses. Your best score, best rank per chapter and unlocked chapters are saved in the browser, and the title screen has a chapter select.

## Controls
| Action | Keyboard | Touch |
|---|---|---|
| Run | ← → / A D | ◀ ▶ pad |
| Jump (hold to go higher) / wall-jump on bark | Space / W / ↑ | JUMP |
| Drop through thin ledges | ↓ + Jump | n/a |
| Dash (also in mid-air; smashes beetles) | Shift / K | DASH |
| Throw pine-needle shuriken | J / X | THROW |
| Advance cutscene | Space / Enter / click | tap (Skip button) |
| Pause | P / Esc | ⏸ |
| Mute | M | ♪ |

You can also stomp beetles and pots by landing on them.

## Notes
- Single player only.
- One self-contained `index.html`: Canvas 2D procedural graphics, Web Audio synth sound effects and a plucked pentatonic music loop for each chapter. It uses no external assets.
- Works on desktop and on iPhone/iPad in portrait and landscape. Touch controls use multi-touch Pointer Events.
- Debug hook: `window.__bonsai` (`state`, `chapter`, `x`, `y`, `hearts`, `score`, `info()`, `goto(n[, withCutscene])` where 7 is the epilogue, `teleport(x, y)` in tiles, `skipCutscene()`, `god()`).
