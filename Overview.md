# File Structure
## There are total 3 folders:
* `Single_Axion_active`: computes the perturbations in asingle component axionic universe.

* `Two_Axion_active`: computes the perturbations in a two-component axionic universe

* `Axion_CDM_active`: computes the perturbations in an axion-CDM combined universe.

## File names:
* Files starting with `run*` are the main function that one can input required parameters and run the programs.
  1.  The ones called `run*active.m` compute the evolution of the perturbations for a single mode. This can be used to check where goes wrong when one finds the program for the spectra breaks down.
  2.  The ones called `run*allk.m` outputs the spectra at a given time.

* Files starting with `calculate*` and `Psi.m` are the functions for Runge-Kutta integration. The names and the contents of these files should NOT be changed unless one has some specific purposes; otherwise, the main program may not run properly.

* There is an addition file called `Data_analysis.m`, which is an example for data analysis in a single component universe. I hope this helps on understanding the data structure.

# Output
1. Running `run*active.m` gives the evolution of axion, baryon and photon density and velocity perturbations. It also generates the evolution of metric perturbations. These figures will be directly presented on the screen but not saved.

2. Running `run*allk.m` provides the density and velocity perturbations for every wave modes at a given time. It saves the critical k_c, axion, baryon, photon density and velocity potential as well as some input parameters in a ".txt" file. One can see the file name at the bottom of the code. The name generally includes the universe one has chosen, including the axion mass(es), axion angle(s), the time, axion energy ratio (only in multi-component universes), the range of wavenumber k.