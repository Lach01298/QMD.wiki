# Intro 
Linear Accelerators accelerate particles from a Ion source to high energy.

# Construction
Linear Accelerators are a cuboid of Accelerator Casings or glass that must be 5 wide. They must have a Coolant inlet, outlet and energy port. There must be a continuous line of Accelerator Beams down the center. where the beams meet the casing there must be an accelerator Ion source at one end and a Accelerator beam port at the other.

Pictured is a empty Linear Accelerator.
![](https://imgur.com/JlSDloC)

Inside the Accelerator there can be 2 types of structure A Radio Frequency (RF) Cavity or a Quadrupole Magnet.
## RF Cavity
A RF cavity is constructed from RF Cavity blocks in a ring of 8 around the accelerator beam as shown. Rf Cavities cannot be directly next to each other requiring at least a block space between them. RF cavities increase the accelerating voltage of the accelerator and thus the energy of the resulting particle out the end.

## Quadrupole Magnet
Quadrupole Magnets are constructed from 4 Accelerator Electromagnets around a Accelerator Beam as shown. Quadrupoles increase the luminosity (Basically focus/confinement) of the particle beam. Currently Luminosity is used to tell how far a beam can travel in a beam line and that a target chamber to perform a recipe must have a beam of at least 100 lu (Luminosity Units). In the future luminosity will be more important for colliders.

## Coolers
each component rf cavity blocks and electromagnet produce heat while operating to get rid of this heat coolers are placed inside the accelerator. They only work if there required rules as shown on the tool tip are meet.

# Operation
For Accelerator to function they need to be cooled to below 10 K. This is done by pumping liquid helium into the coolant inlet as a result the helium comes out of the coolant outlet to be recondensed for later use. Cooling a Accelerator does not use power just liquid helium.

To choose the particle you want to accelerate you must place a item e.g a canister of gas in the Accelerator Ion Source. the item will be used up while the accelerator is running so must be continually replaced for the accelerator to function. 

To Start the accelerator just give the controller a redstone signal. Note: this will start the power usage which can be quite high and increase the heating to the max heating. 

