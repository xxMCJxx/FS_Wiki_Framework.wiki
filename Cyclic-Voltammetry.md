### Cyclic Voltammetry
Cyclic voltammetry with current averaging. After each voltage step the data is
send in a JSON frame (see section about JSON-telegrams) to the Python library 
where it is stored and displayed.
Supports sweeping up or down, depending on the chosen values for the FirstVertex and SecondVertex: 
- Sweeping down : FirstVertex < SecondVertex
- Sweeping up : SecondVertex < FirstVertex


Parameters:
- StartVoltage : Starting potential in V at which the CV should start ramping up
- FirstVertex : Potential of the first vertex in V
- SecondVertex : Potential of the second vertex in V
- Stepsize : Stepsize in V (min 537 uV)
- Scanrate : Scanrate in V/s 
- Cycle : Amount of cycles
- CurrentRange : Current range at which the potentiostat should operate in A
- FixedWEPotential : Use a fixed potential for the working electrode
- MainsFilter : Actiavete the 50/ 60 Hz mains filter
- Sinc2_Oversampling : Oversampling rate for Sinc2
- Sinc3_Oversampling : Oversampling rate for Sinc3
- EnableOptimizer : Enable the optimzier which tunes the parameters
- LowPerformanceMode : Disabling the plotting of the data

Limits of operation:

- Stepsize / Scanrate > 2.875 ms