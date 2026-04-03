> [!Important]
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

> [!Note]
> Everything listed below can only be used in behavior's own `properties`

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

> [!Warning]
> The specified metal variant should exist for both base game items:
> - `game:workitem`
> - `game:ingot`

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

> [!Caution]
> Make sure to stay within 16x6x16 boundaries.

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

> [!Caution]
> Only use values within 6-8 for X or Y offset, otherwise voxels might get placed outside of working area.

Example:
```json
"offset": {
    "key-value": { "x": 6, "y": 6 },
    "key2-value2": { "x": 8, "y": 6 }
}
```
</details>