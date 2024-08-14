# Welcome to the Via Romana wiki!

## Pathing
- For a path to be valid, you must hit a certain threshold of **infrastructure blocks**. If your path has too many natural blocks it will not be valid.
- You will be able to link any two unlinked signs across any distance if the path connecting them is valid. To link a sign, **sneak & punch** the sign you want to link from, then **sneak & punch** the sign you want to link to.
- If there is any issues with the path, an warning will be displayed. If the path is valid, the signs will be linked upon finishing. To teleport between two linked signs, **punch** a linked sign, you will be teleported to the other linked sign.
- To break linked signs, either unlink them first and destroy them while standing, or sneak & destroy the sign you want to break. If using a supplementaries sign post, you would need to either link both signs or unlink both signs to break the block as it cannot be broken while partially linked.

## Config
### Allowed Blocks
- Valid Block Tags
  - A comma separated list of accepted block tags for path (eg. "via_romana:path_block, minecraft:mineable/pickaxe")
- Valid Block IDs
  - A comma separated list of accepted block IDs for path (eg. "minecraft:diamond_block, minecraft:gold_block")
- Valid Block Strings
  - A comma separated list of text that, if a block name or mod name contains that text, will be considered a path block (eg. "diamond, gold, create" will target all blocks containing the string "diamond" and "gold", as well as every create block)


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

### Note:
As of v1.2, `forge:via_romana_path_block` has been renamed to `via_romana:path_block`, this must be updated in any external scripting such as KubeJS

## Configuration
### Default Infrastructure Blocks:

Primarily: planks, slabs, stairs, walls, bricks (all variants), cobblestone (all variants), dirt path