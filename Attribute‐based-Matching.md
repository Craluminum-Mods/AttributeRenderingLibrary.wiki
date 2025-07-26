# Introduction

This library uses a similar system to vanilla's `XByType` variant groups system. When using this mod's classes or behaviors, the settings are always matched against the attributes present on the itemstack. You can think of these fields as being `XByAttribute`; eg `shapeByAttribute` or `texturesByAttribute`. The `ByAttribute` part of it is assumed, and should not be explicitly stated; just use `shape` or `textures`.

The format it will compare your wildcard match to is: `{key}-{value}`. You must define attributes nested within a root attribute, called `types`. It will then scan each of the key-value pairs inside that root attribute, and create a "Matching string" for each of them, similar to generating variants in vanilla. For example, let's say we want to add new shoes, which can have their laces either tied or untied, and would have different shapes for each. The itemstacks for those would look like this:
```json
[
  { "type": "item", "code": "my_shoes", "attributes": { "types": { "laces": "tied" } } },
  { "type": "item", "code": "my_shoes", "attributes": { "types": { "laces": "untied" } } },
]
```
These attributes would generate a "Matching string" for each itemstack: `laces-tied`, and `laces-untied`. You could then assign different shapes to them by matching based on:
```json
"shape": {
  "laces-tied": { "base": "my_shoes/tied" },
  "laces-untied": { "base": "my_shoes/untied" }
}
```

When multiple matches are valid, ones defined earlier have priority, much like vanilla's ByType behavior. It also supports vanilla's Wildcards and Regex matches (using @).

## Placeholders
You can also use placeholders here, much like vanilla's variants. The placeholder should use the Key of the attribute. We could use this to simplify the previous example:
```json
"shape": {
  "laces-*": { "base": "my_shoes/{laces}" }
}
```
This method of matching, `laces-*`, matches anything that has the `laces` attribute defined within `types` at all, regardless of the value.

## Matching multiple attributes
Unlike vanilla, the matching strings you define do not need to match against _all_ of the attributes. In the previous color example, even if other attributes were present for things like metal color, or shape, those do not need to be specified in the Matching Rule you define. Each attribute is compared separately.

`::` acts as `&&` (AND operator). It is used to define texture/shape/name etc. based on few existing attributes, e.g. `stone-*::wood-*` would match attributes that have both `stone-andesite` and `wood-oak`. We could then use their values in placeholders by referencing `{stone}` or `{wood}`.