# Ginger Ramparts

A gingerbread soldier defends the glowing Sugar Heart of a candy fortress against the Sour Legion, together with other online defenders.

**Play:** https://games.getsimpleinvoice.app/ginger-ramparts/

2D (Canvas), multiplayer (Supabase Realtime), single-screen arena platformer / base defense with progression. Everything is procedural: gingerbread, icing, candy creatures, particles and a Web Audio chiptune.

## How it plays

Raiders pour in through the keep's side gates (and over the walls) and head for the Sugar Heart. Stomp them by landing on their heads, or pelt them with gumdrops. Each siege has a raider quota: defeat enough raiders before the Sugar Heart crumbles. You can't die; getting hit only stuns you and spills some sugar.
- Defeated raiders drop **sugar**. Sugar is XP: each level lets you pick **1 of 3 upgrades** (each stacks up to 5): Spring Boots, Sugar Wings (mid-air jumps), Gumdrop Volley, Quick Hands, Peppermint Punch, Sugar Magnet, Icing Repair, Fleet Feet.
- Your level and upgrades carry across sieges (and retries).
- 8 icing colours unlock as your best level grows.
- Best score, best siege, best level, name and colour are saved in localStorage.

## Progression: 6 sieges, then endless

| # | Siege | What's new |
|---|-------|------------|
| 1 | Frosting Gate | Gummy worms |
| 2 | Candy Cane Wall | Licorice raiders: faster, two hits, jump onto platforms |
| 3 | Licorice Bridge | Flying sour drops and strong wind gusts |
| 4 | Sour Rain | Acid candy drops land on shadows (they melt enemies too), bubble-gum brutes |
| 5 | Caramel Moat | Rising caramel slows everything on the ground floor |
| 6 | The Sour King's Siege | Boss: the Sour King leaps across the keep, shakes the ground and throws sour drops |
| 7+ | Endless Siege | Rising quotas, alternating wind/rain, the King returns every third siege |

## Controls

| Action | Keyboard | Mouse | Touch |
|--------|----------|-------|-------|
| Run | A D / ← → | | ◀ ▶ buttons |
| Jump (and mid-air jumps) | W / ↑ / Space | | JUMP |
| Drop through a platform | S / ↓ | | |
| Throw gumdrops | J / K / X | Click (throws toward the cursor) | THROW |
| Pick upgrade | 1 / 2 / 3 | Click a card | Tap a card |
| Pause / mute | P or Esc / M | ⏸ / ♪ | ⏸ / ♪ |

On phones, play in landscape (portrait shows a "turn your phone" message).

## Multiplayer

Enter a name on the title screen. Everyone playing joins one Supabase Realtime room (`ginger-ramparts-room`, broadcast + presence only, no database). Other defenders appear as translucent icing ghosts with name tags, and the online list shows their names and current siege. Whenever anyone breaks a siege or levels up, every player gets a **sprinkle storm** of free sugar. If the connection fails, the game shows "Offline: playing solo" and plays normally.
