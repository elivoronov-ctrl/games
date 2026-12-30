# Lifeline Bay

You're a beach lifeguard on a packed summer bay. Sprint across the sand, dive into the surf and tow struggling swimmers back to the first-aid tent before their time runs out, alongside other lifeguards online.

**Play:** https://games.getsimpleinvoice.app/lifeline-bay/

2D (Canvas) · online multiplayer (Supabase Realtime) · progression

## How it plays
- Swimmers in trouble flail with a **HELP!** bubble and a drowning timer.
- Swim into them to grab them. They trail behind you on your rescue tube, and each one you tow slows you down.
- Tow them back to shore and into one of the two **first-aid tents ⛑** to score.
- Quick back-to-back deliveries build a **combo** (up to x4).
- Lose 3 swimmers and the beach closes.

## Progression
Six events, each with a rescue quota and a timer:
1. **Sunny Shallows**: tutorial. Calm water, swimmers close to shore.
2. **Rip Current Reef**: rip-current channels drag you (and swimmers) out to sea. Swim sideways to escape.
3. **Jellyfish Bloom**: drifting jellies sting you, stun you and make you drop a swimmer. Dive under them.
4. **Surf Contest**: big waves sweep across the bay and tumble you. Dive under them at the right moment.
5. **Sunset Fog**: you can only see a small circle around you. Blow your whistle to reveal and calm swimmers nearby.
6. **Big Wave Bertha** (boss): a huge, playful sea-serpent knocks swimmers off their pool floats. When she surfaces, whistle at her up close to boop her (6 boops) while you keep rescuing.

Beating the six events starts the **Endless Season**: random hazard mixes, rising quotas and shorter drowning timers.

Rescues, whistle calms and boops earn XP. Each level-up offers a 1-of-3 pick from 8 upgrades with 5 ranks each:
- Swim Fins
- Sand Sprinters
- Tow Strength
- Long Tube
- Rescue Board (+1 tow)
- Big Whistle
- Lifeguard Lungs (stamina)
- Wetsuit

You can choose from 8 swimsuit/cap colours. Your best season score is saved in your browser.

## Controls
| Action | Keyboard | Touch / Mouse |
|---|---|---|
| Run / swim | WASD / Arrows | Drag anywhere (virtual stick) / hold the mouse |
| Sprint (sand) / Dive (water) | Space (or Shift) | DIVE button |
| Whistle | E | WHISTLE button |
| Grab a swimmer | Swim into them | same |
| Deliver | Walk into a first-aid tent | same |
| Upgrade choice | 1 / 2 / 3 | Tap a card |
| Pause / Mute | P or Esc / M | ⏸ / ♪ |

## Multiplayer
- Enter a name and you join the shared bay room (`lifeline-bay-room`, Supabase Realtime broadcast + presence only, no database).
- Other lifeguards appear as interpolated swimmers or runners with name tags and the number of swimmers they're towing. You'll also see an online count and a live scoreboard.
- You see a note when someone else saves a swimmer, and you see their whistle pings.
- **Busy Holiday Rush (co-op):** whenever any lifeguard clears an event, everyone online gets 20 seconds of extra swimmers with double points.
- If the connection fails, the game says "Offline: playing solo" and plays fully solo.
