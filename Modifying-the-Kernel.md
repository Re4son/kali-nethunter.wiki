## Modifying the Kernel

We will continue from the [previous page](https://github.com/offensive-security/kali-nethunter/wiki/Porting-Nethunter) and work on the Glaxy Note 3 kernel as an example.  The idea stays the same though, replace the defconfig with one that is used by your kernel.

Let's start fresh:

```
make clean
make msm8974_sec_defconfig
make menuconfig
```

# Patching

By default we use mac80211 injection patch.  You can apply it like this:

```
wget http://patches.aircrack-ng.org/mac80211.compat08082009.wl_frag+ack_v1.patch
patch -p1 < mac80211.compat08082009.wl_frag+ack_v1.patch
```

Other patches are [HID patches for keyboard support](https://github.com/pelya/android-keyboard-gadget) and CDROM patch.

# Configure Builds
We are now presented with options to modify the kernel.  Since I ran into the Touch Wake problem, I will show how easily it was to remove it. This is what the error looked like:

$ /note3/drivers/misc/touch_wake.c:539: undefined reference to `register_power_suspend'

We can see that it's located in the drivers/misc folder so it works the same in menuconfig.  Go to Device Drivers on menu then unselect Touch Wake with spacebar:

![Removing touch wake](http://i.imgur.com/decVf1d.png)

### Defaults

First options to check is in "General Setup." Check System V IPC is enabled and feel free to change hostname to Kali.  Use the spacebar to enable the * next to what you want to enable:

![General Setup](http://i.imgur.com/suxbpl5.png)

### Modules

Next we want to enable modules in "Enable Loadable Module Support" just in case there are any devices we want to load through the commandline using modprobe.  Options look like this:

![Modules](http://i.imgur.com/xyKZrN2.png)

### MAC80211

"Networking Support" is where we go to enable support for most of the network devices we are adding.  Go to wireless (you may need to unselect some of the modules in wireless menu as you don't want "M" unless you want to load a module each time your device starts).  It should look like this:

![](http://i.imgur.com/YiAL9Ue.png)

### Bluetooth

Still in "Networking Support" > Bluetooth subsystem Support > Bluetooth Device Drivers:

![](http://i.imgur.com/nRr5hz6.png)

### Ethernet

"Device Drivers > "Network Device Support" >  "USB Network Adapter":

![USB Ethernet](http://i.imgur.com/7qzmwTB.png)

### Wireless LAN

"Device Drivers > "Network Device Support" >  "Wireless LAN":

![Top](http://i.imgur.com/fML0zM1.png)
![Bottom](http://i.imgur.com/LRFpqEE.png)

![Atheros](http://i.imgur.com/Gc5bZ6V.png)
![RALink](http://i.imgur.com/BALJr8p.png)



### SDR

"Device Drivers > "Multimedia" > 

![](http://i.imgur.com/x5PlnWQ.png)

"Device Drivers > "Multimedia" > "DVB/ATSC adapters" > "Customize DVB Frontends" >

![RTL-SDR](http://i.imgur.com/KPFo66j.png)

### Save

![http://i.imgur.com/fwqE6m8.png](http://i.imgur.com/fwqE6m8.png)

Save it as .config. Make another build using the new config:

```
make
```

If it builds then we can save the new config file:

```
cp .config arch/arm/configs/kali_defconfig
```

Now if we need to build/modify a new kernel we can just use:
```
make clean
make kali_defconfig
make # or if you want to modify make menuconfig
```

You should be a proud owner of a new kernel in arch/arm/boot/zImage or arch/arm/boot/zImage-dtb.  We prefer to use the -dtb extension if given the choice.