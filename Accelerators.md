At the core of Quantum Minecraft Dynamics are the Accelerator Multiblocks. There are many different types: Linear, Synchratron, Beam diverter and decelerator. 
All these do different things, but use the same basic principles and materials. Here we go into the basic principles.

## Cooling
Accelerators need to be cooled as they produce heat. If they overheat while operating, some of the overheating components will explode. To cool an accelerator you need to pipe in a cold coolant and pipe out a hot coolant. Each coolant has a different temperature this determines the minimum temperature your accelerator can reach. Example Liquid helium is 4 Kelvin (K), Liquid Nitrogen is 70 K. The valid coolants and their temperatures can be seen in JEI. To pipe coolant in and out of an accelerator you need at least 2 Accelerator Coolant Vents, one in input mode and one in output mode. The mode can be switched using the nuclearcraft multitool.

## Construction
 All Accelerators are made out of Accelerator Casing require an Energy Port, a input and output Coolant Vents. Inside each accelerator is a connected like of Beam Blocks that the particles will travel through. Around this beam can be 3 different types of component structures: Radio Frequency (RF) Cavities, Dipole Magnets and Quadrupole Magnets. Around these component structures there are coolers to cool the whole accelerator.

### Radio Frequency Cavities
A RF cavity is constructed from RF Cavity blocks of the same type in a ring of 8 around the accelerator beam as shown.
![2020-01-20_10 17 49](https://user-images.githubusercontent.com/8176057/72690434-84496580-3b70-11ea-91c8-0159e16825ad.png)
Rf Cavities cannot be directly next to each other requiring at least a block space between them. RF cavities increase the accelerating voltage of the accelerator and thus the energy of the resulting particle out the end. The accelerating voltage of each Rf Cavity is determined by the type of cavity block the are made of.

### Dipole Magnet
Dipole Magnets are created by placing an Accelerator Electromagnet of the same type above and below a beam and the filling the rest of the 3x3x3 space around that beam with Accelerator yokes. The strength of each dipole is the strength of the electromagnet used to create it.
![2020-01-20_11 29 32](https://user-images.githubusercontent.com/8176057/72691260-2caef800-3b78-11ea-8dfd-2e4aaf162b67.png)
Dipoles bend the path of beams so one must be placed in each corner. Dipoles can not be used in Linear Accelerators.

### Quadrupole Magnet
Quadrupole Magnets are constructed from 4 Accelerator Electromagnets of the same type around a Accelerator Beam as shown.
![2020-01-20_10 18 17](https://user-images.githubusercontent.com/8176057/72690449-a511bb00-3b70-11ea-9ba2-6f521e065df6.png)
Quadrupoles increase the focus (Basically inverse area/confinement) of the particle beam.The focus is used to tell how far a beam can travel. If the beam travels to far in a accelerator it will not output. So more quadrupoles need to be added to compensate the loss in focus. The strength of a quadrupole is determined by the type of electromagnet used to create it.

### Coolers
Each RF cavity block and electromagnet produce heat while operating. To get rid of this heat coolers are placed inside the accelerator. They only work if their required rules are met. These rules are shown on the tool tips of each cooler.
![2020-01-20_10 20 40](https://user-images.githubusercontent.com/8176057/72690464-c5da1080-3b70-11ea-8051-19652d692f87.png)