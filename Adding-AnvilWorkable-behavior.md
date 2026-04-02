> Make sure to familiarize yourself with the library's syntax: [Attribute‐based Matching](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Attribute%E2%80%90based-Matching)

Allows to use item/block on an anvil as an ingredient for smithing recipes.

Add the following behavior:

```jsonc
"behaviors": [
    {
        "name": "AttributeRenderingLibrary.AnvilWorkable",
        "properties": {
            // add properties here
        }
    }
]
```

# properties

> NOTE: Everything listed below can only be used in behavior's own `properties`

<details><summary>WorkableTemperature</summary>

Minimum temperature this item should have to be able to smith with it on an anvil.

Example:
```json
"workableTemperature": {
    "key-value": 500,
    "key2-value2": 700
}
```
</details>
<details><summary>HelveWorkableMode</summary>

Determines whether this item can be automated with a helve hammer.

Possible values:
- `NotWorkable`,
- `FullyWorkable`,
- `TestSufficientVoxelsWorkable`

Example:
```json
"helveWorkableMode": {
    "key-value": "NotWorkable",
    "key2-value2":"FullyWorkable"
}
```
</details>
<details><summary>RequiresAnvilTier</summary>

Minimum anvil tier required to be able to work with this item.

Example:
```json
"requiresAnvilTier": {
    "key-value": 1,
    "key2-value2": 2
}
```
</details>
<details><summary>Metal</summary>

Determines what metal type output stack should have.

> NOTE: specified metal variant should exist for both `game:workitem` and `game:ingot` items

Example:
```json
"metal": {
    "key-value": "copper",
    "key2-value2": "iron"
}
```
</details>
<details><summary>Size</summary>

The size of the item in voxels that will be on an anvil;

> It is recommended to stay within 16x8x16 boundaries.

Example:
```json
"size": {
    "key-value": { "x": 7, "y": 2, "z": 3 },
    "key2-value2": { "x": 7, "y": 1, "z": 3 }
}
```
</details>
<details><summary>Offset</summary>

The offset of the item in voxels that determines where exactly it will be placed on anvil.

> It is recommended to stay within 6-8 for X or Y offset.

Example:
```json
"offset": {
    "key-value": { "x": 4, "y": 6 },
    "key2-value2": { "x": 4, "y": 6 }
}
```
</details>