## hybridmodules.py Documentation
Documentation of the modules needed for all hybridization needs.

### getPN()
    def getPN(x,m1,m2,f_low,distance,delta_t,sAx,sAy,sAz,sBx,sBy,sBz,inclination):
            Sph_Harm = 0.6307831305
            hp, hc = get_td_waveform(approximant = x, mass1=m1,
                                                    mass2=m2,
                                                    f_lower=f_low,
                                                    distance= distance,
                                                    delta_t= delta_t,
                                                    spin1x = sAx,
                                                    spin1y = sAy,
                                                    spin1z = sAz,
                                                    spin2x = sBx,
                                                    spin2y = sBy,
                                                    spin2z = sBz,
                                                    lambda1 = 0,
                                                    lambda2 = 0,
                                                    inclination= inclination)

            new_hp = hp/Sph_Harm
            new_hc = hc/Sph_Harm
            PN_wave = new_hp + new_hc*1j
            times = hp.sample_times
	    shift_times = times - times[0]
	    return (shift_times,PN_wave)

### Phase from polarization and frequency from polarization 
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