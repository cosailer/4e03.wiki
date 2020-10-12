the preliminary avr code is complete, below are some notes:


* 2.5v LDO U2: unknow (marking "A521"), replaced with 2.8v LDO TPS79928DDCR (marking "AWX")


1, timer0 is used to generate 32ms trigger, which is used for global timing. since there are many timing requirements, a global timer is preferred.
2, the powerful u8g2 library is used, each cell voltage is displayed even when usb output is discharging 
3, 3 additional status is also shown: if the usb port has loads, if the internal boost converter is turned on, if therer is input voltage. the chip vcc and usb output voltage is also shown.
4, the unused chip peripherals are turned off to save power, bod and wdt are also disabled to decrease sleep current.
5, a minimum discharge voltage is set, if all cells are below, system sleeps
6, atmega168pa has a internal temperature sensor, which is measured with 1.1v voltage reference. the cells and vcc are measured with vcc as reference.
7, current measurement is not ideal, but works. assume output current to be 2A, with 0.1Ω shunt resistor, the current signal is 0.2V, which is around 18% of 1.1v reference 