## hybridmodules.py Documentation
Below are all the of the modules used in the hybridChar_numerical.py and comparison scripts. Here we provide a basic overview of what each module does. 

### getPN(name,m1=10.0,m2=10.0,f_low=50.0,distance=1,delta_t=1.0/4096.0,sAx=0,sAy=0,sAz=0,sBx=0,sBy=0,sBz=0,inclination=0,tidal1=0,tidal2=0)
This is just a more compact version of the PyCBC [[get_td_waveform|https://ligo-cbc.github.io/pycbc/latest/html/pycbc.waveform.html?highlight=get%20td%20waveform#pycbc.waveform.waveform.get_td_waveform]] returning a time shifted waveform starting at t=0.

    Parameters:  
                1. name: String of the approximate  
                2. m1: mass of object 1 (default is 10 Msun)
                3. m2: mass of object 2 (default is 10 Msun)
                4. f_low: starting frequency  (Hz)
                5. distance: observer distance  (Mpc) 
                6. delta_t: time between samples  (Seconds)
                7. sAx,sAy,sAz: spin of mass 1 in the x,y,z directions respectively   
                8. sBx,sBy,sBz: spin of mass 2 in the x,y,z directions respectively  
                9. inclination: (radians) defined as the angle between the total angular momentum J and the line-of-sight  
                10.tidal1: tidal parameter for mass 1
                11.tidal2: tidal parameter for mass 2 
     
     Returns: tuple (shift_times,PN_wave)    
     Returns a tuple containing a time series starting at t=0 (shift_times) and a complex polarization series (PN_wave).

### Conversions between Geometric Units and SI Units
Functions to convert from geometric units typically used in numerical simulations
#### rhOverM_to_SI(polarization,total_mass)
Converts polarization in geometric rh/M units to strain.

    Parameters:  
               1. polarization: numpy array containing the plus, cross, or complex polarization 
               2. total_mass: scalar, total mass sum m1 + m2
    Returns: numpy array of the gravitational wave polarization 

#### tOverM_to_SI(times,total_mass)
Converts a time series in geometric t/M to time series in seconds

    Parameters:  
               1. times: numpy array containing time series
               2. total_mass: total mass sum m1 + m2
    Returns: numpy array of time series in seconds

#### def SI_to_rhOverM(polarization,total_mass)
Converts polarization in SI unitless rh/M units to strain.

    Parameters:  
               1. polarization: numpy array containing the plus, cross, or complex polarization 
               2. total_mass: scalar, total mass sum m1 + m2
    Returns: numpy array of the gravitational wave polarization 

#### SI_to_rOverM(times,total_mass)
Converts a time series in SI units to time series in geometric t/M

    Parameters:  
               1. times: numpy array containing time series
               2. total_mass: scalar, total mass sum m1 + m2
    Returns: numpy array of time series in t/M

### phase_from_polarizations() and frequency_from_polarization() 
These are very similar to the functions found in PyCBC. Only difference is both functions return np.arrays rather than a PyCBC TimeSeries.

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
    if info = 1 returns: tuple (np.max(norm_z),w,phi,h2_phase_shift,h2_tc,hybrid,h2_tc[0],hh_freq)
               np.max(norm_z) = match value between 0 and 1
               w = the index number on the h1 timeseries h2 was shifted to     
               phi = phase angle between h1 and h2 at maximum match
               h2_phase_shift = phase shifted h2 waveform (in complex form)
               h2_tc = shifted time values for h2
               hybrid = tuple (hybrid_t, hybrid_hp, hybrid_hc)
               h2_tc[0] = beginning time for shift h2
               hh_freq = beginning frequency for h2

### getFormatSXSData(filepath,total_m,delta_t=1.0/4096.0,l=2,m=2,N=4) OUTDATED
This function imports an SXS waveform and converts into a format suitable for use with Pycbc waveforms. This is done by importing an SXS waveform and converting to it strain and applying linear interpolation. Default import is the 2-2 mode.

    Parameters: 
               1. filepath: path to SXS simulation h5
               2. total_m: scalar, total mass of the system m1 + m2
               3. delta_t: time between samples
               4. l: integer, spherical harmonic integer l
               5. m: integer, spherical harmonic integer m
    Returns: tuple, (sim_name,hts,num_wave)
               1. sim_name: simulation name from parsed h5 file name
               2. hts: interpolated time series in SI units
               3. num_wave: interpolated polarization in complex form.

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