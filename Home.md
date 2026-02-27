[NuGet](https://www.nuget.org/packages/CraluminumMods.VintageStory.AttributeRenderingLibrary)

To reference the library in the code mod, add the following to your csproj file (use higher version if you need more features):
```xml
<ItemGroup>
    <PackageReference Include="CraluminumMods.VintageStory.AttributeRenderingLibrary" Version="2.8.0" PrivateAssets="all" />
</ItemGroup>
```
***
The approximate performance for: 34,012,224</span> ids / 18^6 variants:
<html><body>

<!--StartFragment-->

  | VariantGroups | Library
-- | -- | --
Load time (in seconds) | 5340.6 seconds | 1 ms
Object initialization | All at once | On demand

<!--EndFragment-->
</body>
</html>

***

# Important

* [Attribute‐based Matching](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Attribute%E2%80%90based-Matching)
* [Attributes and behavior properties](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Attributes-and-behavior-properties)

# Tutorials
## Items
* [Adding support for modded items](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Adding-support-for-modded-items-using-Item-class) (using Item class) - **Optional**
* [Adding support for modded items](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Adding-support-for-modded-items-using-behavior) (using behavior) - **Recommended**
* [Adding backpack behavior for modded items](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Adding-backpack-behavior-for-modded-items) (using behavior)
## Blocks
* [Adding support for modded blocks](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Adding-support-for-modded-blocks-using-behavior) (using behavior) - **Recommended**
## Other
* [Adding custom transform for items and blocks](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Adding-custom-transform-for-items-and-blocks) (using behavior)
* [Adding attribute-based items to the creative inventory](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Attributes-(GenerateCreativeStacks-collectible-behavior)) (using behavior)