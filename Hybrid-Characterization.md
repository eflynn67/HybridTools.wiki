# hybridChar_numerical.py User Guide
This script imports both a family of PN's from LALsim using PyCBC and a family of numerical simulation from a directory. Hybrid characterizations or waveform comparisons are done with respect to the following parameters
1. Different analytic models (EOB and PN) from PyCBC library. 
2. Numerical Resolution and Extrapolation Order
3. Upper and lower bounds in time and frequency domains for both numerical and analytic models

Here we give an overview of hybridChar_numerical.py and how to use it to perform a characterization or comparison with respect to any combination of these parameters. 

## What the User Needs to do.

### Comparisons between Analytic and Numerical Simulations and Hybrid Characteriazation
 If one is interested in analytic and numerical comparisons, initial masses, spins, and tidal coefficients must be set by the simulation. Here is a list of parameters that must be manually set before the script can run with example settings filled in.

    PN_names = ['TaylorT2','TaylorT4']
    sim_paths = ['../Simulations/BNS/Haas/Haas_Reformat_rh_CceR2090_l2_m2.h5'] 
    wave_read = h5py.File(sim_paths[0], 'r')
    lambda_initial1 = wave_read.attrs['lambda1']
    lambda_final1 = wave_read.attrs['lambda1']
    lambda_initial2 = wave_read.attrs['lambda2']
    lambda_final2 = wave_read.attrs['lambda2']
    delta_tidal = 1.0
    tidal_range1 = np.arange(lambda_initial1,lambda_final1+1,delta_tidal)
    tidal_range2 = np.arange(lambda_initial2,lambda_final2+1,delta_tidal)
    ip1 = 0
    match_i = 0
    final_start_index = 600
    delta_start_index = 50
    starting_index = np.arange(0,final_start_index,delta_start_index)
    type = 'BNS'
    sim_name = 'Haas'
    f_low = 80  
    f_low_long = 30
    distance = 1.0 ### in Mpcs
    inclination = 0
    match_lower = 0.95
    num_hybrids = 100

* **PN_names**: must be an array of strings. One can import all waveforms by setting PN_names = td_approximants(). Please note not all models in td_approximants() will work and will cause an error.
* **sim_paths**: must be an array of strings. glob.glob is typically useful here.
* **lambda_initial** and **lambda_final**: are the beginning and ending values for iteration over lambda for PN. If no iteration is wanted, set lambda_initial = lambda_final
* **ip1**: is the initial starting index number for the PN model. Typically it is kept as ip1 = 0 since the starting frequency can be changed. ip1 just serves as a static variable used throughout the code.
* **match_i**: is another static variable used for characterization calculations.
* **starting_index**: is an array containing starting indices for the _numerical_ waveform. This is used for iterating over the beginning time of the numerical waveform. 
* **final_start_index**: is the final index number for the iteration of the start of the _numerical_ waveform. 
* **delta_star_index**: is the increment step for the iteration. 
* **type**: The simulation type (BNS, BBH, BH-NS, etc) used for hybrid metadata. 
* **sim_name*: Name of the simulation used for hybrid metadata.  
* **f_low**: lower frequency for analytic model used in characterization analysis. Ideally this should be a high starting frequency as to keep the waveforms short enough so that computation times aren't large
* **f_long_low**: lower frequency for the construction of a long hybrid.
* **distance**: Observer distance in Mpcs
* **inclination**: angle from the central axis of the inspiral.
* **match_lower**: lower match threshold for constructing hybrids.
* **num_hybrids**: the number of short hybrids to write to h5.

## Output Files
hybrid_Char_numerical writes two things: a collection of hybrids in standard h5 format (see conventions here) and an associated hybrid characteristics h5 called HybridChars.h5. 
### HybridChars.h5 
HybridChars.h5 contains the following data sets:

    bestFreqRange_approx  Dataset: indices of the h1 frequency iterable that produces a match higher than match_lower parameter
    bestFreqRange_sim     Dataset: indices of the h2 frequency iterable that produces a match higher than match_lower parameter
    bestTimeRange_approx  Dataset: indices of the h1 time iterable that produces a match higher than match_lower parameter
    bestTimeRange_sim     Dataset: indices of the h2 time iterable that produces a match higher than match_lower parameter
    freq_slices           Dataset: frequency iterable
    hybridize_freq        Dataset: tuples with frequency at which the h2 waveform begins, h1 time series index number (for ordering) 
    match_PN_fp           Dataset: match value for each h1 time_slice/frequency_slice (more details here)
    match_num_fp          Dataset: match value for each h2 time_slice/frequency_slice (more details here)
    shift_times           Dataset: tuples with amount of time h2 is shifted to construct the hybrid, h1 time series index number
    tidal_rangeA          Dataset: tidal coefficients used for mass A
    tidal_rangeB          Dataset: tidal coefficients used for mass B 
    time_slices           Dataset: time iterable 

### Hybrids

Currently there are two different types of hybrids that are part of the output files. 

1. A short (ie high starting frequency defined by f_low) hybrid used for hybrid characterization purposes. The number of short hybrids is dictated by the parameter num_hybrids.
2. A single long hybrid which is the final waveform resulting from marginalizing over analytical models, resolutions and extrapolation orders, and the match window. 

All hybrid waveforms are written in the h5 numerical injection format defined by [[Schmidt et al.|https://arxiv.org/abs/1703.01076]]. A complete list of the current hybrid metadata conventions can be found [[here|https://github.com/eflynn67/HybridTools/wiki/Data-Formats,-Conventions,-and-Units#hybrid-waveform-formats]]
