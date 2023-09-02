##  Fields

Field | Default | Description
------|---------|------------
`location_key` | `location` | The location of the block the item was dropped on. Also mapped as `<location_key>_x`, `<location_key>_y` and `<location_key>_z`, indicating the X, Y and Z coordinates respectively.
`item_key` | `item` | The item that was dropped by the Allay.

##  Examples

```json
"criterion name": {
    "trigger": "minecraft:allay_dropped_on_block",
    "advancement-macros:mapping": {
        "location_key": "dropped_on_block",
        "item_key": "dropped_item"
    }
}
```
This example is a criterion that uses the `minecraft:allay_dropped_on_block` criterion trigger with function macros named `dropped_on_block` and `dropped_item` for its location of the block the item was dropped on and the dropped item respectively.