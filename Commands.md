# Commands
## CompetitionSetup
Preconditions:

__Require Context Precondition__ Restricts command usage to Guilds

__Custom Permission__ Requires the user the specified permission level of: ELOAdmin, NOTE: This may be overridden by the server
|Name|Description|Parameters|Example|Aliases|Permissions|Remarks|
|--|--|--|--|--|--|--|
|AddRank|Adds a new rank with the specified amount of points|{role} {points}|N/A|addrank, add rank, updaterank|||
|AddRank|Adds a new rank with the specified amount of points and win/loss modifiers|{role} {points} {win} {lose}|N/A|addrank, add rank, updaterank|||
|AddRank|Adds a new rank with the specified amount of points and win/loss modifiers|{points} {role} {win} {lose}|N/A|addrank, add rank, updaterank|||
|AddRank|Adds a new rank with the specified amount of points|{points} {role}|N/A|addrank, add rank, updaterank|||
|AllowMultiQueuing|Sets whether users are allowed to join multiple queues at once|{allowMulti:optional}|N/A|allowmultiqueuing, allowmultiqueueing, allowmulti-queuing, allowmultiq, allowmultiqing|||
|AllowNegativeScore|Sets whether negative scores are allowed|{allowNegative:optional}|N/A|allownegativescore, allownegative|||
|AllowReRegister|Sets whether users are allowed to run the register command multiple times|{reRegister:optional}|N/A|allowreregister|||
|AllowSelfRename|Sets whether users are allowed to use the rename command|{selfRename:optional}|N/A|allowselfrename, allowrename|||
|AllowVoting|Sets whether users are allowed to vote on the result of games.|{allowVoting:optional}|N/A|allowvoting|||
|ClaimPremium|Claim a patreon premium subscription||N/A|claimpremium|||
|CompetitionInfo|Displays information about the current servers competition settings||N/A|competitioninfo, competitionsettings|||
|DefaultLossModifier|Sets the default amount of points users lose when the lose a game.|{amountToSubtract:optional}|N/A|defaultlossmodifier|||
|DefaultWinModifier|Sets the default amount of points users can earn when winning.|{amountToAdd:optional}|N/A|defaultwinmodifier|||
|DisplayErrors|Sets whether error messages are displayed to users|{displayErrors:optional}|N/A|displayerrors, showerrors|||
|LegacyExpiration|Displays the expiry date of any legacy subscription||N/A|legacyexpiration|||
|MyPremium|Display your premium servers||N/A|mypremium|||
|NicknameFormats|Shows replacements that can be used in the user nickname formats||N/A|nicknameformats, nameformats|||
|PurgeRanks|Remove all ranks that no longer have a role||N/A|purgeranks|||
|PurgeRegistrations|Purges registrations.|{confirm:optional}|N/A|purgeregistrations|||
|RankLossModifier|Sets the amount of points lost for a user with the specified rank.|{role} {amountToSubtract:optional}|N/A|ranklossmodifier|||
|RankWinModifier|Sets the amount of points lost for a user with the specified rank.|{role} {amountToAdd:optional}|N/A|rankwinmodifier|||
|RedeemLegacyToken|Redeem a 16 digit token for the old version of ELO|{token:optional}|N/A|redeemlegacytoken|||
|RegisterMessage|Displays the current register message for the server||N/A|registermessage|||
|RegisterMessageFormats|Shows replacements that can be used in the register message||N/A|registermessageformats, registerformats|||
|RegistrationLimit|Displays the maximum amount of registrations for the server||N/A|registrationlimit|||
|RemovePremium|Remove a premium subscription|{guildId:optional}|N/A|removepremium|||
|RemoveRank|Removes a rank based of the role's id|{roleId}|N/A|removerank, remove rank, delrank|||
|RemoveRank|Removes a rank|{role}|N/A|removerank, remove rank, delrank|||
|ReQueueDelay|Set or displays the amount of time required between joining queues.|{delay:optional}|N/A|requeuedelay, setrequeuedelay|||
|ResetQueueTimeout|Remove the queue timeout.||N/A|resetqueuetimeout|||
|ResetReQueueDelay|Removes the amount of time required between joining queues.||N/A|resetrequeuedelay|||
|SetNicknameFormat|Sets how user nicknames are formatted|{format}|N/A|setnicknameformat, set nicknameformat, nicknameformat, nameformat, setnameformat|||
|SetPrefix|Set the server's prefix|{prefix:optional}|N/A|setprefix|||
|SetQueueTimeout|Set an automated queue timeout value.|{timeout:optional}|N/A|setqueuetimeout|||
|SetRegisterMessage|Sets the message shown to users when they register|{message:optional}|N/A|setregistermessage, set registermessage|||
|SetRegisterRole|Sets or displays the current register role|{role:optional}|N/A|setregisterrole, set registerrole, registerrole|||
|SetRegisterScore|Sets default points when registering|{amount:optional(0)}|N/A|setregisterscore|||
|UpdateNicknames|Sets whether the bot will update user nicknames.|{updateNicknames:optional}|N/A|updatenicknames|||
## devcmd
Preconditions:

__Developer Only__ This may only be executed by a whitelisted developer.
|Name|Description|Parameters|Example|Aliases|Permissions|Remarks|
|--|--|--|--|--|--|--|
|AddDeveloperUser||{user}|N/A|devcmd adddeveloperuser|||
|AddPremiumRole||{role} {maxCount}|N/A|devcmd addpremiumrole|||
|CannotBeRun|This command should never be able to run||N/A|devcmd cannotberun|__Cannot Run__ This command should not be able to run under any circumstances||
|ConsoleDoc|||N/A|devcmd consoledoc|||
|DeveloperUsers|||N/A|devcmd developerusers|||
|LastLegacyPremium|||N/A|devcmd lastlegacypremium|||
|PremiumRoles|||N/A|devcmd premiumroles|||
|PurgePermissionCache||{url}|N/A|devcmd purgepermissioncache|||
|ScanWebhookDeleteMessage||{messageId}|N/A|devcmd scanwebhookdeletemessage|||
## GameInfo
Preconditions:

RequireContextAttribute

__Custom Permission__ Requires the user the specified permission level of: Registered, NOTE: This may be overridden by the server
|Name|Description|Parameters|Example|Aliases|Permissions|Remarks|
|--|--|--|--|--|--|--|
|GameInfo|Shows information about the specified game in the current (or specified) lobby|{lobbyChannel} {gameNumber}|N/A|gameinfo, game info, show game, showgame, sg|||
|GameInfo|Shows information about the specified game in the current (or specified) lobby|{gameNumber} {lobbyChannel:optional}|N/A|gameinfo, game info, show game, showgame, sg|||
|GameList|Displays statuses for the last 100 games in the lobby|{lobbyChannel:optional}|N/A|gamelist, game list, gameslist, showgames, listgames|||
|LastGame|Shows information about the most recent game in the current (or specified) lobby|{lobbyChannel:optional}|N/A|lastgame, last game, latest game, latestgame, lg|||
|ManualGameInfo|Shows information about the specified manual game|{gameNumber}|N/A|manualgameinfo, manual game info, show manual game, showmanualgame, smg|||
|ManualGameList|Displays statuses for the last 100 manual games in the server||N/A|manualgamelist, manual game list, manualgameslist, showmanualgames, listmanualgames|||
## GameManagement
Preconditions:

__Require Context Precondition__ Restricts command usage to Guilds
|Name|Description|Parameters|Example|Aliases|Permissions|Remarks|
|--|--|--|--|--|--|--|
|Cancel|Cancels the specified game in the specified lobby with an optional comment.|{lobbyChannel} {gameNumber} {comment:optional}|N/A|cancel, cancelgame|__Custom Permission__ Requires the user the specified permission level of: Moderator, NOTE: This may be overridden by the server||
|Cancel|Cancels the specified game in the current (or specified) lobby with an optional comment.|{gameNumber} {lobbyChannel:optional} {comment:optional}|N/A|cancel, cancelgame|__Custom Permission__ Requires the user the specified permission level of: Moderator, NOTE: This may be overridden by the server||
|Draw|Calls a draw for the specified game in the specified lobby with an optional comment.|{lobbyChannel} {gameNumber} {comment:optional}|N/A|draw|__Custom Permission__ Requires the user the specified permission level of: Moderator, NOTE: This may be overridden by the server||
|Draw|Calls a draw for the specified in the current (or specified) lobby with an optional comment.|{gameNumber} {lobbyChannel:optional} {comment:optional}|N/A|draw|__Custom Permission__ Requires the user the specified permission level of: Moderator, NOTE: This may be overridden by the server||
|Game|Calls a win for the specified team in the specified game and lobby with an optional comment|{lobbyChannel} {gameNumber} {[winning_team](#TeamSelection)} {comment:optional}|N/A|game, g|__Custom Permission__ Requires the user the specified permission level of: Moderator, NOTE: This may be overridden by the server||
|Game|Calls a win for the specified team in the specified game and current (or specified) lobby with an optional comment|{gameNumber} {[winning_team](#TeamSelection)} {lobbyChannel:optional} {comment:optional}|N/A|game, g|__Custom Permission__ Requires the user the specified permission level of: Moderator, NOTE: This may be overridden by the server||
|UndoGame|Undoes the specified game in the specified lobby|{lobbyChannel} {gameNumber}|N/A|undogame, undo game|__Custom Permission__ Requires the user the specified permission level of: Moderator, NOTE: This may be overridden by the server||
|UndoGame|Undoes the specified game in the current (or specified) lobby|{gameNumber} {lobbyChannel:optional}|N/A|undogame, undo game|__Custom Permission__ Requires the user the specified permission level of: Moderator, NOTE: This may be overridden by the server||
|Vote|Vote on the specified game's outcome in the specified lobby|{lobbyChannel} {gameNumber} {voteState}|N/A|vote, gameresult, result|__Custom Permission__ Requires the user the specified permission level of: Registered, NOTE: This may be overridden by the server||
|Vote|Vote on the specified game's outcome in the current (or specified) lobby|{gameNumber} {voteState} {lobbyChannel:optional}|N/A|vote, gameresult, result|__Custom Permission__ Requires the user the specified permission level of: Registered, NOTE: This may be overridden by the server||
|VoteStates|Shows possible vote options for the Result command||N/A|votestates, results, votetypes|__Custom Permission__ Requires the user the specified permission level of: Registered, NOTE: This may be overridden by the server||
## Info
Preconditions:

__Require Context Precondition__ Restricts command usage to Guilds
|Name|Description|Parameters|Example|Aliases|Permissions|Remarks|
|--|--|--|--|--|--|--|
|FullHelp|Displays all commands without checking permissions||N/A|fullhelp|__Custom Permission__ Requires the user the specified permission level of: Moderator, NOTE: This may be overridden by the server||
|Help|Shows available commands based on the current user permissions||N/A|help|||
|Invite|Returns the bot invite||N/A|invite|||
|Leaderboard|Shows the current server-wide leaderboard.|{[mode:optional(point)](#LeaderboardSortMode)}|N/A|leaderboard, lb, top20|__Custom Permission__ Requires the user the specified permission level of: Registered, NOTE: This may be overridden by the server<hr>__RateLimit Precondition__ Limits command usage to 1 uses per 10 Second(s)||
|Profile|Displays information about you or the specified user.|{user:optional}|N/A|profile, info, getuser|__Custom Permission__ Requires the user the specified permission level of: Registered, NOTE: This may be overridden by the server||
|Ranks|Displays information about the server's current ranks||N/A|ranks|__Custom Permission__ Requires the user the specified permission level of: Registered, NOTE: This may be overridden by the server||
|Shards|Displays information about all shards||N/A|shards|||
|Stats|Bot Info and Stats||N/A|stats|__RateLimit Precondition__ Limits command usage to 1 uses per 1 Minute(s) ||
## LobbyManagement
Preconditions:

__Require Context Precondition__ Restricts command usage to Guilds
|Name|Description|Parameters|Example|Aliases|Permissions|Remarks|
|--|--|--|--|--|--|--|
|ClearQueue|Clears the current queue.||N/A|clearqueue, clear queue, clearq, clearque|__Custom Permission__ Requires the user the specified permission level of: Moderator, NOTE: This may be overridden by the server||
|ForceJoin|Forcefully adds a user to queue, bypasses minimum points|{users:multiple}|N/A|forcejoin|__Custom Permission__ Requires the user the specified permission level of: Moderator, NOTE: This may be overridden by the server||
|ForceJoin|Forcefully adds a user to queue, bypasses minimum points|{user}|N/A|forcejoin, fj|__Custom Permission__ Requires the user the specified permission level of: Moderator, NOTE: This may be overridden by the server||
|ForceRemove|Forcefully removes a player for the queue|{user}|N/A|forceremove, fr|__Custom Permission__ Requires the user the specified permission level of: Moderator, NOTE: This may be overridden by the server||
|Lobby|Displays information about the current lobby.||N/A|lobby|||
|LobbyLeaderboard|Displays a leaderboard with stats for the current lobby only.|{channel:optional}|N/A|lobbyleaderboard|||
|Maps|Displays map information||N/A|maps, maplist|||
|Pick|Picks the specified player(s) for your team.|{users:multiple}|N/A|pick, p|||
|Queue|Displays information about the current queue or current game being picked.||N/A|queue, q, lps, listplayers, playerlist, who|||
|Sub|Replace a user in the specified game with another.|{user} {replacedWith}|N/A|sub|__Custom Permission__ Requires the user the specified permission level of: Moderator, NOTE: This may be overridden by the server||
|Sub|Replace a user in the specified game with another.|{gameNumber} {user} {replacedWith}|N/A|sub|__Custom Permission__ Requires the user the specified permission level of: Moderator, NOTE: This may be overridden by the server||
## LobbySetup
Preconditions:

__Require Context Precondition__ Restricts command usage to Guilds

__Custom Permission__ Requires the user the specified permission level of: ELOAdmin, NOTE: This may be overridden by the server
|Name|Description|Parameters|Example|Aliases|Permissions|Remarks|
|--|--|--|--|--|--|--|
|AddMaps|Adds multiple maps to the map list.|{commaSeparatedMapNames}|N/A|addmaps, add maps, addmap, add map||Separate the names using commas.|
|ClearMaps|Removes all maps set for the current lobby.||N/A|clearmaps|||
|CreateLobby|Creates a lobby with the specified players per team and specified pick mode|{playersPerTeam:optional(5)} {[pickMode:optional(Captains_RandomHighestRanked)](#PickMode)}|N/A|createlobby, create lobby|||
|DeleteLobby|Deletes the current lobby and all games played in it.||N/A|deletelobby|||
|DeleteLobby|Deletes the given lobby and all games played in it.|{lobbyId}|N/A|deletelobby|||
|DeleteLobby|Deletes the given lobby and all games played in it.|{channel}|N/A|deletelobby|||
|DelMap|Removes the specified map from the map list.|{mapName}|N/A|delmap|||
|HideQueue|Sets whether players in queue are shown.|{hideQueue:optional}|N/A|hidequeue|__Require Bot Permission Precondition__ Requires that the bot has the ManageMessages permissions for the server||
|HostModes|Displays a list of host selection modes available||N/A|hostmodes|||
|LobbyMultiplierLoss|Sets whether the lobby multiplier affects the amount of points removed from users.|{value:optional}|N/A|lobbymultiplierloss|||
|MentionUsersInReadyAnnouncement|Sets whether players are pinged in the ready announcement.|{mentionUsers:optional}|N/A|mentionusersinreadyannouncement|__Require Bot Permission Precondition__ Requires that the bot has the ManageMessages permissions for the server||
|PickModes|Displays all pick modes to use with the SetPickMode command||N/A|pickmodes|||
|PickOrders|Shows pickorder settings for the SetPickOrder command||N/A|pickorders|||
|PurgeLobbies|Deletes all lobbies that no longer have a channel associated with it.||N/A|purgelobbies, purgelobbys|||
|ResetMinimumPoints|Resets minimum points to join the lobby, allowing all players to join.||N/A|resetminimumpoints|||
|SetDescription|Sets the lobbys description.|{description}|N/A|setdescription|||
|SetHighLimit|Sets max user points before point reduction multiplier is applied.|{highLimit:optional}|N/A|sethighlimit|||
|SetHostMode|Sets if and how the host is selected.|{[hostMode](#HostSelection)}|N/A|sethostmode|||
|SetMinimumPoints|Set the minimum amount of points required to queue for the current lobby.|{points}|N/A|setminimumpoints|||
|SetMultiplier|Sets the lobby score multiplier.|{multiplier}|N/A|setmultiplier|||
|SetPickMode|Sets how players will be picked for teams in the current lobby.|{[pickMode](#PickMode)}|N/A|setpickmode, set pickmode, set pick mode|||
|SetPickOrder|Sets how captains pick players.|{[orderMode](#CaptainPickOrder)}|N/A|setpickorder, set pickorder, set pick order|||
|SetPlayerCount|Sets the amount of players per team.|{playersPerTeam}|N/A|setplayercount, set player count, set playercount|||
|SetReadyChannel|Set a channel to send game ready announcements for the current lobby to.|{destinationChannel:optional}|N/A|setreadychannel, setgamereadyannouncementchannel, gamereadyannouncementschannel, gamereadyannouncements, readyannouncements, setreadyannouncements|||
|SetReductionPercent|Sets a multiplier for users who have a higher amount of points than what is defined in the SetHighLimit command.|{percent:optional(0.5)}|N/A|setreductionpercent|||
|SetResultChannel|Set a channel to send game result announcements for the current lobby to.|{destinationChannel:optional}|N/A|setresultchannel, setgameresultannouncementchannel, setgameresultannouncements, gameresultannouncements|||
|ToggleDms|Sets whether the bot will dm players when a game is ready.||N/A|toggledms|||
## ManagementSetup
Preconditions:

__Custom Permission__ Requires the user the specified permission level of: ServerAdmin, NOTE: This may be overridden by the server

__Require Context Precondition__ Restricts command usage to Guilds
|Name|Description|Parameters|Example|Aliases|Permissions|Remarks|
|--|--|--|--|--|--|--|
|PermissionLevels|Shows all possible permission levels.||N/A|permissionlevels|||
|RemoveCommandPermission|Sets the required permission for a specified command.|{commandName}|N/A|removecommandpermission|||
|SetAdmin|Sets the ELO admin role for the server.|{adminRole:optional}|N/A|setadmin|||
|SetCommandPermission|Sets the required permission for a specified command.|{commandName} {[level](#PermissionLevel)}|N/A|setcommandpermission|||
|SetModerator|Sets the ELO moderator role for the server.|{modRole:optional}|N/A|setmoderator, set moderator, set moderator role, setmod, set mod role|||
|ShowPermissions|Shows all custom set permission levels.||N/A|showpermissions|||
## ManualGameManagement
Preconditions:

__Custom Permission__ Requires the user the specified permission level of: Moderator, NOTE: This may be overridden by the server

__Require Context Precondition__ Restricts command usage to Guilds
|Name|Description|Parameters|Example|Aliases|Permissions|Remarks|
|--|--|--|--|--|--|--|
|Lose|Adds a loss and updates points for the specified users.|{users:multiple}|N/A|lose|||
|UndoManualGame|Adds a win and updates points for the specified users.|{gameId}|N/A|undomanualgame|||
|Win|Adds a win and updates points for the specified users.|{users:multiple}|N/A|win|||
## PartyCommands
Preconditions:

__Require Context Precondition__ Restricts command usage to Guilds
|Name|Description|Parameters|Example|Aliases|Permissions|Remarks|
|--|--|--|--|--|--|--|
|Disband|Leave the current duo you're in.||N/A|disband|||
|DisbandAll|Disbands all parties for the current lobby.||N/A|disbandall|__Custom Permission__ Requires the user the specified permission level of: ELOAdmin, NOTE: This may be overridden by the server||
|Duo|Join the queue with another user in the current lobby.|{user}|N/A|duo|__Custom Permission__ Requires the user the specified permission level of: Registered, NOTE: This may be overridden by the server||
|ForceDuo|Join the queue with another user in the current lobby.|{host} {user}|N/A|forceduo|__Custom Permission__ Requires the user the specified permission level of: ELOAdmin, NOTE: This may be overridden by the server||
|Parties|Check you current party info.||N/A|parties|__Custom Permission__ Requires the user the specified permission level of: Registered, NOTE: This may be overridden by the server||
|Party|Check you current party info.||N/A|party|__Custom Permission__ Requires the user the specified permission level of: Registered, NOTE: This may be overridden by the server||
## QueueManagement
|Name|Description|Parameters|Example|Aliases|Permissions|Remarks|
|--|--|--|--|--|--|--|
|Join|Join the queue in the current lobby.||N/A|join, joinlobby, join lobby, j, sign, play, ready|||
|Leave|Leave the queue in the current lobby.||N/A|leave, leavelobby, leave lobby, l, out, unsign, remove, unready|||
## ScoreManagement
Preconditions:

__Require Context Precondition__ Restricts command usage to Guilds

__Custom Permission__ Requires the user the specified permission level of: Moderator, NOTE: This may be overridden by the server
|Name|Description|Parameters|Example|Aliases|Permissions|Remarks|
|--|--|--|--|--|--|--|
|Deaths|Modifies deaths for the specified user.|{user} {[state](#ModifyState)} {amount}|N/A|deaths|||
|Deaths|Modifies deaths for the specified users.|{[state](#ModifyState)} {amount} {users:multiple}|N/A|deaths|||
|Draws|Modifies draws for the specified user.|{user} {[state](#ModifyState)} {amount}|N/A|draws|||
|Draws|Modifies draws for the specified users.|{[state](#ModifyState)} {amount} {users:multiple}|N/A|draws|||
|Kills|Modifies kills for the specified user.|{user} {[state](#ModifyState)} {amount}|N/A|kills|||
|Kills|Modifies kills for the specified users.|{[state](#ModifyState)} {amount} {users:multiple}|N/A|kills|||
|Losses|Modifies losses for the specified user.|{user} {[state](#ModifyState)} {amount}|N/A|losses|||
|Losses|Modifies losses for the specified users.|{[state](#ModifyState)} {amount} {users:multiple}|N/A|losses|||
|ModifyStates|Shows modifier values for score management commands||N/A|modifystates|||
|Points|Modifies points for the specified user|{user} {[state](#ModifyState)} {amount}|N/A|points|||
|Points|Modifies points for the specified users.|{[state](#ModifyState)} {amount} {users:multiple}|N/A|points|||
|RefreshUser|Refreshes given users name and roles|{user}|N/A|refreshuser|__Custom Permission__ Requires the user the specified permission level of: ELOAdmin, NOTE: This may be overridden by the server<hr>RequireBotPermissionAttribute||
|ResetLeaderboard|Resets the leaderboard||N/A|resetleaderboard|__Custom Permission__ Requires the user the specified permission level of: ELOAdmin, NOTE: This may be overridden by the server||
|Wins|Modifies wins for the specified user.|{user} {[state](#ModifyState)} {amount}|N/A|wins|||
|Wins|Modifies wins for the specified users.|{[state](#ModifyState)} {amount} {users:multiple}|N/A|wins|||
## UserCommands
Preconditions:

__Require Context Precondition__ Restricts command usage to Guilds
|Name|Description|Parameters|Example|Aliases|Permissions|Remarks|
|--|--|--|--|--|--|--|
|ForceRegisterUsers||{users:multiple}|N/A|forceregisterusers|__Custom Permission__ Requires the user the specified permission level of: ELOAdmin, NOTE: This may be overridden by the server||
|Register|Register for the ELO competition.|{name:optional}|N/A|register, reg|||
|Rename|Rename yourself.|{user} {name}|N/A|rename|||
|Rename|Rename yourself.|{name:optional}|N/A|rename|||
|RenameUser|Renames the specified user.|{user} {newname}|N/A|renameuser, forcerename|__Custom Permission__ Requires the user the specified permission level of: Moderator, NOTE: This may be overridden by the server||
## UserManagement
Preconditions:

__Custom Permission__ Requires the user the specified permission level of: Moderator, NOTE: This may be overridden by the server
|Name|Description|Parameters|Example|Aliases|Permissions|Remarks|
|--|--|--|--|--|--|--|
|AllBans|Shows all bans for the current server.||N/A|allbans|||
|Bans|Shows all bans for the current server.||N/A|bans, banlist|||
|BanUser|Bans the specified user for the specified amount of time, optional reason.|{user} {time} {reason:optional}|N/A|banuser, ban|||
|BanUser|Bans the specified user for the specified amount of time, optional reason.|{time} {user} {reason:optional}|N/A|banuser, ban|||
|Unban|Unbans the specified user.|{user}|N/A|unban|||

# Types
## TeamSelection
`t1`

`team1`

`team2`

`t2`
## LeaderboardSortMode
`point`

`points`

`wins`

`win`

`losses`

`lose`

`loss`

`wlr`

`winloss`

`games`

`gamesPlayed`

`kills`

`kdr`
## PickMode
`Captains_HighestRanked`

`Captains_RandomHighestRanked`

`Captains_Random`

`Random`

`TryBalance`
## HostSelection
`None`

`HighestRanked`

`Random`
## CaptainPickOrder
`PickOne`

`PickTwo`
## PermissionLevel
`Owner`

`ServerAdmin`

`ELOAdmin`

`Moderator`

`Registered`

`Default`
## ModifyState
`Modify`

`Set`