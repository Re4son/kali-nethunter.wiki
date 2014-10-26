# Device File

The device file is a bash script which builds the kernel based off the sources you defined and copies over your edify installer.  The edify installer is what allows you to flash the kernel in TWRP/Clockwork Mod.

------------------

Around line 50 in androidmenu.sh you will see source/links to device files.  All device/kernel build scripts reside in the devices folder.  Here is how a typical nexus is broken down in devices/nexusXX:

```
f_nexusXX_kernel(){ 
```
This is the function that starts the build. It's called in androidmenu.sh main menu.

Next part is frozen kernel option and update script checker.  Not crucial to build script so I will remove it from instructions.

```
f_kernel_build_init
```
This downloads the android toolchain/ copies typical kernel build templates
```
if [ $LOCALGIT == 1 ]; then
  echo "Copying kernel to rootfs"
  cp -rf ${basepwd}/XXXXXXXXXXXX ${basedir}/kernel
else
  git clone https://github.com/XXXXXXX/XXXXXXX.git -b XXXXXX ${basedir}/kernel
fi
cd ${basedir}/kernel
```
This is where you will want to define the kernel folder.  You have two options.  Copy a local kernel folder or download one from github.  Localgit is set in androidmenu.sh and you will have to have a copy of the kernel folder in order for it to work.  Change the "XX" to name of kernel.
```
make clean
sleep 10
make kali_defconfig
```
Now we are building the kernel.  We make clean to start fresh then use the configuration file kali_defconfig.  The config files live in arch/arm/configs in the kernel folder.  We are getting a bit ahead of ourselves though!
```
# Attach kernel builder to updater-script
echo "#KERNEL_SCRIPT_START" >> ${basedir}/flashkernel/META-INF/com/google/android/updater-script
cat << EOF > ${basedir}/flashkernel/META-INF/com/google/android/updater-script
# <-- This is where the kernel installer will go
EOF
```
We attach the edify script that will be used to install the kernel.  It's best to see an example by looking at another device
```
f_kernel_build
fi
}
```
This is the final portion.  It will copy kernel to flashable folder then zip up everything for you.