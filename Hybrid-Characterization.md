## hybridChar_numerical.py User Guide
This script imports both a family of PN's from LALsim using PyCBC and a family of numerical simulation from a directory. Hybrid characterizations or waveform comparisons are done with respect to the following parameters
1. Different analytic models (EOB and PN) from PyCBC library. 
2. Numerical Resolution and Extrapolation Order
3. Upper and lower bounds in time and frequency domains for both numerical and other approximates

Here we give an overview of hybridChar_numerical.py and how to use it to perform a characterization or comparison with respect to any combination of these parameters. 

### What the User Needs to do.

#### Hybrids and Comparisons between Analytic and Numerical Simulations
 If one is interested in analytic and numerical comparisons, initial masses, spins, and tidal coefficients must be set by the simulation. Here is a list of parameters that must be manually set before the script can run with example settings filled in.

    PN_names = ['TaylorT2','TaylorT4']
    sim_paths = ['../Simulations/BNS/Haas/Haas_Reformat_rh_CceR2090_l2_m2.h5'] 
    wave_read = h5py.File(sim_paths[0], 'r')
    lambda_initial = wave_read.attrs['lambda1']
    lambda_final = wave_read.attrs['lambda2']
    delta_tidal = 1.0
    tidal_range = np.arange(lambda_initial,lambda_final+1,delta_tidal)
    ip1 = 0
    match_i = 0
    final_start_index = 600
    delta_start_index = 50
    starting_index = np.arange(0,final_start_index,delta_start_index)
    type = 'BNS'
* PN_names must be an array of strings. One can import all waveforms by setting PN_names = td_approximants(). Please note not all models in td_approximants() will work and will cause an error.
* sim_paths must be an array of strings. glob.glob is typically useful here.
* lambda_initial and lambda_final are the beginning and ending values for iteration over lambda. If no iteration is wanted, set lambda_initial = lambda_final or tidal_range = [lambda_value]
* ip1 is the initial starting index number for the PN model. Typically it is kept as ip1 = 0 since the starting frequency can be changed. ip1 just serves as a static variable used throughout the code.
* match_i is another static variable used for characterization calculations.
* starting_index is an array containing starting indices for the _numerical_ waveform. This is used for iterating over the beginning time of the numerical waveform. 
* final_start_index is the final index number for the iteration of the start of the _numerical_ waveform. 
* delta_star_index is the increment step for the iteration. 
* type is the simulation type (BNS, BBH, BH-NS, etc) used for hybrid metadata. 
    
    ### PN params
    ### Note: REMEMBER TO PICK A MASS under the __main__
    sim_name = 'Haas'
    f_low = 80 ### lower frequency bound for hybrid characteristics 
    f_low_long = 30 #### lower frequency for best hybrid
    distance = 1.0 ### in Mpcs
    inclination = 0

    
    #### Hybrid Params
    match_lower = 0.95
    num_hybrids = 100
    
Each PN_model is then separated into an index list called PN_index and a corresponding data array PN_all_waves. The index numbers in PN_index correspond to the model stored in PN_all_waves.

    PN_index = []
    for i,val in enumerate(PN_models):
	    PN_index.append(PN_models[i][0])
    PN_all_waves = []
    for i,val in enumerate(PN_models):
	    PN_all_waves.append(PN_models[i][2])
    PN_all_waves = np.array(PN_all_waves) 

PN_all_waves is a np.array of the form ((time1,PN_wave1),(time2,PN_wave2),...).

### Numerical Resolution and Extrapolation Order
Glob is used to grab the directory for each simulation resolution and then the internal h5 path is concatenated onto each string.

    num_levs  = glob.glob('Insert Simulation Directory Here /Lev*/rhOverM_Asymptotic_GeometricUnits.h5')
    add_num_levs = [x + '/Extrapolated_N3.dir/Y_l2_m2.dat' for x in num_levs]
    index_lev = np.arange(len(num_levs))
   

Each numerical wave needs to be formatted and interpolated. formatNum() is an iterable function which will take all the strings from add_num_levs and import each wave, convert them to SI units, interpolate them, then put them into complex form hp - j*hc. It's only parameter here is the integer length of add_num_levs.

    def formatNum(i):
	    data_raw = H5Graph.importH5Data([add_num_levs[i]])
	    data = H5Graph.formatData(data_raw)
	num_hp = data[0][0][:,1][550:]*h_conversion
	num_hc = data[0][0][:,2][550:]*h_conversion
	num_t = data[0][0][:,0][550:]*t_conversion
	interpo_hp = sci.interpolate.interp1d(num_t,num_hp, kind = 'linear')
	interpo_hc = sci.interpolate.interp1d(num_t,num_hc, kind = 'linear')
    ##### interpolate the numerical hp and hc with PN timeseries
	num_ts = np.arange(num_t[0],num_t[-1],delta_t)
	new_num_hp = interpo_hp(num_ts)
	new_num_hc = interpo_hc(num_ts)
    #### Cast waves into complex form
	num_wave = (new_num_hp - new_num_hc*1j)
	return('Lev'+ str(i),num_ts,num_wave)

    Returns: a tuple containing (string,np.array,np.array)
    a tuple containing ('Lev*', time array, numerical wave in complex form)  

Each tuple is then concatenated into a list called all_levs

    all_levs = []
    for i in index_lev:
	    all_levs.append(formatNum(i))

    for i,val in enumerate(all_levs):
            num_ts = all_levs[i][1]

### Upper and Lower Time and Frequency Bounds

Under the main interpreter, mp.pool is used to iterate over a time or frequency range for either the numerical wave or the PyCBC wave. The first iteration over i (shown below) selects the ith time and polarization data from the PyCBC models generated by getPN() and also calculates a corresponding frequency series. 

    initial = 0 ### initial starting index for h1 and h2 time and polarization data
    for i in itertools.islice(np.arange(0,len(PN_index)),0,len(PN_index)): 
		    h1 = PN_all_waves[i][1]
		    h1_ts = PN_all_waves[i][0]
		    h2_fs = m_frequency_from_polarizations(np.real(h1),np.imag(h1),delta_t)

The second iteration j selects the jth numerical resolution time and polarization data and generates a frequency series.

		    for j in itertools.islice(np.arange(0,len(index_lev)),1,len(index_lev)): 
			    h2 = all_levs[j][2]
                            h2_ts = all_levs[j][1]
			    h2_fs = m_frequency_from_polarizations(np.real(h2),np.imag(h2),delta_t)	

Within the jth iteration, frequency or time bounds can be set. This is done using the num_iteration and PN_iteration arrays. These are sets of integers that allows mp.pool to iterate over either a time or frequency series. [[Partial|https://docs.python.org/2/library/functools.html#functools.partial]] is used to keep all but one argument constant to allow mp.pool to be used. For particular frequency/time ranges, the iteration arrays must start and end at the desired places. 

			    num_iteration = np.arange(1,len(h2),1)
			    #PN_iteration = np.arange(len(h2),len(h1),1)
			    func_num_match = partial(match_generator_num, h1, h2, initial)
			    #func_PNmatch = partial(match_generator_PN,h1,h2, initial)
			    num_z = p.map(func_num_match,num_iteration)
			    #PN_z = p.map(func_PNmatch,PN_iteration)
			    num_z = np.array(num_z)

num_z and PN_z return a list of match values corresponding to a time or frequency bound for given numerical resolution and extrapolation order and PyCBC model. If one wanted to consider a minimum match threshold, best_z and array_z_index can be set to return only match values and indices satisfying the constraint shown below. The indices to pull the desired frequency values from the full frequency series.

			    #### for best_z, give a minimum match threshold
			    best_z = np.where(num_z>=0.99)
			    array_z_index = np.argwhere(num_z>=0.99)
			    freq_range = []
			    for n in array_z_index:
        			    freq_range.append(h2_fs[n][0])
			### native way to get rid of negative frequencies after collison argmax
			    #N_lev_z.append((num_z[:np.argmax(h2_fs)],h2_fs[:np.argmax(h2_fs)]))
			    #N_lev_freq_range.append((best_z[0],freq_range))
			    #### 2-d with best match value and corresponding freq value	
			    #best_z_freq = np.column_stack((best_z[0],freq_range))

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

### Combinations of these

The current method of characterizing with respect to multiple parameters is crude. Basically just comment in or out the section not needed in the main interpreter.
