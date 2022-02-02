# Telegram Exchange
The FreiStat software on the microcontroller communicates by using JSON-telegrams. The exchange of telegrams is thereby bidirectional and can be separated into the following types of telegrams: 
  
#### Defined `"Telegram Identifier"` : 
- "[[C|Telegram Exchange and Communication#Command telegrams]]" : Command Telegram
- "[[A|Telegram Exchange and Communication#Acknowledge telegrams]]" : Acknowledge Telegram
  
## Command telegrams
Command telegrams are used to configurate the FreiStat software on the microcontroller by an external software. 

#### Defined `"Command Type"` : 
- "[[ExT|Telegram Exchange and Communication#1 Experiment Type]]" : Experiment type
- "[[ExP|Telegram Exchange and Communication#2 Experiment Parameters]]" : Experiment parameters
- "[[ExC|Telegram Exchange and Communication#3 Control Commands]]" : Control Command
- "[[ExS|Telegram Exchange and Communication#4 Enable or Disable Sequence Mode]]" : Experiment sequence

### 1 Experiment Type
  
#### Defined `"Experiment Type"` : 
- "[[CA|Electrochemical methods#Chronoamperometry]]" : Chronoamperometry
- "[[LSV|Electrochemical methods#Linear Sweep Voltammetry]]" : Linear Sweep Voltammetry
- "[[CV|Electrochemical methods#Cyclic Voltammetry]]" : Cyclic Voltammetry
- "[[NPV|Electrochemical methods#Normal Pulse Voltammetry]]" : Normal Pulse Voltammetry
- "[[DPV|Electrochemical methods#Differential Pulse Voltammetry]]" : Differential Pulse Voltammetry
- "[[SWV|Electrochemical methods#Square Wave Voltammetry]]" : Square Wave Voltammetry
  
  
#### Structure:
```JSON
{"Telegram Identifier": 1,"Command Type": "Experiment Type"}
```
  
#### Example:
```JSON
{"C":1,"ExT": "CV"}
```

### 2 Experiment Parameters
  

#### Structure:
```JSON
{"Telegram Identifier": 2,"Command Type": {"Parameter 1":"Value", "Parameter 2":"Value"}}
```
  
#### Example:
```JSON
{"C":2,"ExP":{"pSP":500.4395,"pLP":-620.0,"pUP":1050.0,"pSZ":2.0,"pSR":200.0,"pC":1,"pLRS":11,"pFWP":1,"pMF":0,"pOS2":1,"pOS3":2}}
```

### 3 Control Commands
  
#### Defined `"Operating Commands"` : 
- "Start" : Start experiment
- "Stop" : Stop experiment
  
#### Structure:
```JSON
{"Telegram Identifier": 3,"Command Type": "Operating Commands"}
```
  
#### Example:
```JSON
{"C":3,"ExC": "Start"}
```

### 4 Enable or Disable Sequence Mode
  
#### Defined `"Operating Commands"` : 
- "SE" : Sequence mode enabled
- "SD" : Sequence mode disabled

#### Structure:
```JSON
{"Telegram Identifier": 1,"Command Type": "Operating Commands"}
```
  
#### Example:
```JSON
{"C":4,"ExS": "SE"}
```

## Acknowledge telegrams
  
#### Structure:
```JSON
{"Telegram Identifier": 1}
```
  
#### Example:
```JSON
{"A":1}
```

## Data telegrams
  
#### Structure:
```JSON
{"Cycle": "Cycle number","M":{"D":"Datapoint","V":"Voltage value","C":"Current value","T":"Time stamp"}}
```
  
#### Example:
```JSON
{"R":1,"M":{"D":180,"V":889.40173,"C":8.88046,"T":14451}}
```

