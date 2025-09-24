The Nucleosynthesis Chamber is a new multiblock, added in v1.0.0-beta of QMD.
Its purpose is to perform muon-catalyzed fusion and the r-process.

# Construction
## Frame
To build the multiblock, first build a frame of vacuum chamber casings that is 11 blocks long, 5 blocks wide and 7 blocks tall.

## Components
Inside the multiblock's frame, place vacuum chamber beam blocks in an arch as shown below, then attach vacuum chamber plasma nozzles towards the inside of the multiblock, with the circle being towards the player.
![fusion5](https://github.com/Lach01298/QMD/assets/63863162/f053df78-fb67-4aaf-bd78-6aa34e00fb92)

*The multiblock with the frame, the beam and the plasma nozzles.*

Lastly, place vacuum chamber plasma glass between the two nozzles, in a + formation without the middle.
![fusion6](https://github.com/Lach01298/QMD/assets/63863162/32f050b0-3172-4ef9-977a-47b6076af308)

*Angled view of the chamber with all of our placed components so far.*


## Ports
You will need four fluid ports (2 in + 2 out) and one beam input port. All inputs must be on the same side, likewise for the outputs. Inputs can also be on the right side, and outputs on the left side (ie. opposite to what the image below shows)

You will also need a nucleosynthesis chamber controller, two vacuum chamber coolant vents (one input, one output), two vacuum chamber heater vents (one input, one output) and a vacuum chamber energy port. (These can be placed anywhere else on the casing that is not a fluid or beam port position)

Optionally, redstone ports can also be added to the multiblock to allow for enhanced safety and prevent explosions.

The image below shows placement of the various ports. (Fluid ports are rotated to show they are fluid ports, normally they face outwards)
![fusion7](https://github.com/Lach01298/QMD/assets/63863162/7df328a0-f313-4ade-9cd0-dd35ea84a555)

*Multiblock with components and ports.*


## Finalising the multiblock
The multiblock now is almost done. You can fill the remaining gaps in the casing with vacuum chamber glass or casing block. After you've done this, the multiblock should look like this:
![fusion1](https://github.com/Lach01298/QMD/assets/63863162/4ac843f9-28ff-48f5-9210-03eca7a388e0)

*Multiblock without heaters*

For the multiblock to form, you will need to place vacuum chamber heaters, to connect the topmost plasma glass to the rest of the multiblock.
More on heaters later!
![fusion8](https://github.com/Lach01298/QMD/assets/63863162/bd191953-5d28-43ed-80b5-befeaf0dc220)

*Final multiblock with heaters.*


# Multiblock Mechanics
## Operation Principle
The multiblock uses fluids, particles and energy to create other fluids and heat.
Every recipe produces a certain amount of heat (which must be cooled using the heaters) and requires a certain amount of particle units (pu) to complete.
To calculate the produced heat per tick, take the heat per recipe and divide it by the recipe time, which is just the pu needed divided by the pu/t of the input particle beam.

For example:
The Hydrogen/Deuterium recipe requires 143.1 kpu of muons and produces 5.49 MH when complete. If the input beam is 10 kpu/t of muons, then the produced heat per tick is 5.49M/(143.1k/10) = 383.65 kH/t
## Heaters
The vacuum chamber heaters are required to cool the multiblock while recipes are taking place in it. Vacuum chamber heaters are the equivalent of heatsinks (SFR) or coolant heaters (MSR) for the nucleosynthesis chamber, they have placement rules and provide cooling when these rules are satisfied.

Just like with NCO reactors, overcooling penalties can also apply here, so try to cool as close as you can to the produced heat! The overcooling penalty kicks in at 20 kH/t of overcooling.

Heaters perform the following heating recipes:

1 Mercury + 512 H = 2 High Pressure Mercury

1 Hot Mercury + 256 H = 2 High Pressure Mercury

# Standard Operation
![fusion2](https://github.com/Lach01298/QMD/assets/63863162/12f5364c-443c-4ca2-8d3c-ee2ebc9ec8dd)
*Working multiblock*

A multiblock that has enough energy, magnet coolant (liquid nitrogen is recommended), mercury, and the right fluids-particle combination, it performs fusion (or nucleosynthesis), while also heating up mercury!
The produced high-pressure mercury can be used in a turbine to produce energy, with a power density of 256 RF/mB HPM. The exhaust mercury then requires cooling into hot mercury, to complete the coolant loop. This cooling can be done in a heat exchanger with water, to produce HPS for additional energy, or in a condenser. In the following image, you can see a flowchart of example coolant loops!
![coolant loops](https://github.com/user-attachments/assets/0cfce5fd-1aaf-4e94-87af-363f5e399bfb)


# Precautions
1) Keep LN2 and mercury coolants topped up at all times!
2) NEVER, and I mean, ***NEVER***, break the multiblock while it is running.

If you don't follow the above precautions...
![fusion3](https://github.com/Lach01298/QMD/assets/63863162/d4226ff2-65cc-489d-ac7d-21e1183de3de)

*Multiblock overheated...*

![fusion4](https://github.com/Lach01298/QMD/assets/63863162/f80dedf8-934e-488c-8122-618712b635b0)

*Don't aim your gluon gun at your nucleosynthesis chamber!*
