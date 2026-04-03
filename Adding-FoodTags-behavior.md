> [!Important]
> Make sure to familiarize yourself with the library's syntax: [Attribute‐based Matching](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Attribute%E2%80%90based-Matching)

Allows you to assign custom food tags for attribute-typed item / block (held).

Add the following behavior:

```jsonc
"behaviors": [
    {
        "name": "AttributeRenderingLibrary.FoodTags",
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
<summary>foodTags</summary>

Example:
```json
"foodTags": {
    "key-value": ["{fruit}", "fruit"],
    "key2-value2": ["{type}", "tastyvegetable"]
}
```
</details>