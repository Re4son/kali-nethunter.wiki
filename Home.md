# Kali NetHunter Documentation

The Kali NetHunter is an Android ROM overlay that includes a robust **Mobile Penetration Testing Platform**. The overlay includes a custom kernel, a Kali Linux chroot, and an accompanying Android application, which allows for easier interaction with various security tools and attacks. Beyond the [penetration testing tools](http://tools.kali.org) arsenal within Kali Linux, NetHunter also supports several additional classes, such as **HID Keyboard Attacks**, **BadUSB attacks**, **Evil AP Mana attacks**, and much more. For more information about the moving parts that make up NetHunter, check out our [NetHunter Components](https://github.com/offensive-security/kali-nethunter/wiki/Nethunter-Components) page. NetHunter is an open-source project developed by [Offensive Security](https://www.offensive-security.com).

## 1.0 Supported Devices and ROMs
The following table lays out NetHunter supported hardware as well as the corresponding ROM or AOSP versions for which NetHunter is built:

| Device        | AOSP Version  	|Notes		|
| ------------- |:---------:		|---------------|
| Nexus 4 (mako)| **5.1.1** or **6.0**		|	|
| Nexus 5 (hammerhead)| **5.1.1** or **6.0**	|	|
| Nexus 6 (shamu)| **5.1.1** or **6.0**		|	|
| Nexus 7 2012 (nakasi)| **5.1.1** or **6.0**	|	|
| Nexus 7 2013 (razor)| **5.1.1** or **6.0**	|	|
| Nexus 9 (volantis)| **5.1.1** or **6.0**	|	|
| Nexus 10 (mantaray)| **5.1.1** or **6.0**	|	|
| OnePlus One (bacon)| **CM 12.1**		|Our preferred device	|

## 2.0 Downloading NetHunter
NetHunter images for your specific supported device can be download from the Offensive Security NetHunter project page located at the following URL:

* https://www.offensive-security.com/kali-linux-nethunter-download

Once the zip file has downloaded, verify the SHA1 sum of the NetHunter zip image against the values on the Offensive Security NetHunter download page. If the SHA1 sums do not match, do not attempt to continue with the installation procedure.

## 3.0 Building NetHunter
Those of you who want to build a NetHunter image from our GitHub repository may do so using our Python build scripts.  Check out our [Building NetHunter](https://github.com/offensive-security/kali-nethunter/wiki/Building-Nethunter) page for more information.

## 4.0 Installing NetHunter on your Android
Now that you've either downloaded a NetHunter image or built one yourself, the next steps are to prepare your Android device and then install the image. "Preparing your Android device" includes **unlocking** your device, updating it to stock AOSP (or CM in the case of OPO), and then **rooting** it. Once rooted, all that remains is to flash the NetHunter image zip file onto your Android device.

**IMPORTANT NOTE**: To ensure a hassle free installation, use USB 2.0 ports during the installation. If installations fail inexplicably, it's most likely a USB version standard issue. We use a powered USB 2.0 hub to connect our OPO to a computer during installation.

### 4.1 Installing from Linux / OSX

Our preferred method for installing NetHunter on our devices using Linux or OSX involves using the [NetHunter Linux Root Toolkit](https://github.com/offensive-security/nethunter-LRT) by @jmingov.

### 4.2 Installing from Windows

Alternatively, if you would like to preform the unlocking, flashing, and rooting from a Windows OS, you can use the [Nexus Root Toolkit](http://www.wugfresh.com/nrt/) (for Nexus devices) and the [Bacon Root Toolkit](http://www.wugfresh.com/brt/) (for OnePlus One devices). For further instructions, check the [Installing from Windows](https://github.com/offensive-security/kali-nethunter/wiki/Windows-install) guide.

**IMPORTANT NOTE**: The initial installation of NetHunter can be a frustrating experience if the installation requirements are not met. Most of the installation issues arise from misconfigured Android drivers on your Windows system. It is therefore extremely important to make sure the Android drivers are installed properly before proceeding with the installation. Make sure you carefully follow the **"Installing BRT/ NRT and Google / Android Windows drivers"** process described below in the "Installing from Windows" section.

## 5.0 Post Installation Setup

* Open the NetHunter App and start the Kali Chroot Manager.
* Set up Hacker Keyboard.
* Configure Kali Services, such as SSH.
* Set up custom commands.
* Initialize the Exploit Database.

NH-App-Csploit.md## 6.0 Kali NetHunter Attacks and Features
####Kali NetHunter Application
* [**Home Screen**](https://github.com/offensive-security/kali-nethunter/wiki/NetHunter-Home-Screen) - General information panel, network interfaces and HID device status.
* [**Kali Chroot Manager**](https://github.com/offensive-security/kali-nethunter/wiki/NetHunter-Chroot-Manager) - For managing chroot metapackage installations.
* [**Check App Update**](https://github.com/offensive-security/kali-nethunter/wiki/NetHunter-Chroot-Manager) - For checking Kali NetHunter Android App updates.
* [**Kali Services**](https://github.com/offensive-security/kali-nethunter/wiki/NetHunter-Kali-Services) - Start / stop various chrooted services. Enable or disable them at boot time.
* [**Custom Commands**](https://github.com/offensive-security/kali-nethunter/wiki/NetHunter-Custom-Commands) - Add your own custom commands and functions to the launcher.
* [**MAC Changer**](https://github.com/offensive-security/kali-nethunter/wiki/NetHunter-MAC-Changer) - Change your Wi-Fi MAC address (only on certain devices)
* [**VNC Manager**](https://github.com/offensive-security/kali-nethunter/wiki/NetHunter-VNC-Manager) - Set up an instant VNC session with your Kali chroot.
* [**HID Attacks**](https://github.com/offensive-security/kali-nethunter/wiki/NetHunter-HID-Attacks) - Various HID attacks, Teensy style.
* [**DuckHunter HID**](https://github.com/offensive-security/kali-nethunter/wiki/NetHunter-DuckHunter) - Rubber Ducky style HID attacks
* [**BadUSB MITM Attack**](https://github.com/offensive-security/kali-nethunter/wiki/NetHunter-BadUSB) - Nuff said.
* [**Mana Wireless Toolkit**](https://github.com/offensive-security/kali-nethunter/wiki/NetHunter-Mana-Wireless) - Setup a malicious Access Point at the click of a button.
* [**MITM Framework**](https://github.com/offensive-security/kali-nethunter/wiki/NetHunter-MITMf) - Inject binary backdoors into downloaded executables on the fly.
* [**NMap Scan**](https://github.com/offensive-security/kali-nethunter/wiki/NetHunter-NMAP) - Quick Nmap scanner interface.
* [**Metasploit Payload Generator**](https://github.com/offensive-security/kali-nethunter/wiki/NetHunter-MPG) - Generating Metasploit payloads on the fly.
* [**Searchsploit**](https://github.com/offensive-security/kali-nethunter/wiki/NetHunter-Searchsploit) - Easy searching for exploits in the Exploit-DB.

####3rd Party Android Applications (WIP)
* [**NetHunter Terminal Application**](https://github.com/offensive-security/kali-nethunter/wiki/NH-App-Terminal)
* [**DriveDroid**](https://github.com/offensive-security/kali-nethunter/wiki/NH-App-DriveDriod)
* [**USB Keyboard**](https://github.com/offensive-security/kali-nethunter/wiki/NH-App-Keyboard)
* [**Shodan**](https://github.com/offensive-security/kali-nethunter/wiki/NH-App-Shodan)
* [**Router Keygen**](https://github.com/offensive-security/kali-nethunter/wiki/NH-App-Router-Keygen)
* [**cSploit**](https://github.com/offensive-security/kali-nethunter/wiki/NH-App-Csploit)

## 7.0 Porting NetHunter to New Devices:

If you're interested in porting NetHunter to other Android devices, check the following links. If your port works, make sure to tell us about it so we can include these kernels in our releases!

1. [Getting Started](https://github.com/offensive-security/kali-nethunter/wiki/Porting-Nethunter)
2. [Modifying a Kernel](https://github.com/offensive-security/kali-nethunter/wiki/Modifying-the-Kernel)
3. [Building a Device Script](https://github.com/offensive-security/kali-nethunter/wiki/Building-a-new-Device-File)

## 8.0 Known Working Hardware:

1. [Wireless Cards](https://github.com/offensive-security/kali-nethunter/wiki/Wireless-Cards)
2. SDR - RTL-SDR
3. [Bluetooth](https://github.com/offensive-security/kali-nethunter/wiki/Bluetooth)

## NetHunter App:

1. The NetHunter App can be found [here](https://github.com/offensive-security/kali-nethunter/blob/master/flash/data/app/nethunter.apk)
