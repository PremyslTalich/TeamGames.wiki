TeamGames provides you two teams, red team and blue team.

![TeamGames teams](https://raw.githubusercontent.com/KissLick/TeamGames/master/extras/wiki/teams.jpg)

***Q:*** *Why only two team?*  
***A:*** *I found out that two teams are just right and simple for making games.*


### Few rules about moving prisoners to teams:

1. Only wardens (CTs - not warden plugin, although this could be done via `TG_Warden` module) can move prisoners to TG teams (through TG menu).
2. Admins with access to `sm_teamgames` can use TG menu and so can move prisoners to TG teams.
3. TG teams are locked (no moving allowed) during TG game.

### Teams settings
ConVar | Description
------ | -----------
`tg_team_changedelay` | Team change immunity after team change (to prevent team change spam)
`tg_team_diff` | How to differ TG teams <br/> `0` = Render color <br/> `1` = Use model in `[PlayerSkin]`
`tg_team_attack` | Can prisoners attack each other even if there is no game?
`tg_team_notification` | Location for notifications about player's team <br/> `0` = turned off <br/> `1` = KeyHint text (bottom-right) <br/> `2` = hsay <br/> `3` = tg hud <br/> `4` = screen overlay (this might break other overlays!)
`tg_chat_teamprefix` | Use TG team chat prefix for players in TG team?

<br/>

**File prefix** `[PlayerSkin <team>]`
- Example: `[PlayerSkin Red] models/player/techknow/prison/team_1/leet_p2.mdl`

Argument | Description
-------- | -----------
`team` | Team (`Red` or `Blue`)

<br/>

**File prefix** `[TeamOverlay <team>]`
- Example: `[TeamOverlay Red] materials/overlays/teamgames/redteam.vmt`

Argument | Description
-------- | -----------
`team` | Team (`Red` or `Blue`)

<br/>

**File prefix** `[RebelSound]`
- Example: `[RebelSound] sound/tg/jetorebel.mp3`
