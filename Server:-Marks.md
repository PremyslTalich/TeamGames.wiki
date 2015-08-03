Wardens can spawn marks by `Shooting + USE` (red mark) or `Shooting + WALK` (blue mark).
![marks](https://raw.githubusercontent.com/KissLick/TeamGames/master/extras/screenshots/marks.jpg)

###Marks settings
ConVar | Description
------ | -----------
`tg_mark_allow` | Allow marks?
`tg_mark_limit` | Maximum number of marks spawned at once
`tg_mark_life` | Time the marks are spawned for
`tg_mark_laser` | Time the mark's lasers are spawned for (0.0 = no laser)

<br/>
File prefix `[Mark <team> <vertical offset> <scale>]`
- Example: `[Mark Red 12.0 0.125] materials/decals/custom/redstar.vmt`

Argument | Description
-------- | -----------
`team` | Team (`Red` or `Blue`)
`vertical offset` | Vertical offset of spawned mark from shot impact
`scale` | Scale of texture used for mark

<br/>
File prefix `[MarkLaser <team> <r> <g> <b> <a>]`
- Example: `[MarkLaser Red 255 0 0 255] materials/sprites/laserbeam.vmt`

Argument | Description
-------- | -----------
`team` | Team (Red or Blue)
`r` | Amount of red color in render (`0-255`)
`g` | Amount of green color in render (`0-255`)
`b` | Amount of blue color in render (`0-255`)
`a` | Amount of alpha in render (`0-255`)