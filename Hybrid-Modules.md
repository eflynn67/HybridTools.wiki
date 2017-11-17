## hybridmodules.py Documentation
Below are all the of the modules used in the hybrid_Charv2.py and hybrid2.py scripts. Here we provide a basic overview of what each module does. 

### getPN('name',m1,m2,f_low,distance,delta_t,sAx,sAy,sAz,sBx,sBy,sBz,inclination)
This is just a more compact version of the PyCBC [[get_td_waveform|https://ligo-cbc.github.io/pycbc/latest/html/pycbc.waveform.html?highlight=get%20td%20waveform#pycbc.waveform.waveform.get_td_waveform]] returning a 2-2 mode time series.

    Parameters:  
                1. name: String of the approximate  
                2. m1: mass of object 1  
                3. m2: mass of object 2  
                4. f_low: starting frequency   
                5. distance: observer distance  
                6. delta_t: time between samples  
                7. sAx,sAy,sAz: spin of mass 1 in the x,y,z directions respectively   
                8. sBx,sBy,sBz: spin of mass 2 in the x,y,z directions respectively  
                9. inclination: (radians) defined as the angle between the total angular momentum J and the line-of-sight  
     
     Returns: tuple (shift_times,PN_wave)    
     Returns a tuple containing times starting at 0 and a 2-2 mode polarization.


### phase_from_polarizations() and frequency_from_polarization() 
These are very similar to the functions found in PyCBC. Only difference is both functions return np.arrays rather than arrays in the PyCBC TimeSeries format.

#### m_phase_from_polarizations(hp,hc,remove_start_phase=True)
    Parameters:  
               1. hp: numpy array containing the plus polarization of the gravitational waveform
               2. hc: numpy array containing the cross polarization of the gravitational waveform
    Returns: Numpy array of the gravitational wave phase 
#### m_frequency_from_polarizations(hp,hc,delta_t):
    Parameters:  
               1. hp: numpy array containing the plus polarization of the gravitational waveform
               2. hc: numpy array containing the cross polarization of the gravitational waveform
	       3. delta_t: numpy array containing sample times
    Returns: Numpy array containing the gravitational wave frequency series 

### matchfft(h1,h2)
This is just a simple normalized cross-correlation using fft.
    
    Parameters: 
               1. h1: Numpy array containing complex waveform hp1 + j*hc1
               2. h2: Numpy array containing complex waveform hp2 + j*hc2
    Returns: scalar  
    A number between 0 and 1.

### match_generator_num(h1,h2,initial,f)
An iterable version of matchfft() for numerical waves.

    Parameters: 
               1. h1: Numpy array containing complex waveform hp1 + j*hc1
               2. h2: Numpy array containing complex waveform hp2 + j*hc2
               3. initial: starting index for h2
               4. f: ending index for h2
    Returns: scalar  
    A number between 0 and 1.

### match_generator_PN(h1,h2,f,delta_t) (Might be Troublesome. Needs Updating)
An iterable version of matchfft() for PyCBC waveforms.

    Parameters: 
               1. h1: Numpy array containing complex waveform hp1 + j*hc1
               2. h2: Numpy array containing complex waveform hp2 + j*hc2
               3. f: ending index for h2 (initial position is handled with f_low in getPN())
    Returns: scalar  
    A number between 0 and 1.

### corrintegral(h1,h2,initial,f)
Same thing as matchfft() except in the time domain and iterable.

    Parameters: 
               1. h1: Numpy array containing complex waveform hp1 + j*hc1
               2. h2: Numpy array containing complex waveform hp2 + j*hc2
               3. initial: starting index for h2
               4. f: ending index for h2
    Returns: tuple (scalar,scalar)  
    Gives match between 0 and 1 and the index of max match in the form (match, index)

### hybridize(h1,h1_ts,h2,h2_ts,match_i,match_f,delta_t=1/4096.0,M=200,info=0):
This matches and hybridizes h1 and h2 using a Hann window of length 200 by default.

    Parameters: 
               1. h1: Numpy array containing complex waveform hp1 + j*hc1
               2. h2: Numpy array containing complex waveform hp2 + j*hc2
               3. h1_ts: Numpy array containing the time series for h1
               4. h2_ts: Numpy array containing the time series for h2
               5. match_i: starting index for h2
               6. match_f: ending index for h2
               7. delta_t: time distance between samples. Defaults to 1/4096.0 if 
                           nothing is provided
               8. M: matching window length. Default is 200.
               9. info: option to return a completed hybrid by itself or with 
                        extra data
    if info = 0 (default) returns: tuple (hybrid_t, hybrid_hp, hybrid_hc)
               -tuple containing the hybridized polarizations and corresponding times series
    if info = 1: return(np.max(norm_z),w,phi,h2_phase_shift,h2_tc,hybrid,h2_tc[0],hh_freq)
               np.max(norm_z) = match value between 0 and 1
               w = the index number on the h1 timeseries h2 was shifted to     
               phi = phase angle between h1 and h2 at maximum match
               h2_phase_shift = phase shifted h2 waveform (h2_phase_shift is in complex)
               h2_tc = shifted time values for h2
               hybrid = tuple (hybrid_t, hybrid_hp, hybrid_hc)
               h2_tc[0] = beginning time for shift h2
               hh_freq = frequency h2 was hybridized at

### SI units to NINJA Units 
This just converts time and amplitude data from SI units to NINJA units 

####  SItoNinjaTime(x):
Time conversion: a*M * G/c^3 where M is in solar masses where a is some integer
   
    Parameters: 
               1. h1: Numpy array containing complex waveform hp1 + j*hc1
    Returns: Numpy array 
    Time array in NINJA units

####  SItoNinjah(h):
Amp conversion: 1M = (1 megaparsec) * c^3/G in solar masses (r is in terms of solar masses)
The h_conversion is of the form M_tot/1mpc
  
    Parameters: 
               1. h1: Numpy array containing complex waveform hp1 + j*hc1
    Returns: Numpy array 
    Time array in NINJA units

### Filters match_bpfil, match_lpfil, match_hpfil (h1,h2,order,sample_rate,cutoff)
All filters have the same parameters. The bandpass filter is centered at 250 Hz by default.  

    Parameters: 
               1. h1: Numpy array containing complex waveform hp1 + j*hc1
               2. h2: Numpy array containing complex waveform hp2 + j*hc2
               3. sample_rate: scalar
               4. cutoff: scalar, frequency cutoff for lp and hp
               5. cutoff (bp only): scalar, sets cutoff for a symmetric bandpass filter centered at a default 250 Hz  
    Returns: np.array  
    Returns a filtered gravitational wave
    


	