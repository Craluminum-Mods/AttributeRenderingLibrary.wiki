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

For blocks with custom rotation that doesn't rotate shape with `Shape.rotateY`, you need to create your own behavior that inherits `BlockBehaviorShapeTexturesFromAttributes`, then override `GetRotation` (e.g. if your block [has rotation like MeshAngle from BlockEntityGroundStorage](https://github.com/anegostudios/vssurvivalmod/blob/099f168f61b1bcab1ea98170e621081f04767840/BlockEntity/BEGroundStorage.cs#L154)).

## JSON part

All possible properties that can be used in the JSON part are described on the [Attributes and behavior properties](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Attributes-and-behavior-properties) page.

If block uses the following vanilla behaviors, you need to replace them with modded behaviors:
- `HorizontalOrientable` => `AttributeRenderingLibrary.HorizontalOrientable`
- `HorizontalAttachable` => `AttributeRenderingLibrary.HorizontalAttachable`
- `NWOrientable` => `AttributeRenderingLibrary.NWOrientable`


### class

If your block has no class, set the following class:

```json
"class": "BlockGeneric"
```

### entityBehaviors
In `entityBehaviors: [ ]` (add one if there is none), add the following behavior:
```jsonc
// it is very important to add this behavior, even if no properties needed
{ "name": "AttributeRenderingLibrary.ShapeTexturesFromAttributes" }
```

### behaviors
In `behaviors: [ ]` (add one if there is none), add the following behavior:
```jsonc
{
    "name": "AttributeRenderingLibrary.BlockShapeTexturesFromAttributes",
    "properties": {}
}
```

### creativeInventoryStacks

You have two ways to add your items to creative inventory and handbook:
- use [GenerateCreativeStacks behavior](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Attributes-(GenerateCreativeStacks-collectible-behavior))
- add `creativeInventoryStacks: [ ]` and do the following (just an example):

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
