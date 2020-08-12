Target Chambers are where you smash particle beams into a fixed target of material to induce nuclear reactions.

# Construction
Target Chambers are a Cubes of Particle Chamber Casings or Glass. They can be any odd size from 3 to 9 across. They must have only one Particle Chamber Beam Port in input mode but can have from 0 to 3 Beam Ports in output mode. They must have Particle Chamber Energy Port  and can have the option of Particle Chamber ports for piping items in and out . In the centre there must be a Particle Chamber connected to any beam ports via a line of Particle Chamber Beams. 
Empty 5x5x5 Target chamber without outputs shown:
![2020-08-12_20 58 39](https://user-images.githubusercontent.com/8176057/90007758-a65a2f00-dcde-11ea-9ed5-cc751c77ff79.png)

## Detectors
Detectors can be place in Target Chambers this increases the efficiency of the chamber which speeds up the process of converting items and can make reactions more efficient. For them to work they need to be place within a certain distance from the Target Chamber shown on their tool tip.

5x5x5 Target chamber with one output Beam Port, one Particle Chamber Port and detectors in it:
![2020-08-12_21 03 30](https://user-images.githubusercontent.com/8176057/90008368-8d05b280-dcdf-11ea-8018-8c237685abf6.png)

## Outputs
There can be 0 to 3 output beams depending on how the Target Chamber is constructed. The Position the output is in relative to the input determines which beam comes out. The beams come out 1 to 3 clockwise from the input and correspond to top to bottom in the Gui of the Target Chamber. But this can be switched by shift right clicking one of the 2 "side" beam ports

Chamber with 2 outputs:
![2020-01-20_12 16 43](https://user-images.githubusercontent.com/8176057/72692225-c1b4ef80-3b7e-11ea-9495-9e2be01d2b90.png)

# Operation
Particle beams at the right energy must be feed into the Target chamber to work. Here is an example:
![2020-04-15_16 53 25](https://user-images.githubusercontent.com/8176057/79307653-969e2a00-7f3a-11ea-94ee-768d6f3fbd86.png)
A 100 pu/t 2.014 GeV proton beam is being smashed into a Lead Ingot this produces a beam of positive Pions and negative Pions each at 20 pu/t 237.14 MeV. It is slowly converting the Lead Ingot into a Platinum Ingot. The focus of the output beams is the same as the input beam. To calculate how much the pu/t and energy of the output beams we need to look at the recipe in JEI.

# JEI
![2020-04-15_16 53 11](https://user-images.githubusercontent.com/8176057/79308294-acf8b580-7f3b-11ea-90b5-7c66e578a693.png)
Here we see important information about the recipe.

 This is the same example as given in the Operation. we can see that 1 pu of Pion + is made and that the cross-section is 4% so to calculate the amount of pion + outputted we use `a_out = a_in*a*(crossSection*efficiency <=1)` where `a_in` is the amount of particles inputted, `a` is the amount said in the recipe, `crossSection` is the recipe Cross-Section and `efficiency` is the chambers efficiency. So in this case `100*1*0.04*5.10 = 20.4 -> 20` so 20 pu is outputted as in the picture in the Operation section. Note that the value of `crossSection*efficiency` is capped at 100% e.g if the chamber efficiency was 5000%: it would output `100*1*1 = 100` not `100*1*0.04*50 = 200`.

To figure out the energy of the particles out we use `E=(E_0+Q)/n`where `E_0` is the input particle energy `Q` is the energy released and `n` is the total amount of particles outputted in the recipe. In the example case 1 pion + and 1 pion - are outputed so `n = 2` so `(2.014 GeV + -1.539 GeV)/2 = 0.2375 GeV = 237.5 MeV` which is close to the 237.14 MeV the reason for the difference is that the actual energy of the input beam is not exactly 2.014 GeV there is some rounding errors with the gui (and the code)

