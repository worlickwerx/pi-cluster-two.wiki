NOTE: J4 is wired backwards on v2 and is unusable for Pi Hat boards

## ECO 1: increase CAN oscillator frequency  ###

Problem: the Pi CAN interface cannot run at designed 1MB/s due to wrong clock frequency.

Solution: Replace X1 Abracon ASE-8.000MHz-LC oscillator with Abracon ASE-16.000MHz-LC

Alt Solution: since solder rework of this package is difficult due to pads completely under the part, an alternative is to remove X1 and install 16 MHz through-hole XTAL on the proto area with bodge wires to MCP2515 XTAL inputs.  Add 22pF caps close to MCP2515 from XTAL inputs to ground.

## ECO 2: Improve pi power delivery/control

Problem: under compute load or with USB devices plugged in, 5V_PI dips below 4.75 V causing under-voltage warnings from Linux, CPU throttling, and potentially sdcard corruption. In addition, firmware has switched to using pi J2 to control power instead of switching PI_5V externally.

Solution: do the following
- Remove R6 current shunt
- Solder a jumper from pi J4 pins 2,4 to BUSS5V_2 (J1 pins A32, B32, C32)
- Solder a jumper from pi J2 GLOBAL_EN to U6 pin 27 (PB14)
- Solder a jumper from pi J2 RUN_PG to U6 pin 29 (PA8)

## ECO 3: remove I2C pull-ups to pi 3V3

Problem: R12 and R13 pull the Pi I2C SDA, SCL lines to PI_3V3, but the Pi already has on-board pullups.

Solution: Remove R12, R13.

## ECO 4: Add on board programmability

Problem: STM32 cannot be programmed by the pi.

Solution: Connect SWD to pi GPIO and program using openocd:
- Solder a jumper from J9 pin 3 (SWDIO) to J5 pin 36 (GPIO 16)
- Solder a jumper from J9 pin 2 (SWCLK) to J5 pin 33 (GPIO 13)

## ECO 5: Remove power LED

Problem: power LED D1 is too bright and serves little purpose next to pi LEDs

Solution: remove D1

## ECO 6: add I2C pull-ups to STM32 3V3

Problem: First access to I2C from pi sometimes fails

Solution: I2C bus floats until pi pull-ups are energized. Add 4.7K resistors from 3V3 pad in breadboard area and SDA (J4 pin 3) and SCL (pin 5).

## ECO 7: relocate GA0, GA1

Problem: GA0, GA1 use 32KHZ OSC pins as GPIO inputs so real time clock cannot work on battery.

Solution: cut traces from bus GA0 to PC15, GA1 to PC14; solder jumper from GA0 to PA0, GA1 to PA1.

## ECO 8: add back panel power button

Problem: pi cannot be turned on without CAN controller

Solution: repurpose TROUT backplane connector in slot 0 for power button

Connect STM32 PA3 (pin 13) to J1 A2; connect J1 A32 to J1 A26.

## ECO 9: repurpose PA6

Problem: later firmware relies on PA6 pull low to indicate P5 power mode, but original boards used it for power toggle and it is pulled low by R2.

Solution: remove R2.