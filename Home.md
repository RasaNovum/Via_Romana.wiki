# Welcome to the Via Romana wiki!

## The Basics
- For a path to be valid, you must hit a certain threshold of **infrastructure blocks**. If your path has too many natural blocks it will not be valid.
- You will be able to link any two unlinked signs across a distance if the path connecting them is valid. To link a sign, **sneak & punch** the sign you want to link from, then **sneak & punch** the sign you want to link to.
- You are able to break any linked sign by **sneak & punching** it. This will automatically unlink the sign it was linked to.
- If there is any issues with the path, an warning will be displayed. If the path is valid, the signs will be linked upon finishing.
- To fast-travel between two linked signs, **punch** a linked sign, you will be transported to the connected linked sign.

## Config
### Allowed Blocks
- Valid Block Tags
  - A comma separated list of accepted block tags for path (eg. "via_romana:path_block, minecraft:mineable/pickaxe")
- Valid Block IDs
  - A comma separated list of accepted block IDs for path (eg. "minecraft:diamond_block, minecraft:gold_block")
- Valid Block Strings
  - A comma separated list of text that, if a block name or mod name contains that text, will be considered a path block (eg. "diamond, gold, create" will target all blocks containing the string "diamond" and "gold", as well as every create block)

### Default Infrastructure Blocks:
Primarily: planks, slabs, stairs, bricks (all variants), dirt path, crafted mod blocks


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

### Add a block as a valid warp sign:
```js
ServerEvents.tags('item', event => { // despite being an item event / tag, only items with block forms can be used
    const warp_array = ['minecraft:oak_fence', 'modid:a_sign_block']

    warp_array.forEach(block => {
        event.add('via_romana:warp_sign', block)
    })
})
```

### Note:
As of v1.2, `forge:via_romana_path_block` has been renamed to `via_romana:path_block`, this must be updated in any external scripting such as KubeJS and your config file may need to be regenerated

As of v1.3 the valid sign **item** tag is `via_romana:warp_sign`

Wiki only reflects current version of mod, information may not be accurate for builds of a previous Minecraft or mod version