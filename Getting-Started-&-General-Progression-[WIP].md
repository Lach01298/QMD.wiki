This page has been created as a guide to starting QMD as well as give a general progression "path".

**It is currently WIP!**

# Stage 0: Setting up
In this stage, you are building up the infrastructure to support accelerator resource costs, and running costs.

## Chemicals Required
First, you need to build the following chemical chains: 
1) Calcium Sulfate
2) Boron Arsenide
3) Sulfuric Acid
4) Nitric Acid
5) Hydrochloric Acid

Other materials you should automate are diborane, hydrogen and deuterium for making particle sources.

## Machine Time
Afterwards, you need to craft the Atmosphere Collector, and the Ore Leacher.

The Atmosphere Collector is used to collect compressed air. For maximum efficiency, the collector must be placed in the air, with as few blocks as possible in a sphere of radius 4 around it. It produces up to 1,000 mb/t of compressed air at a cost of 100 RF/t (all numbers by default)
This compressed air is centrifuged in a centrifuge, to obtain Nitrogen, Oxygen, Argon, Neon and Helium gases. Nitrogen and Oxygen are useful in the acid production chains, while the other three gases are used in accelerator cooling (mainly Helium)

The Ore Leacher is a machine that takes in an ore, and 16 mb of each of the three aforementioned acids, to produce 3 ore dusts and a couple byproducts.
The byproducts are essential for progression in the mod, as many components in the various multiblocks require them. Some byproducts can be found from other mods, outside of QMD (for example, Nickel from Thermal Series or Immersive Engineering). For other byproducts that you can't get outside of QMD, you must use the ore leacher to obtain them.

*insert pic of ore leacher/atmosphere collector setup*

## Spicing it up!
Once you have set up the above, you will need a fission reactor with irradiators. In order to make an accelerator, you will need a resource called "N-Type Doped Silicon". It is obtained by placing Silicon Wafers in a (fission reactor, **not the machine**) irradiator. It is recommended to have an irradiator or two in a reactor dedicated to N-type doped silicon production.


# Stage 1: (Linear) Accelerator Time
The moment you have been waiting for: Accelerators!
It is time to gather up a crapton of resources: iron, steel, tough alloy, bronze, stainless steel, as well as various alloys such as thermoconducting, magnesium diboride or niobium-titanium!

Note: Mechanics of accelerators such as cooling, operation and construction will not be discussed here, please refer to the appropriate wiki pages!

## P-doped silicon
The next step in QMD progression is obtaining the P-doped type silicon, required for higher tier multiblocks.
For this purpose, you need a linear accelerator and a target chamber, as well as a diborane canister and silicon wafers.
Looking at the recipe stats in JEI, you will need a boron ion with an energy of 500 keV to 1 MeV, and a (minimum) focus of 2, to obtain the P-doped type silicon.
This means, you will need an accelerator with a voltage between 500 kV and 1 MV, as well as a quadrupole strength of at least 2.5, so that the particle is able to reach the target chamber with the required focus.

Tips: The target chamber can be placed adjacent to the linear accelerator to save some focus.
The target chamber does not need detectors, you can add them if you'd like for making P-doped silicon more quickly!


# Stage 2: Synchrotrons make me dizzy
After obtaining your p-doped silicon, you can move to the next tier of QMD multiblocks, which are the synchrotrons. The synchrotrons are used to create particles with vastly higher energies, required for the most advanced of recipes! However, there's a catch...

Note: Likewise with linear accelerators, please refer to the appropriate wiki page for synchrotrons.

## The minimum energy requirement
Synchrotrons do not take ion sources, they need particles piped into them. Not just any particles, but particles with at least 5 MeV (default configs) of energy! Therefore, it is mandatory to have a linear accelerator that is able to accelerate particles at such energies.

## Synchrotrons are very useful!
Synchrotrons are able to accelerate particles at very high energies, which are impractical (or impossible) to obtain with linear accelerators. These particles are able to perform target chamber recipes, required to get certain materials (or becoming an alternative source of ore leacher materials)
Here's a list of recipes you'll need to perform:
- Light Fission Waste (provides Strontium for BSCCO)
- Heavy Fission Waste (provides Neodymium)
- Spallation (provides various useful materials like Tungsten, Iridium, Osmium, Platinum, Hafnium)

Other useful recipes:
- Transmutations (Chromium -> Titanium, Zirconium -> Strontium/Yttrium)

# Stage 3: New resources
The late game of QMD requires the most resources (just more of what was already required), as well as some very advanced resources, such as BSCCO, Super Alloy and Osmiridium. Each resource will get a small section showcasing its uses.

## BSCCO uses
BSCCO is used to craft the HEV suit, an RF-powered suit that has various special abilities, and provides a lot more radiation resistance than the hazmat suit!
BSCCO can be used to craft BSCCO components, which have the best stats of any component, but also make a lot of heat, making them harder to use than other components.
Lastly, BSCCO is used in elite processors, to craft controllers for the most advanced of multiblocks (and also HEV suit)

## Super Alloy
Super Alloy is a crafting ingredient for the HEV suit, for some multiblock controllers, and the super alloy turbine blades!
These blades have a very high efficiency, which can increase your power generation from your turbine. However, they're pretty expensive to craft...

## Osmiridium
An instrumental component in all vacuum chamber multiblocks! It is required to craft the casing and many of the internal components comprising these multiblocks.

# Stage 4: The rise of the Vacuum Chamber
You've built so many accelerators and target chambers, sunk tens of thousands of ingots, billions of RF, days of playtime to reach this point. Are you ready to do this again? If you are, great rewards await you.

## The Nucleosynthesis Chamber
The Nucleosynthesis Chamber (NSC) is a multiblock that can perform muon-catalyzed fusion, and the r-process.
Muon-catalyzed fusion can be used to fuse light elements/isotopes with the aid of muons, producing heat. This heat can be captured via a mercury coolant, which is input into a turbine to make energy. With the correct setup, you can make hundreds of kRF/t out of essentially water!

R-process is a process found in stars, in which elements absorb neutrons to turn into new, heavier elements. The r-process starts from iron, and can reach Cf-252 (in QMD). In the NSC, you input 1,000 mb of molten element and neutrons, and it starts transmuting into a heavier element!
The r-process is a fairly endothermic process (requires energy), so it's nearly impossible to produce energy from it!

## The Neutral Exotic Containment
Neutral Exotic Containment (basically antimatter storage) is a multiblock in which antiparticles (or a particle-antiparticle pair) can be input, to produce antimatter. You can use cells to store the contained antimatter, for making Trinity antimatter bombs, or for ammo for Lepton Cannons or Gluon Guns! The multiblock must have a constant supply of coolant and energy, else it can explode and emit a powerful gamma ray flash, killing entities nearby.