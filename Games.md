TeamGames has two types of games
- **FiftyFifty** - Red prisoners against Blue prisoners (equal numbers by default, could be changed via `tg_game_checkteams`).
- **RedOnly** - Only Red prisoners are allowed.

But most games are made in both types.

### Official games list

- Chicken hunt *(CS:GO only)*
- Gun fight
- HeadShot only
- Knife fight
- No zoom
- Pistol zoom battle
- Reload battle
- Taser mania *(CS:GO only)*
- WildWest *(CS:GO only)*

**Team games (Red vs. Blue) only:**
- HE grenades
- Machines + 500 HP
- Cocktail party *(CS:GO only)*

**Red team games only:**
- [Hot popato](https://github.com/KissLick/TeamGames/wiki/HotPotato)
- [Drunken Rambo](https://github.com/KissLick/TeamGames/wiki/DrunkenRambo)

### Commands

Player command | Description
------ | -----------
`sm_games` | List of all loaded games (you can also choose preffered one).

Admin command | Description
------ | -----------
`sm_stoptg` | Stop current TG game.


### Settings

ConVar | Description
------ | -----------
`tg_game_roundlimit` | How many games can be played in one round? <br/> `-1` = no limit
`tg_game_checkteams` | Check teams equality when starting FiftyFifty game?
`tg_game_movesurvivors` | Move surviving prisoners to None team after game? <br/> `0` = No <br/> `1` = Yes <br/> `2` = Let the game decide
`tg_game_saveweapons` | Return weapons and health to surviving prisoners after game? <br/> `0` = No <br/> `1` = Yes <br/> `2` = Let the game decide
`tg_game_rebelattack` | Action taken when Red/Blue prisoner attacks a warden during a game. <br/> `0` = no dmg & no rebel <br/> `1` = no dmg & make rebel
`tg_game_killfrags` | How many frags will prisoner get for killing enemy in team game?
`tg_game_killscore` | How many score points will prisoner get for killing enemy in team game? *(Only for CS:GO)*
`tg_game_timelock` | Time lock for TG games. (in seconds)
 | 
`tg_player_selfdmg` | Allow prisoners self damage? <br/> `0` = No self damage <br/> `1` = Allow self damage, but not in game <br/> `2` = Allow self damage, even in game

**P.S.:** You can see who started the game in user console.