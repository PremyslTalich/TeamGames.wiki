Module config is automatically created by TeamGames and is used to determine TeamGames main and game menu.

You can do following things with the config:
- Change the order of items in menu
- Change the visibility of items in menu
- Set separators for items (prepend, append or both)
- Change default item name
- Disable module item loading

```SourcePawn
"Root"
{
	"MainMenu"
	{
		"Core_TeamsMenu"{}
		"Core_GamesMenu"{}
		"Core_GamesMenu-FiftyFifty"{}
		"Core_GamesMenu-RedOnly"{}
		"Core_FencesMenu"{}
		"Core_StopGame"{}
		"Core_GamesRoundLimitInfo"{}
		"Core_Separator"{}
		"BombToss-SpawnBomb"
		{
			"name"	"Spawn bomb (32)"
		}
		"BombToss-Target"
		{
			"name"	"Spawn target"
		}
	}
	"GamesMenu"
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