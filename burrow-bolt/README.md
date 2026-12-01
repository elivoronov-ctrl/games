# Burrow Bolt

Hamsters race through a giant cage maze, stuffing their cheeks with seeds and bolting back to the nest before the timer runs out.

**Play:** https://games.getsimpleinvoice.app/burrow-bolt/

A cosy maze racer and collector made with Canvas 2D and Web Audio. Every cage is a procedurally generated maze of wooden blocks and wire bars on a floor of wood-shaving bedding. Seeds go into your cheek pouches. The pouches have a capacity limit and full cheeks slow you down, so you keep weighing one more seed against getting home in time. Bank seeds by running into your nest and hit the cage's quota before the clock runs out. Once you meet the quota you get 20 seconds of bonus time in which every seed you bank counts double.

## Cages (progression)

| # | Cage | Quota / time | What's new |
|---|------|--------------|------------|
| 1 | Starter Cage | 25 seeds / 75 s | 1 wheel, 1 tube. Learn the basics |
| 2 | Bedding Burrows | 45 / 80 s | Leaky water bottles drip sticky puddles that slow you |
| 3 | Tube Town | 65 / 85 s | 3 tubes, plus a cat paw that swipes through the bars and spills your seeds |
| 4 | Wheelhouse Heights | 90 / 90 s | A robot vacuum patrols the maze, pulls you in and empties your cheeks |
| 5 | Bottle Bayou | 115 / 95 s | Five drips, a hungrier cat and the vacuum together |
| 6 | The Great Habitat | 150 / 110 s | A huge mega-cage with two vacuums. Clear it to win |

- **Seeds:** sunflower (1), pumpkin (2) and golden hazelnut (5). Seeds deep in the maze are worth more.
- **Wheels** give speed bursts. **Tubes** carry you across the cage.
- **Seed Shop** (saved in localStorage): 5 upgrades with 5 tiers each. Zoomies (speed), Stretchy Cheeks (pouch size), Bolt Dash (dash recharge), Seed Sniffer (magnet) and Wheel Legs (wheel boost). Banked seeds go into your stash even if you miss the quota.
- **Hamster XP levels** unlock fur colours: Golden, Snowball, Cinnamon, Panda, Smoky, Cocoa and Disco.
- The game saves the highest cage you reached (Continue), your best run score, your stash, upgrades and XP.
- The Keeper drops a random seed shower every 40 seconds or so.

## Controls

| Action | Keyboard | Mouse / touch |
|--------|----------|---------------|
| Move | WASD / arrow keys | Hold the mouse button (hamster runs toward the cursor) / virtual joystick |
| Dash | Space | DASH button |
| Pause | P / Esc | ⏸ button |
| Mute | M | ♪ button |
| Start / continue | Enter | Buttons |

## Multiplayer

- Uses Supabase Realtime only: broadcast and presence on channel `burrow-bolt-room`. There are no database tables.
- You enter a hamster name when you start. The HUD shows `Online: N`, or `Offline: playing solo` if there's no connection, and a scoreboard lists the hamsters online.
- Positions are broadcast at about 8 Hz and interpolated. Other players in the same cage number appear as ghosted hamsters with name tags. Each cage's maze comes from a seed based on the cage number, so everyone in that cage runs the same layout.
- **Seed shower:** when you bank a big haul (14+ seeds at once), every other hamster who is playing gets a shower of bonus seeds raining down around them.
- The game is fully playable solo if the connection fails. Connection problems are logged with `console.warn`.

Debug hook: `window.__burrow` exposes `state`, `cage`, `score`, `level`, `goto(n)`, `teleport(tx, ty)` (tile coordinates), `connected`, `online` and `remotes()`.
