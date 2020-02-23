# Intro 
Beam Diverters can change the direction a charged particle beam goes. Doing so the particle beam losses energy to synchrotron radiation.

# Construction
Beam Diverters are a 5x5x5 cube of accelerator casing that has a dipole filling the center. All the same requirements of a accelerator are required. So it must have a Coolant inlet, outlet and energy port. The Beam Diverters does not need coolers in them. 

Pictured is a vertical Beam Diverter.
![2020-02-23_12 09 16](https://user-images.githubusercontent.com/8176057/75101735-6d95a300-5635-11ea-8dcc-4350e3748e95.png)

# Operation
For Beam Diverter to function it needs to be cooled to below 10 K. This is done by pumping liquid helium into the coolant inlet as a result the helium comes out of the coolant outlet to be recondensed for later use. Cooling a Beam Diverter does not use power just liquid helium.

To Start the Beam Diverter just give the controller a redstone signal. Note: this will start the power usage which can be quite high and increase the heating to the max heating. 

## Maximum Particle Energy
The Maximum particle energy (in GeV) the Beam Diverter can bend is 'E=(QdR)^2/(2m)' where 'Q' is the particle charge, d is the dipole strength (this depends on what electromagnet you use), 'R' is the Beam diverters effective radius (this by default is 100 but can be set in the configs) and 'm' is the mass of the particle in MeV/c^2.

## Particle Energy loss
The amount of Energy lost by a particle bent in the Beam Diverter is 'E_loss= E * Q^2/(6*m^4*R^2)' where 'E' is the energy of the particle, 'Q' is the particle charge, 'm' is the mass of the particle in MeV/c^2 and 'R' is the Beam diverters effective radius (this by default is 100 but can be set in the configs).

Note:the energy loss only occurs when the beam is bent if it goes straight through no energy is lost.

## Luminosity 
The Beam Luminosity is lost like in Accelerators so make sure that the luminosity is high enough to get through the beam diverter.

## Power Usage
Same as [Linear Accelerator](https://github.com/Lach01298/QMD/wiki/Linear-Accelerators).

## Max Heating
Same as [Linear Accelerator](https://github.com/Lach01298/QMD/wiki/Linear-Accelerators).


# Control
## Redstone
Accelerator Beam Ports can be controlled using redstone. By default if a disabled port is given a redstone pulse it will turn into a input port and turn the previous input port off into a disabled port. This can be changed by shift right clicking with an empty hand on port. Changing the switch type to output mode. This means if the disabled port is giving a redstone pulse it will turn into an output port and disable the previous output.
