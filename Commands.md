A full list of commands for Advanced Teleport, including their permissions and usages. Commands that are currently not released, but available in either [Github Releases](https://github.com/Niestrat99/AT-Rewritten/releases) or the Jenkins builds are specified in their own section.

<!-- Corn was here -->

> NOTE: \<> indicates required arguments in a command whilst \[] indicates optional arguments.

# Contents
### Member Commands
- [/tpa](https://github.com/Niestrat99/AT-Rewritten/wiki/Commands#tpa)
- [/tpahere](https://github.com/Niestrat99/AT-Rewritten/wiki/Commands#tpahere)
- [/tpcancel](https://github.com/Niestrat99/AT-Rewritten/wiki/Commands#tpcancel)
- [/tpayes](https://github.com/Niestrat99/AT-Rewritten/wiki/Commands#tpayes)
- [/tpano](https://github.com/Niestrat99/AT-Rewritten/wiki/Commands#tpano)
- [/tpblock](https://github.com/Niestrat99/AT-Rewritten/wiki/Commands#tpblock)
- [/tpunblock](https://github.com/Niestrat99/AT-Rewritten/wiki/Commands#tpunblock)
- [/tpalist](https://github.com/Niestrat99/AT-Rewritten/wiki/Commands#tpalist)
- [/toggletp](https://github.com/Niestrat99/AT-Rewritten/wiki/Commands#toggletp)
- [/tpon](https://github.com/Niestrat99/AT-Rewritten/wiki/Commands#tpon)
- [/tpoff](https://github.com/Niestrat99/AT-Rewritten/wiki/Commands#tpoff)
- [/rtp](https://github.com/Niestrat99/AT-Rewritten/wiki/Commands#rtp)
- [/warp](https://github.com/Niestrat99/AT-Rewritten/wiki/Commands#warp)
- [/warps](https://github.com/Niestrat99/AT-Rewritten/wiki/Commands#warps)
- [/spawn](https://github.com/Niestrat99/AT-Rewritten/wiki/Commands#spawn)
- [/home](https://github.com/Niestrat99/AT-Rewritten/wiki/Commands#home)
- [/homes](https://github.com/Niestrat99/AT-Rewritten/wiki/Commands#homes)
- [/sethome](https://github.com/Niestrat99/AT-Rewritten/wiki/Commands#sethome)
- [/delhome](https://github.com/Niestrat99/AT-Rewritten/wiki/Commands#delhome)
- [/movehome](https://github.com/Niestrat99/AT-Rewritten/wiki/Commands#movehome)
- [/setmainhome](https://github.com/Niestrat99/AT-Rewritten/wiki/Commands#setmainhome)
- [/athelp](https://github.com/Niestrat99/AT-Rewritten/wiki/Commands#athelp)
- [/back](https://github.com/Niestrat99/AT-Rewritten/wiki/Commands#back)

### Admin Commands
- [/tpo](https://github.com/Niestrat99/AT-Rewritten/wiki/Commands#tpo)
- [/tpohere](https://github.com/Niestrat99/AT-Rewritten/wiki/Commands#tpohere)
- [/tpaall](https://github.com/Niestrat99/AT-Rewritten/wiki/Commands#tpaall)
- [/setspawn](https://github.com/Niestrat99/AT-Rewritten/wiki/Commands#setspawn)
- [/setwarp](https://github.com/Niestrat99/AT-Rewritten/wiki/Commands#setwarp)
- [/delwarp](https://github.com/Niestrat99/AT-Rewritten/wiki/Commands#delwarp)
- [/movewarp](https://github.com/Niestrat99/AT-Rewritten/wiki/Commands#movewarp)
- [/tpoffline](https://github.com/Niestrat99/AT-Rewritten/wiki/Commands#tpoffline)
- [/tpofflinehere](https://github.com/Niestrat99/AT-Rewritten/wiki/Commands#tpofflinehere)
- [/atreload](https://github.com/Niestrat99/AT-Rewritten/wiki/Commands#atreload)
- [/atinfo](https://github.com/Niestrat99/AT-Rewritten/wiki/Commands#atinfo)
- [/tploc](https://github.com/Niestrat99/AT-Rewritten/wiki/Commands#tploc)

### SNAPSHOT commands
- [/spawn (NEW)](https://github.com/Niestrat99/AT-Rewritten/wiki/Commands#spawn-new)
- [/setspawn (NEW)](https://github.com/Niestrat99/AT-Rewritten/wiki/Commands#setspawn-new)
- [/mirrorspawn](https://github.com/Niestrat99/AT-Rewritten/wiki/Commands#mirrorspawn)
- [/setmainspawn](https://github.com/Niestrat99/AT-Rewritten/wiki/Commands#setmainspawn)
- [/removespawn](https://github.com/Niestrat99/AT-Rewritten/wiki/Commands#removespawn)
- [/at](https://github.com/Niestrat99/AT-Rewritten/wiki/Commands#at)
- [/at info](https://github.com/Niestrat99/AT-Rewritten/wiki/Commands#at-info)
- [/at help](https://github.com/Niestrat99/AT-Rewritten/wiki/Commands#at-help)
- [/at reload](https://github.com/Niestrat99/AT-Rewritten/wiki/Commands#at-reload)
- [/at import](https://github.com/Niestrat99/AT-Rewritten/wiki/Commands#at-import)
- [/at export](https://github.com/Niestrat99/AT-Rewritten/wiki/Commands#at-export)

# Member Commands
### `/tpa`
**Usage:** /tpa \<Player Name>  
**Description:** Sends a teleportation request to another player, asking to teleport to the player's location.  
**Permission:** at.member.tpa  
**Arguments:**
- `<Player Name>` - the name of the player to be teleported to.
***
### `/tpahere`
**Usage:** /tpahere \<Player Name>  
**Description:** Sends a teleportation request to another player, asking the player to teleport to them.  
**Permission:** at.member.here  
**Arguments:** 
- `<Player Name>` - the name of the player to be teleported to the sender.
***
### `/tpcancel`
**Usage:** /tpcancel \[Player Name]  
**Description:** Cancels a previously sent teleport request.  
**Permission:** at.member.cancel  
**Arguments:**
- `[Player Name]` - the name of the player whose request to is being cancelled.
***
### `/tpayes`
**Usage:** /tpayes \[Player Name]  
**Description:** Accepts a specified teleport request.  
**Permission:** at.member.yes  
**Aliases:** /tpaccept, /tpyes  
**Arguments:**
- `[Player Name]` - the name of the player whose request is being accepted.
***
### `/tpano`
**Usage:** /tpano \[Player Name]  
**Description:** Denies a specified teleport request.  
**Permission:** at.member.no  
**Aliases:** /tpdeny, /tpno  
**Arguments:**
- `[Player Name]` - the name of the player whose request is being denied.
***
### `/tpblock`
**Usage:** /tpblock \<Player Name>  
**Description:** Blocks a specified player from sending teleport requests to you.  
**Permission:** at.member.block  
**Arguments:** 
- `<Player Name>` - the name of the player to be blocked.
***
### `/tpunblock`
**Usage:** /tpunblock \<Player Name>  
**Description:** Unblocks a specified player, allowing them to send teleport requests to you again.  
**Permission:** at.member.unblock  
**Arguments:** 
- `<Player Name>` - the name of the player to be unblocked.
***
### `/tpalist`
**Usage:** /tpalist \[Page Number]  
**Description:** Lists pending teleport requests directed to you.  
**Permission:** at.member.tpalist  
**Arguments:**
- `[Page Number]` - the page number of TPA requests to be shown.
***
### `/toggletp`
**Usage:** /toggletp \[Player Name]  
**Description:** Lets you switch between receiving TP requests or blocking them.  
**Permission:** at.member.toggletp  
**Argument:**
- `[Player Name]` - The player to have their teleportation toggled, requires the permission `at.admin.toggletp`
***
### `/tpon`
**Usage:** /tpon  
**Description:** Lets you receive TP requests.  
**Permission:** at.member.on
***
### `/tpoff`
**Usage:** /tpoff  
**Description:** Stops you receiving teleport requests.  
**Permission:** at.member.off
***
### `/rtp`
**Usage:** /rtp \[World Name] \[Player Name]  
**Description:** Teleports you, or a specified player, to a random location in either the given world, the world they are currently in or the first world in the whitelist should it be enabled.  
**Permission:** at.member.tpr  
**Aliases:** /tpr  
**Arguments:**
- `[World Name]` - The name of the world that /rtp is to be used in. Requires `at.member.tpr.other`.
- `[Player Name]` - The name of the player to be randomly teleported. Requires a world name to be specified in front. Also requires the sender to have the permission `at.admin.tpr.other`.
***
### `/warp`
**Usage:** /warp \<Warp Name>  
**Description:** Teleports you to a specified warp.  
**Permission:** at.member.warp  
**Arguments:**
- `<Warp Name>` - The name of the warp to be teleported to.
***
### `/warps`
**Usage:** /warps  
**Description:** Either opens up a GUI or sends the player a list of warps, depending on what is specified in the config.  
**Permission:** at.member.warps  
***
### `/spawn`
**Usage:** /spawn   
**Description:** Teleports you to the spawnpoint of either your world or the spawn specified in the plugin.  
**Permission:** at.member.spawn
***
### `/home`
**Usage:** /home \[Home Name|Player Name] \[Home Name]  
**Description:** Teleports you to your specified home point or your main home if no home is specified.  
**Permission:** at.member.home  
**Arguments:**
- `[Home Name]` - The name of the home to be teleported to.
- `[Player Name]` - The name of the player whose homes are to be teleported to and will replace the first `[Home Name]` argument when it is able to. Must have a home specified after it and the sender must have the permission `at.admin.home`. (Example: /home Thatsmusic99 chicken-nuggies)
***
### `/homes`
**Usage:** /homes \[Player Name]  
**Description:** Sends a list of homes to the user.  
**Permission:** at.member.homes  
**Arguments:**
- `[Player Name]` - The name of the player to have their homes listed. Must have the permission `at.admin.homes`.
***
### `/sethome`
**Usage:** /sethome \<Home Name>|(\<Player Name> \<Home Name>)  
**Description:** Sets a home for either yourself or a specified player at your current location.  
**Permission:** at.member.sethome  
**Arguments:**
- `<Home Name>` - The name of the home to be set.
- `<Player Name>` - The name of the player to have a home set for them. Must have a home name specified after it and must have the permission `at.admin.sethome`.
***
### `/delhome`
**Usage:** /delhome \<Home Name>|(\<Player Name> \<Home Name>)  
**Description:** Deletes one of your own homes or another player's home.  
**Permission:** at.member.delhome  
**Arguments:**
- `<Home Name>` - The name of the home to be deleted.
- `<Player Name>` - The name of the player to have their home deleted. Must have a home name specified after it and must have the permission `at.admin.delhome`.
***
### `/movehome`
**Usage:** /movehome \<Home Name>|(\<Player Name> \<Home Name>)  
**Description:** Moves either one of your own homes or another player's home.  
**Permission:** at.member.movehome  
**Arguments:**
- `<Home Name>` - The name of the home to be moved.
- `<Player Name>` - The name of the player to have their home moved. Must have a home name specified after it and must have the permission `at.admin.movehome`.
***
### `/setmainhome`
**Usage:** /setmainhome \<Home Name>|(\<Player Name> \<Home Name>)  
**Description:** Sets your own or another player's main home. If the home name specified does not represent an existing home, one will be set.  
**Permission:** at.member.setmainhome  
**Arguments:**
- `<Home Name>` - The name of the home to be considered the player's main home.
- `<Player Name>` - The name of the player to have a main home set. Must have a home name specified after it and must have the permission `at.member.setmainhome`.
***
### `/athelp`
**Usage:** /athelp \[Section]  
**Description:** Shows the help menu for commands depending on the section specified.  
**Permission:** at.member.help  
**Arguments:** 
- `[Category]` - A category of which includes any of the following: `Teleport`, `Warps`, `Spawn`, `RandomTP`, `Homes` and `Admin`. Extra commands are provided with the permission `at.admin.help`.
> NOTE: This command is to be replaced by `/at help` in v5.5.
***
### `/back`
**Usage:** /back  
**Description:** Returns you to your previous location.  
**Permission:** at.member.back
***
# Admin Commands
### `/tpo`
**Usage:** /tpo \<Player Name>  
**Description:** Teleports yourself to a specified player.  
**Permission:** at.admin.tpo  
**Arguments:** 
- `<Player Name>` - The name of the player you want to teleport to. If they are not online, the command will not run.
***
### `/tpohere`
**Usage:** /tpohere \<Player Name>  
**Description:** Teleports a player to you.  
**Permission:** at.admin.tpohere  
**Arguments:**  
- `<Player Name>` - The name of the player to be teleported to you. If they are not online, the command will not run.
***
### `/tpaall`
**Usage:** /tpaall  
**Description:** Sends a teleport request to everyone online, which teleports the player to you when accepted, acting similar to /tpahere.  
**Permission:** at.admin.all  
***
### `/setspawn`
**Usage:** /setspawn  
**Description:** Sets the spawnpoint of your server at your location.  
**Permission:** at.admin.setspawn
***
### `/setwarp`
**Usage:** /setwarp \<Warp Name>  
**Description:** Sets a warp with a specified name at your location.  
**Permission:** at.admin.setwarp  
**Arguments:**
- `<Warp Name>` - The name to be used for the warp. This will be used in the /warp command when a player wants to teleport to the warp.
***
### `/delwarp`
**Usage:** /delwarp \<Warp Name>  
**Description:** Deletes a warp with the specified name.  
**Permission:** at.admin.delwarp  
**Arguments:**
- `<Warp Name>` - The name of the warp to be deleted.
***
### `/movewarp`
**Usage:** /movewarp \<Warp Name>  
**Description:** Moves the warp with the specified name.  
**Permission:** at.admin.movewarp  
**Arguments:**
- `<Warp Name>` - The name of the warp to be moved.
***
### `/tpoffline`
**Usage:** /tpoffline \<Player Name>  
**Description:** Teleports to a player's location. If they are online, the command will operate as /tpo instead with all permission checks. Otherwise, their last known location is used.  
**Permission:** at.admin.tpoffline  
**Aliases:** /tpoffl  
**Arguments:**
- `<Player Name>` - The name of the player to be teleported to. 
***
### `/tpofflinehere`
**Usage:** /tpofflinehere \<Player Name>  
**Description:** Teleports a player to your location. If they are online, the command will operate as /tpohere instead with all permission checks. Otherwise, their login location is updated.  
**Permission:** at.admin.tpofflinehere  
**Aliases:** /tpofflh, /tpofflhere  
**Arguments:**
- `<Player Name>` - The name of the player to be teleported.
***
### `/atreload`
**Usage:** /atreload  
**Description:** Reloads all configuration within the plugin.  
**Permission:** at.admin.reload
> NOTE: This command is to be replaced by `/at info` in v5.5.
***
### `/atinfo`
**Usage:** /atinfo  
**Description:** Shows the majority of plugin information, such as version.  
**Permission:** at.admin.info
> NOTE: This command is to be replaced by `/at reload` in v5.5.
***
### `/tploc`
**Usage:** /tploc \<X> \<Y> \<Z> \[Yaw] \[Pitch] \[World] \[Player] \[noflight|precise]  
**Description:** Teleports you or another player to a specific location.  
**Permission:** at.admin.tploc  
**Arguments:**
- `<X>` - The X coordinate you are to be teleported to, you can use ~ to represent your current X coordinate.
- `<Y>` - The Y coordinate you are to be teleported to, you can use ~ to represent your current Y coordinate.
- `<Z>` - The Z coordinate you are to be teleported to, you can use ~ to represent your current Z coordinate.
- `[Yaw]` - The yaw at which your head will be at when teleported (looking left/right), you can use ~ to represent your current yaw. <!-- You yee'd your last yaw -->
- `[Pitch]` - The pitch at which your head will be at when teleported (looking up/down), you can use ~ to represent your current pitch.
- `[World]` - The world at which you will be teleported to, you can use ~ to represent your current world.
- `[Player]` - The player to be teleported. Requires the `at.admin.tploc.others` permission.
- `[noflight|precise]` - Two options which specify how you end up teleported. `noflight` means your flight is turned off and you are left to fall freely. `precise` means you will be flying and `at.admin.tploc.safe-teleport` is required for this.
***
# SNAPSHOT commands
### `/spawn (NEW)`
**Usage:** /spawn \[ID]  
**Description:** Teleports you to your world's spawnpoint or the spawnpoint with the specified ID.  
**Permission:** at.member.spawn  
**Arguments:**
- `[ID]` - The ID of the spawn to be teleported to.
*** 
### `/setspawn (NEW)`
**Usage:** /setspawn \[ID]  
**Description:** Sets a spawn either for the specified world or a given ID. If no spawnpoint used within the plugin has been set previously, this will be made the main spawnpoint.  
**Permission:** at.admin.setspawn  
**Arguments:**
- `[ID]` - The ID of the spawn to be used when creating this spawnpoint.
***
### `/mirrorspawn`
**Usage:** /mirrorspawn \<To Spawn>|\[From World] \[To Spawn]  
**Description:** Mirrors the /spawn location of a world to another spawnpoint of a given ID.  
**Permission:** at.admin.mirrorspawn  
**Arguments:**
- `<To Spawn>` - The ID of the spawnpoint that the world you're currently in will redirect to when /spawn is used in that world.
- `[From World]` - The name of the world that will have its spawn mirrored to a different point. Must have a `To Spawn` argument following it.
***
### `/setmainspawn`
**Usage:** /setmainspawn \[ID]  
**Description:** Sets the main spawn in the plugin, so that if /spawn is used in a world with no redirects, it will teleport to this spawn.  
**Permission:** at.admin.setmainspawn  
**Arguments:**
- `[ID]` - The ID of the spawnpoint that will be used for the main spawnpoint. If the spawnpoint with the ID does not exist, it is created as long as the user has `at.member.setspawn` or `at.member.setspawn.other` if setting in a different world.
***
### `/removespawn`
**Usage:** /removespawn \[ID]  
**Description:** Removes the spawn of a given ID.  
**Permission:** at.admin.removespawn  
**Arguments:**
- `[ID]` - The ID of the spawnpoint that will be removed.
***
### `/at`
**Usage:** /at \[Command]  
**Description:** The core command for AT.  
**Permission:** at.member.core
***
### `/at info`
**Usage:** /at info  
**Description:** Shows the majority of plugin information, such as version.  
**Permission:** at.member.core.info
***
### `/at help`
**Usage:** /at help \[Category]|\[Page Number]  
**Description:** Shows the help menu for commands depending on the section specified.  
**Permission:** at.member.core.help  
**Arguments:** 
- `[Category]` - A category of which includes any of the following: `Teleport`, `Warps`, `Spawn`, `RandomTP`, `Homes` and `Admin`. Extra commands are provided with the permission `at.admin.help`.
- `[Page Number]` - The page in the help menu to check.
***
### `/at reload`
**Usage:** /at reload  
**Description:** Reloads all configuration within the plugin.  
**Permission:** at.member.core.reload
***
### `/at import`
**Usage:** /at import \<Plugin> \[Data]  
**Description:** Imports data from a specified plugin into AT's data storage.  
**Permission:** at.member.core.import  
**Arguments:**
- `<Plugin>` - The plugin to have its data imported. Currently, this can only be Essentials.
- `[Data]` - The type of data to be imported. Valid options include `Homes`, `Warps`, `Spawns`, `lastlocs`, `Players`. Any other specified option imports all data.
***
### `/at export`
**Usage:** /at export \<Plugin> \[Data]  
**Description:** Exports data from AT's data storage into another plugin's storage.  
**Permission:** at.member.core.export  
**Arguments:**
- `<Plugin>` - The plugin to have its data exported. Currently, this can only be Essentials.
- `[Data]` - The type of data to be exported. Valid options include `Homes`, `Warps`, `Spawns`, `lastlocs`, `Players`. Any other specified option exports all data.
***