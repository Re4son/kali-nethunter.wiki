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

### Installation Caveats
The initial installation of NetHunter can be a frustrating experience if the installation requirements are not met. Most of the installation issues arise from misconfigured Android drivers on your Windows system. It is therefore extremely important to make sure the Android drivers are installed properly before proceeding with the installation. Make sure you carefully follow the **"Installing BRT/ NRT and Google / Android Windows drivers"** process described below in order to minimise frustration.

### Putting your device in "Developer Mode"
Before the installation begins you must enable "Developer mode" on your device. This is done by navigating to Settings -> About and tapping on the "Build number" field 7 times until you receive the notification that developer mode has been enabled. Go back to the main Settings page and you will have a new section titled "Developer options". Tap on the new "Developer options" field and enable both the "Advanced Reboot" and "Android Debugging" options.

### Unlocking and rooting your Android device (Windows)
For first time installations, it is usually best to completely flash your device "to stock" and bring it to a known good state. This will ensure a painless installation as possible, removing many of the variables that would cause an incomplete or failed installation. While there are many of ways to unlock and root your Android devices, we chose to use the Windows based "Boot Rootkit" by WugFresh. Depending on which type of device you’re setting up, choose the correct Boot Rootkit installer:
* Nexus devices -  Nexus Boot Rootkit -  http://www.wugfresh.com/nrt/
* OnePlus devices - Bacon Boot Rootkit -  http://www.wugfresh.com/brt/

### Installing BRT/ NRT and Google / Android Windows drivers
Download and install the NRT/BRT application (as needed) and execute it for the first time. Once loaded, click the "Full Driver Installation Guide" button. A Windows with installation instructions will pop up – **it is vital you read these instructions very carefully and follow them slowly**. Once you have successfully completed a "Full Driver Test" on Step 4, proceed on with the installation process described below.

### Flashing back to Stock
Flashing your device back to stock allows for an installation over a clean slate, reducing the possibility of errors during the installation process. You can "flash to stock" using either NRT or BRT - however make sure to adhere to the compatibility table outlined in the **Supported Devices and ROMs** section above.

Depending on the version of NRT / BRT you are using, you may need to manually apply "Over The Air" updates to your device once flashed to stock. This is done by navigating to Settings -> About and tapping on the "System updates" field.  You may need to apply several updates before the device will be at the latest version, rebooting between each. Once there are no more updates, continue with the installation process described below.
### Rooting your Device
PLACEHOLDER
### Installing the NetHunter Image
PLACEHOLDER
### Post installation setup
PLACEHOLDER

## Porting NetHunter to new Devices:

1. [Getting Started](https://github.com/offensive-security/kali-nethunter/wiki/Porting-Nethunter)
2. [Modifying a Kernel](https://github.com/offensive-security/kali-nethunter/wiki/Modifying-the-Kernel)
3. [Building a device script](https://github.com/offensive-security/kali-nethunter/wiki/Building-a-new-Device-File)

## Working Hardware:

1. [Wireless Cards](https://github.com/offensive-security/kali-nethunter/wiki/Wireless-Cards)
2. SDR - RTL-SDR
3. [Bluetooth](https://github.com/offensive-security/kali-nethunter/wiki/Bluetooth)

## NetHunter App:

1. The NetHunter App can be found [here](https://github.com/offensive-security/kali-nethunter/blob/master/flash/data/app/nethunter.apk)