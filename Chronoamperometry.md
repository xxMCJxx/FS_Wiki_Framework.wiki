### Chronoamperometry
Chronoamperometry with a defined sampling rate of values, independent of the 
chosen pulse length. After the sampling time is over, the data is send in a JSON 
frame (see section about JSON-telegrams) to the Python library  where it is 
stored and displayed.

Parameters:
- Potential_Steps : List of potential steps in V (limited to 50 values)
- Pulse_Lengths : List of pulse lenghts in s (need to match length of potential step list)
- Sampling_Rate : Sampling rate in s
- Cycle : Amount of cycles
- CurrentRange : Current range at which the potentiostat should operate in A
- FixedWEPotential : Use a fixed potential for the working electrode
- MainsFilter : Actiavete the 50/ 60 Hz mains filter
- Sinc2_Oversampling : Oversampling rate for Sinc2
- Sinc3_Oversampling : Oversampling rate for Sinc3
- EnableOptimizer : Enable the optimzier which tunes the parameters
- LowPerformanceMode : Disabling the plotting of the data

Limits of operation:

- Sampling rate > 3 ms
- Amount of distinct steps = 50