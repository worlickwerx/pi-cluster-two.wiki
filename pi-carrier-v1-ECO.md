## ECO 1: disconnect SWO from J1

Problem: SWO from service processor is routed to J1 pin A15 trace, but A15 is OR_INA in later bus layouts.

Solution: cut trace A15 to avoid future conflicts

## ECO 2: Improve Pi power delivery/control

Problem: under compute load or with USB devices plugged in, 5V_PI dips below 4.75 V causing under-voltage warnings from Linux, CPU throttling, and potentially sdcard corruption.  In addition, firmware has switched to using pi J2 to control power instead of switching PI_5V externally.

Solution: do the following
- Remove R6 current shunt
- Solder a jumper from pi J4 pins 2,4 to J1 A32, B32, C32
- Solder a jumper from pi J2 GLOBAL_EN to blue pill PB14 (pin 3)
- Solder a jumper from pi J2 RUN_PG to blue pill PA8 (pin 5)

## ECO 3: Remove I2C pull-ups to pi 3V3

Problem: R12 and R13 pull the Pi I2C SDA, SCL lines to PI_3V3, but the Pi already has on-board pullups.

Solution: Remove R12, R13.

## ECO 4: Add on board programmability

Problem: STM32 cannot be programmed by the pi.

Solution: Connect SWD to pi GPIO and program using openocd:
- Cut trace between J4 pin 1 and J1 pin A16
- Cut trace between J4 pin 2 and J1 pin A17
- Solder a jumper from blue pill SWDIO to J4 pin 1
- Solder a jumper from blue pill SWCLK to J4 pin 2
- Solder a jumper from J4 pin 1 to J5 pin 36 (GPIO 16)
- Solder a jumper from J4 pin 2 to J5 pin 33 (GPIO 13)

## ECO 5: Remove power LED

Problem: power LED D1 is too bright and serves little purpose next to pi LEDs

Solution: remove D1

## ECO 6: add I2C pull-ups to STM32 3V3

Problem: First access to I2C from pi sometimes fails

Solution: I2C bus floats until pi pull-ups are energized.  Add 4.7K resistors between blue pill 3V3 (pin 38) and SDA (pin 36);  3V3 (pin 38) and SCL (pin 35).

## ECO 7: relocate GA0, GA1

Problem: GA0, GA1 use 32KHZ OSC pins as GPIO inputs so real time clock cannot work on battery.

Solution: cut traces from bus GA0, PA1 to PC15, PC14; solder jumper from GA0 to PA0, GA1 to PA1.

## ECO 8: repurpose PA6

Problem: later firmware relies on PA6 pull low to indicate P5 power mode, but original boards used it for power toggle and it is pulled low by R2.

Solution: remove R2.