# Kali NetHunter Documentation
The Kali NetHunter is an Android ROM overlay which includes a robust **Mobile Penetration Testing Platform**. The overlay includes a custom kernel, a Kali Linux chroot, and an accompanying Android application, which allows for easier interaction with various security tools and attacks. Beyond the [penetration testing tools](http://tools.kali.org) arsenal within Kali Linux, NetHunter supports several additional classes, such as **HID Keyboard Attacks**, **BadUSB attacks**, **Evil AP Mana attacks** and much more. For more information about the moving parts that make NetHunter, check our [Nethunter Components](https://github.com/offensive-security/kali-nethunter/wiki/Nethunter-Components) page. NetHunter is an open-source project developed by [Offensive Security](https://www.offensive-security.com). 

## Supported Devices and ROMs
The following table lays out NetHunter supported hardware, as well as the corresponding ROM or AOSP version for which NetHunter is built for:

| Device        | Version  |
| ------------- |:---------:|
| Nexus 4 (mako)| 5.1.1	|
| Nexus 5 (hammerhead)| 5.1.1|
| Nexus 6 (shamu)| 5.1.1	|
| Nexus 7 2012 (nakasi)| 5.1.1	|
| Nexus 7 2013 (razor)| 5.1.1	|
| Nexus 9 (volantis)| 5.1.1	|
| Nexus 10 (mantaray)| 5.1.1	|
| OnePlus One (bacon)| CM 12.1|

## Downloading NetHunter
NetHunter images for your specific supported device can be download from the Offensive Security NetHunter project page, located at the following URL:

* https://www.offensive-security.com/kali-linux-nethunter-download

Once the zip file has downloaded, verify the SHA1 sum of the NetHunter zip image against the values on the Offensive Security NetHunter download page. If the SHA1 sums do not match, do not attempt to continue the installation procedure.

## Building NetHunter 
Those of you who want to build a NetHunter image from our GitHub repositories may do so using our Python build scripts.  Check our [building the Nethunter image](https://github.com/offensive-security/kali-nethunter/wiki/Building-Nethunter) page for more information.

## Installing NetHunter on your Android
Now that you've either downloaded a NetHunter image of built one by yourself, the next steps are to prepare your Android device and then install the image. "Preparing your Android device" includes **unlocking** your device, updating it to stock AOSP (or CM in the case of OPO) and then **rooting** it.

### Installing from Windows
PLACEHOLDER
### Installing from Linux
PLACEHOLDER

## Post installation setup
PLACEHOLDER

## Porting NetHunter to new Devices:

If you're interested in porting NetHunter to other Andropid devices, check the following links. If your port works, make sure to tell us about it, so we can include these kernels in our releases.

1. [Getting Started](https://github.com/offensive-security/kali-nethunter/wiki/Porting-Nethunter)
2. [Modifying a Kernel](https://github.com/offensive-security/kali-nethunter/wiki/Modifying-the-Kernel)
3. [Building a device script](https://github.com/offensive-security/kali-nethunter/wiki/Building-a-new-Device-File)

## Working Hardware:

1. [Wireless Cards](https://github.com/offensive-security/kali-nethunter/wiki/Wireless-Cards)
2. SDR - RTL-SDR
3. [Bluetooth](https://github.com/offensive-security/kali-nethunter/wiki/Bluetooth)

## NetHunter App:

1. The NetHunter App can be found [here](https://github.com/offensive-security/kali-nethunter/blob/master/flash/data/app/nethunter.apk)
