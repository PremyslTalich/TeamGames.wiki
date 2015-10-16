TeamGames hooks `trigger_multiple` entities to perform some actions:


Entity target name prefix | event | TeamGames action
------------------------- | ----- | ----------------
`[TG_TEAM 1]` | `OnStartTouch` | Move activator player to Red team
`[TG_TEAM Blue]` | `OnStartTouch` | Move activator player to Blue team
`[TG_TEAM NoneTeam]` | `OnStartTouch` | Move activator player to None team
`[TG_FENCE]` | `OnEndTouch` | Activator player crossed TeamGames fence

**Examples:**
- `[TG_TEAM 1] MyTeamSwtichingTrigger`
- `[TG_TEAM Red] MyTeamSwtichingTrigger`
- `[TG_TEAM RedTeam] MyTeamSwtichingTrigger`
- `[TG_FENCE] MyFence`