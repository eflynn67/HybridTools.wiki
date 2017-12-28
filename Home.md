## Gravitational Wave Hybrid Tools

HybridTools is toolkit for constructing and characterizing hybrid gravitational waves using SXS and PyCBC formats. Match and characterization calculations are based on an overlap integral maximization over time and phase. Python multiprocessing utilized in hybridChar_numerical.py and hybrid comparison script ligo_comp.py. For more technical information about this tool kit, a LaTex document is currently being written and should be available soon (hopefully).
#### Dependencies
1) PyCBC version 170902 or later is assumed
* Warning: updates to PyCbC may include changes to the get_td_waveform() format for numerical waveforms. This may require changes in the numerical simulation format. 
2) Python multiprocessing
3) Chad Galley's RomSpline found at <https://bitbucket.org/chadgalley/romspline>
4) Standard Scipy and Numpy modules

#### PyCBC

PyCBC plays a central role in this framework as it contains methods for the generation of Post-Newtonian and EOB waveforms as well as a number of tools useful for building and characterizing hybrid waves. An installation tutorial for PyCBC can be found at

<https://ligo-cbc.github.io/pycbc/latest/html/install.html>