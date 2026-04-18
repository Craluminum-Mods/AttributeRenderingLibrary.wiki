> [!Important]
> Make sure to familiarize yourself with the library's syntax: [Attribute‐based Matching](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Attribute%E2%80%90based-Matching)

Here are listed all extra properties for attribute-based wearables. For other properties, [see Attributes and properties](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Attributes-and-properties).

> [!Note]
> Behaviors use `"properties": { }` only and ignore `"attributes": { }`.


| Property                      | Used in                                                                               |
| ----------------------------- | ------------------------------------------------------------------------------------- |
| IsFoldable                    | `AttributeRenderingLibrary.Wearable`, `AttributeRenderingLibrary.WearableAttachment`  |
| VisibleDamageEffect           | `AttributeRenderingLibrary.Wearable`, `AttributeRenderingLibrary.WearableAttachment`  |
| ClothesCategory               | `AttributeRenderingLibrary.Wearable`                                                  |
| StatModifiers                 | `AttributeRenderingLibrary.Wearable`                                                  |
| ProtectionModifiers           | `AttributeRenderingLibrary.Wearable`                                                  |
| DefaultProtLoss               | `AttributeRenderingLibrary.Wearable`                                                  |
| FootStepSound                 | `AttributeRenderingLibrary.Wearable`                                                  |
| Warmth                        | `AttributeRenderingLibrary.Wearable`                                                  |


<!--<details><summary>PROPERTY_NAME</summary>

PLACEHOLDER_DESC

Example:
```json
"PROPERTY_NAME": {
    "key-value": RESULT,
    "key2-value2": RESULT2
}
```
</details>-->

<details><summary>IsFoldable</summary>

Not implemented.

Example:
```json
"isFoldable": {
    "key-value": true,
    "key2-value2": false 
}
```
</details>
<details><summary>VisibleDamageEffect</summary>

Whether durability damage should affect the item model.

Example:
```json
"visibleDamageEffect": {
    "key-value": true,
    "key2-value2": false 
}
```
</details>
<details><summary>ClothesCategory</summary>

Determines clothing type of this wearable.

[Value example / Available values](https://apidocs.vintagestory.at/api/Vintagestory.API.Common.EnumCharacterDressType.html)

Example:
```json
"clothesCategory": {
    "key-value": "Legs",
    "key2-value2": "ArmorHead"
}
```
</details>
<details><summary>StatModifiers</summary>

How much and what stats of its wearer (player/entity) the armor should affect.

[Value example / Available values](https://apidocs.vintagestory.at/api/Vintagestory.API.Common.StatModifiers.html)

Example:
```json
"statModifiers": {
    "key-value": {
        "rangedWeaponsAcc": -0.03,
        "rangedWeaponsSpeed": -0.07,
        "walkSpeed": -0.03,
        "healingeffectivness": -0.1,
        "hungerrate": 0.08
    },
    "key2-value2": {
        "walkSpeed": -0.02,
        "healingeffectivness": -0.17,
        "hungerrate": 0.03
    } 
}
```
</details>
<details><summary>ProtectionModifiers</summary>

Protection values of the armor.

Whether durability damage should affect the item model.

[Value example / Available values](https://apidocs.vintagestory.at/api/Vintagestory.API.Common.ProtectionModifiers.html)

Example:
```json
"protectionModifiers": {
    "key-value": {
        "protectionTier": 1,
        "relativeProtection": 0.55,
        "flatDamageReduction": 0.5,
        "perTierRelativeProtectionLoss": [0.015, 0.075],
        "perTierFlatDamageReductionLoss": [0.015, 0.075]
    },
    "key2-value2": {
        "relativeProtection": 0.75,
        "flatDamageReduction": 0.75,
        "protectionTier": 2,
        "perTierRelativeProtectionLoss": [0.015, 0.075],
        "perTierFlatDamageReductionLoss": [0.05, 0.1]
    }
}
```
</details>
<details><summary>DefaultProtLoss</summary>

Default protection loss values of the armor.

[Value example / Available values](https://apidocs.vintagestory.at/api/Vintagestory.API.Common.ProtectionModifiers.html)

Example:
```json
"defaultProtLoss": {
    "key-value": {
        "perTierRelativeProtectionLoss": [0.03, 0.15],
        "perTierFlatDamageReductionLoss": [0.1, 0.2]
    },
    "key2-value2": {
        "perTierRelativeProtectionLoss": [0.05, 0.12],
        "perTierFlatDamageReductionLoss": [0.2, 0.25]
    } 
}
```
</details>
<details><summary>FootStepSound</summary>

What sounds this clothing should make when wearer is moving.

Example:
```json
"footStepSound": {
    "key-value": "wearable/leather*",
    "key2-value2": ["wearable/plate1","wearable/plate2","wearable/extraplate*"]
}
```
</details>
<details><summary>Warmth</summary>

How much warmth should this clothing have.

Used in:
- Wearable behavior

Example:
```json
"warmth": {
    "key-value": 1.5,
    "key2-value2": 4
}
```
</details>