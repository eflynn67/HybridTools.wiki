### Units 

Geometric rhOverM polarization data and tOverM time data are converted to SI units so that it is consistent with PyCBC units. If needed there are functions to convert from SI to geometric units and the converse found in [[hybridmodules|https://github.com/eflynn67/HybridTools/wiki/Hybrid-Modules]].

#### Numerical Waveform Formats
HybridTools requires all numerical data to be in the standard formats format = 1 or format = 2 used by the SXS collaboration. More details refer to <https://arxiv.org/abs/1703.01076> and <https://arxiv.org/abs/0709.0093v3>

### Reading 
SXS hdf5, PyCBC TimeSeries/FrequencySeries, and .txt formats are supported


### Writing 

Currently data is written as a .txt file. **Future Work**: Add ability to write to hdf5 and PyCBC TimeSeries/FrequencySeries formats.