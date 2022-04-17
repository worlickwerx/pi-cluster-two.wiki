## Before installing pi

- [ ] STM32 can be flashed using STLinkV2 on 3-wire SWD header
- [ ] all elements of U01 5x7 matrix flash on firmware startup
- [ ] D2 stacked LEDs flash on firmware startup
- [ ] D3 LED flashes at about T=1s
- [ ] 5V present on J4 pin 2 (Pi 40 pin header)

## After installing pi

- [ ] pi power led (red) is on
- [ ] with remote/on header fitted in remote position, pi activity led (green) is off (GLOBAL_EN = 0V)
- [ ] with remote/on header fitted in on position, pi activity led (green) is blinking (GLOBAL_EN pulled to 5V by pi)

## With board in backplane

- [ ] 5x7 matrix displays slot address on firmware startup
- [ ] `bramble canping 1N` (where N is slot number) is successful, and green CAN activity light blinks
- [ ] `bramble powerman-helper` then `on N` turns on pi power; `off N` turns off pi power

## With OS on pi

- [ ] `bramble version` displays firmware version (uses i2c)
- [ ] STM32 can be flashed from pi using openocd
- [ ] `bramble canping 1N` works for another slot (uses local pi can interface)