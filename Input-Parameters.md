# General 
The input parameters are at the first blocks of the `run*` codes. The comments in the blocks describe what the parameters are.

# Rudimentary Usage
Here I present some parameters that are constantly changed for costume usage.

## Choose a desired universe background:
* `Omega_axion` -- the ratio of the axion density to the critical density today
* `Omega_baryon` -- the ratio of the baryon density to the critical density today
* `Omega_neutrino` -- the ratio of the neutrino density to the critical density today
* `Omega_photon` -- the ratio of the photon density to the critical density today
* `kappa21` -- the ratio of the massive axion density to light axion density today (This only appears in multi-component cases. In Axion-CDM universe, this refers to (CDM density)/(Axion density).)
* `Hubble_constant` -- current Hubble constant/100 in km/s/Mpc

## Choose desired axion types:
* `mr` -- the axion mass in 10^-22 eV. For multi-component universes, this is the axion mass for the lighter component.
* `mu` -- (only in two-axion cases) the mass ratio of massive component to light component (always larger than 1)

### Single component universe
* `angle_shift` -- the zeroth order angle shift from the top of the axionic potential.

### Two-axion universe
* `angle_shift1` -- the angle shift for the lighter component
* `angle_shift2` -- the angle shift for the massive component

### Axion-CDM universe
* `angle_shift1` -- the angle shift for the axion component