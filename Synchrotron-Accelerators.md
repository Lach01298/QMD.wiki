Synchrotron Accelerators accelerate particles put into them to much higher energies.

# Construction
Synchrotron Accelerators are a square torus of Accelerator Casings or Glass that must be 5 wide. Like all Accelerators they require Coolant vent in input and output modes and an Energy Port. There must be a continuous ring of Accelerator Beams down the centre. Any Beam Port must be placed on the same level as the beam ring and there must be a beam block connecting it to the beam ring. At each corner and beam port intersection there must be a dipole magnet.

Pictured is a empty Synchrotron Accelerator with out dipoles.
![2020-08-12_17 42 58](https://user-images.githubusercontent.com/8176057/89988737-4efa9580-dcc3-11ea-8c51-364f32beb9c4.png)

With dipoles.
![2020-08-12_17 50 51](https://user-images.githubusercontent.com/8176057/89989553-6f771f80-dcc4-11ea-9c99-713567460793.png)

Inside the Accelerator there can be 3 types of structure A Radio Frequency (RF) Cavity, a Quadrupole Magnet or a Dipole Magnet.
## RF Cavity
Same as [Linear Accelerator](https://github.com/Lach01298/QMD/wiki/Linear-Accelerators).

## Quadrupole Magnet
Same as [Linear Accelerator](https://github.com/Lach01298/QMD/wiki/Linear-Accelerators).

## Dipole Magnet
Are created by placing an Accelerator Electromagnet of the same type above and below a beam and the filling the rest of the 3x3x3 space around that beam with Accelerator yokes. The strength of each dipole is the strength of the electromagnet used to create it.
![2020-01-20_11 29 32](https://user-images.githubusercontent.com/8176057/72691260-2caef800-3b78-11ea-8dfd-2e4aaf162b67.png)
Dipoles bend the path of beams so one must be placed in each conner.

## Coolers
Same as [Linear Accelerator](https://github.com/Lach01298/QMD/wiki/Linear-Accelerators).

# Operation
Same as [Linear Accelerator](https://github.com/Lach01298/QMD/wiki/Linear-Accelerators) except without the Ion source. The particle beam must come from a Linear Accelerator connected to the Syncratron via Beamline pipes


## Particle Energy
The resulting Particle Energy is more complicated to figure out than a linear accelerator the energy is limited by 2 factors it is the smaller of the 2. These factors are from the dipole field strength and the synchrotron radiation losses. 
 
The max energy (in GeV) from the dipole strength `E_f=(q*B_d*R)^2/(2m)` where `q` is the particle charge, `B_d` is the dipole strength which is the sum of the strengths of the dipoles, `R` is the radius of the synchrotron and 'm' is the mass of the particle in MeV/c^2.
For heavy particles like the proton this is the major concern.

The max energy (in GeV) from the Radiation losses `E_r=m(3*VR/|q|)^0.25` where `V` is the accelerator's voltage (in kV).
For light particles like the electron this is the major concern.

## Focus 
Same as [Linear Accelerator](https://github.com/Lach01298/QMD/wiki/Linear-Accelerators).

## Power Usage
Same as [Linear Accelerator](https://github.com/Lach01298/QMD/wiki/Linear-Accelerators).

## Max Heating
Same as [Linear Accelerator](https://github.com/Lach01298/QMD/wiki/Linear-Accelerators).

# Control

## Redstone
Accelerator Beam Ports can be controlled using redstone. By default if a disabled port is given a redstone pulse it will turn into a input port and turn the previous input port off into a disabled port. This can be changed by shift right clicking with an empty hand on port. Changing the switch type to output mode. This means if the disabled port is giving a redstone pulse it will turn into an output port and disable the previous output.

Just like on the [Linear Accelerator](https://github.com/Lach01298/QMD/wiki/Linear-Accelerators) the strength of the redstone signal on the controller determines the output particle energy. 
