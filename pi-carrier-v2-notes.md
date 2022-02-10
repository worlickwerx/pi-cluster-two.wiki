## pi-carrier v2 bring-up ##

Steps needed to bring up a pi-carrier v2 board.

### First boot

Set boot1 jumper (J3) to `flash` and using StlinkV2, load service processor firmware.

Set power control jumper (J2) to `on`.

Burn a copy of raspbian into an sdcard, mount the boot partition, and add an empty file named `ssh`.

Install the card, plug in network, and power up.  The pi should power on (front panel red LED on).
It will DHCP a network address.  It should be possible to ssh to `raspberrypi` and login as user `pi`, password `raspberry`.

### Raspi-config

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

Advanced
* Expand filesystem

### Disable wireless

Append to `/boot/config.txt` (and reboot):

```
[all]
dtoverlay=disable-wifi
dtoverlay=disable-bt
```

### Configure CAN network

Append to `/boot/config.txt` (and reboot):
```
# Enable pi-carrier CAN interface on SPI1.0
dtparam=spi=on
dtoverlay=spi1-1cs
dtoverlay=mcp2515,spi1-0,oscillator=16000000,speed=1000000,interrupt=12
```
Create `/etc/systemd/network/80-can-network`:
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

### Verify I2C communication with service processor
```
$ bramble slot
0
$ bramble firmware-version
1
$ bramble led Z
$
```

### Engineering Change Order 1: Pi CAN oscillator replacement  ###

Problem: the Pi CAN interface cannot run at designed 1MB/s due to wrong clock frequency.

Solution: Replace X1 Abracon ASE-8.000MHz-LC oscillator with Abracon ASE-16.000MHz-LC

Alt Solution: since solder rework of this package is difficult due to pads completely under the part, an alternative is to remove X1 and install 16 MHz through-hole XTAL on the proto area with bodge wires to MCP2515 XTAL inputs.  Add 22pF caps close to MCP2515 from XTAL inputs to ground.
![xtal hack](https://lh3.googleusercontent.com/MnryO5w9qY4oYV5TgLua46mNKmHwlLSL4vmbBBa5Ggf7BGNGy2bZ3Y3Ud6LRWieC8mAVqEKaJS8ylt5r203XoL-2guzzSYL4qNvibYqsraxtcqYWyIGlEl4pFaboG-CMza9DauMwG2R6LI8lwwfbFD851-ie-zvB4_7B5AfgcqRDTSxgbDo5BGGQg_MkSwpVLiwWB3_3EXZMc26h11OLHStHcDxJhjg_7se8iFzKEhDqASqhvy_frjWcBPUtwRARV6InCixrdSxbnCqk9ia7hnGFuRk_V3VX_9Hw5rHdBrqhsEnT7696rbU7YsOhlU-cN7oJeyfcEqi_IGG8vacyhXwPDHFRdhaQ-XDrqsX_8RoivxfdNZLnNTDZyNdA7hnJONbMYOtW_nLuBVGzVRwB_iUSu21KleCKJxlYNUAW5XtjisOKFp0vaSnoDZUVOxED9OywBMDiFEhkgV668LQSD7LsY9dm4es3JVEEFoVL6EFUunXot0khL7K0iskX1BRCdRzm_Fu88CIt8kR4_TwmhEO_g-r4jZOAhprPk_5d8-7Pg0wqrwtlgHNylIgpUTjaRyqv8YA1fTWyAj9ZM1L3wrtyxPgEhen0R643EjbEO5SapTYa2uFzqP35wAgk7Mp3p3Iph4Uvr5fSijyn2ZRtOXghUuTmIfbg48CHfORoOfyN2KY_sEdFS0Js2HX8iSBOcFuCwlcKOUrA1qcdb0kIMBbv=w704-h839-no?authuser=0)