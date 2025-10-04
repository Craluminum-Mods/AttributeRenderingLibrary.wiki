## Code part

No code needed

## JSON part

### behaviors

In `behaviors: [ ]` (add one if there is none), add the following behavior:

```jsonc
{
    "name": "AttributeRenderingLibrary.ContainedTransform",
    "properties": {}
}
```

Make sure to read about [Attribute‐based Matching](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Attribute%E2%80%90based-Matching) before using any properties.

#### transforms

Supported transforms:

-   GuiTransform
-   TpHandTransform
-   TpOffHandTransform
-   GroundTransform

Usage example:

```json
"transforms": {
    "key-value": {
        "guiTransform": {
            "translation": { "x": 1, "y": 0, "z": 0 },
            "rotation": { "x": 120, "y": 41, "z": 7 },
            "origin": { "x": 0.5, "y": 0.11, "z": 0.5 },
            "scale": 2.55
        }
    },
    "key2-value2": {
        "guiTransform": {
            "translation": { "x": 2, "y": 1, "z": 0 },
            "rotation": { "x": 150, "y": -38, "z": 0 },
            "origin": { "x": 0.5, "y": 0.1, "z": 0.5 },
            "scale": 3.5
        }
    }
}
```

#### extraTransforms

Any transforms (except transforms mentioned above) are supported, some of those include:

-   onShelfTransform
-   onDisplayTransform
-   groundStorageTransform
-   onTongTransform
-   onscrollrackTransform
-   inTrapTransform
-   inMouthTransform

The list is not exhaustive, since modded transforms are also supported.

Usage example:

```json
"extraTransforms": {
    "key-value": {
        "onshelfTransform": {
            "translation": { "x": -0.03, "y": 0, "z": 0 },
            "origin": { "x": 0.5, "y": 0, "z": 0.5 }
        }
    },
    "key2-value2": {
        "groundStorageTransform": {
            "translation": { "x": 0, "y": 0.015, "z": 0 },
            "rotation": { "x": 0, "y": 33, "z": 0 }
        }
    }
}
```
