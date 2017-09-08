[center][b][size=24pt]Subspace Corridor[/size][/b][/center]

[center][img]http://imgur.com/QjimETA.png[/img][/center]
[hr]
This is a modders recources, designed to mimick /teleport, due to server commands not being available through the api.


[b]FAQ[/b]
[hr]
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
[hr]

[center]Click to see gif of script in use.[/center]
[center][url=http://i.imgur.com/crwVmq9][img]http://i.imgur.com/crwVmq9l.jpg[/img][/url][/center]
[b]INSTALL[/b]
[hr]
Place the SubspaceCorridor.lua inside data/scripts/player/
Access the script like so:

     local x = 1
     local y = 1
     player:addScriptOnce("SubspaceCorridor.lua",x,y)

The script will then teleport the player to that destination.
The script has built in safegaurds preventing a teleportation inside of a rift.
In later versions i'll be making the script easier to use with 'require()' this will allow me to return an error if the x,y provided are not reachable. Or if their is an error in teleporting.

[b]UNINSTALL[/b]
[hr]
Just delete the files, and remove refrences to them out of your own scripts.

[center][b]Downloads[/b][/center]
[hr]
Version 1.1.0
[url=https://github.com/dirtyredz/Subspace-Corridor/releases/download/1.1.0/Subspace-Corridor-v1.1.0.zip]Subspace-Corridor v1.1.0[/url]

Version 1.0.0
[url=https://www.dropbox.com/s/9p1qbkz98nwo6pj/Subspace-Corridor-V1.0.0.zip?dl=0]Subspace-Corridor-V1.0.0[/url]

[center][b]Changelog[/b][/center]
[hr]
[b]Changelog[/b]
Version 1.1.0
-Added more print outs
-Added check to identify if to close to other entities
-Added configs page, (no required)
-Cleaned up code for performance

[b]GITHUB[/b]
[hr]
[url=https://github.com/dirtyredz/Subspace-Corridor]https://github.com/dirtyredz/Subspace-Corridor[/url]


[b][size=24pt]MY OTHER MODS[/size][/b]
[hr]
[spoiler]
[b]DSM[/b]
-A project dedicated to server deployment, management, and exposing features to a web interface.
http://www.avorion.net/forum/index.php/topic,3507.0.html

[b]Reganerative Asteroid Fields[/b]
-Regenerates designated sectors, and randomly appearing sectors, of minable asteroids.
http://www.avorion.net/forum/index.php/topic,3055.0.html

[b]MoveUI[/b]
-A mod for adding custom UIs to the screen.
http://www.avorion.net/forum/index.php/topic,3834.0.html

[b]Subspace Corridor[/b]
-A modders recources, designed to mimick /teleport, due to server commands not being available through the api.
http://www.avorion.net/forum/index.php/topic,3148.0.html

[b]Dirty Buoy's[/b]
-Allows players to spawn Navigational and Sentry Buoys, More to come soon.
-These buoys have unique features players cant get in normal game play, for example: Navigational buoys are invincible and cannot be moved. A great way to mark a distance wreckage or minarable rich asteroid field.
--Rusty Servers only at the moment.

[b]LogLevels[/b]
-LogLevels gives modders the ability to set levels for there print functions.
-Aswell as allowing server owners to clean up there consoles, making it easier to read.
http://www.avorion.net/forum/index.php/topic,3799.0.html

[b]NoNeutralCore[/b]
-A small script for stopping the creation of neutral zones inside the core.
http://www.avorion.net/forum/index.php/topic,3472.0.html

[b]DirtyCargoExtender[/b]
-Extends the cargo hold of any NPC station discovered with low cargo holds.
--Patreon Members only

[b]DirtySecure[/b]
-A mod which assigned PVP or PVE sectors based on distance from core.
-Provides Offline Protection to Players ships.
-Provides protection for NPC stations.
--Rusty Servers only at the moment

[b]Reganerative Claimable Asteroids[/b]
-A mod which respawns claimable asteroids, when theyve been moved or turned into a mine.
-Also will unclaim or unsell an asteroid after a configured number of days
-Keeps the galaxy alive, providing claimable asteroids for new players.
--Rusty Servers only at the moment

[b]Death Info[/b]
-Used to track cords of a players death point, assigning player values, for other mods to use.
--Rusty Servers only at the moment.

[b]/Back[/b]
-A command using DeathInfo and Subspace Corridor, to teleport a players drone BACK to there death point.
--Rusty Servers only at the moment.

[b]DistCore HUD[/b]
-Displays distance to the core on the players hud
--Rusty Servers only at the moment.

Any mod listed as Rusty Servers only, are live and active on the Rusty Servers.
Want the mod for your server? Lets talk and ill see about releasing the mod to you/public.
Not all mods on Rusty will remain there, they will eventually be released to the public.
[/spoiler]
