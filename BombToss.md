This module allows wardens to spawn special bombs and target for bombtoss.

**Bomb**
  - Can be picked only once
  - Aiming on droped bomb will show who droped the bomb
    - Also distance to the target (if spawned)
  - *Shooting bomb will delete it (wardens only)*
  - Bomb change color when droped


**Target**
  - Aiming on target will show the nearest and the furthest droped bomb (distance and player)
  - *Shooting target will delete it (wardens only)*

![BombToss](https://raw.githubusercontent.com/KissLick/TeamGames/master/extras/wiki/bombtoss.jpg)

ConVar | Description
------ | -----------
`sm_tg_bombtoss_onebomb` | Prisoners can carry only one bomb. This is not just for this plugin, but for all bombs on server.
`sm_tg_bombtoss_maxbombs` | Maximum number of bombs spawned at once.

<br/>
**File prefix** `[BombToss-Target]`
- Example: `[BombToss-Target] models/ks/tg/bombtoss_flag.mdl`