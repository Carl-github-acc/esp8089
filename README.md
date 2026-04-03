esp8089
======

**ESP8089 Linux driver**

v1.9 imported from the Rockchip Linux kernel github repo

Modified to build as a standalone module for SDIO devices.

**Note for kernel 7.0+:** This driver has been patched to compile against
kernel 7.0.0.  The following changes were required and are already applied:
- mac80211 API signature updates (`config`, `stop`, `set_rts_threshold`, …)
- Channel context emulation stubs (required since kernel 6.9)
- `del_timer_sync` → `timer_delete_sync`
- `ccflags-y` for modern Kbuild

## Building:

### Standalone build (out-of-tree module):

```bash
# KBUILD must point to a configured kernel source/build tree
# ARCH and CROSS_COMPILE are needed for cross-compilation (e.g. arm64)
make clean
KBUILD=/path/to/kernel/source ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- make
sudo KBUILD=/path/to/kernel/source ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- make install
```

For a native build on the target device:
```bash
KBUILD=/lib/modules/$(uname -r)/build make
sudo make install
```

### As part of the kernel source tree:

Copy this directory to `drivers/net/wireless/esp8089/` in the kernel tree
and add `obj-$(CONFIG_ESP8089) += esp8089/` to the parent Makefile.

## Installing on a target root filesystem (e.g. SD card / eMMC):

```bash
sudo KBUILD=/path/to/kernel/source ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- \
    make install DESTDIR=/mnt/target_rootfs
sudo depmod -a -b /mnt/target_rootfs $(uname -r)
```

## Using:

modprobe should autoload the module as the ESP8089 should be detected by
the SDIO driver and loaded as a dependency.

The ESP8089 requires that the CH_PD signal be reset before the driver
can load properly, so a GPIO is used by the driver to assert this signal
for 200ms.  The GPIO defaults to 0 (ID_SD on the Raspberry Pi) but this
can be changed to any GPIO mapped by the kernel GPIO driver through the
esp_reset_gpio module parameter.  This can be accomplished by creating a
new modprobe.d config file.  For example, to use GPIO 5 instead, create
as root /etc/modprobe.d/esp.conf and add the line:

    options esp8089 esp_reset_gpio=5

which changes the GPIO from 0 to 5.


## Building a Debian source package:

To build a source package for release, first install the following:

    apt-get install debhelper dkms raspberrypi-kernel-headers

Then build the package:

    sudo make dkmsdeb

The module will be named `esp8089-dkms_*.deb`.  Don't forget to update the version
in dkms.conf and committing before making a release!

If the build fails to create a source package, try installing dkms from github:

    sudo apt-get remove dkms
    sudo apt-get install devscripts quilt
    git clone https://github.com/dell/dkms.git
    cd dkms
    sed -ie "s/module-init-tools/kmod/g" debian/control
    make debs

and install the resulting package in dist/
