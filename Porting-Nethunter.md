# Porting Nethunter to new Devices
-------------

In order to port Nethunter to a new device, it's important to understand how Nethunter is seperated. Nethunter is divided by the rootfs (also known as the chroot but will refer to as rootfs) and the kernel.  For the most part, the rootfs is not important to your Android device as it only contains Kali.  The kernel is integral to getting things like Bluetooth, wireless usb, and hid keyboard (etc) working.

You also need a device with an unlocked bootloader, for flashing the kernel, and you must be able to get root.  Root is needed so we can write applications to system, such as busybox and bootkali, and execute commands that allow us to get Kali running.

**tldr; If you are looking to port a device, it's all about the kernel. Device must be unlockable/rootable.**

## Getting Started
-------------
Lets assume that you've already followed the directions on the [main github page](https://github.com/offensive-security/kali-nethunter#building-from-sources). You have all the dependencies met and you are ready to go.  First thing we want to do is build a test kernel.

## Finding Kernel Sources

Before you start building a kernel, you need to know which Android version you are building for.  At the time of this writing, Kitkat (4.4.4) is newest but Lollipop (5.0) will be available soon.  This will determine which kernel sources you will need to find.

> One of the reasons why Nexus was chosen because all kernel sources are made available through [Google's own website](https://android.googlesource.com).

Finding sources can be easy or difficult depending on the manufacture.  A good resource is usually [XDA forums](http://forum.xda-developers.com/) as someone else has probably already built a working kernel and they must provide the sources under GPL.  Most kernel development pages will have a link to the sources.

For an example we will use something like the Samsung Galaxy Note 3.  Here is [a posted kernel by imoseyon](http://forum.xda-developers.com/showthread.php?t=2488082).  You will find a link to his [kernel sources here](https://github.com/imoseyon/leanKernel-note3).  You will want to make note of his branches, with the main one being "lk-kk" so we can assume that's lean kernel Kit Kat.  For testing purposes, lets try doing a test build.

## Making a Test Kernel

Following the previous example, we can download his sources:

```
git clone https://github.com/imoseyon/leanKernel-note3.git -b lk-kk note3
```
It will now download the Kit Kat branch of Lean Kernel into the folder note3.  After that's done, we need to set our toolchain for the build.  Assuming you don't have one downloaded already:
```
git clone https://android.googlesource.com/platform/prebuilts/gcc/linux-x86/arm/arm-eabi-4.7 toolchain
export ARCH=arm
export SUBARCH=arm
export CROSS_COMPILE=`pwd`/toolchain/bin/arm-eabi-
```
All builds are currently done with toolchain 4.7 to minimize errors during builds, but later on you may want to try changing the toolchain to 4.9 or higher.  The toolchains are what builds/makes the kernels and we are just telling the system where to find the compiler.

Let's jump into the kernel folder and make a test kernel with the default settings to make sure we get no errors.
```
cd note3
make clean
make lk_defconfig
make
```
We wiped any previous .config files and kernels and used the default configuration file located in arch/arm/configs/lk_defconfig.  Using "make lk_defconfig" will write the configuration file to .config in the kernel folder.  Assuming all goes well, the kernel will be built into a file called arch/arm/boot/zImage.  Congratulations, you just built a kernel!

But that's not enough.  We need to add patches and enable extra hardware devices.  So let's start over in the kernel folder:

```
make clean
make lk_defconfig
make menuconfig
```

We are now presented with options to modify the kernel.