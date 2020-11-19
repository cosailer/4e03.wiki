The avr code for both E4 and S4 is complete. Since some hardware modifications are made, the code for each version will be provided separately. below lists some implementation details that are relevant:

1. timer0 is used to generate 32ms trigger, which is used for global timing. since there are many timing requirements, a global timer is preferred.
2. the powerful u8g2 library is used, each cell voltage is displayed even when usb output is discharging 
3. 3 additional status is also shown: if the usb port has loads, if the internal boost converter is turned on, if therer is input voltage. the chip vcc and usb output voltage is also shown.
4. the unused chip peripherals are turned off to save power, bod and wdt are also disabled to decrease sleep current.
5. a minimum discharge voltage is set, if all cells are below, system sleeps
6. atmega168pa has a internal temperature sensor, which is measured with 1.1v voltage reference. the cells and vcc are measured with vcc as reference.
7. current measurement is not ideal, but works. assume output current to be 2A, with 0.1Ω shunt resistor, the current signal is 0.2V, which is around 18% of 1.1v reference 

In the epilot_e4_s4 folder, folder m168pa contains the firmware that matches the original hardware, folder m328pb contains the firmware that matches with modified hardware.

hardware modifications for E4:

1. 2.5v LDO U2 is replaced with 2.8v LDO TPS79928DDCR (marking "AWX")
2. for E4, mcu is replaced with atmega328pb
3. onboard temperature sensor U8 is removed
4. original temperature adc pin ADC0 is connected to the charge input pin to measure input voltage. PB4 is freed, since there is some issue utilizing PB4.
5. UART0 (PD0, PD1) is brought to the USB port 2, the mcu now controls the 9926A via PD7
6. resistor array for USB port 2 is removed
7. the second I2C port (PE0, PE1) is brought to the USB port 1
8. some bypass caps are also added

<img src="https://raw.githubusercontent.com/cosailer/4e03/master/image/E4_mod.jpg" height="400">

current consumption comparison:

```
                                       | original E4 + stock firmware | modified E4 + 4e03 firmware
system on, back light on , booster on  |    9.90 mA                   |    9.30 mA
system on, back light off, booster on  |    X                         |    3.58 mA
system on, back light off, booster off |    4.72 mA                   |    3.33 mA
system sleep                           |    0.65 mA                   |    0.36 mA
```
I cannot tell if the boost converter is on or not for the original current consumption measurement. However the sleep current is definitely reduce a lot, although it is still far from perfect.