To estimate the remaining capacity of the power-bank, the traditional method utilize the voltage of the battery. Since the li-ion battery discharge curve is non-linear, the battery voltage only provides a rough estimation. Fortunately, all hardware (E4, S4, M4) has current measurement capability. Although it is not very precise, it is still possible to calibrate capacity percentage more accurately.

The picture below shows the discharge curve of a UR18650ZY battery, measured with the power logger tool. The test load is a small torch bulb, which serves as a constant resistor load.

<img src="https://raw.githubusercontent.com/cosailer/4e03/master/image/UR18650ZY_small.png" height="480">

[larger image](https://raw.githubusercontent.com/cosailer/4e03/master/image/UR18650ZY.png)

To obtain similar graph for the power-bank, not only the internal data are collected, the power logger is also used to validate the internal data. The easiest way to send out the data via the uart port of the m328pb. Since the original E4 does not have uart port, some modification is done. The following image shows the measurement setup. Please note that this is the initial one pc setup. Due to some current interference the later measurements are done on two pcs, one pc receive data from E4 and one pc receive data from the power logger. Both of them send data through serial port. 

<img src="https://raw.githubusercontent.com/cosailer/4e03/master/image/power_logger.jpg" height="480">

The following picture shows the internal data combined with external measurement. Two torch bulb are connected parallel to form a 0.7A load. For some reason the voltage reading from m328pb is a little high, but for capacity calibration, it is not an issue. The batteries used are 4 no name batteries, with capacity measured beforehand: 6424mWh, 6811mWh, 6711mWh, 6974mWh, totally 26920mWh.

1. vcc: m328pb measured vcc
2. u_in: m328pb measured voltage on charge input pin
3. u_out: m328pb measured voltage on the boost converter output pin
4. b1-b4: m328pb measured battery voltage
5. u_load: external measurement on the power logger

<img src="https://raw.githubusercontent.com/cosailer/4e03/master/image/E4_u_small.png" height="480">

In the zoomed section, when battery drops to around 2.6V, the 2.8v voltage regulator U5 finally crashed and dropped to 1.75v. The MCU is still working, but the back light will not work. Boost converter shortly gave out when battery drops 2.5V. To maintain the u_load above 4.5V (u_out above 5V), the battery should be above 2.75V. It is therefore not recommended to discharge the battery too much. 

<img src="https://raw.githubusercontent.com/cosailer/4e03/master/image/E4_u.png">


The internal current reading on the other hand matches with external measurements pretty well.

<img src="https://raw.githubusercontent.com/cosailer/4e03/master/image/E4_i_small.png" height="480">

<img src="https://raw.githubusercontent.com/cosailer/4e03/master/image/E4_i.png">

With the voltage output and current output, the energy output can be calculated as 20804mWh. We can calculate the efficiency as 20804/26920=77.3%. By dividing the energy output evenly, 10 for example, we have the following 10 level gauge graph with respect to the battery voltage.

<img src="https://raw.githubusercontent.com/cosailer/4e03/master/image/E4_capacity_gauge.png" height="480">

[100 level gauge](https://raw.githubusercontent.com/cosailer/4e03/master/image/E4_capacity.png)

Now that the voltage of different energy level is obtained, the table can be stored in mcu eeprom, which can be updated easily later, since the battery discharge curve changes. 

NOTE: all graphs are generated with python scripts that can be found in epilot_e4_s4\E4_log
1. 02.7z: logged data of E4, both internal and external measurements
2. battery_10.txt: measurement data of a UR18650ZY
3. log_USB0.py: the PC side scripts to read from serial port of E4, apply a timestamp and save to file
4. log_USB1.py: the PC side scripts to read from serial port of power logger, apply a timestamp and save to file
5. power_logger.ino: power logger arduino sketch
6. process.py: python script to generate E4 graph and eeprom gauge table
7. battery.py: python script to generate battery graph

