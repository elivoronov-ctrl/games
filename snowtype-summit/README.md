# Snowtype Summit

A yeti defends its mountaintop snow fort against waves of sledding kids, snowmen and toboggan penguins. Type the word each attacker carries to hurl a snowball at it, and chain words into combos that send avalanches to every other yeti online.

**Play:** https://games.getsimpleinvoice.app/snowtype-summit/

2D (Canvas) · multiplayer (Supabase Realtime) · typing action / snowball defense · progression

## Progression
- **6 peaks**, each with 3 waves (kill quota) and a boss:
  1. **Bunny Hill**: sledding kids, short words. Boss: *Snow-Plow Mech*
  2. **Pine Ridge**: two-hit snowmen join. Boss: *King Frosty*
  3. **Icefall Glacier**: fast penguins on toboggans. Boss: *Zamboni Emperor*
  4. **Blizzard Pass**: whiteout, so words stay hidden until attackers get close, plus zig-zagging snowboarders. Boss: *Blizzard Balloon*
  5. **Frostfang Crags**: helmeted kids with trash-lid shields (two hits). Boss: *Ice Golem*
  6. **Summit Crown**: everything at once under the aurora, with long words. Boss: *Mega-Plow Mk II*
- **Yeti XP levels**: knockouts give XP. Each level adds max fort HP and repairs the wall a little.
- **Pick 1 of 3 upgrades after every wave**: Flurry Throw (multi-throw chips letters off other words), Freeze Bomb (combos freeze the slope), Fort Repair, Long Memory (longer combo window), Slushy Slopes, Ice Wall, Steady Paws (typo forgiveness), Packed Powder (knockback splash), Showboat (+score), Echo Avalanche.
- **Unlockable fur colours** (saved): Glacier Blue, Sherbet Pink, Mossy Green, Ember, Midnight, Summit Gold.
- Combo multiplier up to x4. Accuracy and WPM are tracked live. The high score is saved locally.

## Controls
| Action | Keyboard | Touch / mouse |
|---|---|---|
| Lock on and type a word | Letter keys (A to Z) | On-screen keyboard (glowing keys are useful letters) |
| Choose a specific attacker | Type its first letter | Tap / click the attacker |
| Drop current lock | Backspace | ⌫ key |
| Pause / resume | Esc (P also resumes on the pause screen) | ⏸ |
| Mute | M on the title and pause screens | ♪ |
| Pick upgrade | 1 / 2 / 3 | Tap a card |
| Start / restart | Enter | Buttons |

Letters are game input, so P and M are not used during play. Pause with Esc and mute with the ♪ button.

## Multiplayer
Enter a yeti name on the title screen. All players share the `snowtype-summit-room` channel (Supabase Realtime broadcast + presence only, no database). The HUD shows how many yetis are online and lists the other yetis with their score and peak. Other players appear as ghost yetis on the neighbouring peaks, with their aim and throws animated. Whenever anyone lands a 10-combo, an **avalanche** gust sweeps away one attacker on every other player's slope ("Avalanche from <name>!"). If the connection fails the game says "Offline: playing solo" and is fully playable alone.

Debug hook: `window.__snow` (`state`, `info()`, `goto(peak)`, `boss()`, `typeWord()`, `pick(i)`, `avalanche(name)`, `connected`, `online`, `remotes()`).
