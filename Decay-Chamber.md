# Intro 
Decay Chambers are where you unstable particles to decay.

# Construction
Decay Chambers are a Cubes of Particle Chamber Casings or glass. They must have one input Particle Chamber Beam Port and Particle Chamber Energy Port. In the center there must be a Particle Chamber Target connected to any beam ports via a line of Particle Chamber Beams. Empty Target chamber without outputs shown:

## Detectors
Detectors can be place in Decay Chambers to increase the particle efficiency of the recipe up to a max of 100%. For them to work they need to be place within a certain distance from the Particle Chamber.

## Outputs
There can be 0 to 3 output beams depending on how the Decay Chamber is constructed. The Position the output is in relative to the input determines which beam comes out. The beams come out 1 to 3 clockwise from the input and correspond to top to bottom in the Gui of the Decay Chamber. But this can be switched by shift right clicking one of the 2 "side" beam ports


# Operation
Unstable Particle beams at feed into the Decay chamber to work. Here is an example:

# JEI
Here is an Decay Chamber recipe in jei.
![2020-02-10_08 07 53](https://user-images.githubusercontent.com/8176057/74110064-5be7e080-4bdd-11ea-9333-3a59b03cefe1.png)
In it a neutron decays into proton, electron and electron antineutrino. The amount indicates the amount of particles in the reaction in this case all 1. The energy indicates the amount of energy released to each particle in the decay in this case 262 keV. So if a 500 keV neutron is inputted the initial energy will be split equally to all particles then the energy added so for the proton 500/3 + 262 = 428 keV. The particle Efficiency  tells you the base particle efficiency for the reaction. here is 100% so each neutron creates a proton, electron and electron antineutrino. If it were 50% each each neutron creates half a proton, electron and electron antineutrino so you will need to input at least 2 pu/t of Neutrons to get an output.

