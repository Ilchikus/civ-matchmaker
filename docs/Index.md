## About project
Civ 6 matchmaking app is meant for multiplayer players to make competitive experience better:
- Matchmaking: find a lobby, create a match
- Voting: game settings, picks/bans, irrelevance vote, cc (concede) vote, take a break
- Post-game: input game results, calculate ELO
Functionality will be bases on current discord communities, such as [CPL](https://cpl.gg/) and [CivFR](https://civfr.com/).

## MVP user flow
1. Login via Discord
2. Start lobby search
	1. The match requires at least one host. Upon joining, user can join as player or a host.
3. When minimum amount of players are found (8), users are prompted to apply for lobby or wait more players. If all agree to play with minimal amount, match is created.
4. Discord bot creates a dedicated channel with permissions for participants, with a link from app to join the server - it's where communication happens
5. Players are redirected to a match page, game settings vote is initialized
	1. Map type
	2. Barbarians
	3. Disasters
	4. Leaders ban
	5. ...
6. After everyone has finished voting, players are drafted with random leaders (excluding bans)
7. Host is asked to share a join lobby link from steam #think *Perhaps, we need to link Steam account and grab a join link from public profile*
8. If game settings votes allow draft trade, players can ask to trade with another player. Other player should accept or deny trade offer.
9. Once everyone joined lobby, game starts. #think *Maybe we can track somehow the game start or ask host to press a button when a game starts. It's kinda important to know since breaks are only available after 2 hours from start.*
10. When in game, players can initiate voting:
	1. Irrel - let player disconnect, the first one who leaves takes last place automatically, the next one - place above it and so on.
	2. CC - vote for a player to win before the victory screen. This players take the 1st place, rest by score and Irrel players by order from bottom.
	3. Break - take a 15 minute break. Before timer ends, players need to confirm they are here. If not - host have a right to kick a player who takes place the same as irrel players.
11. When game ends, winner need to fill the positions and a leader. #think *Ideally to get the leader of a player from a game, if not - suggest leaders from the player's draft (dropdown)*
	1. Winner - victory screen or CC vote
	2. Rest by score
	3. Irrel and kicked players are automatically placed
12. If no disputes in 30 minutes, the results are being frozen and ELO change is calculated for each player depending on its position and other players ELO
_______
## Out of scope (for later)
This functionality is what truly distinguish the 
> Requires parsing save files or custom Steam mod
1. After completing the match, any user can upload the save files (t0-tXX) #think *We need to validate the players and data integrity to avoid cheating*. Alternatively, Steam mod can upload data each turn.
2. If one player uploaded the save files, match can show detailed stats for each player such as
	1. Stats per turn
	2. Cities settled/captured
	3. Districts/buildings built
	4. Units and their position
	5. ...
3. Users can analyze their game: compare graphs from different games and overlap them.
4. Users can analyze build order and war moves of top ranked players
5. This system is also can help find cheaters by metrics like `AVG Huts / Unit / Turn` or `AVG City States / Unit / Turn`