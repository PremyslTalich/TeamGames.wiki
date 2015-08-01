```SourcePawn
// Should TeamGames use plugin Updater? (https://forums.alliedmods.net/showthread.php?t=169095) (1 = true, 0 = false)
// -
// Default: "1"
tg_autoupdate "1"

// Print important messages twice (translations: GamePreparation, GameStart, TeamWins-RedTeam, TeamWins-BlueTeam and TeamWins-Tie)? (1 = true, 0 = false)
// -
// Default: "1"
tg_chat_doubleimportant "1"

// Use chat name prefix (for player in team red or team blue)? (1 = true, 0 = false) (requires plugin "simple-chatprocessor.smx")
// -
// Default: "1"
tg_chat_teamprefix "1"

// Force set convar "mp_autokick 0" every map start? (1 = true, 0 = false)
// -
// Default: "1"
tg_cvar_autokick "1"

// Force set convar "ff_damage_reduction_bullets", "ff_damage_reduction_grenade", "ff_damage_reduction_grenade_self" and "ff_damage_reduction_other" to "1" every map start? Only for CS:GO. (1 = true, 0 = false)
// -
// Default: "1"
tg_cvar_ff_reduction "1"

// 0 = do nothing "mp_friendlyfire"
// 1 = set "mp_friendlyfire 1" every map start (after configs are loaded)
// 2 = set "mp_friendlyfire 1" when game is in progress and set "mp_friendlyfire 0" otherwise.
// -
// Default: "1"
tg_cvar_friendlyfire "1"

// Force set convar "mp_tkpunish 0" every map start? (1 = true, 0 = false)
// -
// Default: "1"
tg_cvar_tkpunish "1"

// Color player who crossed laser fence?
// 	0 = no
// 	1 = yes
// 	2 = only when game is in progress)
// -
// Default: "1"
tg_fence_color "1"

// Freeze player who crossed laser fence.
// 	0 = no
// 	1 = yes
// 	2 = only when game is in progress)
// -
// Default: "2"
tg_fence_freeze "2"

// Height of fence. (Player can jump over fence)
// -
// Default: "72.0"
// Minimum: "12.000000"
// Maximum: "1024.000000"
tg_fence_height "72.0"

// Notify in chat that player crossed laser fence?
// 	0 = no
// 	1 = yes
// 	2 = only when game is in progress)
// -
// Default: "2"
tg_fence_notify "2"

// RRGGBB (hex rgb) - color used on punished player
// -
// Default: "000000"
tg_fence_punishcolor "000000"

// Time in seconds to punish (color and freeze) player who crossed laser fence.
// -
// Default: "0.75"
// Minimum: "0.000000"
// Maximum: "600.000000"
tg_fence_punishlength "0.75"

// Fence type:
// 	0 = fence is turned off
// 	1 = beam fence
// 	2 = rope fence
// -
// Default: "1"
tg_fence_type "1"

// Should be survivors (after game end) moved to "NoneTeam"?
// 	0 = don't move them
// 	1 = move them
// 	2 = let the game decide)
// -
// Default: "0"
tg_game_movesurvivors "0"

// Action taken when red/blue T attack CT during game
// 	0 = no dmg & no rebel
// 	1 = no dmg & make rebel
// -
// Default: "1"
tg_game_rebelattack "1"

// How many games can be played in one round. (-1 = no limit)
// -
// Default: "-1"
tg_game_roundlimit "-1"

// Should survivors recieve striped weapons, health and armor in Game preparation?
// 	0 = no
// 	1 = yes
// 	2 = let the game decide)
// -
// Default: "2"
tg_game_saveweapons "2"

// How long should logs be hold (in hours)
// 	0.0 = logging turned off
// 	-1.0 = loggin on + logs are hold forever
// 	>0.0 = loggin on + older logs are deleted
// -
// Default: "72.0"
// Minimum: "-1.000000"
// Maximum: "600.000000"
tg_logtime "72.0"

// Should be marks enabled? (1 = true, 0 = false)
// -
// Default: "1"
tg_mark_allow "1"

// Mark spawn laser life (in seconds) (0.0 = no laser).
// -
// Default: "0.4"
// Minimum: "0.000000"
// Maximum: "600.000000"
tg_mark_laser "0.4"

// How many seconds should be one mark spawned
// -
// Default: "20.0"
// Minimum: "0.500000"
// Maximum: "600.000000"
tg_mark_life "20.0"

// How many marks can be spawned at the moment
// -
// Default: "20"
tg_mark_limit "20"

// How many percent of alive CTs must use !tg to unlock !tg menu (0.0 = no limit)
// -
// Default: "0.0"
// Minimum: "0.000000"
// Maximum: "1.000000"
tg_menu_percent "0.0"

// Default visibility of new modules (might not work properly). (1 = visible, 0 = invisible)
// -
// Default: "1"
tg_module_defvisibility "1"

// Allow self damage (only for Ts)?
// 	0 = No self damage
// 	1 = Allow self damage, but not in game
// 	2 = Allow sefl damage, even in game
// -
// Default: "0"
tg_player_selfdmg "0"

// Can Ts in different teams (excluding none team) attack themselves even if there is no game? (requires "mp_friendlyfire 1") (1 = true, 0 = false)
// -
// Default: "0"
tg_team_attack "0"

// How many seconds after team change should be player immune from changing team.
// -
// Default: "2.0"
// Minimum: "0.000000"
// Maximum: "600.000000"
tg_team_changedelay "2.0"

// How should be teams differentiated? (0 = color, 1 = skin)
// -
// Default: "1"
tg_team_diff "1"

// Location for notification about player's team.
// 	0 = turned off
// 	1 = KeyHint text (bottom-right)
// 	2 = hsay
// 	3 = tg hud)
// 	4 = screen overlay (this might break other overlays!)
// -
// Default: "1"
tg_team_notification "1"
```