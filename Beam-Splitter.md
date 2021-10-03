Beam Splitter is a multiblock introduced in v1.0.0-beta of QMD. Its purpose is to split an incoming beam of charged particles into two beams of half the pu/t of the original beam.

# Construction
Beam Splitters are constructed just like beam diverters, a 5x5x5 cube with casings on the exterior, an energy port, two coolant vents and the beam splitter controller, with a vertical or horizontal dipole inside. The beam splitter needs one input beam port, and two output beam ports.

![](https://cdn.discordapp.com/attachments/745257089357709402/872470725615820830/beamsplitter.png)
*A complete beam splitter multiblock*

# Operation
The beam splitter works like the other accelerator multiblocks, they turn on with a redstone signal, and keep coolant topped up to prevent explosions.
Currently (v1.0.0-beta2), the beam splitter doesn't have any special behaviour when a redstone signal strength of less than 15 is applied.

## Maximum Energy
Like in beam diverters, maximum particle beam energy that can be split is E<sub>max</sub> = (q\*B<sub>d</sub>\*R)<sup>2</sup>/(2\*m), where E<sub>max</sub> is in GeV, q is the particle's charge, B<sub>d</sub> is the strength of the dipole, R is the radius (by default 160) and m is the particle's mass in MeV.

## Energy Loss
Beams split in this multiblock lose energy equal to E<sub>lost</sub> = E<sub>input</sub>\*q<sup>2</sup>/(6\*m<sup>4</sup>\*R<sup>2</sup>). Symbols and their units are the same as above.

## Focus Loss
The beams will still lose focus while inside the multiblock, so consider that while using this multiblock in your builds.

## Beam port toggling (NOT WORKING PROPERLY!)
**Warning: This behavior is not working properly as of v1.0.2 of QMD!**

Like other multiblocks (eg. beam diverter), you can add more beam ports for beam input and output from other sides of the multiblock. However, the multiblock must always have exactly 1 input port, and exactly 2 output ports.

Beam ports can be toggled between input or output mode when they receive a redstone signal, using sneak + multitool on them.