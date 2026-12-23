# Squallbrew

Weather witches on broomsticks gather floating sun, rain, snow and thunder motes and deliver them to villages that ordered weather. Other witches fly the same shire online.

**Play:** https://games.getsimpleinvoice.app/squallbrew/

2D (Canvas) · **online multiplayer** · progression

## Events (season)
1. **Meadowmere Fair**: sun and rain only, learn the broom
2. **Orchard Hills**: snow orders and mote-stealing crows (dash through them)
3. **Windy Downs**: gusts push you and the motes, and thunder motes appear
4. **Thunderhead Vale**: storm shadows warn of lightning that knocks off every mote
5. **Night Market**: darkness, lit only by your broom-light and the village lanterns
6. **The Grey Gale**: a storm-giant boss that swallows motes. Fly ☀ sun motes into it 8 times.

Each event has an order quota and a timer. After event 6, a harder endless season begins.

## Progression
- XP from orders and boss hits. Each level-up offers 1 of 3 broom charms: speed, satchel capacity, mote magnet, dash recharge, extra time, crow ward, storm brolly, village favour (5 ranks each).
- 8 broom colours. Your name and colour are saved locally, along with your best score.

## Multiplayer
Supabase Realtime (broadcast + presence, no database). You see other witches flying with their carried motes, a live online count, and the player list in the pause menu. When any witch levels up, **golden motes** (wildcards) rain on everyone. If the connection fails, the game stays fully playable solo.

## Controls
| Action | Keyboard | Mouse | Touch |
|---|---|---|---|
| Fly | WASD / Arrows | hold left button toward a point | left stick |
| Dash | Space / Shift | right-click | DASH button |
| Pause | P / Esc | ⏸ | ⏸ |
| Mute | M | ♪ | ♪ |
