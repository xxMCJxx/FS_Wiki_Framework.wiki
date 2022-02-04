

## How to use the code
* Follow the instructions for the reqiurements of the microcontroller and the
  Python library
* Compile and upload the microcontroller code using the Arduino IDE or a similar
  program using the Arduino Extension.
* Include Python library into your project
* Import a ec-method into your project 
  ```
  from FreiStat.Methods.run_chronoamperometry import Run_CA

  Run_CA().start(...)
  ```
* Run your Python script with the parameters you want to use (see
  Examples.py for how to implement each method)