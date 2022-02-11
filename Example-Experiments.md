# 1 Mode of Operation
The following section shows example implementations for using the FreiStat Python framework either as a standalone software, or as an backend. In both cases the software is used with serial communication via USB between FreiStat and framework, implementing [[cyclic voltammetry|Cyclic Voltammetry]]
  
## Standalone
In order to operate the FreiStat software in `Standalone` mode, the `mode` argument must be set like depicted below (or not defined since `mode= FREISTAT_STANDALONE` is the default value).
```Python
from FreiStat.Methods.run_cyclic_voltammetry import Run_CV

run_CV = Run_CV(commnicationMode= FREISTAT_SERIAL ,
                mode= FREISTAT_STANDALONE
                )

strExportPath = run_CV.start(StartVoltage= 0.5,
                             FirstVertex= 1.05,
                             SecondVertex= -0.62,
                             Stepsize= 0.002,
                             Scanrate= 0.1,
                             Cycle= 10,
                             CurrentRange= 45e-6,
                             FixedWEPotential= True,
                             MainsFilter= True,
                             Sinc2_Oversampling= 222,
                             Sinc3_Oversampling= 2,
                             EnableOptimizer= True,
                             LowPerformanceMode= False
                             )
```
  
In standalone mode the framework opens up `matplotlib` windows plotting the measurement results in real time (execption: `LowPerformanceMode= True`). Furthermore, the measurement results are outputted to the standard terminal. After the experiment is completed, the data is stored as `.csv-file` under the location saved in the return value `strExportPath`.
  
## Backend

```Python

```
# 2 Sequence mode

# 3 Data Recovery
