# Servo Sumo

Wind-up scrap robots shove each other out of a neon sumo ring. Charge your dash, brace against the shove, and topple ten rivals to become Grand Champion.

**Play:** https://games.getsimpleinvoice.app/servo-sumo/

3D (Three.js), single player, sumo-pushing arena brawler. Each bout is best of 3 rounds. Ring your rival out (or stand closer to the center when the 45-second clock runs out) to win a round.

## Bouts

1. **Dojo Ring** vs Rusty Ratchet: the basics of the shove.
2. **Oil Slick** vs Greasemonkey G-9: black oil puddles kill your grip.
3. **Ice Ring** vs Frostbyte: the whole floor is frozen and momentum rules.
4. **Shrinking Ring** vs The Compactor: the ring closes in every second.
5. **Magnetic Pylons** vs Magnetta: pylons take turns pulling everything toward the edge.
6. **Turntable** vs Spindle Sensei: the spinning ring flings you outward and reverses direction.
7. **Bumper Alley** vs Boing-Boing Bertha: spring posts launch you, and rotating spring walls bounce you back in.
8. **Tag-Team Twins** vs Tick & Tock: two rivals at once, and you have to ring out both.
9. **Blackout Ring** vs Blackout Bolt: a night bout with an electrified edge and crates falling from the rafters.
10. **Grand Final** vs Grand Yokozuna-Mech: a heavyweight boss. Phase I is raw power, Phase II adds shockwave stomps, and Phase III adds rocket double-charges.

Rival AI gets better from bout to bout: faster reactions, longer dash charges, feints, sidesteps, predictive aiming and bracing. You score for dash hits, ring-outs, round wins (with a time bonus), bout wins and flawless bouts. Your high score and unlocked bouts are saved locally.

## Controls

| Action | Keyboard | Touch |
|---|---|---|
| Move | WASD / Arrow keys | Left virtual joystick |
| Charge-dash shove | Hold Space, release to launch | Hold DASH, release |
| Brace / anchor (drains battery) | Hold Shift | Hold BRACE |
| Pause | P / Esc | ⏸ button |
| Mute | M | ♪ button |

If you release a dash without steering, it aims at the nearest rival automatically.

## Notes

- Single player only.
- All graphics are procedural and all sound is a Web Audio synth (including the taiko-style music loop).
- Debug hook: `window.__sumo` (`info()`, `goto(n)`, `teleport(x,z)`, `rival(x,z,i)`, `winRound()`, `loseRound()`, `god()`, `freezeAI()`, `bot()`, `fast(sec)`).
