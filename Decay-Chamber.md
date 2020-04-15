Decay Chambers are where you unstable particles to decay.

# Construction
Decay Chambers are a Cubes of Particle Chamber Casings or glass. They must have one input Particle Chamber Beam Port and Particle Chamber Energy Port. In the center there must be a Particle Chamber Target connected to any beam ports via a line of Particle Chamber Beams. Empty Target chamber without outputs shown:
![2020-04-15_16 19 43](https://user-images.githubusercontent.com/8176057/79305466-cb0fe700-7f36-11ea-838f-7d206835815f.png)

## Detectors
Detectors can be place in Decay Chambers to increase the chambers efficiency. For them to work they need to be place within a certain distance from the Particle Chamber.
![2020-04-15_16 23 44](https://user-images.githubusercontent.com/8176057/79305494-db27c680-7f36-11ea-9319-a0c1b8be5324.png)

## Outputs
There can be 0 to 3 output beams depending on how the Decay Chamber is constructed. The Position the output is in relative to the input determines which beam comes out. The beams come out 1 to 3 clockwise from the input and correspond to top to bottom in the Gui of the Decay Chamber. But this can be switched by shift right clicking one of the 2 "side" beam ports


# Operation
Unstable Particle beams are feed into the Decay chamber to work. Here is an example:
![2020-04-15_18 19 45](https://user-images.githubusercontent.com/8176057/79314957-c0108300-7f45-11ea-8a3d-bfa5c07e9b62.png)
A 20 pu/t 237.41Mev pion + beam decays into 20 antimouns and muon neutrinos. To calculate how many the energy and pu/t of output beams we use the same equations as in the [Target chamber](https://github.com/Lach01298/QMD/wiki/Target-Chamber). The focus is the same as the input beam. This example continues in the next section JEI.
# JEI
![2020-04-15_18 21 28](https://user-images.githubusercontent.com/8176057/79315153-f77f2f80-7f45-11ea-8d98-97bd015a9b66.png)
Here we see important information about the recipe.
The same as in the [Target chamber](https://github.com/Lach01298/QMD/wiki/Target-Chamber) the pu/t outputted is `a_out = a_in*a*(crossSection*efficiency <=1)` so for the example in the previous section `20*1*(1)= 20` since `(0.99*1.30 > 1)`. THe energy is calculated the same to `E=(E_0+Q)/n` in this case only 1 antimuon and 1 muon neutrino is outputted in the recipe so `n = 2` so `(237.41Mev + 33.899 MeV)/2 = 135.6545 Mev -> 135.654Mev` the last digit is lost because the lowest energy in QMD is 1 keV.


