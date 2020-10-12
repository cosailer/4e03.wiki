the preliminary test arduino code is complete, the file is eploit_arduino.ino, compiled binary is arduino_v1.0.bin. most basic functions are implemented and are usable, but the software structure should be improved.
    the display is shown as the following example,
```
     334|U3537|CHG:1
    3801|R2760|USB:1
    3530|T 266|I   0
    3900|t  24|I   0
```
there are 3 columns,
* first column shows the voltage of 4 batteries in mV.
* second column, U3537 is the voltage of the USB output in mV, it is low because boost converter is not enabled. R2760 is the VCC for the atmega168pa in mV. T266 is the measured ADC value from onboard temperature sensor U8, no conversion is done. t24 is the reading from the internal temperature sensor of atmega168pa.
* thrid column, CHG:1 shows whether the usb input charger is inserted. USB:1 shows whether the USB load is present. the last two I0 is the current of two USB output port in mA.

the picture below shows the development setup. to the left is a hand made usbasp, to the right is a hand made power logger(from great scott) displaying the current information of cell in socket 4.

<img src="https://raw.githubusercontent.com/cosailer/4e03/master/image/E4_0_s.jpg" height="400">

some notes:
1. the voltage/current measurement is accurate enough for casual indication, however, when cell is charging, voltage measurement cannot show the actual cell voltage, only the voltage connected to charger
2. usb load detection is a little tricky. when the boost converter is enabled, it is not possible to detect usb load, only by measuring usb output current at the moment. however, if the current is small, it will not be detectable, which is a problem
3. both display back light led and the front led light are connected to hardware pwm pins, the brightness of both can be adjusted easily
4. the onboard 2.5v ldo has no reverse voltage protection, however the TPS799 seemed to be OK for 3.3v at Vout when program the MCU

some data:

single cell in socket 4, current measured on battery side:
```
                                      [E4]        [mod1]
1. idle, lcd back light on, led on:     30mA      
2. idle, lcd back light on :          4.72mA      4.60mA
3. idle, lcd back light off:          3.50mA      3.42mA
4. system sleep:                      0.65mA      0.40mA
5. MCU removed:                                   0.14mA
```