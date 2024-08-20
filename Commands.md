# Commands

- **/ban \<player\> \[reason\]** bans a player permanently for the given or the default reason
- **/mute \<player\> \[reason\]** mutes a player permanently for the given or the default reason
- **/tempban <player> <duration> [reason]** bans a player for the given duration for the given or the default reason
- **/tempmute <player> <duration> [reason]** mutes a player for the given duration for the given or the default reason
- **/unban <player>** unbans the given player
- **/unmute <player>** unmutes the given player
- **/necrify user \<player\> \<info|delete|whitelist\>** shows either information about a player's punishments and his whitelist status,
  deletes this user including all punishments or inverts his whitelist status (from whitelisted to blacklisted or vice versa) 
- **/necrify punishment \<punishment id\> <cancel|change|info|remove|chain> [other punishment's id]** cancels/removes, changes or shows information about the given punishment(must be a uuid); lets this punishment be suceded by the other punishment