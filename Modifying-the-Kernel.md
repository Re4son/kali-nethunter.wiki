## Modifying the Kernel

```
make clean
make msm8974_sec_defconfig
make menuconfig
```

We are now presented with options to modify the kernel.  

First options to check is in "General Setup." Check System V IPC is enabled and feel free to change hostname to Kali.  Use the spacebar to enable the * next to what you want to enable:


Next we want to enable modules in "Enable Loadable Module Support" just in case there are any devices we want to load through the commandline using modprobe.  Options look like this:

"Networking Support" is where we go to enable support for most of the network devices we are adding.  Go to wireless (you may need to unselect some of the modules in wireless menu as you don't want "M" unless you want to load a module each time your device starts).  It should look like this:


Still in "Networking Support" > Bluetooth subsystem Support > Bluetooth Device Drivers:

"Device Drivers > "USB Support" > 



