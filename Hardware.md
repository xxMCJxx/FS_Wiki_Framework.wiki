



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
