# Partition and format
```
echo 0 > /sys/block/mmcblk1boot0/force_ro
echo 0 > /sys/block/mmcblk1boot1/force_ro
dd if=/dev/zero of=/dev/mmcblk1boot0 bs=512
dd if=/dev/zero of=/dev/mmcblk1boot1 bs=512
umount /dev/mmcblk1p1
umount /dev/mmcblk1p2
fdisk /dev/mmcblk1
Type:
1. p - print the partition table
2. o - create a new empty DOS partition table
3. p - print the partition table
4. n - add a new partition
5. p - primary
6. 1 - default
7. 2048 - default
8. 145407 - sectors
9. t - change a partition type
10. c - W95 FAT32 (LBA)
11. p - print the partition table
12. a - toggle a bootable flag
13. p - print the partition table
14. n - add a new partition
15. Press 4 times Enter and take the default values
16. p - print the partition table
17. w - write table to disk and exit
umount /dev/mmcblk1p1
umount /dev/mmcblk1p2
mkfs.vfat /dev/mmcblk1p1
mkfs.ext4 /dev/mmcblk1p2
Press 'y' if it ask you to proceed anyway.
sync
sync
sync
shutdown now
```

# Format MMC from u-boot
```
Select the partition:

Apalis TK1 # mmc dev 0 0
switch to partitions #0, OK
mmc0(part 0) is current device

Find out how many blocks that one actualy has by trying to read a block from an exceptionaly big address:

Apalis TK1 # mmc read ${loadaddr} 0x7fffffff 1

MMC read: dev # 0, block # 2147483647, count 1 ... MMC: block number 0x80000000 exceeds max(0xe90000)
0 blocks read: ERROR

Erase all blocks thereof:

Apalis TK1 # mmc read ${loadaddr} 0x7fffffff 1

MMC read: dev # 0, block # 2147483647, count 1 ... MMC: block number 0x80000000 exceeds max(0xe90000)
0 blocks read: ERROR
Apalis TK1 # mmc erase 0 0xe90000

MMC erase: dev # 0, block # 0, count 15269888 ... 15269888 blocks erased: OK
```

# Installation u-boot, linux and filesystem
**Note**: transfer the following files in advance:
- MLO
- u-boot.img
- rootfs.tar

```
umount /dev/mmcblk1p1
mkfs.vfat /dev/mmcblk1p1
mkdir boot
mount -t vfat /dev/mmcblk1p1 boot/
cp MLO boot/MLO
cp u-boot.img boot/u-boot.img

umount /dev/mmcblk1p2
mkfs.ext4 /dev/mmcblk1p2
Press 'y' if it ask you to proceed anyway.
mkdir rootfs
mount -t ext4 /dev/mmcblk1p2 rootfs/
tar xvf rootfs.tar -C rootfs/

sync
sync
sync
shutdown now
```

Change position of rotary switches in order to boot from eMMC:
![image](https://github.com/sc3automation/SC3SWBUILDROOT/assets/43801547/8d3d9ec3-3a32-45b2-a394-fe35b792846b)

Once Linux boots from the eMMC chip, the default login is "root" and password is "admin"