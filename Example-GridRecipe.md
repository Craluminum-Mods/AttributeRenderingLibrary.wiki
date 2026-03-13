Examples for adding recipes for your item/block.

> NOTE: In the example below we do this for block, for items you need to use `"type": "item"`

Example:

```json
[
    {
        "ingredientPattern": "PPP",
        "ingredients": {
            "P": { "type": "item", "code": "game:plank-*", "name": "wood" }
        },
        "width": 3,
        "height": 1,
        "output": {
            "type": "block",
            "code": "myblock",
            "attributes": {

                "types": {
                    "wood": "{wood}"
                }

            }
        }
    },
```

You can also make make output with mutliple types. Example:
```json
    {
        "ingredientPattern": "PSM",
        "ingredients": {
            "P": { "type": "item", "code": "game:plank-*", "name": "wood" },
            "S": { "type": "item", "code": "game:stone-*", "name": "stone" },
            "M": { "type": "item", "code": "game:ingot-*", "name": "metal" }
        },
        "width": 3,
        "height": 1,
        "output": {
            "type": "block",
            "code": "myblock",
            "attributes": {

                "types": {
                    "wood": "{wood}",
                    "stone": "{stone}",
                    "metal": "{metal}"
                }

            }
        }
    }
]
```