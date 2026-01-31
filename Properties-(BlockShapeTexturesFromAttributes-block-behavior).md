Here are listed all implemented properties that can be used for blocks with `BlockShapeTexturesFromAttributes` block behavior.

Make sure to read about [Attribute‐based Matching](https://github.com/Craluminum-Mods/AttributeRenderingLibrary/wiki/Attribute%E2%80%90based-Matching) before using any properties.

# properties

Properties are used like this:

```jsonc
"behaviors": [
    {
        "name": "AttributeRenderingLibrary.BlockShapeTexturesFromAttributes",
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

Only used for blocks stored inside a container with visual inventory, such as ground storage, shelves etc.

## shape

Same usage as for normal shape. Example:

```json
"shape": {
    "key-value": { "base": "block/shape" }
}
```

## shapeInventory

Used to define held block shape (when in GUI, in hand or dropped).

Inventory shape is used in following order if shape doesn't exist:
* shapeInventory (by attributes)
* shape (by attributes)
* shapeInventory
* shape 

Same usage as for normal shape. Example:

```json
"shapeInventory": {
    "key-value": { "base": "block/inventoryshape" }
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

## drops

Used to define custom block drops. Supports placeholders like `{type}`.
Example:

```json
"textures": {
    "key-value": [
        { "type": "item", "code": "bone", "quantity": { "avg": 4, "var": 2 } }
    ],
    "key2-value2": [
        { "type": "item", "code": "plank", "quantity": { "avg": 2 } },
        { "type": "item", "code": "charcoal" }
    ],
}
```

## collisionBoxes

Used to define custom block collisions.
Example:

```json
"collisionBoxes": {
    "key-value": [
        { "x1": 0, "y1": 0, "z1": 0, "x2": 1, "y2": 1, "z2": 0.0625 },
        { "x1": 0, "y1": 0, "z1": 0.9375, "x2": 1, "y2": 1, "z2": 1 },
        { "x1": 0, "y1": 0, "z1": 0.0625, "x2": 0.0625, "y2": 1, "z2": 0.9375 },
        { "x1": 0.9375, "y1": 0, "z1": 0.0625, "x2": 1, "y2": 1, "z2": 0.9375 }
    ]
}
```

## selectionBoxes

Used to define custom block hitbox.
Example:

```json
"selectionBoxes": {
    "key-value": [
        { "x1": 0, "y1": 0, "z1": 0, "x2": 1, "y2": 1, "z2": 0.95 },
        { "x1": 0.25, "y1": 0.28125, "z1": 0.95, "x2": 0.75, "y2": 0.875, "z2": 1 }
    ]
}
```

## collisionSelectionBoxes

Used to overwrite both collisionBoxes and selectionBoxes.
Example:

```json
"collisionSelectionBoxes": {
    "key-value": [
        { "x1": 0.175, "y1": 0, "z1": 0.25, "x2": 0.625, "y2": 0.3125, "z2": 0.75 },
        { "x1": 0, "y1": 0.275, "z1": 0.325, "x2": 1.025, "y2": 0.625, "z2": 0.6875 }
    ]
}
```

