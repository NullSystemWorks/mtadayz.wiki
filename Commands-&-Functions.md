## COMMANDS ##
`````
/add <admin/supporter/remove> <Player>
-> Promotes player to status admin/supporter (/add remove <Player> demotes player back to normal)

/ambience
-> Turns ambience sounds on/off

/gps
-> Turns GPS on/off if in inventory

/compass
-> Turns Compass on/off if in inventory

/chat
-> Turns Arma II styled chatbox on/off

/language <en/de/cs/nl/br/zh/es/fr/ro/pl>
-> Changes language of inventory according to language specified

/backup
-> Creates backup of vehicles and tents (admins only)
`````

## EXPORTED FUNCTIONS
`````
getPlayerBlood(element player) - Returns: Amount of blood the player has (int)
setPlayerBlood(element player,int amount) - Effect: sets player's blood to specified amount
getPlayerZombiesKilled(player) - Returns: Amount of zombies player has killed (int)
setPlayerZombiesKilled(element player, int amount) - Effect: sets amount of killed zombies for player to specified value
getPlayerHeadshots(element player) - Returns: Amount of head shots player has delivered (int)
setPlayerHeadshots(element player, int amount) - Effect: sets amount of head shots player has delivered to specified value
getPlayerMurders(element player) - Returns: Amount of murders player has committed (int)
setPlayerMurders(element player, int amount) - Effect: sets amount of murders to specified value
getPlayerBanditsKilled(element player) - Returns: Amount of bandits player has killed
setPlayerBanditsKilled(element player, int amount) - Effect: sets amount of killed bandits to specified value
getPlayerTemperature(element player) - Returns: Temperature of player (int)
setPlayerTemperature(element player, int amount) - Effect: sets temperature to specified value
getPlayerHumanity(element player) - Returns: Humanity of player (int)
setPlayerHumanity(element player, int amount) - Effect: sets humanity to specified value
getDayZVersion() - Effect: Returns current DayZ version
`````