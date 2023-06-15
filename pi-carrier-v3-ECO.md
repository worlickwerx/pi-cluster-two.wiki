ECO 1: Improve pi power delivery

Problem: with wifi or USB devices plugged in, 5V_PI dips below 4.75 V causing under-voltage warnings from Linux.

Solution:  Bypass the PTC
* Cut the heavy 5V trace on the front of the board next to J4 pins 2,4
* Solder a jumper from pi J4 pins 2,4 to J1 A32, B32, C32

ECO 2: Wrong RTC supply voltage