There are two kinds of twitch commands:
- The normal ones that update counters. Starts with !mpo.
- The admin ones that update settings. Starts with !mpo**a**.
Users need to have the right permissions to use these, users on the normal whitelist can only use the normal commands while admins can use both of them.  

Heres a in-depth tutorial for all normal commands: [https://github.com/blueYOSHI9000/MarioPartyOverlay/wiki/Normal-Twitch-Commands](https://github.com/blueYOSHI9000/MarioPartyOverlay/wiki/Normal-Twitch-Commands)  
Heres one for admin commands: [https://github.com/blueYOSHI9000/MarioPartyOverlay/wiki/Twitch-Admin-Commands](https://github.com/blueYOSHI9000/MarioPartyOverlay/wiki/Twitch-Admin-Commands)

## Normal commands

* `!mpo help`
     > Aliases: !mpo commands

     Gives a command example and a link to this wiki (if the command wasn't changed).
* `!mpo *counter* *player* *action*`
     > Counter: "happening" or "hap"; "minigame" or "mini"; "redspace" or "red"; "running" or "run"; "shopping" or "shop"; "orb"; "candy"; "spinspace" or "spin"; "ztar" or "miniztar" or "minus"; "specialdiceblock" or "specialdice" or "dice" 
Player: "1", "2", "3" or "4"  
Action: "+3", "p5", "-7", "m9" etc or "34"

     Updates the specified counter.
* `!mpo turn *action*`
     > Aliases: !mpo curturn & currentturn  
Action: "+3", "p5", "-7", "m9" etc & "34"  

     Updates the current Turn.
* `!mpo coinstar *action* *player(s)*`
     > Aliases: !mpo coin  
Action: "+3", "p5", "-7", "m9" etc or "34"  
Player(s): "1", "2", "3" or "4"

     Updates the coin star.

## Admin commands

* `!mpoa character *player* *character* *com*`
     > Aliases: !mpoa char  
Player: "1", "2", "3" or "4"  
Character: "mario", "luigi", "peach", "yoshi", "wario", "waluigi", "rosalina", "daisy", "toad", "toadette", "dk", "koopa", "boo", "spike", "drybones", "blooper", "shyguy", "hammerbro", "kamek", "birdo", "koopakid"  
Com: "com", "c" or "nocom", "nc", "n"  

     Changes the characters.
* `!mpoa computer *player*`  
     > Aliases: !mpoa com  
Player: "1", "2", "3" or "4"

     Changes the computer status of a player.
* `!mpoa maxturn *turns*`  
     > Aliases: !mpoa max  
Turns: "10", "15", "20" etc

     Changes the max. turns.
* `!mpoa backup`  
     Backups all counters.
* `!mpoa restore`  
     Restores all counters.
* `!mpoa reset`  
     Resets all counters.
* `!mpoa reloadmpo`  
     Reloads MPO and gets rid of everything temporary.
* `!mpoa activate *counter*`
     > Aliases: !mpoa enable & disable & deactivate  
Counter: "happening" or "hap"; "minigame" or "mini"; "redspace" or "red"; "running" or "run"; "shopping" or "shop"; "orb"; "candy"; "spinspace" or "spin"; "ztar" or "miniztar" or "minus"; "specialdiceblock" or "specialdice" or "dice"

     De/activates counters (doesn't matter what alias you use, it's always the same result).
* `!mpoa highlight *on/off/color*`
     > On/Off/Color: "on", "off" or "#35F7BB", "D4E931" etc.

     De/activates highlighting or changes the color of it.
* `!mpoa backgroundcolor *color*`
     > Aliases: !mpoa background & bgcolor & bg  
Color: "#35F7BB", "D4E931" etc.

     Changes the background color.
* `!mpoa changetie`  
     Uses a ? image instead of showing multiple characters for a coin star tie.
* `!mpoa activatecmd *command* *on/off*`
     > Aliases: !mpoa deactivatecmd & enablecmd & disablecmd & cmd
Command: "all"; "connected"; "help"; "completed"; "error" or "invalid"; "lastmissing" or "missing"; "nopermission" or "noperm"  
On/Off: "on" or "off"

     De/activates a command reply.
* `!mpoa adduser *user*`
     > User: "blueYOSHI9000", "Robo_Yoshi" etc

     Adds a user to the whitelist.
* `!mpoa addadmin *user*`
     > User: "blueYOSHI9000", "Robo_Yoshi" etc

     Adds a user to the admin list.