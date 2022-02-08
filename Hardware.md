Different hardware components can be used, depending on the chosen mode of operation. The selection provided below is thereby based on our default PCB layout. This uses the Adafruit Feather M0 form factor (53.65 x 23 x 8 mm).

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
- [SD-Card reader](https://www.adafruit.com/product/2922)


## FreiStat-Standalone
The Standalone mode uses an OLED-display in combination with the default values on the microcontroller to execute measurements, without requiring a computer. The data is directly stored as .csv-file on the SD-card.
#### Required Components:
- Adafruit Feather M0 microcontroller (see [[FreiStat-USB|Hardware#FreiStat-USB]])
- AD5940 PCB
- [SD-Card extension](https://www.adafruit.com/product/2922)
- [OLED display](https://www.adafruit.com/product/2900)

## Pin Interface
The pins of the AD5941 are connected like described below:
- AD5941 GPIO0 connected to A1 (Interrupt Pin)
- AD5941 GPIO1 connected to A2
- AD5941 GPIO2 connected to A3
- AD5941 Reset connected to A4
- SPI (CS line connected to A5)
