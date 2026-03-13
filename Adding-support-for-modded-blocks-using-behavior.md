> Make sure to familiarize yourself with the library's syntax: [Attribute‐based Matching](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Attribute%E2%80%90based-Matching)

## Code part
> If your mod is purely content or your block uses VariantGroups for rotations, then skip to JSON part below.

If block implements custom `Block` class, it should inherit from BlockGeneric, otherwise collisions, selections and decals won't work properly.
For example:
```cs
public class MyBlock : BlockGeneric
```
`BlockEntity` class shouldn't override `OnTesselation` at all, or at least [should do it the same way as BlockEntityDisplay does](https://github.com/anegostudios/vssurvivalmod/blob/099f168f61b1bcab1ea98170e621081f04767840/BlockEntity/BEContainerDisplay.cs#L311-L324), which means, it should always call the following method in the end:
```cs
return base.OnTesselation(mesher, tessThreadTesselator);
```

> For blocks with custom rotation that doesn't rotate shape with `Shape.rotateY`, you need to create your own behavior that inherits `BlockBehaviorShapeTexturesFromAttributes`, then override `GetRotation` (e.g. if your block [has rotation like MeshAngle from BlockEntityGroundStorage](https://github.com/anegostudios/vssurvivalmod/blob/099f168f61b1bcab1ea98170e621081f04767840/BlockEntity/BEGroundStorage.cs#L154)).

## JSON part

All possible properties/attributes that can be used in the JSON part can be found [here](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Attributes-and-properties).

> NOTE: If block uses the following vanilla behaviors, you need to replace them with modded behaviors:
> - `HorizontalOrientable` => `AttributeRenderingLibrary.HorizontalOrientable`
> - `HorizontalAttachable` => `AttributeRenderingLibrary.HorizontalAttachable`
> - `NWOrientable` => `AttributeRenderingLibrary.NWOrientable`

### class

Set the following class if you need custom hitboxes and proper rendering of decal mesh:

```json
"class": "BlockGeneric"
```

### entityBehaviors

> NOTE: It is very important to add this behavior

Add the following block entity behavior:
```json
"entityBehaviors": [
    { "name": "AttributeRenderingLibrary.ShapeTexturesFromAttributes" }
]
```

### behaviors

Add the following behavior:

```jsonc
"behaviors": [
    {
        "name": "AttributeRenderingLibrary.BlockShapeTexturesFromAttributes",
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
// adds our block to creative inventory and handbook
"creativeInventoryStacks":  [
    {
        // default creative tabs
        "tabs": ["general", "decorative"],
        "stacks": [
            // in this case, we add our block with all possible wood types, but we can make our block have more types, for example:
            // "types": {
            //    "wood": "birch",
            //    "stone": "granite",
            //    "metal": "iron"
            // }

            { "type": "block", "code": "myblock", "attributes": { "types": { "wood": "birch" } } },
            { "type": "block", "code": "myblock", "attributes": { "types": { "wood": "oak" } } },
            { "type": "block", "code": "myblock", "attributes": { "types": { "wood": "maple" } } },
            { "type": "block", "code": "myblock", "attributes": { "types": { "wood": "pine" } } },
            { "type": "block", "code": "myblock", "attributes": { "types": { "wood": "acacia" } } },
            { "type": "block", "code": "myblock", "attributes": { "types": { "wood": "kapok" } } },
            { "type": "block", "code": "myblock", "attributes": { "types": { "wood": "baldcypress" } } },
            { "type": "block", "code": "myblock", "attributes": { "types": { "wood": "larch" } } },
            { "type": "block", "code": "myblock", "attributes": { "types": { "wood": "redwood" } } },
            { "type": "block", "code": "myblock", "attributes": { "types": { "wood": "ebony" } } },
            { "type": "block", "code": "myblock", "attributes": { "types": { "wood": "walnut" } } },
            { "type": "block", "code": "myblock", "attributes": { "types": { "wood": "purpleheart" } } }
        ]
    }
]
```

### how to add recipe for your block
Example:
```jsonc
[
    {
        "ingredientPattern": "PPP",
        "ingredients": {
            "P": { "type": "item", "code": "game:plank-*", "name": "wood" },
        },
        "width": 3,
        "height": 1,
        "output": {
            "type": "block",
            "code": "myblock", 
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
            "M": { "type": "item", "code": "game:ingot-*", "name": "metal" },
        },
        "width": 3,
        "height": 1,
        "output": {
            "type": "block",
            "code": "myblock", 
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
