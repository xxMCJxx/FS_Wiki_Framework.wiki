### Parametrization of the electrochemical methods
All ec-methods are parametrized in the Python library when calling the facade
of the chosen method.

All parameters are explained in the function calls of the methods, but the 
different parameters of the different ec-methods are also additionally listed
below.

General limits of operation:

- FixedWEPotential: True -> Voltage range = 2.1 V
- FixedWEPotential: Flase -> Voltage range = ±2.0 V
- Max. current = ±4.5 mA 








### Differential Pulse Voltammetry
After each voltage step the data is send in a JSON frame (see section about JSON-telegrams) to the Python library where it is stored and displayed.

Parameters:
- StartVoltage : Potential at which the DPV should start in V
- StopVoltage : Potential at which the DPV should stop in V
- DeltaV_Staircase : Increament of the underlying staircase in V
- DeltaV_Peak : Size of the peak in V
- Pulse_Lengths [Tau' Tau] : Pulse lengths in s
- Sampling_Duration : Time defining how long data should be sampled at the end of each step in s.
- Cycle : Amount of cycles
- CurrentRange : Current range at which the potentiostat should operate in A
- FixedWEPotential : Use a fixed potential for the working electrode
- MainsFilter : Actiavete the 50/ 60 Hz mains filter
- Sinc2_Oversampling : Oversampling rate for Sinc2
- Sinc3_Oversampling : Oversampling rate for Sinc3
- EnableOptimizer : Enable the optimzier which tunes the parameters
- LowPerformanceMode : Disabling the plotting of the data

Limits of operation:

- Tau and Tau' > 3 ms
- Sinc2_Oversampling * Sinc3_Oversampling / 800 000 Hz < Sampling_Duration




