* kmod

`wget https://www.kernel.org/pub/linux/utils/kernel/hotplug/udev-175.tar.bz2`

`tar jxvf udev-175.tar.bz2`

`wget https://raw.githubusercontent.com/flathub/shared-modules/be562eb628df06bfedc45b32fdb04c5f4c3871ce/udev/sysmacros.patch`

`patch -p0 < sysmacros.patch`

`cd kmod`

`./configure --host=arm-linux-gnueabihf --prefix=$(pwd)/out && make && install`

* blkid

`git clone https://github.com/karelzak/util-linux.git`

`cd util-linux`

`./configure --host=arm-linux-gnueabihf --prefix=$(pwd)/out`

`make libblkid.la -j`

* udev


`cp ../util-linux/libblkid/*.h inc/blkid/`

`KMOD_CFLAGS="-I../kmod/libkmod" KMOD_LIBS="-L../kmod/out/lib -lkmod" BLKID_CFLAGS="-Iinc" BLKID_LIBS="-L../util-linux/.libs -lblkid"  ./configure --host=arm-linux-gnueabihf --prefix=$(pwd)/out     --disable-introspection --with-usb-ids-path=no --with-pci-ids-path=no     --disable-gtk-doc-html --disable-gudev --disable-keymap --disable-logging --disable-mtd_probe`
