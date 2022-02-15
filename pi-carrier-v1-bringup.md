### ECO 1

Problem: SWO from service processor is routed to J1 pin A15 trace, but A15 is OR_INA in later designs.

Solution: cut trace A15 to avoid future conflicts

## ECO 2

Problem: under compute load or with USB devices plugged in, 5V_PI dips below 4.75 V causing under-voltage warnings from Linux, CPU throttling, and potentially sdcard corruption.

Solution: Replace R6 current shunt with 0R jumper, effectively disabling current measurement.

## ECO 3

Problem: U4 has wrong footprint

Solution: hand solder jumpers from chip to pads

## ECO 4

Problem: Matrix driver logic powers on to a random state.

Solution: