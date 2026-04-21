> [!Note]
> Documentation is up-to-date for library version 3.0.0-pre.12

> [!Important]
> Make sure to check these pages first
> * [Attribute‐based Matching](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Attribute%E2%80%90based-Matching)
> * [Attributes and properties](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Attributes-and-properties)
> * [List of classes and behaviors](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/List-of-classes-and-behaviors)

## JSON Examples
* Item
    * [using behavior](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Adding-support-for-modded-items-using-behavior) - **Recommended**
    * [using class](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Adding-support-for-modded-items-using-Item-class) - **Optional**
* Block
    * [using behavior](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Adding-support-for-modded-blocks-using-behavior) - **Recommended**
* Crafting
    * [Grid recipe](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Example-GridRecipe)
    * [Ground stored processable](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Adding-GroundStoredProcessable-behavior)
    * [Smithing ingredient](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Adding-AnvilWorkable-behavior)
* Other
    * [Adding attribute-based items to creative inventory](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Example-CreativeInventoryStacks)
    * [Backpack](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Adding-HeldBag-behavior)
    * [Displayable properties](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Adding-DisplayableProps-behavior)
    * [Custom transforms](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Adding-CustomTransform-behavior)
    * [Food tags](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Adding-FoodTags-behavior)
    * [Healing item](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Adding-HealingItem-behavior)

## NuGet

> If you are JSON modder, skip this

[CraluminumMods.VintageStory.AttributeRenderingLibrary](https://www.nuget.org/packages/CraluminumMods.VintageStory.AttributeRenderingLibrary)

To reference the library in the code mod, add the following to your `.csproj` file:
```xml
<ItemGroup>
    <PackageReference Include="CraluminumMods.VintageStory.AttributeRenderingLibrary" Version="3.0.0-pre.12" PrivateAssets="all" />
</ItemGroup>
```