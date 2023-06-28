## How Do I setup NPC?
1. Install the datapack!
2. OP'd player will have do command: <b>"/function loot_npc:commands/build"</b> to place down minigame. It's directional based.
3. If you make a mistake do <b>NOT</b> punch chests or NPC just use following command: <b>"/function loot_npc:commands/remove"</b> and stand 1-3 blocks next to NPC.
4. <b>Player's can type command</b> or <b>Optional get a "command block"</b> and paste this code inside: <b>"/execute as @p at @s run trigger trade_loot_npc"</b>
5. If you go with optional route place it infront villager on ground with pressure plate ontop command block.

## Server Operator Commands:
* <b>/function loot_npc:commands/build</b> - Builds a chest minigame player directional based.
* <b>/function loot_npc:commands/remove</b> - Stand (1-2) blocks near NPC to remove all custom data summoned.
* <b>/function #loot_npc:uninstall</b> - Removes all scoreboard and displays command remove rest datapack.


## Player Commands:
* <b>/trigger trade_loot_npc</b> - (Required stand 1-2 Blocks near NPC) Then command, takes 1 <b>"minecraft:gold_block"</b> from player to allow them play game.
