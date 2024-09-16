# LVM iSCSI root notes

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
    # mkfs.ext4 /dev/mapper/picljar-bookworm
    # mkdir /osimage
    # vi /etc/fstab  # add entry to mount /dev/mapper/picljar-bookworm on /osimage
    # mount /osimage

    # fdisk -l 2024-07-04-raspios-bookworm-arm64-lite.img  # get start block of root and boot
    # mount -o loop,offset=$((512*root_start)) 2024-07-04-raspios-bookworm-arm64-lite.img /mnt
    # mount -o loop,offset=$((512*firmware_start)) 2024-07-04-raspios-bookworm-arm64-lite.img /mnt/boot/firmware

    # rsync -av /mnt/ /osimage/
    # umount /mnt/boot/firmware
    # umount /mnt

## Update base OS image

Chroot into `/osimage`.  Or use a script that mounts the special file systems in a private namespace to avoid needing to unmount when done, like [this one](https://gist.github.com/lpenz/a80eca8420bbe689e42e45767fe0fa63)

    # mount -t proc /proc /osimage/proc
    # mount --rbind /sys /osimage/sys
    # mount --rbind /dev /osimage/dev
    # chroot /osimage

Remove the root and `/boot/firmware` entries from fstab:

    (chroot)# vi /etc/fstab

Remove the static hostname so the DHCP one is used

    (chroot)# rm /etc/hostname

Update the OS

    (chroot)# apt update
    (chroot)# apt dist-upgrade

Localize, enable serial console, etc (see other wiki page)

    (chroot)# raspi-config

Add packages

    (chroot)# apt install open-iscsi

## Set up TFTP

Dnsmasq can do it with e.g.

    enable-tftp
    tftp-root=/osimage/boot/firmware
    pxe-service=0,"Raspberry Pi Boot"

Create per-client subdirectories in firmware with symlinks (for pi 4 in this example).
The base image's `/osimage/boot/firmware` will be used for tftpboot so we do this per-client stuff there
and assume any updates to the kernel, initrd, or firmware will be done in the base image, not in the client snapshot.

Although the per-client subdirectory is not required to bootstrap, it is required if `config.txt` or `cmdline.txt` are
different on some clients.  For iSCSI boot, the root path on the kernel command line will be different for each client.

    (chroot)# cd /osimage/boot/firmware
    (chroot)# mkdir 34b47fcf
    (chroot)# for i in bcm2711-rpi-4-b.dtb start4.elf fixup4.dat kernel8.img initramfs8 overlays; do
        ln -s ../$i 34b47fcf/$i; done
    (chroot)# cp cmdline.txt config.txt 34b47fcf/

Note that the symlinks for kernel and initramfs point to files in `/boot/firmware` which are in turn copies of files in `/boot`.
When a new kernel is installed or initramfs is rebuilt, the copies in `/boot/firmware` are updated from originals in `/boot`

## Create client snapshots

set
Running out of space in the snapshot is not handled well so configure LVM to automatically extend snapshots when they reach 70 percent of the configured size.  Edit /etc/lvm/lvm.conf and uncomment

    snapshot_autoextend_threshold = 70

Space is utilized in the snapshot as either `/osimage` or the read-write snapshot are changed.

    # lvcreate -L 1G -n root1 --snapshot /dev/picljar/bookworm
    # e2label /dev/mapper/picljar-root1 root1

## Create iSCSI targets
   
    # apt install tgt

Create `/etc/tgt/conf.d/root.conf`

    <target iqn.2022-01.com.worlickwerx:root1>
        backing-store /dev/mapper/picljar-root1
        initiator-name iqn.2022-01.com.worlickwerx:root1
    </target>

Enable/start tgt service

    # systemctl enable tgt
    # systemctl start tgt

Confirm that target exists

    # tgtadm --mode target --op show

## Pre-boot client setup

Edit client's `cmdline.txt` to look like this (line breaks added for clarity - remove them)

    console=serial0,115200 ip=dhcp rootfstype=ext4 elevator=deadline root=LABEL=root1 
        iscsi_initiator=qn.2022-01.com.worlickwerx:root1
        iscsi_target_name=iqn.2022-01.com.worlickwerx:root1
        iscsi_target_ip=192.168.88.252
        rw rootwait

## Post-boot client setup

After booting the client perform the following steps and reboot:

Add root to /etc/fstab:

    LABEL=root1     /               ext4    defaults          0       1

Drop the static hostname so the DHCP one is used on the next rebooot

    # hostnamectl hostname --static ""