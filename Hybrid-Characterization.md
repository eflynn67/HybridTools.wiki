## hybridChar_v2.py User Guide

This script is capable of characterizing a hybrid gravitational wave with respect to the following parameters
1. Different approximation models found in the PyCBC library. 
2. Numerical Resolution and Extrapolation Order
3. Upper and lower bounds in time and frequency domains for both numerical and other approximates

Here we show how to use hybridChar_v2.py script to perform a characterization with respect to any combination of these parameters. 

### Different PyCBC Models
 Initial parameters q, m1,m2,f_low, observer distance, inclination, sample_rate, and delta_t must be given a


    q = 5.0 ### mass ratio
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

With these parameters any waveform in the PyCBC Library can be generated; just input the names of the desired approximate in the PN_names array shown below. One can also use td_approximants() to request all waveforms. In this case the NR_hdf5_pycbc, NR_hdf5pycbc_sxs, PhenSpinTaylor, PhenSpinTaylorRD, and SpinDominatedWf waves will be ignored since they don't work at the moment. td waveforms are generated using the [[getPN()|https://github.com/eflynn67/HybridTools/wiki/Hybrid-Modules-(Technical)]] function which returns a formatted tuple of the form (shift_times,hp+jhc).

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
A tuple with each entry of the form (index number, val (name of model (string)),(time,PN_wave)) is returned.

Each PN_model is then separated into an index array PN_index and a corresponding data array PN_all_waves. The index numbers in PN_index correspond to the model stored in PN_all_waves.

    PN_index = []
    for i,val in enumerate(PN_models):
	    PN_index.append(PN_models[i][0])
    PN_all_waves = []
    for i,val in enumerate(PN_models):
	    PN_all_waves.append(PN_models[i][2])
    PN_all_waves = np.array(PN_all_waves) 

PN_all_waves has the form ((time1,PN_wave1),(time2,PN_wave2),...).

### Numerical Resolution and Extrapolation Order

    num_levs  = glob.glob('Insert Simulation Directory Here /Lev*/rhOverM_Asymptotic_GeometricUnits.h5')
    add_num_levs = [x + '/Extrapolated_N3.dir/Y_l2_m2.dat' for x in num_levs]
    index_lev = np.arange(len(num_levs))
    all_levs = []
    ### data has a different lev in its entries.each lev has extrapolatedN4.dir.extrapolatedN4.dir has each harmonic each 
    lev has t,hp,hc.
    ### iterate over number of entries in data.  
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
	#num_t_zeros = np.concatenate((num_ts,np.zeros(np.absolute(len(PN_tc)-len(num_t)))),axis = 0)
	new_num_hp = interpo_hp(num_ts)
	new_num_hc = interpo_hc(num_ts)
    #### Cast waves into complex form and take fft of num_wave
	num_wave = (new_num_hp - new_num_hc*1j)
	return('Lev'+ str(i),num_ts,num_wave)

    for i in index_lev:
	    all_levs.append(formatNum(i))

    for i,val in enumerate(all_levs):
            num_ts = all_levs[i][1]

### Upper and Lower Time and Frequency Bounds

### Combinations of these

The current method of characterizing with respect to multiple parameters is crude. Basically just comment in or out the section not needed in the main interpreter.
