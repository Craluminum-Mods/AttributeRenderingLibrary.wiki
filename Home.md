# Attribute Rendering Library (ARL)

Welcome to the **Attribute Rendering Library** documentation. This library provides a standardized way to efficiently handle large amounts of item/block variants in Vintage Story.

> [!Note]
> Documentation is up-to-date for library version **3.0.0-pre.12**

## 🚀 Getting Started
If you are new to the library, please read the following page in order to understand how library works:
1. [Attribute‐based Matching](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Attribute%E2%80%90based-Matching) — *The library's syntax*

For all implemented features, check the following pages:
1. [Attributes and Properties](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Attributes-and-properties) — *Implemented attributes and properties that can be used in classes and behaviors*
2. [List of Classes and Behaviors](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/List-of-classes-and-behaviors) — *All JSON classes and behaviors added by the library*

## 🛠️ JSON Implementation Examples
Common templates for adding support to your mod:

### Items & Blocks
* **Items:** [using behavior](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Adding-support-for-modded-items-using-behavior) (**Recommended**) | [using class](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Adding-support-for-modded-items-using-Item-class)
* **Blocks:** [using behavior](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Adding-support-for-modded-blocks-using-behavior) (**Recommended**)

### Recipes & Crafting
* [Grid Recipes](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Example-GridRecipe)
* [Smithing Ingredients](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Adding-AnvilWorkable-behavior)
* [Ground Storable Processing](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Adding-GroundStoredProcessable-behavior)

### Specific Features
* [Adding Attribute-based Items to Creative Inventory](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Example-CreativeInventoryStacks)
* [Custom Transforms](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Adding-CustomTransform-behavior)
* [Displayable Properties](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Adding-DisplayableProps-behavior)
* [Backpacks](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Adding-HeldBag-behavior)
* [Healing Properties](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Adding-HealingItem-behavior)
* [Food Tags](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Adding-FoodTags-behavior)

## For code modders

> [!Tip]
> If you are only doing JSON modding, you can skip this section.

To use this library in your code mod, add the [NuGet package](https://www.nuget.org/packages/CraluminumMods.VintageStory.AttributeRenderingLibrary):
```
dotnet add package CraluminumMods.VintageStory.AttributeRenderingLibrary --version 3.0.0-pre.12
```

**Or manually edit your .csproj:**
```xml
<ItemGroup>
    <PackageReference Include="CraluminumMods.VintageStory.AttributeRenderingLibrary" Version="3.0.0-pre.12" PrivateAssets="all" />
</ItemGroup>
```