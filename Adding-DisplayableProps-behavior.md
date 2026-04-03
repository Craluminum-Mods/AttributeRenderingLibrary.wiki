> [!Important]
> Make sure to familiarize yourself with the library's syntax: [Attribute‐based Matching](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Attribute%E2%80%90based-Matching)

Allows you to adjust size, model and transform of the attribute-typed item/block when stored on shelf etc.

Add the following behavior:

```jsonc
"behaviors": [
    {
        "name": "AttributeRenderingLibrary.DisplayableProps",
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
<summary>displayable</summary>

Properties that can be used in this property:
- `behavior`
- `size`
- `transform`
- `randYRotAngle`
- `category`
- `pileableSelectiveElements`

Example:
```json
"displayable": {
    "key-value": {
        "shelf": {
            "size": { "width": 2, "height": 1, "length": 2 },
            "RandYRotAngle": 5,
            "transform": {
                "translation": { "x": -0.2, "y": 0, "z": -0.2 }
            }
        }
    },
    "key2-value2": {
        "shelf": {
            "size": { "width": 5, "height": 1, "length": 7 },
            "transform": {
                "translation": { "x": 0, "y": -0.03, "z": 0 },
                "rotation": { "x": -7, "y": 0, "z": 0 },
                "origin": { "x": 0.5, "y": -0, "z": 0.5 },
                "scale": 0.5
            }
        }
    }
}
```
</details>