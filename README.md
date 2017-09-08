# Subspace Corridor

![alt text](http://imgur.com/QjimETA.png)
___
This is a modders recources, designed to mimick /teleport, due to server commands not being available through the api.


## FAQ
___
#### What does this mod do?
   This mod is a modders recource giving modders access to a teleport command. which they can call inside thier scripts.

#### Does the client have to fly through a wormhole?
   No. the picture is just an a nice picture. If you watch the gif below youll see that the client is simply teleported to thier destination.

#### does the client need to be an admin?
   No. This script will teleport any player.

#### Whats an example use of this mod?
   Thier is a command included with the mod showing how you would call this command via /corridor. For examplea modder could limit the where the script is allowed to teleport allowing servers to give strict teleport command to their players. IE players can teleport back to their home base.

#### Why did you make this mod?
   Ive got a mod in development that would not work without access to /teleport. So I made this allowing me to accomplish my mod.

#### Can I use this in my mods?
   Yes, Thats why im posting it here. Some credit would be appreciated though.
___   

[Demo Gif](http://i.imgur.com/crwVmq9.gifv)



## INSTALL
___
Place the SubspaceCorridor.lua inside data/scripts/player/
Access the script like so:

     local x = 1
     local y = 1
     player:addScriptOnce("SubspaceCorridor.lua",x,y)

The script will then teleport the player to that destination.
The script has built in safegaurds preventing a teleportation inside of a rift.
In later versions i'll be making the script easier to use with 'require()' this will allow me to return an error if the x,y provided are not reachable. Or if their is an error in teleporting.

## UNINSTALL
___
Just delete the files, and remove refrences to them out of your own scripts.

## Downloads
___
__Version 1.1.0__
[Subspace-Corridor v1.1.0](https://github.com/dirtyredz/Subspace-Corridor/releases/download/1.1.0/Subspace-Corridor-v1.1.0.zip)

__Version 1.-.0__
https://www.dropbox.com/s/9p1qbkz98nwo6pj/Subspace-Corridor-V1.0.0.zip?dl=0

## Changelog
___
Version 1.1.0
-Added more print outs
-Added check to identify if to close to other entities
-Added configs page, (no required)
-Cleaned up code for performance

## GITHUB
___
https://github.com/dirtyredz/Subspace-Corridor

## MY OTHER MODS
___
__DSM__
-A project dedicated to server deployment, management, and exposing features to a web interface.
http://www.avorion.net/forum/index.php/topic,3507.0.html

__Reganerative Asteroid Fields__
-Regenerates designated sectors, and randomly appearing sectors, of minable asteroids.
http://www.avorion.net/forum/index.php/topic,3055.0.html

__MoveUI__
-A mod for adding custom UIs to the screen.
http://www.avorion.net/forum/index.php/topic,3834.0.html

__Subspace Corridor__
-A modders recources, designed to mimick /teleport, due to server commands not being available through the api.
http://www.avorion.net/forum/index.php/topic,3148.0.html

__Dirty Buoy's__
-Allows players to spawn Navigational and Sentry Buoys, More to come soon.
-These buoys have unique features players cant get in normal game play, for example: Navigational buoys are invincible and cannot be moved. A great way to mark a distance wreckage or minarable rich asteroid field.
--Rusty Servers only at the moment.

__LogLevels__
-LogLevels gives modders the ability to set levels for there print functions.
-Aswell as allowing server owners to clean up there consoles, making it easier to read.
http://www.avorion.net/forum/index.php/topic,3799.0.html

__NoNeutralCore__
-A small script for stopping the creation of neutral zones inside the core.
http://www.avorion.net/forum/index.php/topic,3472.0.html

__DirtyCargoExtender__
-Extends the cargo hold of any NPC station discovered with low cargo holds.
--Patreon Members only

__DirtySecure__
-A mod which assigned PVP or PVE sectors based on distance from core.
-Provides Offline Protection to Players ships.
-Provides protection for NPC stations.
--Rusty Servers only at the moment

__Reganerative Claimable Asteroids__
-A mod which respawns claimable asteroids, when theyve been moved or turned into a mine.
-Also will unclaim or unsell an asteroid after a configured number of days
-Keeps the galaxy alive, providing claimable asteroids for new players.
--Rusty Servers only at the moment

__Death Info__
-Used to track cords of a players death point, assigning player values, for other mods to use.
--Rusty Servers only at the moment.

__/Back__
-A command using DeathInfo and Subspace Corridor, to teleport a players drone BACK to there death point.
--Rusty Servers only at the moment.

__DistCore HUD__
-Displays distance to the core on the players hud
--Rusty Servers only at the moment.

Any mod listed as Rusty Servers only, are live and active on the Rusty Servers.
Want the mod for your server? Lets talk and ill see about releasing the mod to you/public.
Not all mods on Rusty will remain there, they will eventually be released to the public.
