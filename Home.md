Advancement Macros provides macro names that corresponds to the name of the fields of the criterion trigger found in a criterion's `conditions` JSON object as close as possible by default, which can be customized in the `advancement-macros:mapping` JSON object within a criterion of an advancement. 

The data of the criterion, which is provided by the criterion trigger, will then be put into an NBT compound named after the criterion with the characters that aren't `a-zA-Z0-9_` in its name replaced with an underscore. *(e.g: "Example Criterion" --> "Example_Criterion")*

---

Here's an example of an advancement that has a single criterion, named `example_criterion`, that uses the `minecraft:placed_block` criterion trigger. The block position and item data of the `minecraft:placed_block` criterion trigger will be put into the `example_criterion` NBT compound and will be mapped to `place_location` and `used_item` respectively:
<br>

`data/example/advancements/test.json`
```json
{
    "criteria": {
        "example_criterion": {
            "trigger": "minecraft:placed_block",
            "advancement-macros:mapping": {
                "location": "place_location",
                "item": "used_item"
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
# If your advancement only has one criterion, it's fine to pass the NBT data directly
$function example:reward_function/example_criterion $(example_criterion)

# Otherwise, you should check if the player has the criterion to avoid the reward function from stopping executing early
$execute if entity @s[advancements = {example:test = {example_criterion = true}}] run function example:reward_function/example_criterion $(example_criterion)
```

`data/example/functions/reward_function/example_criterion.mcfunction`
```haskell
$title @s actionbar {"text": "You placed a block at $(place_location)!"}

$setblock $(place_location_x) $(place_location_y) $(place_location_z) minecraft:glass
```
