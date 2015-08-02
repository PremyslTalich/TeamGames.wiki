Module config is automatically created by TeamGames and is used to determine TeamGames main and game menu.

You can do following things with the config:
- Change the order of items in menu
- Change the visibility of items in menu
- Set separators for items (prepend, append or both)
- Disable module item loading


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