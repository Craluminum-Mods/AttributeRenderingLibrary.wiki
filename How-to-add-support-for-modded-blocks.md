## Code part


***

If your mod is purely content, skip this part to [JSON part](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/How-to-add-support-for-modded-blocks/_edit#json-part).

***


Your `BlockEntity` class shouldn't override `OnTesselation` at all or at least [should do it the same way as BlockEntityDisplay does](https://github.com/anegostudios/vssurvivalmod/blob/099f168f61b1bcab1ea98170e621081f04767840/BlockEntity/BEContainerDisplay.cs#L311-L324), which is, always call the following method:
```cs
return base.OnTesselation(mesher, tessThreadTesselator);
```

If your block has custom rotation without using `Shape.rotateY` or similar, then you need to create your own behavior that inherits `BlockBehaviorShapeTexturesFromAttributes` and override `GetRotation` (e.g. if your block [has rotation like MeshAngle from BlockEntityGroundStorage](https://github.com/anegostudios/vssurvivalmod/blob/099f168f61b1bcab1ea98170e621081f04767840/BlockEntity/BEGroundStorage.cs#L154)).

## JSON part
