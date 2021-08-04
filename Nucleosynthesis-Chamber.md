The Nucleosynthesis Chamber is a new multiblock, added in v1.0.0-beta of QMD.
Its purpose is to perform muon-catalyzed fusion and the r-process.

# Construction
## Frame
To build the multiblock, first build a frame of vacuum chamber casings that is 11 blocks long, 5 blocks wide and 7 blocks tall.

## Components
Inside the multiblock's frame, place vacuum chamber beam blocks in an arch as shown below, then attach vacuum chamber plasma nozzles towards the inside of the multiblock, with the circle being towards the player. Lastly, place vacuum chamber plasma glass between the two nozzles, in a + formation without the middle.

## Ports
The chamber will also need ports. On the left section of the beam, place on the topmost block a vacuum chamber fluid input, then two blocks below it another fluid input, and right below the second input, place a vacuum chamber beam input. On the right section, place two fluid outputs in the same spots as the left section.
You will also need a nucleosynthesis chamber controller, two vacuum chamber coolant vents (one input, one output), two vacuum chamber heater vents (one input, one output) and a vacuum chamber energy port.

Optionally, you can add redstone ports to enhance the safety of the multiblock and prevent a kaboom or two.

## Finalising the multiblock
After you have placed all the above blocks, you can start placing vacuum chamber heaters. Heaters have placement rules and cooling just like with heatsinks in SFRs. Place your heaters according to the recipe you want to perform in the chamber.

Lastly, fill the remaining air spaces in the frame/casing with either glass or casing (glass looks better)

**_IMPORTANT:_** The chamber will *not* form if the topmost plasma glass is not connected to the rest of the multiblock via heaters!

![](https://cdn.discordapp.com/attachments/745257089357709402/872455995278905394/fusion1.png)
*Multiblock without heaters*

# Multiblock Mechanics
The multiblock uses fluids, particles and energy to create other fluids and heat.
Every recipe produces a certain amount of heat (which must be cooled using the heaters) and requires a certain amount of particle units (pu) to complete.
To calculate the produced heat per tick, take the heat per recipe and divide it by the recipe time, which is just the pu needed divided by the pu/t of the input particle beam.

For example:
The Hydrogen/Deuterium recipe requires 817 pu of muons and produces 5493 H when complete. If the input beam is 100 pu/t of muons, then the produced heat per tick is 5493/(817/100) = 5493/8.17 = 672.34 H/t.

Therefore, we must have heaters that cool a total of at least 672.34 H/t for the multiblock to not explode. For maximum efficiency, do not exceed that value by more than 20 H/t, else you get overcooling penalties like in reactors.

While the multiblock is processing a recipe, heat is produced which is transferred to the mercury coolant. The hot mercury coolant can go in a turbine to produce energy, and then cool down to mercury to be reused in the multiblock.

# Standard Operation
For the multiblock to work, it needs power, liquid nitrogen coolant for the components (colder coolants can work too, but LN2 is the cheapest), mercury for absorbing the produced heat from the recipes in the multiblock, and of course, the fluid inputs and the correct particle for the recipe.
Remember to empty the fluid outputs to keep the recipe going!

![](https://cdn.discordapp.com/attachments/745257089357709402/872462000242970634/fusion2.png)
*Working multiblock*

# Precautions
1) Keep LN2 and mercury coolants topped up at all times!
2) NEVER, and I mean, ***NEVER***, break the multiblock while it is running.

If you don't follow the above precautions...
![](https://cdn.discordapp.com/attachments/745257089357709402/872463587405340702/fusion3.png)
*Multiblock overheated...*

![](https://cdn.discordapp.com/attachments/745257089357709402/872465118242435112/fusion4.png)
*Don't get creepers near the multiblock!*
