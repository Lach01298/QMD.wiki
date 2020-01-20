# Intro
In Quantum Minecraft Dynamics (QMD) there are many particles each with different properties.
Currently in QMD are:
* All the fundamental particles of the standard model of particle physics
* Some light nuclei and anti-nuclei

A Particles properties can be seen using Jei:
![2020-01-20_12 36 34](https://user-images.githubusercontent.com/8176057/72692712-9089ee80-3b81-11ea-9730-2d608e121379.png)

# Particle Stacks
In QMD particles are stored in "particle stacks" like items in minecraft are stored in "item stacks". But there are major differences between particle stacks and item stacks. Particle Stacks cannot be held by the player they are not items but generally beams of particles.

Particle stacks have these properties:
* Amount in particle units (pu)
* Mean energy the average energy of the particles in keV
* Luminosity how focused/compact the particles are in luminosity units (lu)

Recipes can require certain particles to have certain amounts energies and luminosities. This can be seen in jei.

Here is an example of a target chamber recipe:
![2020-01-20_12 48 34](https://user-images.githubusercontent.com/8176057/72693041-40ac2700-3b83-11ea-919e-439fa068e05e.png)
This says that it requires a beam of deuterons at a minimum energy of 4000 keV with a maximum energy of 4000*(1 + 25%) = 5000 keV because the range is 25%. It also requires 166 kpu meaning if we supply 100 pu/t it will take 166000/100 = 1660 ticks or 83 seconds to complete.

Also looking at the output particle: 
![2020-01-20_12 57 13](https://user-images.githubusercontent.com/8176057/72693311-67b72880-3b84-11ea-8e98-dfbd64c50e0f.png)
We see it has a energy of 7152 keV this means that the energy of the resulting particle will be the energy we put in +7152 keV so the reaction releases energy. If there are multiple particle outputs the input energy is split evenly between the output particles.We also se that this releases 30 pu of alpha particles that means that if we put in a beam of 100 pu/t a beam of 30 pu will come out.