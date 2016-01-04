# Porting NetHunter to New Devices
-------------

In order to port NetHunter to a new device, it's important to understand how NetHunter is separated. NetHunter is divided by the rootfs (also known as the chroot but will be referred to here as rootfs) and the kernel.  For the most part, the rootfs is not important to your Android device as it only contains Kali.  The kernel is integral to getting things like Bluetooth, wireless USB, and HID keyboard (etc) working.

You also need a device with an unlocked bootloader, for flashing the kernel, and you must be able to get root on the device.  Root is needed so we can write applications to system, such as busybox and bootkali, and execute commands that allow us to get Kali running.

**tl;dr: If you are looking to port a device, it's all about the kernel. Device must be unlockable/rootable.**

## Getting Started
-------------
Let's assume that you've already followed the directions on the [main GitHub page](https://github.com/offensive-security/kali-nethunter#building-from-sources). You have all the dependencies met and you are ready to go.  The first thing we want to do is build a test kernel.

## Finding Kernel Sources

Before you start building a kernel, you need to know which Android version you are building for.  At the time of this writing, Kitkat (4.4.4) is newest but Lollipop (5.0) will be available soon.  This will determine which kernel sources you will need to find.

> One of the reasons why Nexus was chosen is because all kernel sources are made available through [Google's own website](https://android.googlesource.com).

Finding sources can be easy or difficult depending on the manufacturer.  A good resource is usually the [XDA forums](http://forum.xda-developers.com/) as someone else has probably already built a working kernel and they must provide the sources under GPL. Most kernel development pages will have a link to the sources.

For an example, we will use something like the Samsung Galaxy Note 3. Here is [a posted kernel by da4kgr3y](http://forum.xda-developers.com/showthread.php?t=2488082). You will find a link to their [kernel sources here](https://github.com/imoseyon/leanKernel-note3).  You will want to make note of his branches, with the main one being "lk-kk" so we can assume that's lean kernel Kit Kat.  For testing purposes, let's try doing a test build.

## Making a Test Kernel

Following the previous example, we can download their sources as follows:

```
git clone https://github.com/friedrich420/Note-3-AEL-Kernel-NEW-NG2-2.git -b master note3
```

Make sure to always pay attention to the branch you are downloading.

Assuming you don't have a toolchain downloaded already, you can download it by running the following commands:

```
git clone https://android.googlesource.com/platform/prebuilts/gcc/linux-x86/arm/arm-eabi-4.7 toolchain
export ARCH=arm
export SUBARCH=arm
export CROSS_COMPILE=`pwd`/toolchain/bin/arm-eabi-
```

All builds are currently done with toolchain 4.7 to minimize errors during builds but later on, you may want to try changing the toolchain to 4.9 or higher. The toolchains are what builds/makes the kernels and we are just telling the system where to find the compiler.

Let's jump into the kernel folder and make a test kernel with the default settings to make sure we get no errors.

```
cd note3
make clean
make msm8974_sec_defconfig
make
```

We wiped any previous **.config** files and kernels and used the default configuration file located in **arch/arm/configs/msm8974_sec_defconfig**.  Running `make msm8974_sec_defconfig` will write the configuration file to **.config** in the **kernel** folder.  You may run into an error like we did.  The error we ran into complained about Touch Wake, which was something not needed and can easily be removed.

We will show you how to do that in [modifying the kernel](https://github.com/offensive-security/kali-nethunter/wiki/Modifying-the-Kernel).
