# Overview
This pages summarizes information about the DPS310 Pressure Shield2Go evaluation board and its implementation for the Arduino IDE. The DPS310 Pressure Shield2Go board consists of a DPS310 pressure sensor with a smart circuit to switch between I²C and SPI. The Infineon product page of the sensor can be found [here](https://www.infineon.com/cms/de/product/sensor/capacitive-pressure-sensor-for-consumer-applications/DPS310/productType.html?productType=5546d462525dbac4015312b96a743801).

# Pin Out
The pin layout of the DPS310 Pressure Shield2Go can be found below (the original file is stored [here](https://raw.githubusercontent.com/Infineon/Assets/master/Pictures/DPS310_Pressure_Shield2Go_Pin_Out.png)):

![DPS310 Pressure Shield2Go Pin Out](https://raw.githubusercontent.com/Infineon/Assets/master/Pictures/DPS310_Pressure_Shield2Go_Pin_Out.png)

# Key Features
* DPS310 pressure sensor
* Shield2Go formfactor compatible with the [XMC 2Go](https://github.com/Infineon/XMC-for-Arduino/wiki/XMC-2Go) evaluation board
* Breakable head to get direct access to the DPS310
* Switchable between I²C and SPI by moving 0 Ohm resistors or by adding solder bridges
* Arduino library

# Integration into the Arduino IDE
Just download the library from this repository and integrate it into the Arduino IDE or download the library via the library manager into the Arduino IDE directly.
The examples give a comprehensive overview of the usage of this library. 