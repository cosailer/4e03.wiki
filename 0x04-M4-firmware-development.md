# Hardware issue

The hardware of M4, board version 20160308-V3.0 has several issues:

**1.** The onboard G5177CS boost converter constantly makes a high pitched noise when enabled.

result: none.

**2.** The system needs long press the button to wake/sleep, but the button is hard to press.

result: implement single short button press code.

**3.** The charge status notification pin of battery 1 and 2 shares the same pin (RB1). However, the charge status notifications for all 4 batteries are not necessary in my opinion, as the charging is completed managed by the IC TP4055.

result: remove R11 to dedicate RB1 to battery 2.

**4.** M4 uses a PIC16F1933 as main controller. If program with HVP(High Voltage Programming), maybe R8 and R12 should be removed to protect the reset of the board against high voltage. However, if program with LVP(LOW Voltage Programming), MCLR cannot be used as an general IO pin, whenever U3 is charging, it pulls low on CHRG, the MCU resets.

result: continue to use LVP mode. remove R12 and R8 to free pin RE3.

**5.** The data pin(MOSI) of the LCD is not connected to the hardware SPI data pin (RC5) of the MCU, therefore the LCD driver can only be implemented in software.

result: implement LCD driver in software.

**6.** The backlight of the LCD is connected to the output of the boost converter, so to light up the LCD, the boot converter must be switched on.

result: enable boot converter before turn on the LCD backlight.

**7.** The USB load detect circuitry shares the same pin with the button pin (RB5). To reliably use the USB load detect, the boost converter must be on. And that does not work, since in code design the boost converter needs the signal from USB load detect to switch on.

result: remove the complete USB load detect circuitry (R35, R36, R37, R38, Q2, Q4), and dedicate pin RB5 to the button.

**8.** The most serious problem is in the USB output current measurement. As can be shown below, the current is supposed to follow the red line to the shunt resistor R41, so that it can produce a voltage drop on the yellow line and ends up in GND. But in several test cases, when a device is plugged in, the GND is short to the housing of the USB connector, so it instead follows the blue line and never go to R41. In these cases, the current measurement reading is very unstable, jumping from 0 to normal, which causes the random shutdown, since the system consider the charging is done.

<img src="https://raw.githubusercontent.com/cosailer/4e03/master/image/m4_usb_1.jpg" height="400">

result: cut the trace around the USB connector very carefully with a drill, and it has to be done on both sides of the PCB, so the USB sockets must be temporarily removed. Please note the removal of the old USB socket using hot air gun may damage them, it is advisable to prepare two new female socket beforehand.

<img src="https://raw.githubusercontent.com/cosailer/4e03/master/image/m4_usb_2.jpg" height="400">

**Voltage consideration**

The onboard PIC16F1933 can work from 1.8v to 5.5v. But consider the voltage input is 5v, the voltage divider pin RB4 gets 2.5v. Therefore 2.5v should be a minimum  operation voltage. 2.8v or 3.0v should also work, 3.3v is a little too high, because the battery can discharge to voltage below 3v, the voltage regulate will not function properly.

# Firmware development

The used mcu PIC16F1933 has only 256 byte SRAM. To fully utilize the onboard LCD more easily, it is upgraded with PIC16F1938. It has the same pinout but offers 1KB SRAM, in which 512 bytes are used for memory cache of the LCD (128*32/8=512). Unlike E4 and S4, the U8g2 LCD driver is not used for M4 development, because the XC8 free compiler cannot optimized unused code, which made it even harder to debug the already complicated U8g2 driver. Instead the driver from [edeca](https://github.com/edeca/Electronics/blob/master/Include/st7565.h) is modified and used.

The source code is located under TOMO_M4 folder. The pre-built firmware PIC16F1938.hex is compiled using Microchip XC8 compiler free version under MPLAB X IDE v5.20, and it consumes 6.7KB/28KB flash, 789B/1024B SRAM. Since the original firmware on the PIC16F1933 is protected, I don't have the original firmware.

To actually program the device, it is recommended to use PICkit 3/4. PICkit 2 is not officially supported. But can still be used with modified programming software (PICkit 2 v2.61), no debug capability. Although there is no onboard ICSP header, the 5 programming pad can be easily found. The picture below shows the setup I use for development, to the left is the TOMO M4, to the right is a hand made PICkit 2.

<img src="https://raw.githubusercontent.com/cosailer/4e03/master/image/M4_0_s.jpg" height="400">

current consumption comparison:

```
                                       | original M4 + stock firmware | modified M4 + 4e03 firmware
system on, back light on , booster on  |    17.87 mA                  |    17.39 mA
system on, back light off, booster on  |    3.79 mA                   |    3.79 mA
system on, back light off, booster off |     X                        |    2.49 mA
system sleep                           |    1.35 mA + 3.65 mA pulses  |    1.43 mA
```

I am not really sure why sleep current is higher than before, but since there is no 3.65 mA pulses every few seconds, maybe it is more energy efficient.

Another mcu update candidate is PIC16F19156, it offers 2KB SRAM and 12bit ADC. but programming with PICkit 2 is not straight forward.
