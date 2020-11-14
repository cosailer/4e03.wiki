To estimate the remaining capacity of the powerbank, the traditional method utilize the voltage of the battery. Since the li-ion battery discharge curve is non-linear, the battery voltage only provides a rough estimation. Fortunately, all hardware (E4, S4, M4) has current measurement capability. Although it is not very precise, it is still possible to calibrate capacity percentage more accurately. 

First the powerbank is charged to full. Then a constant load is connected to USB port and the energy output are recorded. The battery scale can be calculated from the discharge curve once the discharge is complete. However, to get the discharge curve, there are two ways: with external measurement or without external measurements.

**with external measurement**

1. charge all cells to full
2. initiate the calibration routine
3. connect one usb port to a constant load, preferably a 10 ohm resister
4. record the output data on PC
4. wait until the powerbank is fully discharged, calculate the capacity scale parameter and write them into the mcu eeprom

**without external measurement**

two discharge is needed, the first discharge record total capacity, the second discharge will record each battery level regarding the total capacity.


