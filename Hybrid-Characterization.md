# hybridChar_numerical.py User Guide
This script imports both a family of PN's from LALsim using PyCBC and a family of numerical simulation from a directory. Hybrid characterizations or waveform comparisons are done with respect to the following parameters
1. Different analytic models (EOB and PN) from PyCBC library. 
2. Numerical Resolution and Extrapolation Order
3. Upper and lower bounds in time and frequency domains for both numerical and other approximates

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
* **f_low**: lower frequency for PN model
* **f_long_low**: lower frequency for the construction of a long hybrid.
* **distance**: Observer distance in Mpcs
* **inclination**: angle from the central axis of the inspiral.
* **match_lower**: lower match threshold for constructing hybrids.
* **num_hybrids**: the number of short hybrids to write to h5.

For each ij combination the following are written as a .txt file:

1. match as a function of ith h1 (PyCBC) and jth h2 (numerical) maximum time bound  
2. match as a function of ith h1 (PyCBC) and jth h2 (numerical) maximum frequency bound
3. match as function of ith h1 (PyCBC) and jth h2 (numerical) threshold frequency (optional)

			    #np.savetxt(path_name_data + '_N3_Lev'+str(j+1)+'num_wt_d1_flow70_freqrange.txt',np.transpose([best_z[0][:], freq_range[:]]), delimiter = ' '
			    np.savetxt(path_name_data + '_N3_Lev'+str(j+1)+'num_wt_d1_flow70Full.txt',np.transpose([num_z[:], h2_ts[1:]]), delimiter = ' ')
			    #### Note: numerical phase is usually noisey in the beginning. This noise creates a garbage num_z for the first 500 data points or so
			    np.savetxt(path_name_data + '_N3_Lev'+str(j+1)+'num_wf_d1_flow70Full.txt',np.transpose([num_z[:np.argmax(h2_fs)], h2_fs[:np.argmax(h2_fs)]]), delimiter = ' ')

(Optional)The next section writes writes a hybrid wave as a .txt file for each ij combination and element in num_iteration.

			    path_name_hybrid = 'Set Hybrid wave output here/'+ PN_models[i][1]  
                            if not os.path.exists(os.path.dirname(path_name_hybrid)):
                                    try:
                                           os.makedirs(os.path.dirname(path_name_hybrid))
                                    except OSError as exc:  
                                           if exc.errno != errno.EEXIST:
                                                    raise
			    for k in num_iteration:
				    hybrid = hybridize(h1,h2,h1_ts,h2_ts,0,k,M=300)	
				    #hybrid_timeseries = (TimeSeries(hybrid[0],delta_t),TimeSeries(hybrid[1],delta_t,),TimeSeries(hybrid[2],delta_t,))
				    np.savetxt(path_name_hybrid + '_hybrid_N3_lev'+str(j+1)+'_d1_flow70_i'+str(int(k))+'.txt',np.transpose([hybrid[0],hybrid[1],hybrid[2]]), delimiter = ' ')

## Output Files
hybrid_Char_numerical outputs two things: hybrids and an associated hybrid characteristics h5 called HybridChars.h5. HybridChars.h5 contains the following data sets:

    bestFreqRange_approx     Dataset {0}
    bestFreqRange_sim        Dataset {2980}
    bestTimeRange_approx     Dataset {0}
    bestTimeRange_sim        Dataset {2980}
    freq_slices              Dataset {3829}
    hybridize_freq           Dataset {100, 2}
    match_PN_fp              Dataset {3830}
    match_num_fp             Dataset {3830}
    shift_times              Dataset {100, 2}
    tidal_rangeA             Dataset {1}
    tidal_rangeB             Dataset {1}
    time_slices              Dataset {3830}

