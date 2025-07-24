# Notice

1. `{type}` can be used as freely as if you would use it with VariantGroups.

2. `::` acts as `&&` (AND operator). It is used to define texture/shape/name etc. based on few existing attributes, e.g. `stone-*::wood-*` would match attributes that have both `stone-andesite` and `wood-oak` and use its value.

3. Regex and wildcards are supported

# Item / CollectibleBehavior

Note that for CollectibleBehavior everything is defined in behavior properties

## Textures

Example:
```json
"textures": {
    "type-generic_piece": {
        "schematic": { "base": "tabletopgames:item/schematic-blackknight" }
    },
    "type-advanced_piece": {
        "schematic": { "base": "tabletopgames:item/schematic-somethingelse" }
    }
}
```

## Shapes

Example:
```json
"shape": {
    "type-generic_piece": { "base": "game:item/utility/schematic-glider" },
    "type-advanced_piece": { "base": "game:item/utility/schematic-somethingelse" }
}
```

## Name / Description

It is recommended to use `"<br>"` or `\n` in description to add linebreak.

Example:
```json
"name": {
    "type-generic_piece": ["tabletopgames:item-schematic-{type}"],
    "type-advanced_piece": ["tabletopgames:item-schematic-{type}", "somethingelse"]
},
"description": {
    "type-generic_piece": ["tabletopgames:itemdesc-schematic-{type}"],
    "type-advanced_piece": ["tabletopgames:itemdesc-schematic-{type}", "<br>", "somethingelse"]
}
```

Example of complex description:
```json
"description": {
    "wood-*": [["tabletopgames:itemdesc-dice-dots", "{dot}"], "<br>", "tabletopgames:itemdesc-dice-{type}", "<br>", "blockmaterial-Wood", ": ", "material-{wood}"],
    "stone-flint": [["tabletopgames:itemdesc-dice-dots", "{dot}"], "<br>", "tabletopgames:itemdesc-dice-{type}", "<br>", "blockmaterial-Stone", ": ", "item-flint"],
    "stone-meteorite-iron": [["tabletopgames:itemdesc-dice-dots", "{dot}"], "<br>", "tabletopgames:itemdesc-dice-{type}", "<br>", "Material: ", "item-stone-meteorite-iron"],
    "stone-*": [["tabletopgames:itemdesc-dice-dots", "{dot}"], "<br>", "tabletopgames:itemdesc-dice-{type}", "<br>", "blockmaterial-Stone", ": ", "rock-{stone}"],
    "metal-*": [["tabletopgames:itemdesc-dice-dots", "{dot}"], "<br>", "tabletopgames:itemdesc-dice-{type}", "<br>", "blockmaterial-Metal", ": ", "material-{metal}"],
    "@ore_ungraded-(charcoal|coke|clearquartz|smokyquartz|rosequartz|amethyst)": [["tabletopgames:itemdesc-dice-dots", "{dot}"], "<br>", "tabletopgames:itemdesc-dice-{type}", "<br>", "item-mineral", ": ", "item-{ore_ungraded}"],
    "ore_ungraded-*": [["tabletopgames:itemdesc-dice-dots", "{dot}"], "<br>", "tabletopgames:itemdesc-dice-{type}", "<br>", "item-mineral", ": ", "ore-{ore_ungraded}"]
}
```

You may have noticed that arrays can be used inside arrays, like:
```json
"wood-*": [["tabletopgames:itemdesc-dice-dots", "{dot}"]],
```

First element in array inside array has `{0}`, `{1}` etc.
That means they are replaced with next elements in array if lang key allows.

e.g. `[["{0}-{1}", value1, value2]]` will output `value1-value2`
