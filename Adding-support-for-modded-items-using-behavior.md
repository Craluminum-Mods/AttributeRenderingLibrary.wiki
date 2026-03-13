> Make sure to familiarize yourself with the library's syntax: [Attribute‐based Matching](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Attribute%E2%80%90based-Matching)

## JSON part

All possible properties/attributes that can be used in the JSON part can be found [here](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Attributes-and-properties).

Add the following behavior:

```jsonc
"behaviors": [
    {
        "name": "AttributeRenderingLibrary.ShapeTexturesFromAttributes",
        "properties": {
            // add properties here
        }
    }
]
```

### creativeInventoryStacks

[Example](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Example-CreativeInventoryStacks)

### how to add recipe for your item

Example:

```jsonc
[
    {
        "ingredientPattern": "PPP",
        "ingredients": {
            "P": { "type": "item", "code": "game:plank-*", "name": "wood" }
        },
        "width": 3,
        "height": 1,
        "output": {
            "type": "item",
            "code": "myitem",
            // the important part is to include attributes with desired types
            "attributes": {
                "types": {
                    "wood": "{wood}"
                }
            }
        }
    },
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
            "type": "item",
            "code": "myitem",
            // the important part is to include attributes with desired types
            "attributes": {
                "types": {
                    "wood": "{wood}",
                    "metal": "{metal}",
                    "stone": "{stone}"
                }
            }
        }
    }
]
```
