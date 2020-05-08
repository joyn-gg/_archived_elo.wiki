
# Commands
## CompetitionSetup
Preconditions:
__Require Context Precondition__ Restricts command usage to Guilds
__Custom Permission__ Requires the user the specified permission level of: ELOAdmin, NOTE: This may be overridden by the server
|Name|Description|Parameters|Example|Aliases|Permissions|Remarks|
|--|--|--|--|--|--|--|
|SetPrefix|Set the server's prefix|{prefix:optional(null):remainder}|N/A|setprefix|||
|RemovePremium|Remove a premium subscription|{guildId:optional(null)}|N/A|removepremium|||
|MyPremium|Display your premium servers||N/A|mypremium|||
|ClaimPremium|Claim a patreon premium subscription||N/A|claimpremium|||
|RedeemLegacyToken|Redeem a 16 digit token for the old version of ELO|{token:optional(null):remainder}|N/A|redeemlegacytoken|||
|LegacyExpiration|Displays the expiry date of any legacy subscription||N/A|legacyexpiration|||
|RegistrationLimit|Displays the maximum amount of registrations for the server||N/A|registrationlimit|||
|CompetitionInfo|Displays information about the current servers competition settings||N/A|competitioninfo, competitionsettings|||
|SetRegisterScore|Sets default points when registering|{amount:optional(0)}|N/A|setregisterscore|||
|SetRegisterRole|Sets or displays the current register role|{role:optional(null):remainder}|N/A|setregisterrole, set registerrole, registerrole|||
|SetRegisterMessage|Sets the message shown to users when they register|{message:optional(null):remainder}|N/A|setregistermessage, set registermessage|||
|RegisterMessage|Displays the current register message for the server||N/A|registermessage|||
|RegisterMessageFormats|Shows replacements that can be used in the register message||N/A|registermessageformats, registerformats|||
|SetNicknameFormat|Sets how user nicknames are formatted|{format:remainder}|N/A|setnicknameformat, set nicknameformat, nicknameformat, nameformat, setnameformat|||
|NicknameFormats|Shows replacements that can be used in the user nickname formats||N/A|nicknameformats, nameformats|||
|AddRank|Adds a new rank with the specified amount of points|{role} {points}|N/A|addrank, add rank, updaterank|||
|AddRank|Adds a new rank with the specified amount of points and win/loss modifiers|{role} {points} {win} {lose}|N/A|addrank, add rank, updaterank|||
|AddRank|Adds a new rank with the specified amount of points and win/loss modifiers|{points} {role} {win} {lose}|N/A|addrank, add rank, updaterank|||
|AddRank|Adds a new rank with the specified amount of points|{points} {role}|N/A|addrank, add rank, updaterank|||
|PurgeRanks|Remove all ranks that no longer have a role||N/A|purgeranks|||
|RemoveRank|Removes a rank based of the role's id|{roleId}|N/A|removerank, remove rank, delrank|||
|RemoveRank|Removes a rank|{role}|N/A|removerank, remove rank, delrank|||
|AllowNegativeScore|Sets whether negative scores are allowed|{allowNegative:optional(null)}|N/A|allownegativescore, allownegative|||
|AllowMultiQueuing|Sets whether users are allowed to join multiple queues at once|{allowMulti:optional(null)}|N/A|allowmultiqueuing, allowmultiqueueing, allowmulti-queuing, allowmultiq, allowmultiqing|||
|AllowReRegister|Sets whether users are allowed to run the register command multiple times|{reRegister:optional(null)}|N/A|allowreregister|||
|AllowSelfRename|Sets whether users are allowed to use the rename command|{selfRename:optional(null)}|N/A|allowselfrename, allowrename|||
|DisplayErrors|Sets whether error messages are displayed to users|{displayErrors:optional(null)}|N/A|displayerrors, showerrors|||
|DefaultWinModifier|Sets the default amount of points users can earn when winning.|{amountToAdd:optional(null)}|N/A|defaultwinmodifier|||
|PurgeRegistrations|Purges registrations.|{confirm:optional(null)}|N/A|purgeregistrations|||
|DefaultLossModifier|Sets the default amount of points users lose when the lose a game.|{amountToSubtract:optional(null)}|N/A|defaultlossmodifier|||
|RankLossModifier|Sets the amount of points lost for a user with the specified rank.|{role} {amountToSubtract:optional(null)}|N/A|ranklossmodifier|||
|RankWinModifier|Sets the amount of points lost for a user with the specified rank.|{role} {amountToAdd:optional(null)}|N/A|rankwinmodifier|||
|UpdateNicknames|Sets whether the bot will update user nicknames.|{updateNicknames:optional(null)}|N/A|updatenicknames|||
|AllowVoting|Sets whether users are allowed to vote on the result of games.|{allowVoting:optional(null)}|N/A|allowvoting|||
|ReQueueDelay|Set or displays the amount of time required between joining queues.|{delay:optional(null):remainder}|N/A|requeuedelay, setrequeuedelay|||
|ResetReQueueDelay|Removes the amount of time required between joining queues.||N/A|resetrequeuedelay|||
|SetQueueTimeout|Set an automated queue timeout value.|{timeout:optional(null)}|N/A|setqueuetimeout|||
|ResetQueueTimeout|Remove the queue timeout.||N/A|resetqueuetimeout|||
## devcmd
Preconditions:
__Require Bot Owner Precondition__ Requires that the command is executed by the account that created this bot.
|Name|Description|Parameters|Example|Aliases|Permissions|Remarks|
|--|--|--|--|--|--|--|
|ConsoleDoc|||N/A|devcmd consoledoc|||
|AddPremiumRole||{role} {maxCount}|N/A|devcmd addpremiumrole|||
|PremiumRoles|||N/A|devcmd premiumroles|||
|LastLegacyPremium|||N/A|devcmd lastlegacypremium|||
|PurgePermissionCache||{url:remainder}|N/A|devcmd purgepermissioncache|||
|CannotBeRun|This command should never be able to run||N/A|devcmd cannotberun|__Cannot Run__ This command should not be able to run under any circumstances||
## GameInfo
Preconditions:
RequireContextAttribute
__Custom Permission__ Requires the user the specified permission level of: Registered, NOTE: This may be overridden by the server
|Name|Description|Parameters|Example|Aliases|Permissions|Remarks|
|--|--|--|--|--|--|--|
|LastGame|Shows information about the most recent game in the current (or specified) lobby|{lobbyChannel:optional(null)}|N/A|lastgame, last game, latest game, latestgame, lg|||
|GameInfo|Shows information about the specified game in the current (or specified) lobby|{lobbyChannel} {gameNumber}|N/A|gameinfo, game info, show game, showgame, sg|||
|GameInfo|Shows information about the specified game in the current (or specified) lobby|{gameNumber} {lobbyChannel:optional(null)}|N/A|gameinfo, game info, show game, showgame, sg|||
|ManualGameInfo|Shows information about the specified manual game|{gameNumber}|N/A|manualgameinfo, manual game info, show manual game, showmanualgame, smg|||
|ManualGameList|Displays statuses for the last 100 manual games in the server||N/A|manualgamelist, manual game list, manualgameslist, showmanualgames, listmanualgames|||
|GameList|Displays statuses for the last 100 games in the lobby|{lobbyChannel:optional(null)}|N/A|gamelist, game list, gameslist, showgames, listgames|||
## GameManagement
Preconditions:
__Require Context Precondition__ Restricts command usage to Guilds
|Name|Description|Parameters|Example|Aliases|Permissions|Remarks|
|--|--|--|--|--|--|--|
|VoteStates|Shows possible vote options for the Result command||N/A|votestates, results, votetypes|__Custom Permission__ Requires the user the specified permission level of: Registered, NOTE: This may be overridden by the server||
|Vote|Vote on the specified game's outcome in the specified lobby|{lobbyChannel} {gameNumber} {voteState}|N/A|vote, gameresult, result|__Custom Permission__ Requires the user the specified permission level of: Registered, NOTE: This may be overridden by the server||
|Vote|Vote on the specified game's outcome in the current (or specified) lobby|{gameNumber} {voteState} {lobbyChannel:optional(null)}|N/A|vote, gameresult, result|__Custom Permission__ Requires the user the specified permission level of: Registered, NOTE: This may be overridden by the server||
|UndoGame|Undoes the specified game in the specified lobby|{lobbyChannel} {gameNumber}|N/A|undogame, undo game|__Custom Permission__ Requires the user the specified permission level of: Moderator, NOTE: This may be overridden by the server||
|UndoGame|Undoes the specified game in the current (or specified) lobby|{gameNumber} {lobbyChannel:optional(null)}|N/A|undogame, undo game|__Custom Permission__ Requires the user the specified permission level of: Moderator, NOTE: This may be overridden by the server||
|Cancel|Cancels the specified game in the specified lobby with an optional comment.|{lobbyChannel} {gameNumber} {comment:optional(null):remainder}|N/A|cancel, cancelgame|__Custom Permission__ Requires the user the specified permission level of: Moderator, NOTE: This may be overridden by the server||
|Cancel|Cancels the specified game in the current (or specified) lobby with an optional comment.|{gameNumber} {lobbyChannel:optional(null)} {comment:optional(null):remainder}|N/A|cancel, cancelgame|__Custom Permission__ Requires the user the specified permission level of: Moderator, NOTE: This may be overridden by the server||
|Draw|Calls a draw for the specified game in the specified lobby with an optional comment.|{lobbyChannel} {gameNumber} {comment:optional(null):remainder}|N/A|draw|__Custom Permission__ Requires the user the specified permission level of: Moderator, NOTE: This may be overridden by the server||
|Draw|Calls a draw for the specified in the current (or specified) lobby with an optional comment.|{gameNumber} {lobbyChannel:optional(null)} {comment:optional(null):remainder}|N/A|draw|__Custom Permission__ Requires the user the specified permission level of: Moderator, NOTE: This may be overridden by the server||
|Game|Calls a win for the specified team in the specified game and lobby with an optional comment|{lobbyChannel} {gameNumber} {winning_team} {comment:optional(null):remainder}|N/A|game, g|__Custom Permission__ Requires the user the specified permission level of: Moderator, NOTE: This may be overridden by the server||
|Game|Calls a win for the specified team in the specified game and current (or specified) lobby with an optional comment|{gameNumber} {winning_team} {lobbyChannel:optional(null)} {comment:optional(null):remainder}|N/A|game, g|__Custom Permission__ Requires the user the specified permission level of: Moderator, NOTE: This may be overridden by the server||
## Info
Preconditions:
__Require Context Precondition__ Restricts command usage to Guilds
|Name|Description|Parameters|Example|Aliases|Permissions|Remarks|
|--|--|--|--|--|--|--|
|Invite|Returns the bot invite||N/A|invite|||
|Help|Shows available commands based on the current user permissions||N/A|help|||
|FullHelp|Displays all commands without checking permissions||N/A|fullhelp|__Custom Permission__ Requires the user the specified permission level of: Moderator, NOTE: This may be overridden by the server||
|Shards|Displays information about all shards||N/A|shards|||
|Stats|Bot Info and Stats||N/A|stats|__RateLimit Precondition__ Limits command usage to 1 uses per 1 Minute(s) ||
|Ranks|Displays information about the server's current ranks||N/A|ranks|__Custom Permission__ Requires the user the specified permission level of: Registered, NOTE: This may be overridden by the server||
|Profile|Displays information about you or the specified user.|{user:optional(null)}|N/A|profile, info, getuser|__Custom Permission__ Requires the user the specified permission level of: Registered, NOTE: This may be overridden by the server||
|Leaderboard|Shows the current server-wide leaderboard.|{mode:optional(point)}|N/A|leaderboard, lb, top20|__Custom Permission__ Requires the user the specified permission level of: Registered, NOTE: This may be overridden by the server<hr>__RateLimit Precondition__ Limits command usage to 1 uses per 10 Second(s)||
## LobbyManagement
Preconditions:
__Require Context Precondition__ Restricts command usage to Guilds
|Name|Description|Parameters|Example|Aliases|Permissions|Remarks|
|--|--|--|--|--|--|--|
|Maps|Displays map information||N/A|maps, maplist|||
|Lobby|Displays information about the current lobby.||N/A|lobby|||
|Queue|Displays information about the current queue or current game being picked.||N/A|queue, q, lps, listplayers, playerlist, who|||
|LobbyLeaderboard|Displays a leaderboard with stats for the current lobby only.|{channel:optional(null)}|N/A|lobbyleaderboard|||
|ClearQueue|Clears the current queue.||N/A|clearqueue, clear queue, clearq, clearque|__Custom Permission__ Requires the user the specified permission level of: Moderator, NOTE: This may be overridden by the server||
|ForceJoin|Forcefully adds a user to queue, bypasses minimum points|{users:multiple}|N/A|forcejoin|__Custom Permission__ Requires the user the specified permission level of: Moderator, NOTE: This may be overridden by the server||
|Sub|Replace a user in the specified game with another.|{user} {replacedWith}|N/A|sub|__Custom Permission__ Requires the user the specified permission level of: Moderator, NOTE: This may be overridden by the server||
|Sub|Replace a user in the specified game with another.|{gameNumber} {user} {replacedWith}|N/A|sub|__Custom Permission__ Requires the user the specified permission level of: Moderator, NOTE: This may be overridden by the server||
|ForceJoin|Forcefully adds a user to queue, bypasses minimum points|{user}|N/A|forcejoin, fj|__Custom Permission__ Requires the user the specified permission level of: Moderator, NOTE: This may be overridden by the server||
|ForceRemove|Forcefully removes a player for the queue|{user}|N/A|forceremove, fr|__Custom Permission__ Requires the user the specified permission level of: Moderator, NOTE: This may be overridden by the server||
|Pick|Picks the specified player(s) for your team.|{users:multiple}|N/A|pick, p|||
## LobbySetup
Preconditions:
__Require Context Precondition__ Restricts command usage to Guilds
__Custom Permission__ Requires the user the specified permission level of: ELOAdmin, NOTE: This may be overridden by the server
|Name|Description|Parameters|Example|Aliases|Permissions|Remarks|
|--|--|--|--|--|--|--|
|CreateLobby|Creates a lobby with the specified players per team and specified pick mode|{playersPerTeam:optional(5)} {pickMode:optional(Captains_RandomHighestRanked)}|N/A|createlobby, create lobby|||
|SetPlayerCount|Sets the amount of players per team.|{playersPerTeam}|N/A|setplayercount, set player count, set playercount|||
|SetPickMode|Sets how players will be picked for teams in the current lobby.|{pickMode}|N/A|setpickmode, set pickmode, set pick mode|||
|PickModes|Displays all pick modes to use with the SetPickMode command||N/A|pickmodes|||
|SetPickOrder|Sets how captains pick players.|{orderMode}|N/A|setpickorder, set pickorder, set pick order|||
|PickOrders|Shows pickorder settings for the SetPickOrder command||N/A|pickorders|||
|SetReadyChannel|Set a channel to send game ready announcements for the current lobby to.|{destinationChannel:optional(null)}|N/A|setreadychannel, setgamereadyannouncementchannel, gamereadyannouncementschannel, gamereadyannouncements, readyannouncements, setreadyannouncements|||
|SetResultChannel|Set a channel to send game result announcements for the current lobby to.|{destinationChannel:optional(null)}|N/A|setresultchannel, setgameresultannouncementchannel, setgameresultannouncements, gameresultannouncements|||
|SetMinimumPoints|Set the minimum amount of points required to queue for the current lobby.|{points}|N/A|setminimumpoints|||
|ResetMinimumPoints|Resets minimum points to join the lobby, allowing all players to join.||N/A|resetminimumpoints|||
|ClearMaps|Removes all maps set for the current lobby.||N/A|clearmaps|||
|AddMaps|Adds multiple maps to the map list.|{commaSeparatedMapNames:remainder}|N/A|addmaps, add maps, addmap, add map||Separate the names using commas.|
|DelMap|Removes the specified map from the map list.|{mapName:remainder}|N/A|delmap|||
|ToggleDms|Sets whether the bot will dm players when a game is ready.||N/A|toggledms|||
|SetDescription|Sets the lobbys description.|{description:remainder}|N/A|setdescription|||
|DeleteLobby|Deletes the current lobby and all games played in it.||N/A|deletelobby|||
|DeleteLobby|Deletes the given lobby and all games played in it.|{lobbyId}|N/A|deletelobby|||
|DeleteLobby|Deletes the given lobby and all games played in it.|{channel}|N/A|deletelobby|||
|PurgeLobbies|Deletes all lobbies that no longer have a channel associated with it.||N/A|purgelobbies, purgelobbys|||
|HideQueue|Sets whether players in queue are shown.|{hideQueue:optional(null)}|N/A|hidequeue|__Require Bot Permission Precondition__ Requires that the bot has the ManageMessages permissions for the server||
|MentionUsersInReadyAnnouncement|Sets whether players are pinged in the ready announcement.|{mentionUsers:optional(null)}|N/A|mentionusersinreadyannouncement|__Require Bot Permission Precondition__ Requires that the bot has the ManageMessages permissions for the server||
|SetMultiplier|Sets the lobby score multiplier.|{multiplier}|N/A|setmultiplier|||
|LobbyMultiplierLoss|Sets whether the lobby multiplier affects the amount of points removed from users.|{value:optional(null)}|N/A|lobbymultiplierloss|||
|SetReductionPercent|Sets a multiplier for users who have a higher amount of points than what is defined in the SetHighLimit command.|{percent:optional(0.5)}|N/A|setreductionpercent|||
|SetHighLimit|Sets max user points before point reduction multiplier is applied.|{highLimit:optional(null)}|N/A|sethighlimit|||
|HostModes|Displays a list of host selection modes available||N/A|hostmodes|||
|SetHostMode|Sets if and how the host is selected.|{hostMode}|N/A|sethostmode|||
## ManagementSetup
Preconditions:
__Custom Permission__ Requires the user the specified permission level of: ServerAdmin, NOTE: This may be overridden by the server
__Require Context Precondition__ Restricts command usage to Guilds
|Name|Description|Parameters|Example|Aliases|Permissions|Remarks|
|--|--|--|--|--|--|--|
|PermissionLevels|Shows all possible permission levels.||N/A|permissionlevels|||
|ShowPermissions|Shows all custom set permission levels.||N/A|showpermissions|||
|SetCommandPermission|Sets the required permission for a specified command.|{commandName} {level}|N/A|setcommandpermission|||
|RemoveCommandPermission|Sets the required permission for a specified command.|{commandName}|N/A|removecommandpermission|||
|SetModerator|Sets the ELO moderator role for the server.|{modRole:optional(null)}|N/A|setmoderator, set moderator, set moderator role, setmod, set mod role|||
|SetAdmin|Sets the ELO admin role for the server.|{adminRole:optional(null)}|N/A|setadmin|||
## ManualGameManagement
Preconditions:
__Custom Permission__ Requires the user the specified permission level of: Moderator, NOTE: This may be overridden by the server
__Require Context Precondition__ Restricts command usage to Guilds
|Name|Description|Parameters|Example|Aliases|Permissions|Remarks|
|--|--|--|--|--|--|--|
|Win|Adds a win and updates points for the specified users.|{users:multiple}|N/A|win|||
|Lose|Adds a loss and updates points for the specified users.|{users:multiple}|N/A|lose|||
|UndoManualGame|Adds a win and updates points for the specified users.|{gameId}|N/A|undomanualgame|||
## PartyCommands
Preconditions:
__Require Context Precondition__ Restricts command usage to Guilds
|Name|Description|Parameters|Example|Aliases|Permissions|Remarks|
|--|--|--|--|--|--|--|
|Duo|Join the queue with another user in the current lobby.|{user}|N/A|duo|__Custom Permission__ Requires the user the specified permission level of: Registered, NOTE: This may be overridden by the server||
|ForceDuo|Join the queue with another user in the current lobby.|{host} {user}|N/A|forceduo|__Custom Permission__ Requires the user the specified permission level of: ELOAdmin, NOTE: This may be overridden by the server||
|Disband|Leave the current duo you're in.||N/A|disband|||
|Party|Check you current party info.||N/A|party|__Custom Permission__ Requires the user the specified permission level of: Registered, NOTE: This may be overridden by the server||
|Parties|Check you current party info.||N/A|parties|__Custom Permission__ Requires the user the specified permission level of: Registered, NOTE: This may be overridden by the server||
|DisbandAll|Disbands all parties for the current lobby.||N/A|disbandall|__Custom Permission__ Requires the user the specified permission level of: ELOAdmin, NOTE: This may be overridden by the server||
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
|ModifyStates|Shows modifier values for score management commands||N/A|modifystates|||
|Points|Modifies points for the specified user|{user} {state} {amount}|N/A|points|||
|Points|Modifies points for the specified users.|{state} {amount} {users:multiple}|N/A|points|||
|Wins|Modifies wins for the specified user.|{user} {state} {amount}|N/A|wins|||
|Wins|Modifies wins for the specified users.|{state} {amount} {users:multiple}|N/A|wins|||
|Losses|Modifies losses for the specified user.|{user} {state} {amount}|N/A|losses|||
|Losses|Modifies losses for the specified users.|{state} {amount} {users:multiple}|N/A|losses|||
|Draws|Modifies draws for the specified user.|{user} {state} {amount}|N/A|draws|||
|Draws|Modifies draws for the specified users.|{state} {amount} {users:multiple}|N/A|draws|||
|Kills|Modifies kills for the specified user.|{user} {state} {amount}|N/A|kills|||
|Kills|Modifies kills for the specified users.|{state} {amount} {users:multiple}|N/A|kills|||
|Deaths|Modifies deaths for the specified user.|{user} {state} {amount}|N/A|deaths|||
|Deaths|Modifies deaths for the specified users.|{state} {amount} {users:multiple}|N/A|deaths|||
|ResetLeaderboard|Resets the leaderboard||N/A|resetleaderboard|__Custom Permission__ Requires the user the specified permission level of: ELOAdmin, NOTE: This may be overridden by the server||
|RefreshUser|Refreshes given users name and roles|{user}|N/A|refreshuser|__Custom Permission__ Requires the user the specified permission level of: ELOAdmin, NOTE: This may be overridden by the server<hr>RequireBotPermissionAttribute||
## UserCommands
Preconditions:
__Require Context Precondition__ Restricts command usage to Guilds
|Name|Description|Parameters|Example|Aliases|Permissions|Remarks|
|--|--|--|--|--|--|--|
|ForceRegisterUsers||{users:multiple}|N/A|forceregisterusers|__Custom Permission__ Requires the user the specified permission level of: ELOAdmin, NOTE: This may be overridden by the server||
|Register|Register for the ELO competition.|{name:optional(null):remainder}|N/A|register, reg|||
|Rename|Rename yourself.|{user} {name:remainder}|N/A|rename|||
|Rename|Rename yourself.|{name:optional(null):remainder}|N/A|rename|||
|RenameUser|Renames the specified user.|{user} {newname:remainder}|N/A|renameuser, forcerename|__Custom Permission__ Requires the user the specified permission level of: Moderator, NOTE: This may be overridden by the server||
## UserManagement
Preconditions:
__Custom Permission__ Requires the user the specified permission level of: Moderator, NOTE: This may be overridden by the server
|Name|Description|Parameters|Example|Aliases|Permissions|Remarks|
|--|--|--|--|--|--|--|
|Bans|Shows all bans for the current server.||N/A|bans, banlist|||
|AllBans|Shows all bans for the current server.||N/A|allbans|||
|Unban|Unbans the specified user.|{user}|N/A|unban|||
|BanUser|Bans the specified user for the specified amount of time, optional reason.|{user} {time} {reason:optional(null):remainder}|N/A|banuser, ban|||
|BanUser|Bans the specified user for the specified amount of time, optional reason.|{time} {user} {reason:optional(null):remainder}|N/A|banuser, ban|||
