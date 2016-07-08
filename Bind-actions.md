You can bind a single action to each of three different keys or rather user commands. This allows you to on pressing a button call almost every item from TeamGames main menu and some other options.

Command | Default key | ConVar to bind action
------- | ----------- | ---------------------
`buyammo1` | `,` | `tg_bindaction_buyammo1`
`buyammo2` | `.` | `tg_bindaction_buyammo2`
`+lookatweapon` | `f` | `tg_bindaction_lookatweapon`

Action | Description
------ | -----------
`Core_SwitchToRedTeam` | Switch player you aim on to Red team
`Core_SwitchToBlueTeam` | Switch player you aim on to Blue team
`Core_SwitchToNoneTeam` | Switch player you aim on to None team
`Core_SwitchAllToNoneTeam` | Switch all players to None team
`Core_SwitchAllToRedTeam` | Switch all players to Red team
`Core_SwitchAllToRedTeamJumpToGames` | Switch all players to Red team and open Red only games menu
`Core_SwitchAllFiftyFifty` | Divide players into Red & Blue teams
`Core_SwitchAllFiftyFiftyJumpToGames` | Divide players into Red & Blue teams and open TeamGame games menu
 | 
`Core_SpawnRedMark` | Spawn Red mark where you aim
`Core_SpawnBlueMark` | Spawn Blue mark where you aim
 | 
`Core_MainMenu` | Open TeamGames main menu
 | 
Menu item ID | Call menu item (from Module config)

**And of course [Core menu items](TG-menu-&-Modules-config#core-menu-items)** except `Core_GamesRoundLimitInfo` and `Core_Separator`.
