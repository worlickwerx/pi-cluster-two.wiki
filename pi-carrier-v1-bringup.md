Follow v2 bringup steps less Linux CAN/SPI configuration since the v1 board does not have a Linux CAN adapter.

The v1 hardware changes are as follows:

## ECO 1

Problem: SWO from service processor is routed to J1 pin A15 trace, but A15 is OR_INA in later bus layouts.

Solution: cut trace A15 to avoid future conflicts

## ECO 2

Problem: under compute load or with USB devices plugged in, 5V_PI dips below 4.75 V causing under-voltage warnings from Linux, CPU throttling, and potentially sdcard corruption.

Solution: Replace R6 current shunt with 0R jumper, effectively disabling current measurement.

## ECO 3

Problem: R12 and R13 pull the Pi I2C SDA, SCL lines to PI_3V3, but the Pi already has on-board pullups.

Solution: Remove R12, R13.
