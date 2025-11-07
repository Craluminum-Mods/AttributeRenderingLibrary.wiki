Here are listed all implemented properties that can be used for items with `ShapeTexturesFromAttributes` item behavior.

Make sure to read about [Attribute‐based Matching](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Attribute%E2%80%90based-Matching) before using any properties.

# properties

Properties are used like this:

```jsonc
"behaviors": [
    {
        "name": "AttributeRenderingLibrary.ShapeTexturesFromAttributes",
        "properties": {
            // add properties here
        }
    }
]
```

Everything listed below can only be used in properties.

## name

Name uses arrays. Usage example:

```jsonc
"name": {
    "key-value": [ "name", "with", " (", "something", ")" ], // output: "name with (something)"
    "key2-value2": [ "made", "from", " (",, ["Metal: {0}", "{metal}" ], ")" ], // output: "made from (Metal: copper)"
}
```

## description

The same usage as for name.

## containedDescription

The same usage as for name.

Only used for items stored inside a container with visual inventory, such as ground storage, shelves etc.

## shape

Used to define custom item shape. Example:

```json
"shape": {
    "key-value": { "base": "itemshape" }
}
```

## textures

Same usage as for normal textures. Example:

```json
"textures": {
    "key-value": {
        "texturecode1": { "base": "texture1" }
    },
    "key2-value2": {
        "texturecode1": { "base": "texture2" }
    },
}
```

## attachableToEntity

> Should be used as "STFA_attachableToEntity" key

### attachedShapeBySlotCode

Usage example:

```json
"attachedShapeBySlotCode": {
    "key-value": {
        "slotCode1": { "base": "attachable/itemshape1" },
        "slotCode2": { "base": "attachable/itemshape2" },
        "slotCode3": { "base": "attachable/itemshape3" }
    },
    "key2-value2": {
        "slotCode1": { "base": "attachable/itemshape4" },
        "slotCode2": { "base": "attachable/itemshape5" },
        "slotCode3": { "base": "attachable/itemshape6" }
    }
}
```

### categoryCode

Usage example:

```json
"categoryCode": {
    "key-value": "category1",
    "key2-value2": "category2"
}
```

### disableElements

Usage example:

```json
"disableElements": {
    "key-value": ["hidehat", "Hood", "Hair"],
    "key2-value2": ["Hair"]
}
```

### keepElements

Usage example:

```json
"keepElements": {
    "key-value": ["hair-covered"],
    "key2-value2": ["showshoeR", "showshoeL"]
}
```

## storageFlags
## heldLeftReadyAnimation
## heldRightReadyAnimation
## heldLeftTpIdleAnimation
## heldRightTpIdleAnimation
## heldTpUseAnimation
## heldTpHitAnimation