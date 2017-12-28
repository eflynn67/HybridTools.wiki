### Units 

Geometric rhOverM polarization data and tOverM time data are converted to SI units so that it is consistent with PyCBC units. If needed there are functions to convert from SI to geometric units and the converse found in [[hybridmodules|https://github.com/eflynn67/HybridTools/wiki/Hybrid-Modules]].

### Numerical Waveform Formats
HybridTools requires all numerical data to be in format = 1 or format = 2 used by the SXS collaboration. For more details refer to <https://arxiv.org/abs/1703.01076> and <https://arxiv.org/abs/0709.0093v3>

### Hybrid Waveform Formats
Currently all hybrids are written to an h5 using the numerical injection format defined in [[Schmidt et al.|https://arxiv.org/abs/1703.01076]]. Here we use Format = 1 with the addition of a few pieces of metadata. Below is a complete list of metadata currently being written to all hybrid h5 files. This is subject to change as this convention is tentative at the moment:

    - Group that made the hybrid
    - Format Number (currently format =1)
    - Approximate Name
    - Simulation Name
    - EOS (if applicable)
    - Lmax = 2 (maximum l value of the spherical harmonics)
    - eta
    - Lower frequency at 1 Msun
    - Spins
    - LNhat (angular momentum vector)
    - nhat (separation vector)
    - Gravitational mass (Msun)
    - ADM mass (Msun)
    - Baryon mass (Msun)
    - Lambda values for both masses
    - Ending index of PN (for debugging purposes)
    - Ending index of the match window used for hybrid
    - Numerical starting frequency (Hz)
    - Shift time (seconds)
    - Hybridization frequency (Hz)
