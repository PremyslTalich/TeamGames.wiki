Wardens can spawn marks by `Shooting + USE` (red mark), `Shooting + WALK` (blue mark) or you can [bind it](Bind-actions) to some key.

***Not sure how to create custom mark?*** *See [How to create custom mark](How-to-create-custom-mark) ;-)*

![marks](https://raw.githubusercontent.com/KissLick/TeamGames/master/extras/wiki/marks.jpg)

###Marks settings
ConVar | Description
------ | -----------
`tg_mark_allow` | Allow marks?
`tg_mark_limit` | Maximum number of marks spawned at once
`tg_mark_life` | Time the marks are spawned for
`tg_mark_laser` | Time the mark's lasers are spawned for.<br/>`0.0` = no laser
`tg_mark_nobullet` | Mark spawning will not consume ammo and deal damage.<br/>`0` = off<br/> `1` = on<br/> `2` = on only for red marks
`tg_mark_spawndelay` | Mark spawn delay (for each player) in seconds.<br/>`0.0` = no delay
`tg_mark_infinitemarks` | If you attempt to spawn mark over limit (`tg_mark_limit + 1`), oldest mark is removed to allow spawn new mark.<br/>`1` = true<br/>`0` = false

<br/>
File prefix `[Mark <team> <vertical offset> <scale> <r> <g> <b> <a>]`
- Example: `[Mark Red 12.0 0.125 255 255 0 255] materials/decals/custom/redstar.vmt`
- **Note:** *Please notice that the ability to color and make transparent depends on material shader, this is Source engine limitation.*

Argument | Description
-------- | -----------
`team` | Team (`Red` or `Blue`)
`vertical offset` | Vertical offset of spawned mark from shot impact
`scale` | Scale of texture used for mark
`r` | Rendered amount of red color (`0-255`)
`g` | Rendered amount of green color (`0-255`)
`b` | Rendered amount of blue color (`0-255`)
`a` | Rendered amount of alpha (`0-255`)

<br/>
File prefix `[MarkLaser <team> <r> <g> <b> <a>]`
- Example: `[MarkLaser Red 255 0 0 255] materials/sprites/laserbeam.vmt`

Argument | Description
-------- | -----------
`team` | Team (`Red` or `Blue`)
`r` | Rendered amount of red color (`0-255`)
`g` | Rendered amount of green color (`0-255`)
`b` | Rendered amount of blue color (`0-255`)
`a` | Rendered amount of alpha (`0-255`)