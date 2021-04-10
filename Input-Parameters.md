# General 
The input parameters are at the first blocks of the `run*` codes. The comments in the blocks describe what the parameters are.

# Rudimentary Usage
Here I present some parameters that are constantly changed for customized usage.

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

## Spectral Run
Spectral runs are the files named `run*allk.m`. In general, one has to change the following parameters:
* `a_f` -- the time outputting the spectrum in a_eq (scale factor at matter-radiation equality)
* `k_initial` -- the smallest wavenumber of the spectrum
* `k_end` -- the largest wavenumber of the spectrum
* `k_del` -- the spectral resolution
Note that the k is in the unit of k_c22 (critical wavenumber for 10^-22 eV axion, typically ~ 1/100 kpc^-1).

## Evolutionary Run
* `a_f` -- the end time of the calculation
* `k` -- the wave mode in k_c22

# Other specific purposes
## Decay constant
* `N_i` -- number of iteration (larger for higher precision in determining decay constant)
* `res_i` -- resolution for iteration runs
* `a_stop` -- end point for iteration runs (shouldn't be too small but shouldn't be too large either for better efficiency)

## First Phase
* `res` -- first phase resolution

## CMB time calculation
* `m_e` -- electron mass in eV
* `m_n` -- neutron mass in eV
* `sigma_T` -- Thomson scattering cross section in eV^-2
* `T_CMB` -- current CMB temperature in eV
* `BE` -- Rydberg constant in eV

## Output File Name
This is put at the end of the code. One can adjust it for convenience.