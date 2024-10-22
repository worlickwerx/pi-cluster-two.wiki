# LVM iSCSI root notes

These are early notes that don't involve any scripts developed to streamline the process for a cluster.
They apply to raspbian 12 (bookworm).

## Goal

Give each diskless node a read-write iSCSI block device served from a private snapshot of a shared root LVM volume.

## LVM setup

Set up volume group consisting of extra disk on management node

    # sudo apt install lvm2
    # fdisk /dev/sda   # create primary partition with type linux LVM (8e)
    # pvcreate /dev/sda1
    # vgcreate picljar /dev/sda1

Create any local file systems, e.g.

    # lvcreate -L 50G -n home picljar
    # mkfs.ext4 /dev/mapper/picljar-home
    # vi fstab # add home fs (use /dev/mapper/picljar-home path)

## Create base OS image

    # lvcreate -L 16G -n bookworm picljar
    # mkfs.ext4 -L root /dev/mapper/picljar-bookworm
    # mkdir /osimage
    # vi /etc/fstab  # add entry to mount /dev/mapper/picljar-bookworm on /osimage
    # mount /osimage

    # fdisk -l 2024-07-04-raspios-bookworm-arm64-lite.img  # get start block of root and boot
    # mount -o loop,offset=$((512*$root_start)) 2024-07-04-raspios-bookworm-arm64-lite.img /mnt
    # mount -o loop,offset=$((512*$firmware_start)) 2024-07-04-raspios-bookworm-arm64-lite.img /mnt/boot/firmware

    # rsync -av /mnt/ /osimage/
    # umount /mnt/boot/firmware
    # umount /mnt

## Update base OS image

Chroot into `/osimage`.  Or use a script that mounts the special file systems in a private namespace to avoid needing to unmount when done, like [this one](https://gist.github.com/lpenz/a80eca8420bbe689e42e45767fe0fa63)

    # mount -t proc /proc /osimage/proc
    # mount --rbind /sys /osimage/sys
    # mount --rbind /dev /osimage/dev
    # chroot /osimage

Remove the static hostname so the DHCP one is used

    (chroot)# rm /etc/hostname

Remove replace the root and firmare mounts in `/etc/fstab` with:

    LABEL=root / ext4 defaults 0 1

Generate ssh host keys and remove some rpi packages that are a nuisance in this environment.
Specifically, userconf-pi nags us to create a user account, and raspberrypi-sys-mods regenerates
ssh host keys on first boot (which means every image build for us).

    (chroot)# dpkg-reconfigure openssh-server
    (chroot)# dpkg -r pi-bluetooth userconf-pi raspberrypi-sys-mods

Update the OS

    (chroot)# apt update
    (chroot)# apt dist-upgrade

Localize, enable serial console, etc (see other wiki page)

    (chroot)# raspi-config

Add packages

    (chroot)# apt install open-iscsi

Perform any other customization such as adding users, ideally an automated process.
To enable ansible to work in the image, call `unshare -u` before the chroot and then set the hostname to the name of one of the compute nodes and bind mount the ansible repo into the image.

## Set up TFTP

Dnsmasq can do it with e.g.

    enable-tftp
    tftp-root=/osimage/boot/firmware
    pxe-service=0,"Raspberry Pi Boot"

Create per-client sub-directories in firmware with symlinks (for pi 4 in this example).
The base image's `/osimage/boot/firmware` will be used for tftpboot so we do this per-client stuff there
and assume any updates to the kernel, initrd, or firmware will be done in the base image, not in the client snapshot.

Although the per-client sub-directory is not required to bootstrap, it is required if `config.txt` or `cmdline.txt` are
different on some clients.  For iSCSI boot, the root path on the kernel command line will be different for each client.

    (chroot)# cd /osimage/boot/firmware
    (chroot)# mkdir 34b47fcf
    (chroot)# for i in bcm2711-rpi-4-b.dtb start4.elf fixup4.dat kernel8.img initramfs8 overlays; do
        ln -s ../$i 34b47fcf/$i; done
    (chroot)# cp cmdline.txt config.txt 34b47fcf/

Note that the symlinks for kernel and initramfs point to files in `/boot/firmware` which are in turn copies of files in `/boot`.
When a new kernel is installed or initramfs is rebuilt, the copies in `/boot/firmware` are updated from originals in `/boot`

## Create client snapshots

Running out of space in the snapshot is not handled well so configure LVM to automatically extend snapshots when they reach 70 percent of the configured size.  Edit /etc/lvm/lvm.conf and uncomment

    activation {
        snapshot_autoextend_threshold = 70
    }

Space is utilized in the snapshot as either `/osimage` or the read-write snapshot are changed.

    # lvcreate -L 1G -n picl1 --snapshot /dev/mapper/picljar-bookworm

## Create iSCSI targets
   
    # apt install tgt

Create `/etc/tgt/conf.d/root.conf`

    <target iqn.2022-01.com.worlickwerx:picl1>
        backing-store /dev/mapper/picljar-picl1
        initiator-name iqn.2022-01.com.worlickwerx:picl1
    </target>

Enable/start tgt service

    # systemctl enable tgt
    # systemctl start tgt

Confirm that target exists

    # tgtadm --mode target --op show

## Pre-boot client setup

Edit client's `cmdline.txt` to look like this (line breaks added for clarity - remove them)

    console=serial0,115200 ip=dhcp rootfstype=ext4 elevator=deadline root=LABEL=root
        iscsi_initiator=qn.2022-01.com.worlickwerx:picl1
        iscsi_target_name=iqn.2022-01.com.worlickwerx:picl1
        iscsi_target_ip=192.168.88.252
        rw rootwait

## Boot the nodes

Turn the nodes on and they should boot.

Do a little dance.

Each node has a private, persistent root file system and can be managed as though it had an sdcard.

## Updates

Updates can be performed directly on compute nodes and they will persist; however, a process that involves updating the base image ensures that compute nodes remain synchronized.  In addition, updates to the firmware directory (e.g. kernel and initrd) must be performed in the base image.  To update the image, perform the following steps:

Stop all the nodes, then stop the tgt service and remove existing snapshots

    systemctl stop tgt  # this may need to time out
    lvremove -f picljar/picl1

Modify `/osimage`.  For example

    # chroot/mount magic from above
    (chroot)# apt update
    (chroot)# apt dist-upgrade

Recreate snapshots and restart tgt

    umount /osimage
    lvcreate -L 1G -n picl1 --snapshot /dev/mapper/picljar-picl1
    mount /osimage
    systemctl start tgt

And nodes can be restarted.

## Caveats

### Slow USB storage probing

Sometimes the management node would fail to boot because LVM startup did not wait long enough for `/dev/sda1` to appear.
This was mitigated with a workaround.  We add a systemd unit that causes the volume group to be activated after the device appears.  The unit is installed to run as part of the `sysinit.target`. so that other things started later that require LVM based storage mounted (like dnsmasq requiring `/tftpboot -> /osimage`) do not fail.
```ini
[Unit]
Description=Start picljar volume group after sda1 is hotplugged
After=dev-sda1.device

[Service]
Type=oneshot
ExecStart=vgchange -ay picljar

[Install]
WantedBy=sysinit.target
```

### eeprom updates

EEPROM updates are scheduled by placing an update file in `/boot/firmware` which would be ignored in the TFTP boot scheme.