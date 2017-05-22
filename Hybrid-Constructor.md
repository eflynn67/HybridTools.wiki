# hybrid2.py User Guide

Hybrid 2 is a basic hybrid constructor with no characterization options. Can output in NINJA units and currently only outputs hybrids in .txt file format.   
### def match()
This is just a combined hybrid and match function that operates the same as match() and hybridize() found in [[hybridmodules.py|https://github.com/eflynn67/HybridTools/wiki/Hybrid-Modules]]. The arguments for match() are the following:

    h1 = wave data in the form (time,hp+jhc)
    h2 = wave data in the form (time,hp+jhc)
    i = initial position for the match window (i.e. beginning index number for either h1 or h2 data sets that will contribute to the match)
    f = final position for the match window 
    bulid = 0 or 1. 0 does a simple match while 1 constructs and writes to .txt a full hybrid wave
    M = matching window length.

### Importing Data
For data imports, this script only takes advantage of the get_td_waveform from PyCBC and an h5 script to read in numerical data. 
    
    import H5Graph 
    from pycbc.waveform import get_td_waveform
#### Importing and formatting Numerical Data
    data_raw = 
    H5Graph.importH5Data(['InputNumericalDataPathHere/rhOverM_Asymptotic_GeometricUnits.h5/Extrapolated_N2.dir/Y_l2_m2.dat'])
    data = H5Graph.formatData(data_raw)
    num_hp = data[0][0][:,1][100:]*h_conversion
    num_hc = data[0][0][:,2][100:]*h_conversion
    num_t = data[0][0][:,0][100:]*t_conversion

Typical SXS-type waveforms have variable sample rates while PyCBC rates are fixed. Both sample rates must be consistent with each other so we need to interpolate the numerical data. Linear interpolation is a quick and easy way to do this. Other interpolation methods can be used at the cost of more computation time. For more technical information on interpolation see Scipy's documentation [[here|https://docs.scipy.org/doc/scipy/reference/generated/scipy.interpolate.interp1d.html#scipy.interpolate.interp1d]].
    
    interpo_hp = sci.interpolate.interp1d(num_t,num_hp, kind = 'linear')
    interpo_hc = sci.interpolate.interp1d(num_t,num_hc, kind = 'linear')
    num_ts = np.arange(num_t[0],num_t[-1],delta_t)
    new_num_hp = interpo_hp(num_ts)
    new_num_hc = interpo_hc(num_ts)

After the waveforms have been generated, def match() 
   
    match_i = np.floor((num_ts[0])/delta_t)
    match_f = np.floor((.3 - num_ts[0])/delta_t)
    hybrid = match(PN_wave,num_wave,match_i,match_f,1,200)
    
Here hybrid returns a multi-dimensional array of the form (hybrid,np.max(norm_z),phi,h2_tc,h2_phase_shift)