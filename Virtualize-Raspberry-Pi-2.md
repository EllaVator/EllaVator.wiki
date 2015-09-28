Please refer to this nice tutorial:

http://www.linux-mitterteich.de/fileadmin/datafile/papers/2013/qemu_raspiemu_lug_18_sep_2013.pdf

Use the latest Raspbian image instead, which can be downloaded from:

https://www.raspberrypi.org/downloads/

And download `kernel-qemu` from:

http://web.archive.org/web/20150214035104/http://www.xecdesign.com/downloads/linux-qemu/kernel-qemu

### Note
1. The second line of `/etc/udev/rules.d/90-qemu.rules` is indeed `KERNEL=="sda?", SYMLINK+="mmcblk0p%n",`, there is a typo in the picture.
2. Although the new RPi 2 model has an ARMv7 processor, Raspbian is still compiled into ARMv6 (for compatibility with old models), so emulating with `-cpu arm1176` is reasonable.
