# hybrid2.py User Guide

Hybrid 2 is a basic hybrid constructor with no characterization options. This script also contains a commented out example match calculation. 
### Importing Data
For data imports, this script only takes advantage of the get_td_waveform from PyCBC and an h5 script to read in numerical data. 
    
    import H5Graph 
    from pycbc.waveform import get_td_waveform
