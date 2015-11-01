Many Jail mod servers use [Warden plugin](https://forums.alliedmods.net/showthread.php?t=157860) and to make TeamGames work with it, I made a [TG Warden module](https://github.com/KissLick/TeamGames/blob/master/addons/sourcemod/scripting/modules/TG_Warden.sp).

<br/>
With Warden module, you can restrict these actions:
- Open TeamGames menu
- Set TeamGames teams
- Start TeamGames game
- Spawn marks
- Spawn fence

<br/>

ConVar | Description
------ | -----------
`sm_tg_warden_admins` | Treat admins (with access to command `sm_teamgames`) as warden.
`sm_tg_warden_menu` | Only warden can use TG menu.
`sm_tg_warden_teams` | Only warden can use TG teams.
`sm_tg_warden_games` | Only warden can use TG games.
`sm_tg_warden_marks` | Only warden can use TG marks.
`sm_tg_warden_fences` | Only warden can use TG fences.