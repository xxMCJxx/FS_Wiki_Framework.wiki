
## Software
### Microcontroller requirements
* Download the [library files](https://github.com/analogdevicesinc/ad5940libusing) ("ad5940.c" and "ad5940.h")
  with for example the external library installer of the Ardunio IDE.
* Open FreiStat/src/ad5940_FreiStat/ad5940_library_extension
* Go to the definition of the "ad5940.h"
* Select the chip you are using by uncommenting the right line in the "ad5940.h"
```
/** 
 * Select the correct chip.
 * Recommend to define this in your compiler.
 * */
//#define CHIPSEL_M355      /**< ADuCM355 */
#define CHIPSEL_594X      /**< AD5940 or AD5941 */
```

### Python library requirements
* Requirements are installed automatically when installing the package via pip install
* Requirements can be installed manually by executing:
  "pip install requirements.txt"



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
