There are two kinds of twitch commands:
- The normal ones that update counters. Starts with !mpo.
- The admin ones that update settings. Starts with !mpo**a**.
Users need to have the right permissions to use these, users on the normal whitelist can only use the normal commands while admins can use both of them.

## Normal commands (counters)
All normal ones are built like this: "`!mpo *counter* *player* *action*`".  
"counter" defines which counter should be updated. Possible attributes (if you only saw MPO on-stream you should check out it out as it helps to better understand this):  
"happening" or "hap"; "minigame" or "mini"; "redspace" or "red"; "running" or "run"; "shopping" or "shop"; "orb"; "candy"; "spinspace" or "spin"; "ztar" or "miniztar" or "minus"; "specialdiceblock" or "specialdice" or "dice".  

"player" defines which player should be updated. Possible values are "1", "2", "3", "4".  

"action" defines what should be done. Start it with "p" or "+" to add a certain amount to them, start with "m" or "-" to subract a certain amount. Both should be immediately followed by a number: "p10" to add 10 and "-4" to subtract 4.  
Only use a number without a p, +, m, - in front of it to set the counter to a certain amount: Use "20" to set the counter to 20.  

### Examples
"!mpo happening 3 +1": Adds one to the happening counter for player 3.  
"!mpo mini 2 +14": Adds 14 to the minigame counter for player 2.  
"!mpo spin 4 p1": Adds 1 to the spin space counter for player 4.  
"!mpo run 1 27": Sets the running counter to 27 for player 1.

## Normal Commands (Current Turn & Coin Star)
Current turn (max turn can only be changed by admins) & coin star work slightly different:

Current turn works like this: "`!mpo turn *action*`" (instead of "turn" you can also use "curturn" or "currentturn").  
Actions work the same way as it did previously: "+1" to add one, "-2" to subtract two and "5" to set it to 5.

Coin star works like this: "`!mpo coin *action* *character(s)*`" (Instead of "coin" you can also use "coinstar")  
Actions work the same way as it did previously: "+10" to add ten, "-5" to subtract five and "53" to set it to 53.  
For "character(s)" you just enter all players that got the coin star with a space in between like "1 2 4" for players 1, 2 and 4.

### Examples
"!mpo curturn p1" Adds 1 to the turn counter.  
"!mpo currentturn 5" Sets the turn counter to 5.

"!mpo coin p10 1": Adds ten coins and sets player one as the player with the coin star.  
"!mpo coinstar p0 1 3 4": Adds no coins and sets player 1, 3 and 4 as the players with the coin star.