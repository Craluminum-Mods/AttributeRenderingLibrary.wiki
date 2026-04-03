> [!Important]
> Make sure to familiarize yourself with the library's syntax: [Attribute‐based Matching](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Attribute%E2%80%90based-Matching)

Allows you to make custom bag/backpack that can store items.

Add the following behavior:

```jsonc
"behaviors": [
    {
        "name": "AttributeRenderingLibrary.HeldBag",
        "properties": {
            // add properties here
        }
    }
]
```

# properties

> [!Note]
> Everything listed below can only be used in behavior's own `properties`

<details>
<summary>quantitySlots</summary>

Slot count

Example:
```json
"quantitySlots": {
    "key-value": 2,
    "key2-value2": 4
}
```
</details>
<details>
<summary>slotBgColor</summary>

Background color for slots

Example:
```json
"slotBgColor": {
    "key-value": `"#99FFFF"`,
    "key2-value2": `"#FF88CC"`
}
```
</details>
<details>
<summary>storageFlags</summary>

Determines which items can be put into a bag

Example:
```json
"storageFlags": {
    "key-value": 128,
    "key2-value2": 513
}
```
</details>
<details>
<summary>tags</summary>

Determines with which tags items can be put into a bag

Example:
```json
"tags": {
    "key-value": ["tag1","tag2","tag3"],
    "key2-value2": ["tag1","tag2"]
}
```
</details>