This guide aims to show you how to use MoreMcmeta's emissive format to make Minecraft textures emissive with MoreMcmeta 4.0.0+.

**You must have the emissive plugin [installed](https://github.com/MoreMcmeta/core/wiki/User-Docs:-Install-Plugins) for your metadata files to have an effect.**

# OptiFine Format
MoreMcmeta also supports the OptiFine format for emissive textures. Please see the [OptiFine documentation](https://github.com/sp614x/optifine/blob/master/OptiFineDoc/doc/emissive.properties) for details about this format.

# Emissive Properties
## Structure
See [Examples](#moremcmeta-examples) for examples of correct syntax. This chart merely describes how properties are nested.
```
.
+-- "overlay"
|   +-- "texture"
|   +-- "emissive"
``` 

## Property Definitions
All of these properties are optional. The default value will be used if you do not specify them.

| Property | Description | Type | Required? | Default |
| ---      | ---         | ---  | ---       | ---
| `"texture"` | full path to a texture to use as the overlay | string | required | N/A
| `"emissive"` | whether the overlay should be emissive | boolean | optional | `false`

# `.moremcmeta` Examples
## Bare Minimum
```
{
    "overlay": {
        "texture": "minecraft:textures/block/spruce_sapling.png"
    }
}
```

## Emissive Overlay
```
{
    "overlay": {
        "texture": "minecraft:textures/block/spruce_sapling.png",
        "emissive": true
    }
}
```