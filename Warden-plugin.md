Many Jail mod servers use [Warden plugin](https://forums.alliedmods.net/showthread.php?t=157860) and to make TeamGames work with it, I made a [TG Warden module](https://github.com/KissLick/TeamGames/blob/master/addons/sourcemod/scripting/modules/TG_Warden.sp).

<br/>

ConVar | Description
------ | -----------
`tgm_warden_menu` | `0` = Everyone can use TG menu.<br/>`1` = Only warden can use TG menu.<br/>`2` = Only warden and admins with access to `sm_teamgames` can use TG menu.
`tgm_warden_teams` | `0` = Everyone can use TG teams.<br/>`1` = Only warden can use TG teams.<br/>`2` = Only warden and admins with access to `sm_teamgames` can use TG teams.
`tgm_warden_games` | `0` = Everyone can use TG games.<br/>`1` = Only warden can use TG games.<br/>`2` = Only warden and admins with access to `sm_teamgames` can use TG games.
`tgm_warden_marks` | `0` = Everyone can use TG marks.<br/>`1` = Only warden can use TG marks.<br/>`2` = Only warden and admins with access to `sm_teamgames` can use TG marks.
`tgm_warden_fences` | `0` = Everyone can use TG fences.<br/>`1` = Only warden can use TG fences.<br/>`2` = Only warden and admins with access to `sm_teamgames` can use TG fences.