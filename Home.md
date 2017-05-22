## Gravitational Wave Hybrid Tools

Here we provide a preliminary toolkit for constructing and characterizing hybrid gravitational waves using SXS and PyCBC formats. Match and characterization calculations are based on maximizing an overlap integral over time and phase. Python multiprocessing is compatible with hybrid2.py and hybridChar.py scripts. Numpy and Scipy are assumed to be installed.

**Note:** HybridTools currently only work on the ORCA cluster at CSU Fullerton. No ports to other machines have been seriously considered yet.

#### PyCBC

PyCBC plays a central role in this framework as it contains methods for the generation of Post-Newtonian and EOB waves as well as a number of tools useful for characterizing hybrid waves. An installation tutorial for PyCBC can be found at

<https://ligo-cbc.github.io/pycbc/latest/html/install.html>