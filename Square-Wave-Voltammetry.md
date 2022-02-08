Square wave voltammetry uses an underlying staircase potential from which peaks are applied below and above the staircase potential. Each potential step is thereby applied for the half duty cycle to the electrochemical cell. The cell current is then measured at the end of each potential step. The method implemented by the framework implements square wave voltammetry with current averaging over the sampling duration at the end of each applied potential. At the end of every applied potential, the data is sampled an either send as a JSON telegram to the python framework or stored directly on an SD-card, depending on the chosen operation mode (see [[Installation|Installation]]).

# General Features
- Current averaging
- 537 μV : step size resolution
- DutyCycle / 2 > 3 ms

# Implementing the method
```Python
from FreiStat.Methods.run_square_wave_voltammetry import Run_SWV

run_SWV = Run_SWV(logger= Logger,
                  commnicationMode= CommunicationMode,
                  wlanSetting= WlanSetting,
                  mode= Mode
                  )

strExportPath = run_SWV.start(StartVoltage= 0.2,
                              StopVoltage= 1.2,
                              DeltaV_Staircase= 0.002,
                              DeltaV_Peak = 0.04,
                              DutyCycle = 0.08,
                              Sampling_Duration= 0.005,
                              Cycle= 10,
                              CurrentRange= 90e-6,
                              FixedWEPotential= True,
                              MainsFilter= False,
                              Sinc2_Oversampling= 44,
                              Sinc3_Oversampling= 4,
                              EnableOptimizer= True,
                              LowPerformanceMode= False
                              )
```

## Run_SWV
Different settings can be defined, when calling the class for square wave voltammetry.
 
### Logger
The logger allows to access the internal logging structure of the framework, to redirect the logging output to a custom location.
The logger is thereby an object of the type `logging.logger`.
  
### CommunicationMode
The communication mode allows the user to define if the FreiStat should be operated in [[FreiStat-USB|Installation#FreiStat-USB]] or [[FreiStat-WiFi|Installation#FreiStat-WiFi]] mode ([[FreiStat-Standalone|Installation#FreiStat-Standalone]] omitted, since it doesn't require the python framework).

**Defined `"Keywords"` :**
- FREISTAT_SERIAL : FreiStat-USB mode
- FREISTAT_WLAN : FreiStat-WiFi mode
  
### WlanSetting
The Wlan or WiFi setting allows the user to define the connection parameters between the FreiStat and the Python framework (see [[Communication|Communication]]). As shown below, the data is defined as an array of strings and integers with 4 entries. If this variable is not defined (e.g., for the USB-mode), default values are used as placeholders.

**Structure:**
```Python
wlanSetting = [FREISTAT_UDP_SERVER_IP, 
               FREISTAT_UDP_SERVER_PORT,
               FREISTAT_UDP_CLIENT_IP,
               FREISTAT_UDP_CLIENT_PORT]
```
  
- FREISTAT_UDP_SERVER_IP : IP of the device the Python Framework is running on
- FREISTAT_UDP_SERVER_PORT : Port of the device the Python Framework is running on
- FREISTAT_UDP_CLIENT_IP : IP of the FreiStat
- FREISTAT_UDP_CLIENT_PORT : Port of the FreiStat


**Example:**
```Python
wlanSetting = ["192.168.0.101", 
               20000,
               "192.168.0.201",
               20001]
```

### Mode
By defining the Mode variable, the user can use the Python framework either as a standalone software or as a backend (**Important!** See [[implementation example| Example Experiments]])

**Defined `"Keywords"` :**
- FREISTAT_STANDALONE: The Python Framework is used as a standalone software
- FREISTAT_BACKEND: The Python Framework is used as a backend

## Run_SWV.start
After defining the class parameters, the actual experiment parameters need to be defined.

**Defined `"Parameters"` :**
- StartVoltage : Potential of the first peak in V
- StopVoltage : Potential of the last peak in V
- DeltaV_Staircase : Increment per peak in V
- DeltaV_Peak : Size of the peak in V
- DutyCycle : Length of the duty cycle in s
- Sampling_Duration : Time defining how long data should be sampled at the end of each step in s.
- Cycle : Amount of cycles
- CurrentRange : Current range at which the potentiostat should operate in A
- FixedWEPotential : Use a fixed potential for the working electrode
- MainsFilter : Activate the 50/ 60 Hz mains filter
- Sinc2_Oversampling : Oversampling rate for Sinc2
- Sinc3_Oversampling : Oversampling rate for Sinc3
- EnableOptimizer : Enable the optimizer which tunes the parameters
- LowPerformanceMode : Disabling the plotting of the data

**Return value:**
- strExportPath : OS path as string
  
**Limits of operation:**
- DutyCycle / 2 > 3 ms
- Sinc2_Oversampling * Sinc3_Oversampling / 800 000 Hz < Sampling_Duration