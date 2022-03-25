Steps needed to bring up a pi-carrier v2 board.

## First boot

Set boot1 jumper (J3) to `flash` and using StlinkV2, load service processor firmware.

Set power control jumper (J2) to `on`.

Burn a copy of raspbian 64-bit into an sdcard, mount the boot partition, and add an empty file named `ssh`.

Install the card, plug in network, and power up.  The pi should power on (front panel red LED on).
It will DHCP a network address.  It should be possible to ssh to `raspberrypi` and login as user `pi`, password `raspberry`.

## Raspi-config

Set the following options via `raspi-config` and reboot:

System Options
* Set password for `pi` account
* Set hostname (may want to append the slot number)
* Set boot mode to `Text console`

Interface options 
* Enable SSH
* Enable SPI
* Enable I2C
* Serial Port - YES

Localization
* Set Locale and Timezone

Advanced Options
* Set Bootloader version to latest

## Bootloader Config

Set bootloader parameters so that shutdown -h turns off PMIC
```
$ sudo rpi-eeprom-config --edit
```
Set WAKE_ON_GPIO=0 and POWER_OFF_ON_HALT=1.  Save and exit.

## Disable wireless

Append to `/boot/config.txt` (and reboot):

```
[all]
dtoverlay=disable-wifi
dtoverlay=disable-bt
```
## Configure CAN network

Append to `/boot/config.txt` (and reboot):
```
# Enable pi-carrier CAN interface on SPI1.0
dtparam=spi=on
dtoverlay=spi1-1cs
dtoverlay=mcp2515,spi1-0,oscillator=16000000,speed=1000000,interrupt=12
```
Create `/etc/systemd/network/80-can.network`:
```
[Match]
Name=can0

[CAN]
BitRate=1M
RestartSec=100ms
```

Enable the `systemd-networkd` unit
```
# sudo systemctl start systemd-networkd
# sudo systemctl enable systemd-networkd
```

Verify CAN network with
```
$ ifconfig can0
can0: flags=193<UP,RUNNING,NOARP>  mtu 16
        unspec 00-00-00-00-00-00-00-00-00-00-00-00-00-00-00-00  txqueuelen 10  (UNSPEC)
        RX packets 3  bytes 21 (21.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 6  bytes 42 (42.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
$ bramble canping 10  # If slot 0, ping my service processor
7 bytes from 10: seq=0 time=1.8 ms
7 bytes from 10: seq=1 time=1.7 ms
```

## Configure real time clock and nvram access

Add to `/etc/config.txt` and reboot:
```
dtoverlay=i2c-rtc,ds1307
```
Verify nvram access:
```
$ bramble slot
0
$ bramble version
bramble: 0.1.0-227-g0a6170a
firmware: 0.1.0-227-g0a6170a
$ bramble led Z
$
```
Configure real time clock
```
$ sudo apt remove -y fake-hwclock
$ sudo update-rc.d -f fake-hwclock remove
$ sudo systemctl disable fake-hwclock 
```
TODO: add instructions to edit `/lib/udev/hwclock-set`

Enable load/temperature graph
```
$ sudo systemctl start bramble
$ sudo systemctl enable bramble
```

## ECO 1: Pi CAN oscillator replacement  ###

Problem: the Pi CAN interface cannot run at designed 1MB/s due to wrong clock frequency.

Solution: Replace X1 Abracon ASE-8.000MHz-LC oscillator with Abracon ASE-16.000MHz-LC

Alt Solution: since solder rework of this package is difficult due to pads completely under the part, an alternative is to remove X1 and install 16 MHz through-hole XTAL on the proto area with bodge wires to MCP2515 XTAL inputs.  Add 22pF caps close to MCP2515 from XTAL inputs to ground.

## ECO 2: Direct wire pi to +5V and control power with J2

Problem: under compute load or with USB devices plugged in, 5V_PI dips below 4.75 V causing under-voltage warnings from Linux, CPU throttling, and potentially sdcard corruption. In addition, firmware v2 and beyond uses pi J2 to control power instead of switching PI_5V externally.

Solution: do the following
- Remove R8 current shunt
- Solder a jumper from R8 PI_5V pad to +5V
- Solder a jumper from pi J2 GLOBAL_EN to U6 pin 27 (PB14)
- Solder a jumper from pi J2 RUN_PG to U6 pin 29 (PA8)

## ECO 3: Remove R12, R13

Problem: R12 and R13 pull the Pi I2C SDA, SCL lines to PI_3V3, but the Pi already has on-board pullups.

Solution: Remove R12, R13.

## ECO 4: Add on board programmability

Problem: STM32 cannot be programmed by the pi.

Solution: Connect SWD to pi GPIO and program using openocd:
- Solder a jumper from J9 pin 3 (SWDIO) to J5 pin 22 (GPIO 25)
- Solder a jumper from J9 pin 2 (SWCLK) to J5 pin 23 (GPIO 11)

## ECO 5: Remove annoying and useless LED

Problem: power LED D1 is too bright and serves little purpose next to pi LEDs

Solution: remove D1

## ECO 6: Fix error on first access to I2C

Problem: First access to I2C from pi sometimes fails

Solution: I2C bus floats until pi pull-ups are energized. Add 4.7K resistors from 3V3 pad in breadboard area and SDA (J4 pin 3) and SCL (pin 5).