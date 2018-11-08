# DPS310 Pressure Shield2Go

<img src="https://github.com/Infineon/Assets/blob/master/Pictures/DPS310-Pressure-Shield2Go_Top.png" width=400>

The DPS310 is a miniaturized Digital Barometric Air Pressure Sensor with a high accuracy and a low current consumption, capable of measuring both pressure and temperature. The pressure sensor element is based on a capacitive sensing principle which guarantees high precision during temperature changes. The small package makes the DPS310 ideal for mobile applications and wearable devices. 

The internal signal processor converts the output from the pressure and temperature sensor elements to 24 bit results. Each unit is individually calibrated, the calibration coefficients calculated during this process are stored in the calibration registers. The coefficients are used in the application to convert the measurement results to high accuracy pressure and temperature values.

The result FIFO can store up to 32 measurement results, allowing for a reduced host processor polling rate. Sensor measurements and calibration coefficients are available through the serial I2C or SPI interface. The measurement status is indicated by status bits or interrupts on the SDO pin.

* Link to [Datasheet](https://www.infineon.com/dgdl/Infineon-DPS310-DS-v01_00-EN.pdf?fileId=5546d462576f34750157750826c42242)
* Link to [Product Page](https://www.infineon.com/cms/de/product/sensor/capacitive-pressure-sensor-for-consumer-applications/DPS310/productType.html?productType=5546d462525dbac4015312b96a743801)

## Additional Information
* Supply voltage is typ. 3.3 V, please refer to DPS310 datasheet for more details about maximum ratings
* Pin out on top (head) is directly connected to the pins of the DPS310 
* If head is broken off, only two capacitors are connected to the DPS310
* Software compatible with Arduino and library fully integrated into the Arduino IDE
* Standard delivery of the board in terms of interface mode is I²C with 0x77 when the 0 Ohm resistors are soldered as shown on the right picture
* Sales Name S2GO PRESSURE DPS310 and OPN S2GOPRESSUREDPS310TOBO1
* Each sensor can only work either SPI or I2C. To convert from SPI to I2C, for example, you have to re-solder the resistors on the Shield2Go evaluation board for DPS310. Please take care that every Shield2Go for the DPS310 is shipped as I2C configuration of the resistors right now.

`Ensure that no voltage applied to any of the pins exceeds the absolute maximum rating of 4 V`

## Pin Out of the DPS310 Pressure Shield2Go

<img src="https://github.com/Infineon/Assets/blob/master/Pictures/DPS310_Pressure_Shield2Go_Pin_Out.png" width=900>

## Schematic of the DPS310 Pressure Shield2Go

<img src="https://github.com/Infineon/Assets/blob/master/Pictures/Schematic_DPS310_Shield2Go.png" width=900>

## Example with XMC 2Go

The Shield2Go form factor of the Shield2Go evaluation board is directly compatible with the [XMC2Go](https://www.infineon.com/cms/de/product/evaluation-boards/kit_xmc_2go_xmc1100_v1/) board

* Stack the DPS310 Pressure Shield2Go board on top of the [XMC2Go](https://www.infineon.com/cms/de/product/evaluation-boards/kit_xmc_2go_xmc1100_v1/) as shown in the picture
* The additional pin on the left-top side (designated with NC) is left floating
* Using the [XMC-for-Arduino](https://github.com/Infineon/XMC-for-Arduino) Arduino integration, the Arduino library for the DPS310 can be directly used

<img src="https://github.com/Infineon/Assets/blob/master/Pictures/DPS310_S2Go_w_XMC2Go.png" width=250>

Open one of the examples for the DPS310 from `File – Examples` and select as board `XMC1100 XMC2Go`. Connect the stacked boards to the PC and press the Upload button. Select the related COM port from `Tools – Port` and open the serial monitor with the set baud rate (see sketch/code with `Serial.begin(<BAUDRATE>);`)

## Important Warning

The DPS310 has a maximum rating of 4 V. Third party boards with 5 V logic, e.g. the Arduino Uno, cannot be connected to the DPS310 Pressure Shield2Go board directly, even if the power is connected to the 3.3 V pin as the interface lines, e.g. SDA/SCL, will still be driven by 5 V. 

Please use appropriate level shifting for these boards

<img src="https://github.com/Infineon/Assets/blob/master/Pictures/Warning_DPS310_Shield2Go.png" width=350>
