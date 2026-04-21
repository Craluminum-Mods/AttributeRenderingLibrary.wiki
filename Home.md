> [!Note]
> Documentation is up-to-date for library version 3.0.0-pre.9

> [!Important]
> Make sure to check these pages first
> * [Attribute‐based Matching](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Attribute%E2%80%90based-Matching)
> * [Attributes and properties](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Attributes-and-properties)
> * [List of classes and behaviors](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/List-of-classes-and-behaviors)

## JSON Examples
### Items
* [Attribute-based item](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Adding-support-for-modded-items-using-behavior) (using behavior) - **Recommended**
* [Attribute-based item](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Adding-support-for-modded-items-using-Item-class) (using class) - **Optional**
### Blocks
* [Attribute-based block](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Adding-support-for-modded-blocks-using-behavior) (using behavior) - **Recommended**
### Storage
* [Attribute‐based backpack](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Adding-HeldBag-behavior)
* [Attribute‐based displayable properties](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Adding-DisplayableProps-behavior)
### Crafting
* [Grid recipe](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Example-GridRecipe) example
* [Attribute‐based ground stored processable](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Adding-GroundStoredProcessable-behavior)
* [Attribute‐based smithing ingredient](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Adding-AnvilWorkable-behavior)
### Other examples
* [Adding attribute-based items to creative inventory](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Example-CreativeInventoryStacks)
* [Attribute-based custom transforms](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Adding-CustomTransform-behavior)
* [Attribute‐based food tags](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Adding-FoodTags-behavior)
* [Attribute‐based healing item](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Adding-HealingItem-behavior)

## NuGet

> If you are JSON modder, skip this

[CraluminumMods.VintageStory.AttributeRenderingLibrary](https://www.nuget.org/packages/CraluminumMods.VintageStory.AttributeRenderingLibrary)

To reference the library in the code mod, add the following to your `.csproj` file:
```xml
<ItemGroup>
    <PackageReference Include="CraluminumMods.VintageStory.AttributeRenderingLibrary" Version="3.0.0-pre.9" PrivateAssets="all" />
</ItemGroup>
```