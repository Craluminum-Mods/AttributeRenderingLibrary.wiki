> [!Important]
> Make sure to familiarize yourself with the library's syntax: [Attribute‐based Matching](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Attribute%E2%80%90based-Matching)

# Code part
> [!Note]
> If your mod is purely content or your block uses VariantGroups for rotations, then skip to JSON part below.

<details>
<summary>Click here to see tutorial for code part</summary>

If block implements custom `Block` class, it should inherit from BlockGeneric, otherwise collisions, selections and decals won't work properly.
For example:
```cs
public class MyBlock : BlockGeneric
```
`BlockEntity` class shouldn't override `OnTesselation` at all, or at least [should do it the same way as BlockEntityDisplay does](https://github.com/anegostudios/vssurvivalmod/blob/099f168f61b1bcab1ea98170e621081f04767840/BlockEntity/BEContainerDisplay.cs#L311-L324), which means, it should always call the following method in the end:
```cs
return base.OnTesselation(mesher, tessThreadTesselator);
```

> [!Warning]
> For blocks with custom rotation that doesn't rotate shape with `Shape.rotateY`, you need to create your own behavior that inherits `BlockBehaviorShapeTexturesFromAttributes`, then override `GetRotation` (e.g. if your block [has rotation like MeshAngle from BlockEntityGroundStorage](https://github.com/anegostudios/vssurvivalmod/blob/099f168f61b1bcab1ea98170e621081f04767840/BlockEntity/BEGroundStorage.cs#L154)).

</details>

# JSON part

For all possible properties/attributes that can be used in the JSON part, see [Attributes and properties](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Attributes-and-properties).

Set the following class if you need custom hitboxes and proper rendering of decal mesh:

```json
"class": "BlockGeneric"
```

> [!Important]
> Make sure to add the following block entity behavior:
> ```json
> "entityBehaviors": [
>     { "name": "AttributeRenderingLibrary.ShapeTexturesFromAttributes" }
> ]
> ```

Also add the following behavior:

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

> [!Warning]
> If block uses the following vanilla behaviors, you need to replace them with modded behaviors:
> - `HorizontalOrientable` => `AttributeRenderingLibrary.HorizontalOrientable`
> - `HorizontalAttachable` => `AttributeRenderingLibrary.HorizontalAttachable`
> - `NWOrientable` => `AttributeRenderingLibrary.NWOrientable`
>
> They should be added before `AttributeRenderingLibrary.BlockShapeTexturesFromAttributes`, not after!
>
> [Example](https://github.com/Craluminum-Mods/DanaCanCook/blob/56e9743a1158b831edef7c70277c29507e38dd3a/DanaCanCook/assets/danacancook/blocktypes/cuttingboard.json#L11-L28) 

[Adding the block to creative inventory and handbook](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Example-CreativeInventoryStacks)

[Adding recipe for the block](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Example-GridRecipe)