# Glassbreath

A seaside glass-blowing rhythm story: blow, turn, heat and shape molten glass on the beat to keep your ailing master's furnace alive until the Winter Lantern Festival.

**Play:** https://games.getsimpleinvoice.app/glassbreath/

## Story: 6 chapters + epilogue
Mira, a young apprentice in the harbor town of Saltglass, must take over her master Oren's furnace-studio and finish six commissions before Festival night, or the workshop is lost. Every chapter has its own live-generated Web Audio song and tempo, plus a new vessel that grows, glows and takes shape with every hit.

1. **The Cold Furnace**: Widow Hask's fruit bowl. Slow (84 BPM), simple taps.
2. **Marbles for the Market**: two hundred marbles for Tove the harbormistress. Fast (132 BPM), short 8th and 16th-note runs.
3. **The Lighthouse Lens**: a new lens for Bram the keeper. Long HOLD notes (long breaths).
4. **Storm-Night Bottles**: bottles for the fishing fleet. The tempo changes mid-song (104, 138, 92, 152 BPM) and wind gusts make the lanes flicker and sway.
5. **The Glass Bell**: a bell for Ilse's silent tower. Syncopated rhythms and DOUBLE notes.
6. **The Festival Chandelier**: a two-minute boss song that combines everything: tempo changes, gusts, holds, doubles and dense runs.
7. **Epilogue: The Winter Lantern Festival**: the whole town gathers under your chandelier.

Cutscenes are drawn procedurally (workshop, harbor, lighthouse, storm, bell tower, festival) with typed dialogue, and you can skip them.

## Scoring
- **Perfect** (within about 55 ms) = 300 points, **Good** = 120 points, multiplied by the combo multiplier (x1 to x4, going up every 10 combo).
- A completed hold note gives a bonus. Releasing it early breaks it.
- Misses crack and sag the glass and drain the **heat** gauge. Hits warm it back up. If the heat reaches zero, the glass shatters (game over, retry the chapter).
- Each chapter gets a rank (S/A/B/C/D) from its accuracy. The best total story score and the best rank for each chapter are saved in localStorage.

## Controls
| Action | Keyboard | Mouse / touch |
|---|---|---|
| Lane 1: BLOW | D or Left arrow | Tap or hold the first lane |
| Lane 2: TURN | F or Down arrow | Tap or hold the second lane |
| Lane 3: HEAT | J or Up arrow | Tap or hold the third lane |
| Lane 4: SHAPE | K or Right arrow | Tap or hold the fourth lane |
| Hold notes | Keep the key held | Keep your finger down (multi-touch works) |
| Advance dialogue | Space / Enter | Tap the screen |
| Skip cutscene | S / Esc | Skip button |
| Pause | P / Esc | ⏸ button |
| Mute | M | ♪ button |

## Notes
- Single player. One self-contained HTML file: Canvas 2D graphics and a Web Audio synth (drums, bass, pads, glass bells and hold voices all sequenced live on the audio clock).
- Works on phones in portrait and landscape, with safe-area insets and large tap lanes.
- Debug hook: `window.__glass` (`goto(n)`, `cutscene(n)`, `autoplay()`, `seek(t)`, `fill()`, `miss(k)`, `finish()`, `win()`, plus state getters).
