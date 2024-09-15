# LVM iSCSI root notes

## Goal

Give each diskless node a read-write iSCSI block device served from a private snapshot of a shared root LVM volume.

## LVM setup

Set up volume group consisting of extra disk on management node

    # sudo apt install lvm2
    # fdisk /dev/sda   # create primary partition with type linux LVM (8e)
    # pvcreate /dev/sda1
    # vgcreate picl /dev/sda1

Create any local file systems, e.g.

    # lvcreate -L 50G -n home picl
    # mkfs.ext4 /dev/mapper/picl-home
    # vi fstab # add home fs (use /dev/mapper/picl-home path)

## Create base OS image

    # lvcreate -L 16G -n bookworm picl
    # mkfs.ext4 /dev/mapper/picl-bookworm
    # mkdir /osimage
    # vi /etc/fstab  # add entry to mount /dev/mapper/picl-bookworm on /osimage
    # mount /osimage

    # fdisk -l 2024-07-04-raspios-bookworm-arm64-lite.img  # get start block of root and boot
    # mount -o loop,offset=$((512*root_start)) 2024-07-04-raspios-bookworm-arm64-lite.img /mnt/src
    # mount -o loop,offset=$((512*firmware_start)) 2024-07-04-raspios-bookworm-arm64-lite.img /mnt/src/boot/firmware

    # rsync -av /mnt/src/ /osimage/
    # umount /mnt/src/boot/firmware
    # umount /mnt/src

## Update base OS image