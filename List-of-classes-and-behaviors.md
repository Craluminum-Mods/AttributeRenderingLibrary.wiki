> [!Note]
> Documentation is up-to-date for library version 3.1.0

Here are listed all classes and behaviors that are implemented in the library.

<table>
  <tbody>
    <tr>
      <th>Term</th>
      <th>Definition</th>
    </tr>
    <tr>
        <td>Item</td>
        <td>Used as "class" in JSON</td>
    </tr>
    <tr>
        <td>CollectibleBehavior</td>
        <td>Added to "behaviors" in JSON</td>
    </tr>
    <tr>
        <td>BlockBehavior</td>
        <td>Added to "behaviors" in JSON</td>
    </tr>
    <tr>
        <td>BlockEntityBehavior</td>
        <td>Added to "entityBehaviors" in JSON</td>
    </tr>
  </tbody>
</table>

| Name																	| Type						| Properties																														| Used for			|
| ---------------------------------------------------------------------	| ------------------------- | --------------------------------------------------------------------------------------------------------------------------------- | -----------------	|
|AttributeRenderingLibrary.ShapeTexturesFromAttributes		            |CollectibleBehavior        |[properties](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Attributes-and-properties)				            |Items			    |
|AttributeRenderingLibrary.ItemShapeTexturesFromAttributes	            |Item				        |[attributes](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Attributes-and-properties)				            |Items			    |
|AttributeRenderingLibrary.BlockShapeTexturesFromAttributes	            |BlockBehavior		        |[properties](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Attributes-and-properties)				            |Blocks			    |
|AttributeRenderingLibrary.ShapeTexturesFromAttributes		            |BlockEntityBehavior        |no properties																											            |Blocks			    |
|AttributeRenderingLibrary.WearableAttachment				            |CollectibleBehavior        |[properties](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Wearable-behavior-properties)			            |Items			    |
|AttributeRenderingLibrary.Wearable							            |CollectibleBehavior        |[properties](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Wearable-behavior-properties)			            |Items			    |
|AttributeRenderingLibrary.CustomTransform					            |CollectibleBehavior        |[properties](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Adding-CustomTransform-behavior)		            |Items / Blocks	    |
|AttributeRenderingLibrary.HeldBag							            |CollectibleBehavior        |[properties](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Adding-HeldBag-behavior)				            |Items / Blocks	    |
|AttributeRenderingLibrary.DisplayableProps					            |CollectibleBehavior        |[properties](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Adding-DisplayableProps-behavior)		            |Items / Blocks	    |
|AttributeRenderingLibrary.FoodTags							            |CollectibleBehavior        |[properties](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Adding-FoodTags-behavior)				            |Items / Blocks	    |
|AttributeRenderingLibrary.HealingItem						            |CollectibleBehavior        |[properties](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Adding-HealingItem-behavior)			            |Items / Blocks	    |
|AttributeRenderingLibrary.GroundStoredProcessable			            |CollectibleBehavior        |[properties](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Adding-GroundStoredProcessable-behavior)            |Items / Blocks	    |
|AttributeRenderingLibrary.AnvilWorkable					            |CollectibleBehavior        |[properties](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Adding-AnvilWorkable-behavior)			            |Items / Blocks	    |
|AttributeRenderingLibrary.Handbook		                                |CollectibleBehavior        |[properties](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Handbook-behavior-properties)                       |Items / Blocks	    |
|AttributeRenderingLibrary.GenerateCreativeStacks			            |CollectibleBehavior        |[properties](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Adding-GenerateCreativeStacks-behavior)	            |Items / Blocks	    |

Obsolete classes and behaviors:

| Name																	| Type						| Properties																														| Used for			|
| ---------------------------------------------------------------------	| ------------------------- | --------------------------------------------------------------------------------------------------------------------------------- | -----------------	|
|AttributeRenderingLibrary.HorizontalOrientable				            |BlockBehavior		        |[properties](https://wiki.vintagestory.at/Modding:HorizontalOrientable_behavior)										            |Blocks			    |
|AttributeRenderingLibrary.HorizontalAttachable				            |BlockBehavior		        |[properties](https://wiki.vintagestory.at/Json_block_behaviors_horizontalattachable)									            |Blocks			    |
|AttributeRenderingLibrary.NWOrientable						            |BlockBehavior		        |[properties](https://wiki.vintagestory.at/Json_block_behaviors_NWOrientable)											            |Blocks			    |
