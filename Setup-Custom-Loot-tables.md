## Adding Entity Loot Columns:
Go to the directory: "**data -> loot_npc -> entities -> rng_prize.mcfunction**"

**If you wanna add more loot columns just add following code below:**
* summon minecraft:marker ~ ~ ~ {CustomNameVisible:1b,CustomName:"{\"text\": \"4\"}",Tags:["4","lnc_reward"]}
* summon minecraft:marker ~ ~ ~ {CustomNameVisible:1b,CustomName:"{\"text\": \"5\"}",Tags:["5","lnc_reward"]}
* summon minecraft:marker ~ ~ ~ {CustomNameVisible:1b,CustomName:"{\"text\": \"6\"}",Tags:["6","lnc_reward"]}

### Tags at end are reward columns.
Tags pull the data from loot table below. <br>
<b>["4","lnc_reward"], ["5","lnc_reward"], ["6","lnc_reward"]</b>

## Adding Custom Loot tables:
Go to the directory: "**data -> loot_npc -> loot.mcfunction**"

### Adding Loot Commands Example,
* execute if entity @e[type=minecraft:marker,tag=rnd_reward,tag=3,distance=0..2] run give @s minecraft:gold_ingot 1 

### Tag is where column pulling "4,5,6":
* execute if entity @e[type=minecraft:marker,tag=rnd_reward,tag=4,distance=0..2] run <b>[Command]</b>
* execute if entity @e[type=minecraft:marker,tag=rnd_reward,tag=5,distance=0..2] run <b>[Command]</b>
* execute if entity @e[type=minecraft:marker,tag=rnd_reward,tag=6,distance=0..2] run <b>[Command]</b>

