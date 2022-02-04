Different hardware components can be used, depending on the chosen mode of operation. The selection provided below is thereby based on our default PCB layout.

## FreiStat-USB
The serial USB mode is the classical way of operation for laboratory or short distance setups.  
#### Required Components:
- Adafruit Feather M0 microcontroller (e.g., [Adafruit Feather M0 Basic](https://www.adafruit.com/product/2772), [Adafruit Feather M0 WiFi](https://www.adafruit.com/product/3010), [Adafruit Feather M0 Bluefruit LE](https://www.adafruit.com/product/2995))
- AD5940 PCB

## FreiStat-WiFi
The WiFi mode allows for long distance setups, by using UDP connection to transmit the data to a specified IP and port.  
#### Required Components:
- [Adafruit Feather M0 WiFi](https://www.adafruit.com/product/3010) microcontroller
- AD5940 PCB
- 


## FreiStat-Standalone
The Standalone mode uses an OLED-display in combination with the default values on the microcontroller to execute measurements, without requiring a computer. The data is directly stored as .csv-file on the SD-card.
#### Required Components:
- Adafruit Feather M0 microcontroller (see [[FreiStat-USB|Hardware#FreiStat-USB]])
- AD5940 PCB

After these steps are done, the software can be flashed onto the microcontroller and the FreiStat is ready for operation.



## About
This repository contains the Python framework and the corresponding software for
the microcontroller in C++ to run the FreiStat for different electrochemical
methods.
Is is compatible to all boards with the same formfactor as the Adafruit M0
series and can be compiled using the Arduino IDE or an Arduino extension.
Furthermore, is the code compatible to the AD5940/AD5941 as long as the hardware 
is connected in the same way.

## Hardware
The hardware of the FreiStat consists of the following components:
* Adafruit Feather M0 Wifi
* Custom-PCB for the AD5941 of Analog Devices Inc. with the following Interface:
    - AD5941 GPIO0 connected to A1 (Interrupt Pin)
    - AD5941 GPIO1 connected to A2
    - AD5941 GPIO2 connected to A3
    - AD5941 Reset connected to A4
    - SPI (CS line connected to A5)
