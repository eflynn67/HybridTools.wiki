Documentation for the pieces of code that calculates hybrid differences and comparisons

    N2_dirs = glob.glob('Data/Hybrids/BBH_SKS_d20_q5_sA_0_0_-0.900_sB_0_0_0/SEOBNRv1N2_Lev*num_w_d1_flow50.txt')
    N3_dirs = glob.glob('Data/Hybrids/BBH_SKS_d20_q5_sA_0_0_-0.900_sB_0_0_0/SEOBNRv1N3_Lev*num_w_d1_flow50.txt')
    N4_dirs = glob.glob('Data/Hybrids/BBH_SKS_d20_q5_sA_0_0_-0.900_sB_0_0_0/SEOBNRv1N4_Lev*num_w_d1_flow50.txt')
    time_N2 = []
    time_N3 = []
    time_N4 = []
    N2_y = []
    N3_y = []
    N4_y = []
    for val in N2_dirs:
            data1 = np.loadtxt(val,usecols = [0])
            data2 = np.loadtxt(val,usecols = [1])
            N2_y.append(data1)
            time_N2.append(data2)
    for val in N3_dirs:
            data1 = np.loadtxt(val,usecols = [0])
            data2 = np.loadtxt(val,usecols = [1])
            N3_y.append(data1)
	    time_N3.append(data2)
    for val in N4_dirs:
	    data1 = np.loadtxt(val,usecols = [0])
	    data2 = np.loadtxt(val,usecols = [1])
	    N4_y.append(data1)
	    time_N4.append(data2)
    N2_y = np.array(N2_y)
    N3_y = np.array(N3_y)
    N4_y = np.array(N4_y)
    time_N2 = np.array(time_N2)
    time_N3 = np.array(time_N3)
    time_N4 = np.array(time_N4)
    times = (time_N2,time_N3,time_N4)

Fix a lev then calculate the differences in N changes

    diff_N2_N3 = []
    diff_N2_N4 = []
    diff_N3_N4 = []
    ### Calculates differences between extrapolation order given lev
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