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

There are two ways to add attribute-typed items to creative inventory and handbook:
- use [GenerateCreativeStacks behavior](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Attributes-(GenerateCreativeStacks-collectible-behavior))
- use example below

```jsonc
// adds our item to creative inventory and handbook
"creativeInventoryStacks": [
    {
        // default creative tabs
        "tabs": ["general", "decorative"],
        "stacks": [
            // in this case, we add our item with all possible wood types, but we can make our item have more types, for example:
            // "types": {
            //    "wood": "birch",
            //    "stone": "granite",
            //    "metal": "iron"
            // }

            { "type": "item", "code": "myitem", "attributes": { "types": { "wood": "birch" } } },
            { "type": "item", "code": "myitem", "attributes": { "types": { "wood": "oak" } } },
            { "type": "item", "code": "myitem", "attributes": { "types": { "wood": "maple" } } },
            { "type": "item", "code": "myitem", "attributes": { "types": { "wood": "pine" } } },
            { "type": "item", "code": "myitem", "attributes": { "types": { "wood": "acacia" } } },
            { "type": "item", "code": "myitem", "attributes": { "types": { "wood": "kapok" } } },
            { "type": "item", "code": "myitem", "attributes": { "types": { "wood": "baldcypress" } } },
            { "type": "item", "code": "myitem", "attributes": { "types": { "wood": "larch" } } },
            { "type": "item", "code": "myitem", "attributes": { "types": { "wood": "redwood" } } },
            { "type": "item", "code": "myitem", "attributes": { "types": { "wood": "ebony" } } },
            { "type": "item", "code": "myitem", "attributes": { "types": { "wood": "walnut" } } },
            { "type": "item", "code": "myitem", "attributes": { "types": { "wood": "purpleheart" } } }
        ]
    }
]
```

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
