Open computers can be used to read information from and control accelerators. to use OC with accelerators simply place a Accelerator Computer Port in the wall of the accelerator and hook a computer up to it. All commands are component commands. you can test them out in the lua prompt using `component.qmd_accelerator.` Here is what commands are available. 

* isComplete()
Returns a Boolean. True if the accelerator is complete else false.

* isAcceleratorOn()
Returns a Boolean, True if the accelerator is on else false.

* getNumberOfRfCavity()
Returns a Integer. The number of RF cavities in the accelerator.

* getNumberOfDipole()
Returns a Integer. The number of dipole magnets in the accelerator.

* getNumberOfQuadrupole()
Returns a Integer. The number of quadrupole magnets in the accelerator.

* getTemperature()
Returns a Integer. The temperature of the accelerator.

* getHeatBufferInfo()
Returns a Table with (stored_heat, heat_capacity).

* getCoolingInfo()
Returns a Table with (cooling_fluid, cooling, max_coolant_in, max_coolant_out).

* getHeatingInfo()
Returns a Table with (internal_heating, external_heating, max_external_heating, ambient_temperature).

* getSizeInfo()
Returns a Table with (x_length, y_length, z_length, volume, surface_area).

* getBeamInfo()
Returns a Table with (beam_length, beam_radius).

* getEnergyInfo()
Returns a Table with (energy_required, energy_stored, energy_capacity, energy_efficiency).

* getStats()
Returns a Table with (accelerating_voltage, dipole_strength, quadrupole_strength, input_particle_min_energy).

* hasParticle()
Returns a Boolean 

* getInputParticleInfo()
Returns a Table with (type, amount, energy, focus).

* getOutputParticleInfo()
Returns a Table with (type, amount, energy, focus).

* getSynchrotronParticleInfo()
Returns a Table with (type, amount, energy, focus).

* getParticleInfo()
Returns a Table with (type, mass, energy, charge, spin, interacts_with_em, interacts_with_weak, interacts_with_stong).

* hasIonSource()
Returns a Boolean 

* getIonSourceInfo()
Returns a Table with (source_item, particle_type, amount, energy, focus).

* setEnergyPercetage()
Returns a Integer 

* getEnergyPercetage()
Returns a Integer 

* setComputerControlled()
Returns a Boolean

* isComputerControlled()
Returns a Boolean

* swichBeamPort()
Returns a Boolean

* getBeamPortMode()
Returns a Boolean

* getBeamPortSwitchMode()
Returns a Boolean

* getBeamPortSwitchMode()
Returns a Boolean