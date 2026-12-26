# Glimmer Rally

Fireflies race through a summer-night lantern festival: drift around paper lanterns, sip flower nectar for glow, burn it to boost, and race other players live.

**Play:** https://games.getsimpleinvoice.app/glimmer-rally/

## Tracks and progression

Each race is 3 laps against 3 rival fireflies. Finish in the top 3 to unlock the next track. On the finale you have to win outright.

1. **Lily Pond Loop**: a gentle loop around a moonlit pond. Pond ripples nudge you sideways.
2. **Paper-Lantern Lane**: lantern strings everywhere, and moths that bump you and slow you down.
3. **Spiderweb Hollow**: sticky webs on the racing line slow you to a crawl.
4. **Frog Bog**: frogs line the banks and lash their tongues across the track to snatch you.
5. **Windy Willow**: willow gusts shove you sideways and bats swoop low.
6. **Festival Fireworks**: firework bursts blast you around, and Old Glowworm (the boss rival) is racing too.
7. **Midsummer Season** (unlocked once you are champion): endless rounds across all six tracks. Rivals get faster every round, and from round 6 fireworks go off on every track. The season ends when you finish outside the top 3. Your best round is saved.

- Placing earns **nectar** and **XP**. Each level-up offers a **1-of-3 upgrade choice**: Swift Wings (speed), Nimble Turns (handling), Big Lantern (boost capacity), Moon Bathing (glow regen), Bump Shield, Quick Wings (acceleration) and Nectar Nose.
- Spend nectar on **8 firefly glow colours**, from Amber to Prism.
- Glow is your boost meter. Flowers on the track refill it, and it slowly regenerates.
- Progress, upgrades, colours, best lap times, the best race score and the career score are saved in localStorage.

## Controls

| Action | Keyboard | Touch |
|---|---|---|
| Steer | Left/Right arrows or A/D | Joystick (you fly toward the direction you point) |
| Thrust / brake | Up/Down arrows or W/S | Thrust is automatic |
| Boost (uses glow) | Space or Shift | BOOST button |
| Pause | P or Esc | ⏸ button |
| Mute | M | ♪ button |

## Multiplayer

- Uses Supabase Realtime only (broadcast plus presence on channel `glimmer-rally-room`). There are no database tables.
- Enter a name on the title screen. The online count is shown on the title screen and in the HUD, along with a presence list of each player's name, track and best time.
- Players on the same track appear in your race as glowing fireflies with name tags, and on the minimap. Positions are broadcast at about 8 Hz and interpolated. Remote players are not authoritative and only give a light bump.
- **Lantern Release**: when someone wins a race, everyone online sees a shower of floating lanterns.
- If the connection fails, the game shows "Offline: racing solo" and stays fully playable.
