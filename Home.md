TeamGames is modular system for JailBreak servers with many features:
- Two teams, red and blue
- Team based games
- Two different marks (each for one team)
- Fences (reacts only to prisoners and according to server settings)

##Commands

Player command | Description
------- | -----------
`sm_tg` | Open TeamGames main menu (Only for living wardens or admins with override access for `sm_teamgames`)
`sm_games` | List of all loaded games
`sm_rebel`, `sm_r` | Make yourself a rebel! (Only for living and non-rebel prisoners)

Admin command | Default access | Description
------------- | -------------- | -----------
`sm_teamgames` | Generic | Open TeamGames main menu
`sm_stoptg` | Generic | Stop current TG game
`sm_tgteam` | Generic | Move player to TG team
`sm_tglist` | Generic | List of all loaded modules
`sm_tgvisible` | Generic | Set module visibility in TG menu
`sm_tgupdate` | Root | Update TeamGames plugin via Updater

Command target | Description
-------------- | -----------
`@r` | All prisoners in Red team
`@b` | All prisoners in Blue team
`@n` | All prisoners neither in Red or Blue team
`@rb` | All prisoners in Red or Blue team
**Example:** `sm_slay @r` - Kills all Red team players