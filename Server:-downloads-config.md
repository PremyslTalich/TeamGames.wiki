TeamGames uses [DTC](https://github.com/KissLick/DownloadTableConfig) to manage downloads.

Prefix | Description
------ | -----------
`[GamePrepare <time left = 1..5>]` | Sound file played in preparation (`<time left>` sec. left) for game
`[GameStart]` | Sound file played on game start
`[GameEnd <team = none|red|blue>]` | Sound file played on game end (`<team>` won the game)
 | 
`[PlayerSkin <team = none|red|blue>]` | Model file used as a player skin for players in `<team>`
`[TeamOverlay <team = none|red|blue>]` | Material file used as an overlay for players in `<team>`
`[RebelSound]` | Sound file played when somebody became a rebel
 | 
`[Mark <team = none|red|blue> <vertical offset> <scale>]` | Material file used for `<team>` mark
`[MarkLaser <team = none|red|blue> <r> <g> <b> <a>]` | Material file used for `<team>` mark laser
 | 
`[FenceMaterial <width> <r> <g> <b> <a>]` | Material file used for fence beam/rope
`[FenceCorner]` | Model file used for fence corners

Every prefixed file is given to TG modules via
```SourcePawn
forward TG_OnDownloadFile(String:file[], String:prefixName[], Handle:args, &bool:known);
```