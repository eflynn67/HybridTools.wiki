This is a small script to calculate differences between extrapolation orders across all numerical resolutions. The format presented here is sufficiently general to calculate differences between arbitrary arrays. 

    N2_dirs = glob.glob('InsertDataDirectoryhere/dataname')
    N3_dirs = glob.glob('InsertDataDirectoryhere/dataname')
    N4_dirs = glob.glob('InsertDataDirectoryhere/dataname')
   
First a numerical resolution is fixed then the differences in extrapolation order is calculated. In order to perform the subtraction, arrays are padded with zeros at the end of each array.
 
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

The rest just plots everything