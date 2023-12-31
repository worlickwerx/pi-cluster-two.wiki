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

## Soft OS Shutdown Config

Append to `/boot/config.txt`

```
dtoverlay=gpio-shutdown,gpio_pin=27,active_low=1,gpio_pull=up
gpio=26=op,dh
```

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
# v2 board
#dtoverlay=spi1-1cs
#dtoverlay=mcp2515,spi1-0,oscillator=16000000,speed=1000000,interrupt=12
# v3 board
dtoverlay=spi1-1cs
dtoverlay=mcp251xfd,spi1-0,interrupt=12,oscillator=40000000,speed=1000000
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

Add to `/boot/config.txt` and reboot:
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