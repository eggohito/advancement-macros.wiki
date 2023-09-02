Advancement Macros provides unique macro mappings for each vanilla criterion trigger by default, which can be customized in the `advancement-macros:mapping` field of a criterion inside an advancement. The data, passed by the criterion trigger, will be put in an NBT compound named after the criterion *(after replacing [illegal resource location characters](https://minecraft.fandom.com/wiki/Resource_location#Legal_characters) with an underscore (`_`))*

Here's an example of an advancement that has a single criterion, named `example_criterion`, that would have its block position and item data put into the `example_criterion` NBT compound and its function macros be renamed to `place_location` and `used_item` respectively:
```json
{
    "criteria": {
        "example_criterion": {
            "trigger": "minecraft:placed_block",
            "advancement-macros:mapping": {
                "location_key": "place_location",
                "item_key": "used_item"
            },
            "conditions": {
                "location": [
                    {
                        "condition": "minecraft:block_state_property",
                        "block": "minecraft:grass_block"
                    }
                ]
            }
        }
    },
    "rewards": {
        "function": "example:reward_function"
    }
}
```
<br>
<br>

...which can then be used like so:
<br>
`data/example/functions/reward_function.mcfunction`
```haskell
$function example:reward_function/example_criterion $(example_criterion)
```

`data/example/functions/reward_function/example_criterion.mcfunction`
```haskell
$title @s actionbar {"text": "You placed a block at $(place_location)"}

$setblock $(place_location_x) ~ $(place_location_z) minecraft:glass
```
