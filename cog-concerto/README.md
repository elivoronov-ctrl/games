# Cog Concerto

Turn scrambled sound-pipes so a tiny repair robot can wake a silent robot orchestra, one instrument (and one layer of music) at a time.

**Play:** https://games.getsimpleinvoice.app/cog-concerto/

## Story: 6 chapters + encore
Tiko, a thumb-sized maintenance bot, wakes inside the conductor's podium of Gearhaven Concert Hall after forty years of silence.

1. **The Silent Strings**: the basics. Connect every pipe to the podium with no open ends.
2. **Brass in the Basement**: branching splitter networks feeding trumpets and tubas.
3. **The Percussion Pit**: bolted steel tiles can't turn, but they already point the right way.
4. **The Woodwind Loft**: every turn costs breath. Run out and you restart the piece.
5. **Choir of Cogs**: tiles with the same coloured gem turn together.
6. **The Grand Organ**: bolts, linked gems and a falling boiler-pressure timer, all at once.
7. **Encore: Opening Night**: the full orchestra plays.

18 hand-seeded puzzles (3 per chapter), built from a random spanning tree and then scrambled, so every puzzle is guaranteed to be solvable. Every instrument you connect adds its own part to a live Web Audio arrangement: violins on the melody, brass stabs, drums, flute arpeggios, choir pads and organ chords over Tiko's bass line.

Scoring: base 500 + move bonus (vs par) + tempo bonus + 100 per star. High score is saved locally, and so is your chapter progress (use Continue).

## Controls
| Action | Keyboard | Mouse / touch |
|---|---|---|
| Turn tile clockwise | Space / E / Enter (at cursor) | Click / tap the tile |
| Turn tile counter-clockwise | Q / Z | Right-click, Shift+click, or toggle the ⟳/⟲ button |
| Move cursor | Arrows / WASD | n/a |
| Reset piece | R | ↺ Reset button |
| Pause | P / Esc | ⏸ button |
| Mute | M | ♪ button |

## Notes
Single player. One self-contained HTML file: Canvas 2D, procedural graphics, Web Audio synth music. Works on iPhone/iPad Safari (safe areas, no zoom or scroll, tap controls).
