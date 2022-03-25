Follow v2 bringup steps less Linux CAN/SPI configuration since the v1 board does not have a Linux CAN adapter.

The v1 hardware changes are as follows:

## ECO 1

Problem: SWO from service processor is routed to J1 pin A15 trace, but A15 is OR_INA in later bus layouts.

Solution: cut trace A15 to avoid future conflicts

## ECO 2

Problem: under compute load or with USB devices plugged in, 5V_PI dips below 4.75 V causing under-voltage warnings from Linux, CPU throttling, and potentially sdcard corruption.  In addition, firmware v2 and beyond uses pi J2 to control power instead of switching PI_5V externally.

Solution: do the following
- Remove R6 current shunt
- Solder a jumper from pi J4 pins 2,4 to +5V
- Solder a jumper from pi J2 GLOBAL_EN to blue pill PB14 (pin 3)
- Solder a jumper from pi J2 RUN_PG to blue pill PA8 (pin 5)

## ECO 3

Problem: R12 and R13 pull the Pi I2C SDA, SCL lines to PI_3V3, but the Pi already has on-board pullups.

Solution: Remove R12, R13.

## ECO 4

Problem: STM32 cannot be programmed by the pi.

Solution: Connect SWD to pi GPIO and program using openocd:
- Cut trace between J4 pin 1 and J1 pin A16
- Cut trace between J4 pin 2 and J1 pin A17
- Solder a jumper from blue pill SWDIO to J4 pin 1
- Solder a jumper from blue pill SWCLK to J4 pin 2
- Solder a jumper from J4 pin 1 to J5 pin 22 (GPIO 25)
- Solder a jumper from J4 pin 2 to J5 pin 23 (GPIO 11)

## ECO 5

Problem: power LED D1 is too bright and serves little purpose next to pi LEDs

Solution: remove D1

## ECO 6

Problem: First access to I2C from pi sometimes fails

Solution: I2C bus floats until pi pull-ups are energized.  Add 4.7K resistors between blue pill 3V3 (pin 38) and SDA (pin 36);  3V3 (pin 38) and SCL (pin 35).