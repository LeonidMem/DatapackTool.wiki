# Source code
## `pack.mcmeta`
```json
{
   "pack": {
      "pack_format": 9,
      "description": "Example DTool datapack | v%version%"
   }
}
```

## `data/example/functions/load.mcfunction`
```
# Add this function to the "minecraft:load" functions' tag
#$ tag minecraft:load

# Set variables
#! set message Thanks for installing! This datapack was made with DTool!

# You can use % in "set" command or not - it won't affect anything
#! set %color% green

tellraw @a {"text":"%message%","color":"%color%"}

# If you didn't set the variable, the compiler won't change anything
say %unset_variable%

scoreboard objectives add example.timer dummy
```

## `data/example/functions/tick.mcfunction`
```
# Add this function to the "minecraft:tick" functions' tag
#$ tag minecraft:tick

# Creating the timer, so all heavy calculations will be called once in two seconds
scoreboard players add *timer example.timer 1

# Just common execute, but more readable and optimized
#! execute if score *timer example.timer matches 40.. { 

    scoreboard players set *timer example.timer 0

    #! execute as @e[tag=!example.checked] {

        say I am a new mob here!

        #! execute if entity @s[type=zombie] {

            item replace entity @s armor.head with white_stained_glass
            item replace entity @s armor.chest with iron_chestplate
            item replace entity @s armor.legs with iron_leggings
            item replace entity @s armor.feet with iron_boots

        #! }

        #! execute if entity @s[type=skeleton] {

            item replace entity @s armor.head with yellow_stained_glass
            item replace entity @s armor.chest with golden_chestplate
            item replace entity @s armor.legs with golden_leggings
            item replace entity @s armor.feet with golden_boots

        #! }

        #! execute if entity @s[type=pig] {

            attribute @s generic.movement_speed base set 1
            attribute @s generic.max_health base set 2

        #! }

    #! }

#! }
```

# Compiled code
## `pack.mcmeta`
```json
{
   "pack": {
      "pack_format": 7,
      "description": "Example DTool datapack"
   }
}
```

## `data/minecraft/tags/functions/load.json`
```json
{"values":["example:load"]}
```

## `data/minecraft/tags/functions/tick.json`
```json
{"values":["tick"]}
```

## `pack.mcmeta`
```json
{
   "pack": {
      "pack_format": 7,
      "description": "Example DTool datapack"
   }
}
```

## `data/example/functions/load.mcfunction`
```
tellraw @a {"text":"Thanks for installing! This datapack was made with DTool!","color":"green"}
say %unset_variable%
scoreboard objectives add example.timer dummy
```

## `data/example/functions/tick.mcfunction`
```
scoreboard players add *timer example.timer 1
execute if score *timer example.timer matches 40.. run function example:tick32706188
```

## `data/example/functions/example/tick32706188.mcfunction`
```
scoreboard players set *timer example.timer 0
execute as @e[tag=!example.checked] run function example:tick32706188-219109377
```

## `data/example/functions/example/tick32706188-219109377.mcfunction`
```
say I am a new mob here!
execute if entity @s[type=zombie] run function example:tick32706188-219109377-1630125102
execute if entity @s[type=skeleton] run function example:tick32706188-219109377-145428424
execute if entity @s[type=pig] run function example:tick32706188-219109377159562945
```

## `data/example/functions/example/tick32706188-219109377-1630125102.mcfunction`
```
item replace entity @s armor.head with white_stained_glass
item replace entity @s armor.chest with iron_chestplate
item replace entity @s armor.legs with iron_leggings
item replace entity @s armor.feet with iron_boots
```

## `data/example/functions/example/tick32706188-219109377-145428424.mcfunction`
```
item replace entity @s armor.head with yellow_stained_glass
item replace entity @s armor.chest with golden_chestplate
item replace entity @s armor.legs with golden_leggings
item replace entity @s armor.feet with golden_boots
```

## `data/example/functions/example/tick32706188-219109377159562945.mcfunction`
```
attribute @s generic.movement_speed base set 1
attribute @s generic.max_health base set 2
```