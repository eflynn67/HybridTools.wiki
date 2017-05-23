## hybridmodules.py Documentation
Documentation of the modules needed for all hybridization needs.

### getPN('name',m1,m2,f_low,distance,delta_t,sAx,sAy,sAz,sBx,sBy,sBz,inclination)
This is just a more compact version of the PyCBC [[get_td_waveform|https://ligo-cbc.github.io/pycbc/latest/html/pycbc.waveform.html?highlight=get%20td%20waveform#pycbc.waveform.waveform.get_td_waveform]] returning a 2-2 mode time series.

    Parameters: 1. name: String of the approximate  
                2. m1: mass of object 1  
                3. m2: mass of object 2  
                4. f_low: starting frequency   
                5. distance: observer distance  
                6. delta_t: time between samples  
                7. sAx,sAy,sAz: spin of mass 1 in the x,y,z directions respectively   
                8. sBx,sBy,sBz: spin of mass 2 in the x,y,z directions respectively  
                9. inclination: (radians) defined as the angle between the total angular momentum J and the line-of-sight  

**Returns**: tuple (shift_times,PN_wave)  
returns a tuple containing times starting at 0 and the 2-2 mode.


### phase_from_polarizations() and frequency_from_polarization() 
These are very similar to the functions found in PyCBC. Only difference is both functions return np.arrays rather than the PyCBC Time series format.

    def m_phase_from_polarizations(hp,hc,remove_start_phase=True):
	    p_wrapped = np.arctan2(hp,hc)
	    p = np.unwrap(p_wrapped)
	    if remove_start_phase:
		    p += -p[0]	
	    return np.abs(p)

    def m_frequency_from_polarizations(hp,hc,delta_t):
	    phase = m_phase_from_polarizations(hp,hc)
	    freq = np.diff(phase)/(2.0*np.pi*delta_t)
	    return freq