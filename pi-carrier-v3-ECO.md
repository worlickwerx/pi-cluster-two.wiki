## ECO 1: Supply voltage range exceeded on STM32 VBATT

Problem: STM32 VBATT operating range is 1V8 - 3V6 but it is connected to BUS5V_SB

Solution:
* Cut trace between D1 pin 2 and BUS5V_SB (J1 A11)
* Solder a jumper between D1 pin 2 and R5 +3V3

## ECO 2: Improve pi power delivery

Problem: with wifi or USB devices plugged in, 5V_PI dips below 4.75 V causing under-voltage warnings from Linux.

Solution:  Bypass the PTC
* Cut the heavy 5V trace on the front of the board next to J4 pins 2,4
* Solder a jumper from pi J4 pins 2,4 to BUSS5V_2 (J1 pins A32, B32, C32)

## ECO 3: Add back panel power button

Problem: pi cannot be turned on without CAN controller

Solution: repurpose TROUT backplane connector in slot 0 for power button

Connect STM32 PA3 (pin 13) to J1 A25 (TROUT_RX+); connect J1 A31 (GND) to J1 A26 (TROUT_RX-).