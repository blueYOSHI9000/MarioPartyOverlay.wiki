## Change Characters
To change characters use this command: "`!mpoa character *player* *character* *com*`" (instead of "character" you can also use "char".  
"**player**" defines what player should be changed, use "1", "2", "3" or "4".  
"**character**" defines which character should be used. Possible characters: "mario", "luigi", "peach", "yoshi", "wario", "waluigi", "rosalina", "daisy", "toad", "toadette", "dk", "koopa", "boo", "spike", "drybones", "blooper", "shyguy", "hammerbro", "kamek", "birdo", "koopakid"  
"**com**" defines if the player should be a computer or not, use "com" or "c" if it should be a computer or "nocom", "nc" or "n" if not.

In case you only want to change the computer status use this command instead: "`!mpoa computer *player*`", it automatically changes the status to the opposite.

### Examples
"!mpoa char 3 waluigi" Sets Waluigi as player 3, computer status is not changed.  
"!mpoa character 2 yoshi nc" Sets Yoshi as player 2 without being a computer.  
"!mpoa char 4 dk c" Sets Donkey Kong as player 4 being a computer.

## Change Max. turn
Use "`!mpoa maxturn *turns*`" (instead of "maxturn" you can also use "max") to update the max. turn. Just insert the number, "+5" or "-2" won't work.

## Backup & Restore
Note: This is **not** saved permanently, once the site has been reloaded this will get lost!  
To backup all counters use "`!mpoa backup`", to restore them use "`!mpoa restore`".

## Reset MPO
Use "`!mpoa reset`" to reset all counters (this also gets rid of any saved backup).  
To reload the whole site (which gets rid of everything temporary) use "`!mpoa reloadmpo`".

## De/activate counters
To de/activate counters use "`!mpoa activate *counter*`" (you can also use "enable", "disable" and "deactivate", same result as it just does the opposite of what the counter already is.)  
A list of all possible counters: "happening" or "hap"; "minigame" or "mini"; "redspace" or "red"; "running" or "run"; "shopping" or "shop"; "orb"; "candy"; "spinspace" or "spin"; "ztar" or "miniztar" or "minus"; "specialdiceblock" or "specialdice" or "dice".

## Highlighting
With this you can de/activate highlight and change the color of it: "`!mpoa highlight *on/off/color*`"  
Use "on" to activate it and "off" to deactivate it. Use a HTML color (#FFFFFF) to change the color, it needs to be HTML, anything else won't work. If the color breaks you likely entered something wrong, just enter a valid color again then.

## Background color
You can't deactivate greenscreen with this, only change the color of it with "`!mpoa backgroundcolor *color*`" (instead of "backgroundcolor" you can also use "background", "bgcolor" or "bg").  
As highlighting, this also requires HTML color (#FFFFFF), anything else won't work. And again, if the color breaks just enter a valid color again.

## Use ? for a coin star tie
To use a ? instead of showing multiple characters for a tie, use "`!mpoa changetie`", it automatically changes it.

## De/activate commands
To deactivate certain command responses, use "`!mpoa activatecmd *command* *on/off*`" (Instead of "activatecmd" you can also use "deactivatecmd", "enablecmd", "disablecmd" or "cmd".  
"**command**" Select one of the following commands (the responses for each command is listed in the MPO settings, helps understanding this): "all" (this deactivates responses altogether, doesn't matter how other commands are set up), "connected" (this isn't affected by the previous one), "help", "completed", "error" or "invalid", "lastmissing" or "missing", "nopermission" or "noperm".  
"**on/off**" Write "on" or "off" to either de- or activate a command.

## Add users/admins
Note: This saves users permanently and uses cookies.  
Use "`!mpoa adduser *user*`" to add a user to the user whitelist. Use "`!mpoa addadmin *user*`" to add a user to the admin list.