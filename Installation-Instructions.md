First of all, thank you for downloading and using MTA DayZ. This means a lot to us, as it shows that our work and dedication will not be in vain. This page explains in detail how you can install MTA:DayZ on your MTA server.

***

## SETTING UP THE MTA DAYZ SERVER ##
Once you have moved the contents of mtadayz.zip to the resources folder, open acl.xml and add the following lines in the admin group:

    <object name="resource.DayZ"></object>
    <object name="resource.login"></object>
    <object name="resource.slothbot"></object>
    <object name="user.[YOUR_NAME]"></object>

You need edit "[YOUR_NAME]" per your nickname in game for playing with your admin rights.
    
Now open mtaserver.conf, scroll down and add these lines:
    <resource src="DayZ" startup="1" protected="0"></resource>
    <resource src="login" startup="1" protected="0"></resource>
    <resource src="slothbot" startup="1" protected="0"></resource>
	
The following resources should have startup set to 0:
scoreboard, mapcycler, mapmanager, spawnmanager, votemanager

And that's it! Start the server and MTA DayZ will start automatically. 

***

## COMMANDS ##
As of Version 0.9.4, the following commands are available for admins:

/add <admin/supporter/remove> <Player>
admin: Makes the player an admin
supporter: Makes the player a supporter
remove: Removes the player from being admin/supporter

***

## EXPORTED FUNCTIONS ##
getPlayerBlood - Arguments: element player. Returns: Amount of blood the player has (int)
setPlayerBlood - Arguments: element player, int amount. Effect: sets player's blood to specified amount
getPlayerZombiesKilled - Arguments: element player. Returns: Amount of zombies player has killed (int)
setPlayerZombiesKilled - Arguments: element player, int amount. Effect: sets amount of killed zombies for player to specified value
getPlayerHeadshots - Arguments: element player. Returns: Amount of head shots player has delivered (int)
setPlayerHeadshots - Arguments: element player, int amount. Effect: sets amount of head shots player has delivered to specified value
getPlayerMurders - Arguments: element player. Returns: Amount of murders player has committed (int)
setPlayerMurders - Arguments: element player, int amount. Effect: sets amount of murders to specified value
getPlayerBanditsKilled - Arguments: element player. Returns: Amount of bandits player has killed
setPlayerBanditsKilled - Arguments: element player, int amount. Effect: sets amount of killed bandits to specified value
getPlayerTemperature - Arguments: element player. Returns: Temperature of player (int)
setPlayerTemperature - Arguments: element player, int amount. Effect: sets temperature to specified value
getPlayerHumanity - Arguments: element player. Returns: Humanity of player (int)
setPlayerHumanity - Arguments: element player, int amount. Effect: sets humanity to specified value
getDayZVersion - No Arguments. Returns running DayZ version