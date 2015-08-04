Module config is automatically created by TeamGames and is used to determine TeamGames main and game menu.

You can do following things with the config:
- Change the order of items in menu
- Change the visibility of items in menu
- Set separators for items (prepend, append or both)
- Disable module item loading

##Config example

```SourcePawn
"Root" // DO NOT CHANGE THINS!
{
	"MainMenu" // DO NOT CHANGE THINS!
	{
		"Core_TeamsMenu"{}
		"Core_GamesMenu"
		{
			"visibility" "0" // Make this item invisible
		}
		"Core_GamesMenu-FiftyFifty"{}
		"Core_GamesMenu-RedOnly"{}
		"Core_FencesMenu"{}
		"Core_StopGame"{}
		"Core_GamesRoundLimitInfo"
		{
			"disabled" "1" // Disable this item
		}
		"Core_Separator"{}
		"BombToss-SpawnBomb"
		{
			"name"	"Spawn bomb (32)"
			"separator" "append" // Append separator after this item
		}
		"BombToss-Target"
		{
			"name"	"Spawn target"
		}
	}
	"GamesMenu" // DO NOT CHANGE THINS!
	{
		"KnifeFight-FiftyFifty"
		{
			"name"	"KnifeFight"
		}
		"KnifeFight-RedOnly"
		{
			"name"	"KnifeFight"
		}
		"ReloadBattle-FiftyFifty"
		{
			"name"	"Reload battle"
		}
		"ReloadBattle-RedOnly"
		{
			"name"	"Reload battle"
		}
	}
}
```
##Core menu items

Item | Description
---- | -----------
`Core_TeamsMenu` | Open TG teams menu
`Core_GamesMenu` | Open TG games menu
`Core_GamesMenu-FiftyFifty` | Open TG games menu (with only FiftyFifty games)
`Core_GamesMenu-RedOnly` | Open TG games menu (with only RedOnly games)
`Core_FencesMenu` | Open TG fences menu
`Core_StopGame` | Stop currently running game
`Core_GamesRoundLimitInfo` | Show how many games left in this round (ConVar `tg_game_roundlimit`)
`Core_Separator` | Menu separator (empty line)

##Overriding menu items access

You can use [SourceMod override system](https://wiki.alliedmods.net/Overriding_Command_Access_%28SourceMod%29) to restrict access to menu items (games included).<br/>
As override command use `TG_Game-GAME_ID`, `TG_MenuItem-MENU_ITEM_ID` or just `MODULE_ID`.

P.S.: `GAME_ID`, `MENU_ITEM_ID` and `MODULE_ID` are in fact same.
