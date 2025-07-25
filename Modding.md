# Notice

1. `{type}` can be used as freely as if you would use it with VariantGroups.

2. `::` acts as `&&` (AND operator). It is used to define texture/shape/name etc. based on few existing attributes, e.g. `stone-*::wood-*` would match attributes that have both `stone-andesite` and `wood-oak` and use its value.

3. Regex and wildcards are supported

# Item / CollectibleBehavior

Note that Item uses attributes and CollectibleBehavior uses behavior properties.

Example:
```json
"textures": {
    "type-value1": {
        "texturecode1": { "base": "modid:path/to/texture/{type}" },
        "texturecode2": { "base": "modid:path/to/texture/{type}" },
    },
    "type-value2": {
        "texturecode1": { "base": "modid:path/to/texture/{type}" },
        "texturecode2": { "base": "modid:path/to/texture/{type}" },
    }
},
"shape": {
    "type-value1": { "base": "modid:path/to/shape/{type}" },
    "type-value2": { "base": "modid:path/to/shape/{type}" }
},
"name": {
    "type-value1": ["key1", " (", "key2", ")"], // key1 (key2)
    "type-value2": ["key1", "key2", " ", ["{0} of {1}", "value1", "value2"]], // key1key2 value1 of value2
},

// It is recommended to use `"<br>"` or `\n` in description to add linebreak.

// Arrays inside arrays like [[]] are supported.
// First element in array should be lang key with `{0}`, `{1}` etc.
// then they are replaced with next elements in array
// e.g. `[["{0}-{1}", value1, value2]]` will output `value1-value2`

"description": {
    "type-value1": ["key1", " (", "key2", ")"], // key1 (key2)
    
    "type-value2": ["key1", "key2", "<br>", ["{0} of {1}", "value1", "value2"]],
    // key1key2
    // value1 of value2
}
```