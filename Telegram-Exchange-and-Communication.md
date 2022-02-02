# Telegram Exchange
The FreiStat software on the microcontroller communicates by using JSON-telegrams. The exchange of telegrams is thereby bidirectional and can be separated into the following types of telegrams: 

## Command telegrams
Command telegrams are used to configurate the FreiStat software on the microcontroller. 

### 1. Experiment Type  
  
Defined Experiment Types: 
- [[CA|Electrochemical methods#Chronoamperometry]]
- [[LSV|Electrochemical methods#Linear Sweep Voltammetry]]
- [[CV|Electrochemical methods#Cyclic Voltammetry]]
- [[NPV|Electrochemical methods#Normal Pulse Voltammetry]]
- [[DPV|Electrochemical methods#Differential Pulse Voltammetry]]
- [[SWV|Electrochemical methods#Square Wave Voltammetry]]
  
  
Structure:
```JSON
{"Telegram Index": 1,"Command Index": "Experiment Type"}
```
  
Example:
```JSON
{"C":1,"ExT": "CV"}
```

### 2. Experiment Parameters

### 3. Operating Commands

### 4. Enable/ Disable Sequence Mode

## Acknowledge telegrams

## Data telegrams

1. Command telegrams:
    1. Sending the experiment type                      PL  -> MCU
        - CV example: {"C":1,"ExT": "CV"}
        - CA example: {"C":1,"ExT": "CA"}

    2. Sending the experiment parameters                PL  -> MCU
        - CV example: {"C":2,"ExP":{"pSP":500.4395,"pLP":-620.0,"pUP":1050.0,"pSZ":2.0,"pSR":200.0,"pC":1,"pLRS":11,"pFWP":1,"pMF":0,"pOS2":1,"pOS3":2}}
        - CA example: {"C":2,"ExP": {"pPS":[-100.1953, 100.1953, -200.1221],"pPL":[1000.0, 500.0, 1000.0],"pSAR":5.0,"pC":3,"pLRS":3,"pMF":0,"pOS2":7,"pOS3":1}}

    3. Sending operating commands: Start/ Stop/ Wait    PL <-> MCU
        - Start: {"C":3,"ExC": "Start"}
        - Stop: {"C":3,"ExC":"Stop"}

    4. Sending enable/ disable of sequence mode         PL  -> MCU
        - Enable sequence: {"C":4,"ExS": "SE"}
        - Disable sequence: {"C":4,"ExS": "SD"}

2. Acknowledge telegrams:
    - Example: {"A":1}

3. Data telegrams:
    - Example: {"R":1,"M":{"D":180,"V":889.40173,"C":8.88046,"T":14451}}

PL  = Pyhon Library
MCU = Microcontroller