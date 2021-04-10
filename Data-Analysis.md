This page is mainly for dealing with the output data from `run*allk.m`.
## Header line
In the output data, one can see what universe background one has chosen. The header lines also provide the calculated critical wavenumber `k_c` for the mass chosen and `k_c22` for 10^-22 eV axions. A special parameter `F` is the ratio of the Hubble parameter to the Hubble parameter with only radiation terms included at the chosen time.

## Data
* The scales k/k_c is put at the first column of the data
* Anything starting with `Delta...` is the covariant energy density. In a sufficiently late time, the covariant energy density is approximated to be the conventional energy density. To get a transfer function, one can divide the density by the density from CDM calculation with the same universe configuration.
* Anything starting with `g...` is the velocity potential times the Hubble constant with only radiation terms. One can directly divide it by the `g...` from CDM data with the same universe configuration to get a transfer function since the Hubble constant is essentially the same.
* Any `A` refers to axion
* Any `b` refers to baryon
* Any `r` refers to photon