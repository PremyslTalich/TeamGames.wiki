Many Jail mod servers use [Warden plugin](https://forums.alliedmods.net/showthread.php?t=157860) and to make TeamGames work with it, I made a [TG Warden module](https://github.com/KissLick/TeamGames/blob/master/addons/sourcemod/scripting/modules/TG_Warden.sp).

<br/>
It restrict these actions:
- Open TeamGames menu
- Start game
- Select menu item
- Spawn fence *(optional)*
- Spawn marks *(optional)*

<br/>

ConVar | Description
------ | -----------
`sm_tg_warden_mark` | Only warden can use TG marks.
`sm_tg_warden_fence` | Only warden can use TG fence.

*Note: Admins with access to command `sm_teamgames` are treated like warden.*