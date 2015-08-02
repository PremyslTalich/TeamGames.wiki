Wardens can spawn marks by `Shooting + USE` (red mard) or `Shooting + WALK` (blue mark).

###Marks settings
ConVar | Description
------ | -----------
`tg_mark_allow` | Allow marks?
`tg_mark_limit` | Maximum number of marks spawned at once
`tg_mark_life` | Time the marks are spawned for
`tg_mark_laser` | Time the mark's lasers are spawned for (0.0 = no laser)

<br/>
File prefix `[Mark <team> <vertical offset> <scale>]`

Argument | Description
-------- | -----------
`team` | Team (Red or Blue)
`vertical offset` | Vertical offset of spawned mark from shot impact
`scale` | Scale of texture used for mark