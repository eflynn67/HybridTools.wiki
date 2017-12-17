## L2 Norms and LIGO Match Filter Comparisons

## Extrapolation Order Differences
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