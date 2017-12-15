## hybridChar_numerical.py User Guide

This script is capable of characterizing a hybrid gravitational wave with respect to the following parameters
1. Different approximation models found in the PyCBC library. 
2. Numerical Resolution and Extrapolation Order
3. Upper and lower bounds in time and frequency domains for both numerical and other approximates

Here we give an overview of hybridChar_numerical.py and how to use it to perform a characterization with respect to any combination of these parameters. 

### Different PyCBC Models
 If one is interested in comparisons involving PyCBC models, initial parameters  m1,m2,f_low, observer distance, inclination, sample_rate, and delta_t must be given. An example is shown below.

    m_1 = 1.4  ### mass 1 
    m_2 = 7.0  ### mass 2 
    total_mass = m_1 + m_2  
    f_low = 70 ### lower frequency bound for PN
    distance = 1 ### observer distance
    sample_rate = 4096*10 
    delta_t = 1.0/sample_rate
    sAx = 0.0  #### spins in x,y,z direction for m1 (A) and m2 (B)
    sAy = 0.0
    sAz = 0.0
    sBx = 0.0
    sBy = 0.0
    sBz = -0.9
    inclination = 0.0 ### angle from the z-axis orthogonal to orbital plane

With these parameters, any waveform in the PyCBC library can be generated; just input the names of the desired approximate in the PN_names array shown below. One can also use td_approximants() to request all waveforms. In this case the NR_hdf5_pycbc, NR_hdf5pycbc_sxs, PhenSpinTaylor, PhenSpinTaylorRD, and SpinDominatedWf waves will be ignored since they don't work at the moment. td waveforms are generated using the [[getPN()|https://github.com/eflynn67/HybridTools/wiki/Hybrid-Modules-(Technical)]] function which returns a formatted tuple of the form (shift_times,hp+jhc).

    PN_names = ['Model1','Model2',...]
    PN_models = []
    ## getPN returns (shift_times,new_hp,new_hc) new meaning the 2-2 spherical harmonic is divided out 
    for i,val in enumerate(PN_names): 
	    if val == 'NR_hdf5_pycbc':
		    pass
	    elif val == 'NR_hdf5_pycbc_sxs':
		    pass
	    elif val == 'PhenSpinTaylor':
                    pass
	    elif val == 'PhenSpinTaylorRD':
                    pass
	    elif val == 'SpinDominatedWf':
                    pass
	    else: 
		    try:		
			
    PN_models.append((i,val,getPN(val,m_1,m_2,f_low,distance,delta_t,sAx,sAy,sAz,sBx,sBy,sBy,inclination)))
		    except Exception:
			    print 'Outside Model Calculations  for: ' + val
			    pass
PN_models is a list of the form (index number, val (name of model (string)),(time,PN_wave)).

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
