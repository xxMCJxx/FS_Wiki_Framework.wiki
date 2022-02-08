Cyclic Voltammetry applies a potential in form of a triangular form to an electrochemical cell and measures the resulting cell current. The method implemented by the framework implements cyclic voltammetry with current averaging. After each voltage step the data is sampled an either send as a JSON telegram to the python framework or stored directly on an SD-card, depending on the chosen operation mode (see [[Installation|Installation]]).

### General Features
- Curent averaging
- Sweeping up or down
- 537 μV : step size resolution
- 2.875 ms : step time resolution

### Implementing the method
```Python
from FreiStat.Methods.run_cyclic_voltammetry import Run_CV

run_CV = Run_CV(logger= Logger
                commnicationMode= CommunicationMode
                wlanSetting= WlanSetting
                mode= Mode
                )

strExportPath = run_CV.start(
                             
                             
                             
                             )
```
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