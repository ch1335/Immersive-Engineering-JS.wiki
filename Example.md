```
ServerEvents.recipes(event => {
    event.recipes.immersiveengineering.alloy(
        TagOutputJS.ofItemStack("minecraft:iron_ingot"),
        IngredientWithSizeJS.ofItemStack("minecraft:copper_ingot"),
        IngredientWithSizeJS.ofItemStack("minecraft:gold_ingot")
    )

    event.recipes.immersiveengineering.cloche(
        [
            StackWithChanceJS.of("minecraft:diamond_block", 1)
        ],
        "minecraft:dirt",
        "minecraft:dirt",
        100
    )

    event.recipes.immersiveengineering.blast_furnace(
        TagOutputJS.ofItemStack("minecraft:iron_ingot"),
        IngredientWithSizeJS.ofItemStack("immersiveengineering:ingot_steel"),
        200
    )

    event.recipes.immersiveengineering.blast_furnace_fuel(
        "minecraft:diamond",
        20 * 360
    )

    event.recipes.immersiveengineering.coke_oven(
        TagOutputJS.ofItemStack("minecraft:iron_ingot"),
        IngredientWithSizeJS.ofItem("minecraft:iron_ore", 1),
        100,
        100
    )

    event.recipes.immersiveengineering.fertilizer(
        "minecraft:iron_ingot",
        1.6
    )

    event.recipes.immersiveengineering.arc_furnace(
        [
            TagOutputJS.ofItemStack("minecraft:iron_ingot"),
            TagOutputJS.ofItemStack("immersiveengineering:ingot_uranium")
        ],
        IngredientWithSizeJS.ofItemStack("minecraft:copper_ingot"),
        200,
        51200,
        [
            IngredientWithSizeJS.ofItemStack("minecraft:gold_ingot"),
            IngredientWithSizeJS.ofItemStack("minecraft:redstone")
        ],
        [
            StackWithChanceJS.of("minecraft:iron_nugget", 0.5),
            StackWithChanceJS.of("minecraft:iron_nugget", 0.5),
            StackWithChanceJS.of("minecraft:iron_nugget", 0.5)
        ]
    )

    event.recipes.immersiveengineering.bottling_machine(
        TagOutputJS.ofItemStack("minecraft:iron_ingot"),
        IngredientWithSizeJS.ofItemStack("immersiveengineering:ingot_uranium"),
        Fluid.of("minecraft:water", 1000)
    )

    event.recipes.immersiveengineering.crusher(
        TagOutputJS.ofItemStack("minecraft:iron_ingot"),
        "minecraft:iron_ore",
        1000,
        [
            StackWithChanceJS.of("minecraft:stone", 0.5)
        ]
    )

    event.recipes.immersiveengineering.sawmill(
        TagOutputJS.ofItemStack("minecraft:iron_ingot"),
        "immersiveengineering:ingot_uranium",
        800,
        TagOutputJS.ofItemStack("minecraft:iron_nugget"),
        [
            TagOutputJS.ofItemStack("minecraft:stone"),
            TagOutputJS.ofItemStack("minecraft:copper_ingot")

        ],
        [
            TagOutputJS.ofItemStack("minecraft:diamond"),
            TagOutputJS.ofItemStack("minecraft:gold_ingot")
        ]
    )

    event.recipes.immersiveengineering.fermenter(
        IngredientWithSizeJS.ofItemStack("minecraft:dirt"),
        6400,
        Fluid.of("minecraft:water"),
        TagOutputJS.ofItemStack("minecraft:stone")
    )

    event.recipes.immersiveengineering.squeezer(
        IngredientWithSizeJS.ofItemStack("minecraft:dirt"),
        6400,
        Fluid.of("minecraft:water"),
        TagOutputJS.ofItemStack("minecraft:stone")
    )


    event.recipes.immersiveengineering.refinery(
        Fluid.of("minecraft:water", 1),
        100,
        Fluid.of("minecraft:lava", 1),
        "minecraft:air",
        Fluid.of("immersiveengineering:biodiesel", 1)
    )

    event.recipes.immersiveengineering.metal_press(
        TagOutputJS.ofItemStack("9x minecraft:iron_ingot"),
        IngredientWithSizeJS.ofItemStack("minecraft:iron_block"),
        "minecraft:iron_axe",
        "1000"
    )

    event.recipes.immersiveengineering.mixer(
        Fluid.of("minecraft:water", 1),
        Fluid.of("minecraft:lava", 1),
        [
            IngredientWithSizeJS.ofItemStack("minecraft:stone")
        ],
        100
    )

    event.recipes.immersiveengineering.blueprint(
        "test",
        TagOutputJS.ofItemStack("minecraft:iron_axe"),
        [
            IngredientWithSizeJS.ofItemStack("3x minecraft:iron_ingot"),
            IngredientWithSizeJS.ofItemStack("2x minecraft:stick")
        ]
    )

    //This is the recipe for virtual veins
    //failChance, if the excavator tries to dig a block, it will use this probability to determine whether it fails
    //If the mine fails, resources will be obtained from Spoil, and if successful, resources will be obtained from ore
    MineralMixBuilder.builder()
        .dimensionOverworld()//This vein only spawns in the Overworld
        .ore("minecraft:diamond_block", 1)//Add a successful product, followed by the specific gravity of this product
        .addOverworldSpoils()//Add the main world generic by-product
        .weight(20)//weight
        .failChance(0.1)
        .build(event, "super_diamond")


    GeneratorFuelHelper.create(event)
        .addFluids(["minecraft:lava"], 1000)
        .addTag("c:water", 1000)

})

IEEvents.createStructure(event => {
    event.player.sendSystemMessage(Component.empty().append(event.getMultiblock().getDisplayName()).append(" Disabled"))
    event.setCanceled(true)
})

```