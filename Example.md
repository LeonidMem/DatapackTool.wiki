# [Source code](https://github.com/LeonidMem/DatapackTool/tree/main/DatapackExample/source)

## `pack.mcmeta`
```json
{
   "pack": {
      "pack_format": 9,
      "description": "Example DTool datapack | v%version%"
   }
}
```

## `dtool/init.mcfunction`
```
#! globalset version 1.0.0

#! globalset steel_sword netherite_sword{display:{Name:'{"text":"Steel Sword","color":"red"}'},Enchantments:[{id:"sharpness",lvl:10}]}
```

## `data/example/functions/load.mcfunction`
```
# Add this function to the "minecraft:load" functions' tag
#$ tag minecraft:load

# Set variables
#! set message Thanks for installing! This datapack was made with DTool!
#! set color green

# Don't use % in "set" command, because it may be replaced with the value of this variable
#! set %color% red

tellraw @a {"text":"%message%","color":"%color%"}
# By the way, all variables are case insensitive, so you can use it like here:
tellraw @a {"text":"Current version: %version%","color":"%COLOR%"}

# If you didn't set the variable, the compiler won't change anything
say %unset_variable%

scoreboard objectives add example.timer dummy

# "Extended function" feature: you can

#% function example:raw_function Single word "or two and more, if there are quotes"

# "#%" means that next symbols should be uncommented
# It's useful when you use Visual Studio Code with extension for datapacks development and
# you don't want to see red error highlights
#% give @a %steel_sword%
```

## `data/example/function/raw_function.mcfunction`
```
# Ignore this file on compilation, so there won't be 'example:raw_function' in compiled datapack
#$ ignore

# The first argument is "Single"
say %0

# The second argument is "word"
say %1

# The third argument is "or two and more, if there are quotes"
say %2

# \% needs to avoid replacement of this percentage symbol as extended function argument
# \% will be replaced to % after compilation
say \%3
```


## `data/example/functions/tick.mcfunction`
```
# Add this function to the "minecraft:tick" functions' tag
#$ tag minecraft:tick

# Creating the timer, so all heavy calculations will be called once in two seconds

# Alias for 'scoreboard players add *timer example.timer 1':
#! var *timer example.timer +1

# Just common execute, but more readable and optimized
#! execute if score *timer example.timer matches 40.. {

    # Alias for 'scoreboard players set *timer example.timer 0':
    #! var *timer example.timer =0

    #! execute as @e[tag=!example.checked] {

        say I am a new mob here!

        #! execute if entity @s[type=zombie] {

            item replace entity @s armor.head with white_stained_glass
            item replace entity @s armor.chest with iron_chestplate
            item replace entity @s armor.legs with iron_leggings
            item replace entity @s armor.feet with iron_boots

            #% item replace entity @s weapon.mainhand with %steel_sword%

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

# [Compiled code](https://github.com/LeonidMem/DatapackTool/tree/main/DatapackExample/out)
## `pack.mcmeta`
```json
{
   "pack": {
      "pack_format": 9,
      "description": "Example DTool datapack | v1.0.0"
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

## `data/example/functions/load.mcfunction`
```
tellraw @a {"text":"Thanks for installing! This datapack was made with DTool!","color":"green"}
tellraw @a {"text":"Current version: 1.0.0","color":"green"}
say %unset_variable%
scoreboard objectives add example.timer dummy
function example:load-1709482948
give @a netherite_sword{display:{Name:'{"text":"Steel Sword","color":"red"}'},Enchantments:[{id:"sharpness",lvl:10}]}
```

## `data/example/functions/load-1709482948.mcfunction`
```
say Single
say word
say or two and more, if there are quotes
say %3
```

## `data/example/functions/raw_function.mcfunction`
Doesn't exist because it has parameter `#$ ignore`.

## `data/example/functions/tick.mcfunction`
```
scoreboard players add *timer example.timer 1
execute if score *timer example.timer matches 40.. run function example:tick-1195765738
```

## `data/example/functions/example/tick-1195765738.mcfunction`
```
scoreboard players set *timer example.timer 0
execute as @e[tag=!example.checked] run function example:tick-1195765738617309335
```

## `data/example/functions/example/tick-1195765738617309335.mcfunction`
```
say I am a new mob here!
execute if entity @s[type=zombie] run function example:tick-1195765738617309335-518387478
execute if entity @s[type=skeleton] run function example:tick-1195765738617309335-145428424
execute if entity @s[type=pig] run function example:tick-1195765738617309335159562945
```

## `data/example/functions/example/tick-1195765738617309335-518387478.mcfunction`
```
item replace entity @s armor.head with white_stained_glass
item replace entity @s armor.chest with iron_chestplate
item replace entity @s armor.legs with iron_leggings
item replace entity @s armor.feet with iron_boots
item replace entity @s weapon.mainhand with netherite_sword{display:{Name:'{"text":"Steel Sword","color":"red"}'},Enchantments:[{id:"sharpness",lvl:10}]}
```

## `data/example/functions/example/tick-1195765738617309335-145428424.mcfunction`
```
item replace entity @s armor.head with yellow_stained_glass
item replace entity @s armor.chest with golden_chestplate
item replace entity @s armor.legs with golden_leggings
item replace entity @s armor.feet with golden_boots
```

## `data/example/functions/example/tick-1195765738617309335159562945.mcfunction`
```
attribute @s generic.movement_speed base set 1
attribute @s generic.max_health base set 2
```