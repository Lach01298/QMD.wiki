# Intro 
Target Chambers are where you smash particle beams into a fixed target of material to induce nuclear reactions.

# Construction
Target Chambers are a Cubes of Particle Chamber Casings or glass. They must have 2 Particle Chamber Ports, 1 input Particle Chamber Beam Port and Particle Chamber Energy Port. In the center there must be a Particle Chamber Target connected to any beam ports via a line of Particle Chamber Beams. Empty Target chamber without outputs shown:
![2020-01-20_12 05 12](https://user-images.githubusercontent.com/8176057/72691942-28d1a480-3b7d-11ea-8188-1a3ed4f977d9.png)

## Detectors
Detectors can be place in Target Chambers to speed up the process of converting items. For them to work they need to be place within a certain distance from the Target Chamber.

Target chamber with detectors in it:
![2020-01-20_12 08 53](https://user-images.githubusercontent.com/8176057/72692011-aac1cd80-3b7d-11ea-8549-a116858f08d4.png)

## Outputs
There can be 0 to 3 output beams depending on how the Target Chamber is constructed. The Position the output is in relative to the input determines which beam comes out. The beams come out 1 to 3 clockwise from the input and correspond to top to bottom in the Gui of the Target Chamber. But this can be switched by shift right clicking one of the 2 "side" beam ports

Chamber with 2 outputs:
![2020-01-20_12 16 43](https://user-images.githubusercontent.com/8176057/72692225-c1b4ef80-3b7e-11ea-9495-9e2be01d2b90.png)

# Operation
Particle beams at the right energy must be feed into the Target chamber to work. Here is an example:
![2020-01-20_12 21 22](https://user-images.githubusercontent.com/8176057/72692347-75b67a80-3b7f-11ea-8be2-33679a9ef470.png)
A 49 MeV proton beam is being smashed into a Aluminium Ingot this produces a beam of Alpha Particles, neutrons and protons each at 8829 keV. It is slowly converting the aluminium into sodium-22.

# JEI
![2020-02-10_17 38 58](https://user-images.githubusercontent.com/8176057/74127086-ad1fc080-4c2d-11ea-972d-8d9c0d9ef84b.png)
In this example carbon is bombarded with a proton between energies of 45-50 MeV this turns it into Beryllium-7 and releases an alpha particle, neutron and proton. This reaction is endothermic so the energy gain is negative. To calculate the output particle energies it is the inputed particle energy divide equally between the particles plus the energy released. e.g if a proton is inputed at 47 MeV the neutron will be released at 47/3 + -8.755 = 6.911 MeV 
