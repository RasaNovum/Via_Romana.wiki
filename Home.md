# Welcome to the Via Romana wiki!

> [!WARNING]
> This wiki is under maintenence and does not reflect the changes in v3.0.0


## The Basics
- For general usage, check the included Tutorial inside the `Charting Map` item.
- For a path to be valid, you must hit a certain threshold of **infrastructure blocks**. If your path has too many natural blocks it will not be valid.

## Config 
Many more config options exist, but this will explain the ones that are more confusing
### Block Substring Blacklist
- This config option allows you to add blocks that should be skipped in the tag generation process to avoid crashes. The only default as of now is Diagonal Block mods as they expect an empty tag before running it's own tag code, but Via Romana's tag creation code runs before hand resulting in a crash. If you run into a tag-related crash try adding the conflicting mod's mod ID to this config option and see if it resolves the issue. If so please still report it so that string can be included by default for future updates
### Maximum Map Dimension
- The maximum dimension in any dimension a Teleport Map will be rendered at, this is for performance as rendering a high-res map only to display it at a lower resolution would be wasteful and result in higher latency upon map request and map display for the user
### Map Refresh Interval
- The amount of time before a map in cache will update block changes that should be displayed
### Map Save Interval
- The amount of time before a map in cache will be saved to disk, this is used as a backup in the case of world crash or first load (upon which it will be sent and operate within cache)

### Default Infrastructure Blocks:
Includes paths, bricks, wooden, and otherwise processed blocks. Will be larger if mods are included that satisfy the string/tag lookup in config.


## KubeJS
### Add blocks as valid path blocks:
```js
ServerEvents.tags('block', event => {
    const path_array = ['minecraft:smooth_basalt', 'minecraft:cobbled_deepslate_slab']

    path_array.forEach(block => {
        event.add('via_romana:path_block', block)
    })
})
```

### Remove blocks as valid path blocks:
```js
ServerEvents.tags('block', event => {
    const path_array = ['minecraft:smooth_basalt', 'minecraft:cobbled_deepslate_slab']

    path_array.forEach(block => {
        event.remove('via_romana:path_block', block)
    })
})
```

### Remove all blocks as valid path blocks:
```js
event.removeAllTagsFrom('via_romana:path_block')
```

### Add a block as a valid warp block:
```js
ServerEvents.tags('block', event => 
    const warp_array = ['minecraft:oak_fence', 'modid:a_sign_block']

    warp_array.forEach(block => {
        event.add('via_romana:warp_block', block)
    })
})
```

This will still require a sign GUI that extends the vanilla sign GUI, if it doesn't work let me know and I can look into adding default support for it in a future update.

### Note:
Wiki only reflects current version of mod, information may not be accurate for builds of a previous Minecraft or mod version