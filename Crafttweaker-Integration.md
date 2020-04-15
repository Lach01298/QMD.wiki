Quantum Minecraft Dynamics has Crafttweaker (CT) integration for almost all machines, recipes and processes. On this page is the current list of commands and how to use them.

# Syntax
Since Particles Stacks have more than just an amount associated with them the syntax about that data is slightly different than with Item and Fluid stacks in Normal CT. 

In CT item stacks and fluid stacks are defined by objects like <minecraft:stick> or <liquid:water>. There is then a operator on the object like * to modify it. An example is <minecraft:stick> * 12 this changes the itemstack to have 12 items. This is same for fluidstacks.

For particle stacks the syntax is like <particle:proton>. But there are more operators to change the different types of data about the particle stacks. The operator * still exist and it does change the amount i.e particle units. But there is also ^ which changes the Energy of the stack and ~ which changes the focus of the stack. By Itself <particle:electron> means a particle stack of electrons with 1 pu and a energy of 0 keV and focus 0 (electron, 1 pu, 0 keV, 0). <particle:electron>^1000 means (electron, 1 pu, 1000 keV, 0) and <particle:electron> ~ 4.2 means (electron, 1 pu, 0 keV, 4.2). Cobininging all the data together is like ((<particle:electron> * 50) ^ 1000) ~ 4.2 which means (electron, 50 pu, 1000 keV, 4.2). Note each time the operation is applied to the thing in () without the () it applies the operator to the numbers which is very different eg 1000 ~ 4.2 = 10004.2

The rest of the syntax is just like normal Nuclearcraft CT integration e.g null means a empty stack etc.

Notation is the same system as Nuclearcraft. Variables in {} are optional

# Ore leacher

mods.qmd.ore_leacher.addRecipe(IIngredient inputInput,IIngredient fluidInput1,IIngredient fluidInput2,IIngredient fluidInput3, IIngredient itemOutput1,IIngredient itemOutput2,IIngredient itemOutput3, {double timeMultiplier, double powerMultiplier, double processRadiation})

Example: mods.qmd.ore_leacher.addRecipe(<ore:oreUranium>, <liquid:nitric_acid>*16, <liquid:water>*20, liquid:sulfuric_acid>*16, <ore:dustUranium>*3,<ore:dustCopper>*2,<ore:dustChromium>, 1.0, 5.0, 0.001)

mods.qmd.ore_leacher.removeAllRecipes()

mods.qmd.ore_leacher.removeWithOutput(output item 1, output item 2, output item 3)

mods.qmd.ore_leacher.removeWithInput(input item, input fluid 1, input fluid 2, input fluid 3)

# Irradiator
mods.qmd.irradiator.addRecipe(IIngredient itemInput, IIngredient itemOutput , {double timeMultiplier, double powerMultiplier, double processRadiation}) 
**Note**: powerMultiplier doesn't do anything.

mods.qmd.irradiator.removeAllRecipes() mods.qmd.irradiator.removeWithOutput(output item)

mods.qmd.irradiator.removeWithInput(input item)



