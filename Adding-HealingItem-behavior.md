> Make sure to familiarize yourself with the library's syntax: [Attribute‐based Matching](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Attribute%E2%80%90based-Matching)

Allows you to make custom healing item from attribute-typed item / block (held).

## JSON part

Add the following behavior:

```jsonc
"behaviors": [
    {
        "name": "AttributeRenderingLibrary.HealingItem",
        "properties": {
            // add properties here
        }
    }
]
```

> NOTE: Everything listed below can only be used in behavior's own `properties`

[Example / Available values](https://github.com/anegostudios/vssurvivalmod/blob/6a79fd8a9f9d344102f84bd9cdff91bf22afca59/CollectibleBehavior/CollectibleBehaviorHealingItem.cs#L15-L40)

> Better examples will appear once base game gets better examples

<details>
<summary>Health</summary>

How many health points to add.

Example:
```json
"health": {
    "key-value": 2,
    "key2-value2": 7
}
```
</details>
<details>
<summary>ApplicationTimeSec</summary>

How long in real-time seconds it should take to apply the healing item.

Example:
```json
"applicationTimeSec": {
    "key-value": 10.0,
    "key2-value2": 9.0
}
```
</details>
<details>
<summary>MaxApplicationTimeSec</summary>

How long in real-time seconds it should take to apply the healing item even if armor is slowing application time.

Example:
```json
"maxApplicationTimeSec": {
    "key-value": 20.0,
    "key2-value2": 15.0
}
```
</details>
<details>
<summary>Ticks</summary>

Example:
```json
"ticks": {
    "key-value": 10,
    "key2-value2": 15
}
```
</details>
<details>
<summary>EffectDurationSec</summary>

How fast in real-time seconds should the healing effect apply all health points.

Example:
```json
"effectDurationSec": {
    "key-value": 10,
    "key2-value2": 12
}
```
</details>
<details>
<summary>CancelInAir</summary>

Control whether player should be able to heal with this item while falling/jumping.

Example:
```json
"cancelInAir": {
    "key-value": true,
    "key2-value2": false
}
```
</details>
<details>
<summary>CancelWhileSwimming</summary>

Control whether player should be able to heal with this item while swimming.

Example:
```json
"cancelWhileSwimming": {
    "key-value": true,
    "key2-value2": false
}
```
</details>
<details>
<summary>Sound</summary>

Sound produced when the healing item is being applied.

Example:
```json
"sound": {
    "key-value": "game:player/poultice",
    "key2-value2": "game:player/bandage"
}
```
</details>
<details>
<summary>AppliedSound</summary>

Sound produced after the healing item is applied.

Example:
```json
"appliedSound": {
    "key-value": "game:player/poultice-applied",
    "key2-value2": "game:player/bandage-applied"
}
```
</details>
<details>
<summary>SoundRange</summary>

Sound range in blocks when the healing item is being applied.

Example:
```json
"soundRange": {
    "key-value": 32,
    "key2-value2": 48
}
```
</details>
<details>
<summary>CanRevive</summary>

Determines whether this healing item can revive other players / tamed animals.

Example:
```json
"canRevive": {
    "key-value": true,
    "key2-value2": false
}
```
</details>
<details>
<summary>AffectedByArmor</summary>

Determines whether application speed of this healing item can be affected by armor.

Example:
```json
"affectedByArmor": {
    "key-value": true,
    "key2-value2": false
}
```
</details>
<details>
<summary>DelayToCancelSec</summary>

Not implemented.

Example:
```json
"delayToCancelSec": {
    "key-value": 0.5,
    "key2-value2": 1
}
```
</details>