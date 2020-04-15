# Intro 
Linear Accelerators can operate in one of two modes. The first accelerates particles from a Ion source to high energy. The second accelerates particles put into it to higher energies.

# Construction
Linear Accelerators are a cuboid of Accelerator Casings or glass that must be 5 wide. They must have a Coolant inlet, outlet and energy port. There must be a continuous line of Accelerator Beams down the center. Where the beams meet the casing there must be an accelerator Ion source (or input beam port if in 2nd mode) at one end and an output Accelerator Beam Port at the other.

Pictured is a empty Linear Accelerator.
![2020-01-20_09 43 26](https://user-images.githubusercontent.com/8176057/72690412-549a5d80-3b70-11ea-8d10-38bff375340f.png)

Inside the Accelerator there can be 2 types of structure A Radio Frequency (RF) Cavity or a Quadrupole Magnet.
## RF Cavity
A RF cavity is constructed from RF Cavity blocks of the same type in a ring of 8 around the accelerator beam as shown.
![2020-01-20_10 17 49](https://user-images.githubusercontent.com/8176057/72690434-84496580-3b70-11ea-91c8-0159e16825ad.png)
Rf Cavities cannot be directly next to each other requiring at least a block space between them. RF cavities increase the accelerating voltage of the accelerator and thus the energy of the resulting particle out the end. The accelerating voltage of each Rf Cavity is determined by the type of cavity block the are made of.

## Quadrupole Magnet
Quadrupole Magnets are constructed from 4 Accelerator Electromagnets of the same type around a Accelerator Beam as shown.
![2020-01-20_10 18 17](https://user-images.githubusercontent.com/8176057/72690449-a511bb00-3b70-11ea-9ba2-6f521e065df6.png)
Quadrupoles increase the focus (Basically inverse area/confinement) of the particle beam. Currently focus is used to tell how far a beam can travel. If the beam travels to far in a accelerator it will not output. So more quadrupoles need to be added to compensate the loss in focus. The strength of a quadrupole is determined by the type of electromagnet used to create it.

## Coolers
each component rf cavity blocks and electromagnet produce heat while operating to get rid of this heat coolers are placed inside the accelerator. They only work if there required rules as shown on the tool tip are meet.
![2020-01-20_10 20 40](https://user-images.githubusercontent.com/8176057/72690464-c5da1080-3b70-11ea-8051-19652d692f87.png)

# Operation
For Accelerator to function they need to be cooled to below 10 K. This is done by pumping liquid helium into the coolant inlet as a result the helium comes out of the coolant outlet to be recondensed for later use. Cooling a Accelerator does not use power just liquid helium.

To choose the particle you want to accelerate you must place a item e.g a canister of gas in the Accelerator Ion Source. the item will be used up while the accelerator is running so must be continually replaced for the accelerator to function. 

To Start the accelerator just give the controller a redstone signal. Note: this will start the power usage which can be quite high and increase the heating to the max heating. 

## Particle Energy
The resulting Particle Energy is calculated using `E= E_0 +|q|V` where 'E_0' is the starting energy (normally 0 for an Ion source), `q` is the particles charge and `V` is the accelerators voltage which is the sum of all the RF Cavities (the structure not the block) voltages.

## Focus
The resulting focus is calculated using `f=f_0+Sl+B_q` where `f_0` is the starting focus (normally 0 for an Ion source), `S` is the beam attenuation rate (this can be seen on Beamlines tool tip), `l` is the length of the accelerator and `B_q` is the Quadrupole strength of the accelerator which is the sum of the strength of each quadrupole.

## Power Usage
`P=p/e` where `p` is sum of all the components Base Power and `e` is the average component efficiency.

## Max Heating
`H=H_c+H_e` where `H_c` is sum of all the components Heat Produced and `H_e` is the maximum external heating which is `H_e=T_e*0.001*A` where `T_e` is the environment temperature usually around 300 K and `A` is the surface area of the accelerator.

# Ion Source
The Ion source must be placed at one end of the beam pointing inwards. Its job is to create the particles from items and put them into the accelerator. Items can be piped into the ion source and it also has a gui for manual access. Ion source recipes can be looked up in JEI. Here is an example:
![2020-02-10_16 50 22](https://user-images.githubusercontent.com/8176057/74124351-1d2a4880-4c26-11ea-909c-bcc531894469.png)
A canister of hydrogen creates 100 pu/t of protons with a starting energy of 0 eV and starting focus of 0.

# Control

## Redstone
The output particle energy can be controlled with a redstone signal. If a redstone power of 15 (max) is applied to the controller it will output the maximum energy anything less than 15 it will output the corresponding fraction of the maximum energy eg a power of 2 is 2/15= 13.3%

