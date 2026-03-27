> Make sure to familiarize yourself with the library's syntax: [Attribute‐based Matching](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Attribute%E2%80%90based-Matching)

Allows an item to be processed with the right mouse button when in ground storage.

Add the following behavior:

```jsonc
"behaviors": [
    {
        "name": "AttributeRenderingLibrary.GroundStoredProcessable",
        "properties": {
            // add properties here
        }
    }
]
```

# properties

> NOTE: Everything listed below can only be used in behavior's own `properties`

[Example / Available values](https://github.com/anegostudios/vssurvivalmod/blob/6a79fd8a9f9d344102f84bd9cdff91bf22afca59/CollectibleBehavior/BehaviorGroundStoredProcessable.cs#L38-L97)

<details><summary>ProcessTime</summary>

The amount of time, in seconds, it takes to process this item.

Example:
```json
"processTime": {
    "key-value": 5.0,
    "key2-value2": 4.0
}
```
</details>
<details><summary>ProcessedStacks</summary>

An array of drops for when the item is processed.

Example:
```json
"processedStacks": {
    "key-value": [
        {
            "type": "item",
            "code": "game:fish-raw",
            "quantity": { "avg": 9 }
        }
    ],
    "key2-value2": [
        {
            "type": "item",
            "code": "game:instrument-flute1",
            "quantity": { "avg": 1 }
        }
    ],
}
```
</details>
<details><summary>ProcessingSound</summary>

The sound to play whilst the object is being processed.

Example:
```json
"processingSound": {
    "key-value": "game:sounds/tool/groundcrafting/boneflute*",
    "key2-value2": "game:sounds/tool/groundcrafting/stonecrushing1"
}
```
</details>
<details><summary>ProcessingAnimationCode</summary>

The animation to play whilst the object is being processed. Needs to match an animation code on the Seraph.

Example:
```json
"processingAnimationCode": {
    "key-value": "knifescrape",
    "key2-value2": "knifescrape"
}
```
</details>
<details><summary>RemainingItem</summary>

The item to replace this one in ground storage after it is processed.

Example:
```json
"remainingItem": {
    "key-value": { "type": "item", "code": "game:hide-scraped-{size}" },
    "key2-value2": { "type": "item", "code": "game:paper-parchment" },
}
```
</details>
<details><summary>InteractionHelpCode</summary>

The code to use for the interaction help of this item.

Example:
```json
"interactionHelpCode": {
    "key-value": "blockhelp-processable-process",
    "key2-value2": "blockhelp-processable-process"
}
```
</details>
<details><summary>HandbookProcessIntoTitle</summary>

The title to use on the handbook page above a list of ___output items___.

Example:
```json
"handbookProcessIntoTitle": {
    "key-value": "groundstoredprocessesdesc-title",
    "key2-value2": "groundstoredprocessesdesc-title"
}
```
</details>
<details><summary>HandbookCreatedByTitle</summary>

The title to use on the handbook page above a list of ___input items___.

Example:
```json
"handbookCreatedByTitle": {
    "key-value": "handbook-createdby-groundstoredprocessing",
    "key2-value2": "handbook-createdby-groundstoredprocessing"
}
```
</details>
<details><summary>Tool</summary>

If set, then the given tool is required to process.

Example:
```json
"tool": {
    "key-value": "knife",
    "key2-value2": "shears"
}
```
</details>
<details><summary>ToolDamage</summary>

If set, changes how much damage is done to the tool in the process.

Example:
```json
"toolDamage": {
    "key-value": 1,
    "key2-value2": 2
}
```
</details>