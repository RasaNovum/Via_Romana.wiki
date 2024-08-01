# Welcome to the Via Romana wiki!

## Pathing
- For a path to be valid, you must hit a certain threshold of **infrastructure blocks**. If your path has too many natural blocks it will not be valid.
- You will be able to link any two unlinked signs across any distance if the path connecting them is valid. To link a sign, **sneak & punch** the sign you want to link from, then **sneak & punch** the sign you want to link to.
- If there is any issues with the path, an warning will be displayed. If the path is valid, the signs will be linked upon finishing. To teleport between two linked signs, **punch** a linked sign, you will be teleported to the other linked sign.
- To break linked signs, either unlink them first and destroy them while standing, or sneak & destroy the sign you want to break. If using a supplementaries sign post, you would need to either link both signs or unlink both signs to break the block as it cannot be broken while partially linked.

## KubeJS
### Add blocks as valid path blocks:
```js
ServerEvents.tags('block', event => {
    const path_array = ['minecraft:smooth_basalt', 'minecraft:cobbled_deepslate_slab']

    path_array.forEach(block => {
        event.add('forge:via_romana_path_block', block)
    })
})
```

### Remove blocks as valid path blocks:
```js
ServerEvents.tags('block', event => {
    const path_array = ['minecraft:smooth_basalt', 'minecraft:cobbled_deepslate_slab']

    path_array.forEach(block => {
        event.remove('forge:via_romana_path_block', block)
    })
})
```

### Remove all blocks as valid path blocks:
```js
event.removeAllTagsFrom('forge:via_romana_path_block')
```

## Configuration
### Default Infrastructure Blocks:
```js
"minecraft:oak_planks", "minecraft:spruce_planks", "minecraft:birch_planks", "minecraft:jungle_planks", "minecraft:acacia_planks", "minecraft:dark_oak_planks", "minecraft:crimson_planks", "minecraft:warped_planks", "minecraft:mangrove_planks", "minecraft:cherry_planks", "minecraft:bamboo_planks", "minecraft:polished_granite_slab", "minecraft:polished_diorite_slab", "minecraft:polished_andesite_slab", "minecraft:cobbled_deepslate_slab", "minecraft:polished_deepslate_slab", "minecraft:deepslate_tile_slab", "minecraft:deepslate_brick_slab", "minecraft:mud_brick_slab", "minecraft:mossy_cobblestone_slab", "minecraft:blackstone_slab", "minecraft:polished_blackstone_brick_slab", "minecraft:polished_blackstone_slab", "minecraft:cut_copper_slab", "minecraft:exposed_cut_copper_slab", "minecraft:weathered_cut_copper_slab", "minecraft:oxidized_cut_copper_slab", "minecraft:waxed_cut_copper_slab", "minecraft:waxed_exposed_cut_copper_slab", "minecraft:waxed_weathered_cut_copper_slab", "minecraft:waxed_oxidized_cut_copper_slab", "minecraft:smooth_quartz_slab", "minecraft:smooth_sandstone_slab", "minecraft:cut_sandstone_slab", "minecraft:smooth_red_sandstone_slab", "minecraft:cut_red_sandstone_slab", "minecraft:red_nether_brick_slab", "minecraft:mossy_stone_brick_slab", "minecraft:end_stone_brick_slab", "minecraft:purpur_slab", "minecraft:oak_slab", "minecraft:spruce_slab", "minecraft:birch_slab", "minecraft:jungle_slab", "minecraft:acacia_slab", "minecraft:dark_oak_slab", "minecraft:crimson_slab", "minecraft:warped_slab", "minecraft:mangrove_slab", "minecraft:cherry_slab", "minecraft:bamboo_slab", "minecraft:bamboo_mosaic_slab", "minecraft:smooth_stone_slab", "minecraft:sandstone_slab", "minecraft:petrified_oak_slab", "minecraft:cobblestone_slab", "minecraft:brick_slab", "minecraft:stone_brick_slab", "minecraft:nether_brick_slab", "minecraft:quartz_slab", "minecraft:red_sandstone_slab", "minecraft:prismarine_slab", "minecraft:prismarine_brick_slab", "minecraft:dark_prismarine_slab", "minecraft:polished_granite_stairs", "minecraft:polished_diorite_stairs", "minecraft:polished_andesite_stairs", "minecraft:cobbled_deepslate_stairs", "minecraft:polished_deepslate_stairs", "minecraft:deepslate_tile_stairs", "minecraft:deepslate_brick_stairs", "minecraft:mud_brick_stairs", "minecraft:mossy_cobblestone_stairs", "minecraft:blackstone_stairs", "minecraft:polished_blackstone_brick_stairs", "minecraft:polished_blackstone_stairs", "minecraft:cut_copper_stairs", "minecraft:exposed_cut_copper_stairs", "minecraft:weathered_cut_copper_stairs", "minecraft:oxidized_cut_copper_stairs", "minecraft:waxed_cut_copper_stairs", "minecraft:waxed_exposed_cut_copper_stairs", "minecraft:waxed_weathered_cut_copper_stairs", "minecraft:waxed_oxidized_cut_copper_stairs", "minecraft:smooth_quartz_stairs", "minecraft:sandstone_stairs", "minecraft:smooth_sandstone_stairs", "minecraft:red_sandstone_stairs", "minecraft:smooth_red_sandstone_stairs", "minecraft:oak_stairs", "minecraft:spruce_stairs", "minecraft:birch_stairs", "minecraft:jungle_stairs", "minecraft:acacia_stairs", "minecraft:dark_oak_stairs", "minecraft:crimson_stairs", "minecraft:warped_stairs", "minecraft:mangrove_stairs", "minecraft:cherry_stairs", "minecraft:bamboo_stairs", "minecraft:bamboo_mosaic_stairs", "minecraft:cobblestone_stairs", "minecraft:brick_stairs", "minecraft:stone_brick_stairs", "minecraft:nether_brick_stairs", "minecraft:quartz_stairs", "minecraft:purpur_stairs", "minecraft:red_nether_brick_stairs", "minecraft:mossy_stone_brick_stairs", "minecraft:end_stone_brick_stairs", "minecraft:prismarine_stairs", "minecraft:prismarine_brick_stairs", "minecraft:dark_prismarine_stairs", "minecraft:deepslate_bricks", "minecraft:deepslate_brick_wall", "minecraft:cracked_deepslate_bricks", "minecraft:mud_bricks", "minecraft:mud_brick_wall", "minecraft:polished_blackstone_bricks", "minecraft:cracked_polished_blackstone_bricks", "minecraft:polished_blackstone_brick_wall", "minecraft:quartz_bricks", "minecraft:bricks", "minecraft:brick_wall", "minecraft:nether_brick_fence", "minecraft:nether_bricks", "minecraft:chiseled_nether_bricks", "minecraft:cracked_nether_bricks", "minecraft:red_nether_bricks", "minecraft:nether_brick_wall", "minecraft:red_nether_brick_wall", "minecraft:stone_bricks", "minecraft:stone_brick_wall", "minecraft:mossy_stone_bricks", "minecraft:mossy_stone_brick_wall", "minecraft:cracked_stone_bricks", "minecraft:chiseled_stone_bricks", "minecraft:end_stone_bricks", "minecraft:end_stone_brick_wall", "minecraft:infested_stone_bricks", "minecraft:infested_mossy_stone_bricks", "minecraft:infested_cracked_stone_bricks", "minecraft:infested_chiseled_stone_bricks", "minecraft:prismarine_bricks", "minecraft:dirt_path", "minecraft:cobbled_deepslate", "minecraft:cobbled_deepslate_wall", "minecraft:cobblestone", "minecraft:mossy_cobblestone", "minecraft:infested_cobblestone", "minecraft:cobblestone_wall", "minecraft:mossy_cobblestone_wall"
```

Primarily: planks, slabs, stairs, walls, bricks (all variants), cobblestone (all variants), dirt path