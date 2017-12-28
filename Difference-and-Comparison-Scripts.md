## L2 Norms and LIGO Match Filter Comparisons
ligo_comp.py is a comparison script that calculates standard L2 norms and LIGO match filter inner products found in Pycbc. This piece of code is currently configured to compare hybrid models written in the format defined by [[hybridChar_numerical.py|https://github.com/eflynn67/HybridTools/wiki/Hybrid-Characterization#output-files]]. It can also be reconfigured to work with analytic models found in Pycbc or numerical simulations in the numerical injection format defined by [[Schmidt et al.|https://arxiv.org/abs/1703.01076]] as we show below.

KNOWN PROBLEM: The Pycbc match function seems to be recreating an fft plan every time a match calculation is made resulting in extended compute time. Only solution at the moment is to consider smaller set of waveforms (typically ~50). Compute time is usual about 3-4 hours with 12 processors enabled depending on the length of the gravitational waves.  
### Hybrid Comparisons
The short hybrids from hybridChar_numerical.py can be used to make cross comparisons between hybrids constructed with different parameter settings. This is useful for determining significant hybrid construction parameters

#### User Input 
Example user input is shown below.

    h1_paths = glob.glob('HybridAnnex/BNS/B00/TEOBResum_ROMlambda_2684.34/B0_TEOBResum_ROMfp2_*.h5')
    h2_paths = glob.glob('HybridAnnex/BNS/B00/TaylorT2lambda_2684.34/B0_TaylorT2fp2_*.h5')
    h1_paths = h1_paths[1:len(h1_paths)]
    h2_paths = h2_paths[:len(h2_paths)-1] this is really stupid. why did i choose such a bad naming scheme?
    ip2_h1 = 0 (Update)
    ip2_h2 = 0 (Update)
    sim_type = 'BNS'
    psd_type = 'aLIGOZeroDetHighPower'
    sample_rate = 4096.0*10
    delta_t = 1.0/sample_rate
    distance = 1.0
    inclination = 0.0

* **h1_paths**: must be an array of strings. glob is useful here but my current hybrid naming convention is stupid.
* **h2_paths**: must be an array of strings. glob is useful here but my current hybrid naming convention is stupid.
* **psd_type**: string, name of the PSD used in the LIGO match filter. If none is wanted, enter 'None'
* **distance**: Observer distance in Mpcs
* **inclination**: angle from the central axis of the inspiral.

#### Output Files

### Analytic Pycbc Comparisons

### Simulation Comparions

## Extrapolation Order Differences (this needs updating)
order_diff.py is a small script that calculates differences between two hybrids considering the extrapolation order and numerical resolution they were made with. The format presented here is sufficiently general to calculate differences between arbitrary arrays. Using the glob function, multiple data sets can be imported. In this case, extrapolation and resolution directory strings are imported.

    N2_dirs = glob.glob('InsertDataDirectoryhere/dataname')
    N3_dirs = glob.glob('InsertDataDirectoryhere/dataname')
    N4_dirs = glob.glob('InsertDataDirectoryhere/dataname')
   
All possible differences between extrapolation order are calculated with varying resolution. In order to perform a subtraction, arrays are padded with zeros at the end of each array.
 
    for i,val in enumerate(N2_y):
	    if len(N2_y[i]) < len(N4_y[i]):
		    N2_y[i] = np.append(N2_y[i],np.zeros(np.abs(len(N2_y[i])-len(N4_y[i]))))
	    if len(N2_y[i]) < len(N3_y[i]):
                    N2_y[i] = np.append(N2_y[i],np.zeros(np.abs(len(N2_y[i])-len(N3_y[i]))))
	    if len(N3_y[i]) < len(N4_y[i]):
                    N3_y[i] = np.append(N3_y[i],np.zeros(np.abs(len(N3_y[i])-len(N4_y[i]))))	
	    if len(N4_y[i]) < len(N3_y[i]):
                    N4_y[i] = np.append(N4_y[i],np.zeros(np.abs(len(N3_y[i])-len(N4_y[i]))))
	    diff_N2_N3.append(np.abs(np.subtract(N2_y[i],N3_y[i])))
	    diff_N2_N4.append(np.abs(np.subtract(N2_y[i],N4_y[i])))
	    diff_N3_N4.append(np.abs(np.subtract(N3_y[i],N4_y[i])))

Plots are generated at the very end as shown in the [[code|https://github.com/eflynn67/HybridTools/blob/master/order_diff.py]] 