It is possible to create a virtual hard drive using a file and loopback devices. Advantages to this method are: it is possible to boot QEMU from the virtual hard drive file, but at the same time it is possible to mount the file on the host operating system in order to transfer files.

During this process we will be using the advantage that on UNIX, given that everything is a file, most commands dealing with file system operations, such as fdisk or mkfs, work on files as well. Thanks to that, we are able to create raw disk images and mount them using loopback devices and mountpoints.

# Creating and formatting the virtual hard drive

**Step 1**. Create a raw hard drive file. I'm using 128 MiB. You can use any size you want.

    $ dd if=/dev/zero of=native.img bs=1048576 count=128

**Step 2**. Create a partition table using fdisk. Let me make this clear. You will be creating a partition table on the virtual drive file. This should NOT damage any real hard drive. Don't use `sudo` now, though.

    $ fdisk native.img

Create a single partition, place the first sector at position 2048, leaving the first 2048 sectors (1 MB) for GRUB.

    Command (m for help): n
    Partition type
       p   primary (0 primary, 0 extended, 4 free)
       e   extended (container for logical partitions)
    Select (default p): 
    
    Using default response p.
    Partition number (1-4, default 1): 
    First sector (2048-262143, default 2048): 
    Last sector, +sectors or +size{K,M,G,T,P} (2048-262143, default 262143): 

Set the partition type to 0xB (W95 FAT32).

    Command (m for help): t
    Selected partition 1
    Partition type (type L to list all types): B
    Changed type of partition 'Linux' to 'W95 FAT32'.

Make it bootable.

    Command (m for help): a
    Selected partition 1
    The bootable flag on partition 1 is enabled now.

Save changes.

    Command (m for help): w
    The partition table has been altered.
    Syncing disks.

**Step 3**. Now, we need to format our partition. Just like on physical hard drives you have /dev/sda for the raw disk and /dev/sda1 for a partition, we need to mount two loopback devices for this.

* We are going to create a loopback device `/dev/loop0` pointing to our virtual hard drive.
* Then, we are going to create a second loopback device `/dev/loop1` pointing to our first partition. As you just did on step 2, the first primary partition starts on sector 2048. This second loopback device will be offseted to skip that empty space; effectively starting on the actual partition.

This is similar to /dev/sda and /dev/sda1. /dev/sda points to the beginning of your hard drive, including the MBR/GPT bootloader such as GRUB. /dev/sda1 points to the beginning of the first partition, whichever file system it is ussing, but skipping the GRUB bootloader and the partition table.

    $ sudo losetup /dev/loop0 native.img
    $ sudo losetup /dev/loop1 native.img -o 1048576

Notice the offset on /dev/loop1. You can test your current loopback devices using `losetup`.

    $ losetup
    NAME       SIZELIMIT  OFFSET AUTOCLEAR RO BACK-FILE                DIO
    /dev/loop1         0 1048576         0  0 /home/danirod/native.img   0
    /dev/loop0         0       0         0  0 /home/danirod/native.img   0

**Step 4**: Format /dev/loop1 (your partition) as a FAT32 device.

    $ sudo mkfs.fat -F32 -f 2 -n NATIVE /dev/loop1
    mkfs.fat 4.1 (2017-01-24)

# Install GRUB

**Step 5**: Mount the partition. I'm using /mnt. You can use any other location if you want.

    $ sudo mount -o loop,rw /dev/loop1 /mnt

**Step 6**: Run grub-install. Remember to use /dev/loop0 as the disk where you want to install the bootloader; and to use /mnt (or wherever you mounted /dev/loop1) as the **root-directory** where to copy module files and where to create the `/boot` folder.

    $ sudo grub-install --root-directory=/mnt /dev/loop0
    Installing for i386-pc platform.
    Installation finished. No error reported.

**Step 7**: Unmount /mnt.

    $ sudo umount /mnt

**Step 8**: Detach your loopback devices.

    $ sudo losetup -d /dev/loop{0,1}

# Mounting your partition

You don't need to attach complex loopback devices after installing GRUB2. Here are some ways to mount your virtual partition.

## Using mount

You can mount files as loopback devices right from mount. Do not try to mount the whole disk; that will just not work because the whole disk file starts with the bootloader and `mount` cannot understand that. Instead, you can use the `offset` mount parameter to skip the bootloader and mount the first partition.

    $ sudo mkdir /mnt/nativeos
    $ sudo mount -o loop,rw,offset=1048576 native.img /mnt/nativeos

And that's it. You can now manage your partition through /mnt/nativeos, although you will probably need to be root.

# Booting your partition from QEMU

Use `-hda`:

    $ qemu-system-i386 -hda native.img