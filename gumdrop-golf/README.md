# Gumdrop Golf

Top-down candy mini-golf: help Pip the jellybean putt the shattered Sugar Star back into the core of planet Bonbonia, one hole at a time.

**Play:** https://games.getsimpleinvoice.app/gumdrop-golf/

Single player. 2D Canvas with procedural graphics and Web Audio synth sound. Works on desktop and on phones in portrait or landscape (the course rotates to fit the screen).

## Story chapters (12 holes)

Each chapter opens with an illustrated cutscene and adds a new mechanic.

1. **Gumdrop Meadow**: the basics and springy gumdrop bumpers (Granny Gumdrop)
2. **Chocolate River**: flowing chocolate currents and wafer bridges (Captain Cocoa)
3. **Sticky Toffee Swamp**: sticky toffee patches and gum walls that soak up bounces (Taffy Toad)
4. **Peppermint Ice Caves**: frictionless ice and spinning mint windmills (Minty the Yeti)
5. **Fizzy Soda Geysers**: launch pads, teleporting straws and drifting cola bubbles (Fizz)
6. **Licorice Fortress**: licorice gates that open and close, sour drop hazards, and a boss hole where the Licorice Lord slides his walls
7. **Epilogue**: The Sugar Star is restored

## Scoring

- Points per hole are based on strokes against par: birdie 500, par 400, bogey 300, and so on (minimum 50).
- A hole-in-one adds a 1000-point bonus.
- Each candy coin is worth 50 points.
- Each hole allows par + 4 strokes. Using them all without sinking the ball is a **Sugar Crash** (game over), and you can retry the chapter.
- Touching a sour drop or pressing Reset costs 1 penalty stroke.
- Your best score is saved in your browser.

## Controls

| Action | Mouse / Touch | Keyboard |
|---|---|---|
| Aim & putt | Drag back anywhere, release to putt | ←/→ or A/D aim, ↑/↓ or W/S power, Space putt |
| Reset ball to last spot (+1 stroke) | ↺ button | R |
| Pause | ⏸ button | P / Esc |
| Mute | ♪ button | M |
| Advance cutscene | Tap | Space / Enter (Esc skips) |

Debug hook: `window.__gum` provides `info()`, `goto(1-12)`, `chapter(1-7)`, `teleport(x,y)`, `sink()`, `shoot(angle,power)` and `solve(n)`, an automatic solver used to check that every hole can be completed.
