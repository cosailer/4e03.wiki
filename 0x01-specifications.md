# original hardware
**[E4]**

epilot_E4.pdf is the schematic of hardware E4, board version: 08/05/2017. The main components are listed below:
* main controller: atmega168pa
* 4 charger IC: TP4055
* boost converter IC: MT5033
* 2.5v LDO U2: unknow (marking "A521")
* temperature sensor U8: unknow (marking "BLJW")
* display: controller ST7565 with 128x32 (the display has no visible marking outside, the controller model is determined experimentally by running U8g2 library examples)
* 4 + 2 diodes for battery regulation: SS34
* output regulation: 9926A MOSFET

front picture of the of E4 PCB (source image is larger):

<img src="https://raw.githubusercontent.com/cosailer/4e03/master/image/E4_front_s.jpg" height="400">

**[S4]**

epilot_S4.pdf is the schematic of hardware S4, board version: 2017-09-25. The main difference of E4 and S4 in hardware is that all diodes after cells are replaced by field-effect transistors, which may increase the overall efficiency and the decrease heating (more comments can be found here: [Epilot E4 Review](https://mysku.ru/blog/china-stores/64575.html))

most components of S4 are identical with version E4, major difference is in battery regulation, S4 uses LM393 and APM4593 instead of pure diodes. There are also some small changes in resistor and capacitor, please refer to the schematics for more information.

front picture of the S4 PCB (source image is larger):

<img src="https://raw.githubusercontent.com/cosailer/4e03/master/image/S4_front_s.jpg" height="400">


**[M4]**

TOMO_M4.pdf is the schematic of hardware M4, board version 20160308-V3.0. Apart from main MCU and booster converter, most components are identical to E4. Also there is no front LED light. The main components of M4 are listed below:
* main controller: PIC16F1933
* 4 charger IC: TP4055
* boost converter IC: G5177CS
* 2.5v LDO U2: unknow
* display: controller ST7565 with 128x32
* 4 + 1 diodes for battery regulation: SS34
* output regulation: 9926A MOSFET

<img src="https://raw.githubusercontent.com/cosailer/4e03/master/image/M4_front_s.jpg" height="400">

# original firmware

**[E4 and S4]**

picture below show the stock UI from the original firmware:

<img src="https://raw.githubusercontent.com/cosailer/4e03/master/image/stock_ui.jpg" height="400">

the firmware from both versions E4 and S4 seem identical, they offer the following functions:

1. detect usb charger input
2. detect usb output load
3. measure the voltage of each cell
4. charge each cell to full (4.2v)
5. disable usb output when cell voltage drops to 3v
6. enable/disable boost converter
7. measure the voltage of usb output port
8. measure the current of two usb output port
9. detect incorrect battery insertion
10. over current protection
11. display information on the lcd screen
12. turn off the display back light after 10 seconds of inactivity
13. in none charging state, go to sleep after 20 seconds of inactivity
14. long press the button to sleep
15. in sleep state, short press button to wake
16. in wake state, short press button to turn on the LED light
17. in LED light on state, short press button to turn on the SOS light
18. in SOS light on state, short press button to turn off LED light

The original firmware has the following known problems:

1. when output charging current is below around 100mA, the output is turned off, this is problematic for low current applications.
2. cell cutoff output voltage is around 3V, not adjustable for power cells
3. self discharge current is a little high.

**[M4]**

The firmware function behave similar to E4 and S4. However, there are some specific problem regarding the hardware, which are discussed in firmware development page.