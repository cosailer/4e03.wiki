# Project 4e03 wiki

This project is an attempt to develop an alternate firmware for the Epilot E4 powerbank. Epilot E4 is a smart powerbank that has removable battery design, so that one could replace its 4 18650 battery cells. It utilizes an atmega168pa to control and monitor the charging of each individual cell, so that salvaged cells can be mixed in use.

There are two hardware versions(E4 and S4) that I know, but currently version E4 and S4 are not on the market anymore. Another similar powerbank named TOMO M4, which has the same UI and functions as the E4 can still be found. However, M4 uses a PIC16F1933 and has no programmimg port on board. Support on M4 is planned after E4 and S4.

E4 and S4 look similar like the left image below, M4 looks different like the right image below, without the front LED light.

<img src="https://raw.githubusercontent.com/cosailer/4e03/master/image/E4_cover.jpg" height="200">
<img src="https://raw.githubusercontent.com/cosailer/4e03/master/image/M4_cover.jpg" height="200">

The two pictures below shows the device running the firmware 4e03

<img src="https://raw.githubusercontent.com/cosailer/4e03/master/image/E4_new.jpg" height="400">
<img src="https://raw.githubusercontent.com/cosailer/4e03/master/image/M4_new.jpg" height="400">

The most distinguishable difference between stock firmware and 4e03 firmware is the detection of charge input and output load. During the development, several issues were presented, so the automatic wake function in sleep mode when attaching charging cable( or the usb load) is not implemented. This is mostly to prevent the wake and sleep loop. The usb detect function for M4 is also removed due to unreliable hardware. To initiate charging input or output, simply press the button to wake the device. When charging current drops to 0, the device goes back to sleep. If the input charging cable is plugged in, the device will not sleep.

# wiki layout

This wiki is divided into the following sections:

[0x01 specifications](https://github.com/cosailer/4e03/wiki/0x01-specifications)
lists the hardware and software information of the powerbank

[0x02 arduino test](https://github.com/cosailer/4e03/wiki/0x02-arduino-test-code)
initial arduino test code

[0x03 E4 and S4 firmware development](https://github.com/cosailer/4e03/wiki/0x03-E4-and-S4-firmware-development)
development section for hardware E4 and S4

[0x04 M4 firmware development](https://github.com/cosailer/4e03/wiki/0x04-M4-firmware-development)
development section for hardware M4

[0x05 capacity calibration](https://github.com/cosailer/4e03/wiki/0x05-capacity-calibration)
calibrate battery level

[0x06 future developments](https://github.com/cosailer/4e03/wiki/0x06-future-development)
development ideas

