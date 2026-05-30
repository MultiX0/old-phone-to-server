# Turning an Old Android Phone into a Linux Server (Step by Step)

This guide walks you through converting an old Android phone into a usable Linux server capable of running databases, web servers, and game servers. The device used throughout this guide is a Samsung Galaxy J7 Prime (SM-G610F) with 3GB of RAM and 32GB of storage. The steps apply to any Android device with minor differences noted where relevant.

Before starting, understand that this process will completely wipe your phone. Do not attempt this on a device you use daily, and back up any data you want to keep before proceeding. Rooting your device will also break banking applications and some games that use root detection.

---

## Table of Contents

- [What You Will Need](#what-you-will-need)
- [A Note on Samsung-Specific Tools](#a-note-on-samsung-specific-tools)
- [1. Setting Up ADB on Your Windows PC](#1-setting-up-adb-on-your-windows-pc)
- [2. Enabling Developer Options on Your Phone](#2-enabling-developer-options-on-your-phone)
- [3. Downloading Your Device Firmware](#3-downloading-your-device-firmware)
- [4. Installing Magisk on Your Phone](#4-installing-magisk-on-your-phone)
- [5. Preparing the Boot Image on Your Phone](#5-preparing-the-boot-image-on-your-phone)
- [6. Creating the Flashable Archive](#6-creating-the-flashable-archive)
- [7. Flashing the Patched Boot Image](#7-flashing-the-patched-boot-image)
- [8. Setting Up Termux and Ubuntu](#8-setting-up-termux-and-ubuntu)
- [9. Testing with a Basic Web Server](#9-testing-with-a-basic-web-server)
- [10. Running a Minecraft Server](#10-running-a-minecraft-server)
- [11. Setting a Static IP on the Phone](#11-setting-a-static-ip-on-the-phone)
- [12. Running PocketBase as a Database Server](#12-running-pocketbase-as-a-database-server)
- [13. Keeping Services Running When the Screen is Off](#13-keeping-services-running-when-the-screen-is-off)
- [14. Exposing Your Server to the Internet](#14-exposing-your-server-to-the-internet)
- [Final Notes](#final-notes)

---

## What You Will Need

Download all of these before you begin so you are not switching between steps mid-process.

- ADB Platform Tools: https://developer.android.com/tools/releases/platform-tools
- Samsung USB Driver (Samsung devices only): https://developer.samsung.com/mobile/android-usb-driver.html
- Magisk APK (latest release): https://github.com/topjohnwu/Magisk/releases
- Firmware for your device: https://samfw.com (Samsung) or the equivalent for your brand listed in the section below
- 7-Zip: https://www.7-zip.org
- Odin 3.13.1 (Samsung devices only): search "Odin 3.13.1 download" on XDA Forums
- Termux APK: https://f-droid.org/en/packages/com.termux
- Termux:Boot APK: https://f-droid.org/en/packages/com.termux.boot

---

## A Note on Samsung-Specific Tools

Odin is a flashing tool developed exclusively for Samsung devices. If your device is not Samsung, you cannot use Odin. Below are the recommended alternatives by brand.

**Xiaomi and Redmi:** Use MiFlash Tool available at https://xiaomiflashtool.com or use standard fastboot commands after unlocking the bootloader through Xiaomi's official unlock tool at https://en.miui.com/unlock

**OnePlus:** Unlocking the bootloader and flashing is done entirely through fastboot commands. No third-party flashing tool is needed.

**Google Pixel:** Same as OnePlus. Use fastboot commands. The Pixel bootloader unlocks with a single fastboot command.

**Motorola:** Use RSD Lite for older devices. For newer devices, use fastboot commands after requesting an unlock code from Motorola's official unlock portal at https://motorola-global-portal.custhelp.com/app/standalone/bootloader/unlock-your-device-a

**LG:** Use LG Flash Tool or LGUP for older models. Newer models support fastboot.

**Realme and OPPO:** Use the DeepFlash or MsmDownloadTool for Qualcomm-based devices. ColorOS devices also support fastboot after bootloader unlock.

**Huawei and Honor (2019 and older):** Use HiSuite at https://consumer.huawei.com/en/support/hisuite. Note that Huawei stopped providing bootloader unlock codes after May 2018, which makes rooting significantly more difficult on newer Huawei devices.

For all non-Samsung brands, the general approach after unlocking the bootloader is to flash a custom recovery using fastboot, then use that recovery to flash Magisk. The steps for patching the boot image using Magisk on the phone remain the same regardless of brand.

---

## 1. Setting Up ADB on Your Windows PC

Download ADB Platform Tools from the link above and extract the zip file to a folder you can easily navigate to. There is no installer. The tools run directly from the extracted folder.

Open PowerShell and navigate to that folder:

```powershell
cd C:\path\to\platform-tools
```

Connect your phone to your PC via USB and run:

```powershell
.\adb.exe devices
```

If your device appears as "unauthorized", look at your phone screen and accept the RSA fingerprint prompt. If nothing appears at all, install the Samsung USB Driver linked above and try again.

Common issues at this step:

If the device does not appear after installing the driver, try a different USB cable. Many phone cables are charge-only and do not carry data. The device must appear as "device" in the output before you can proceed.

If you see "offline" instead of "device", unplug and replug the cable, then run the command again.

---

## 2. Enabling Developer Options on Your Phone

Go to Settings, then About Device, then Software Information. Tap "Build Number" seven times in a row. You will see a countdown message and then a confirmation that Developer Mode has been enabled.

Go back to the main Settings menu. You will now see a new option called "Developer Options". Open it and enable the following two settings:

The first is "OEM Unlocking". This allows the bootloader to be unlocked. If this option is grayed out, connect to the internet and try again. On some carriers it may be permanently disabled.

The second is "USB Debugging". This is what allows ADB to communicate with your device.

Common issues at this step:

On some Samsung devices, OEM Unlocking is grayed out even with internet access. This usually means the device is carrier-locked or the SIM card needs to be inserted. Try inserting a SIM card from the original carrier and connecting to mobile data.

---

## 3. Downloading Your Device Firmware

You need the stock firmware for your specific device model. The firmware contains the boot image that you will patch with Magisk.

For Samsung devices, go to https://samfw.com and search for your model number. Your model number is found in Settings under About Device. Select the firmware that matches your region. The region codes are XSG for Saudi Arabia and Gulf countries, EGY for Egypt, XFE or DBT for Europe, and OXM for global. The region does not need to match exactly. Any compatible firmware will work for the purpose of rooting.

When the download finishes, extract the zip file. Inside you will find several files with names starting with AP, BL, CP, CSC, and HOME_CSC. You only need the file that starts with AP. Everything else can be ignored.

The AP file will have a .tar.md5 extension. Rename it by removing the .md5 part so it ends in .tar only. Then extract this tar file using 7-Zip. Inside you will find a file named boot.img.lz4. This is the file you need.

Common issues at this step:

If samfw.com is slow or asking for a subscription, use Frija instead. Download it from https://github.com/SlackingVeteran/frija/releases, enter your model number and region code, and it will download the firmware directly from Samsung's servers at full speed.

If 7-Zip cannot open the .tar file, make sure you removed the .md5 extension completely before trying to extract.

---

## 4. Installing Magisk on Your Phone

Download the Magisk APK from https://github.com/topjohnwu/Magisk/releases and install it on your phone via ADB:

```powershell
.\adb.exe install Magisk-v30.7.apk
```

Replace the filename with the actual version you downloaded.

Common issues at this step:

If you get a "INSTALL_FAILED_UPDATE_INCOMPATIBLE" error, there is an older version already installed. Uninstall it first:

```powershell
.\adb.exe uninstall io.github.huskydg.magisk
```

Then run the install command again.

---

## 5. Preparing the Boot Image on Your Phone

Push the boot.img.lz4 file to your phone's storage:

```powershell
.\adb.exe push boot.img.lz4 /sdcard/boot.img.lz4
```

Now install Termux on the phone so you can decompress the file. Download the Termux APK from https://f-droid.org/en/packages/com.termux and install it:

```powershell
.\adb.exe install termux.apk
```

Open Termux on your phone. If your phone screen is broken or hard to see, use scrcpy to mirror and control your phone from your PC. Install scrcpy with:

```powershell
winget install Genymobile.scrcpy
```

Then run it:

```powershell
scrcpy
```

Inside Termux, run the following commands one at a time:

```bash
termux-setup-storage
```

This will prompt you to grant storage permission on the phone. Tap Allow.

```bash
pkg install lz4
```

```bash
lz4 -d /sdcard/boot.img.lz4 ~/boot.img
```

```bash
cp ~/boot.img /sdcard/boot.img
```

Now open the Magisk app on your phone. Tap the Install button next to the Magisk label at the top. Choose "Select and Patch a File". Navigate to your internal storage and select boot.img. Tap "LET'S GO" and wait about 30 seconds for the process to complete.

Pull the patched file back to your PC:

```powershell
.\adb.exe shell ls /sdcard/Download/
```

You will see a file named something like magisk_patched_30700_xxxxx.img. Pull it to your PC:

```powershell
.\adb.exe pull /sdcard/Download/magisk_patched_30700_xxxxx.img C:\Users\YourName\Downloads\
```

Replace the filename with the exact name shown in the previous command.

Common issues at this step:

If lz4 is not available through pkg, install it from a different source:

```bash
pkg install root-repo
pkg install lz4
```

If the Magisk app shows an error when patching, make sure the boot.img file is not zero bytes. Run the following to check:

```bash
ls -la /sdcard/boot.img
```

The file size should be several megabytes. If it is zero bytes, the lz4 decompression failed. Try the decompression again.

---

## 6. Creating the Flashable Archive

This step has a naming issue that will cause the flash to fail if you are not careful, so read it fully before doing anything.

The file you pulled from the phone is named something like magisk_patched_30700_xxxxx.img. Windows treats the .img part as the extension. If you rename the file to boot.img, Windows sees "boot" as the name and ".img" as the extension. When you then compress it with 7-Zip, the archive will contain a file called boot.img and the output archive will be named boot.img.tar, which looks correct but Odin will reject it because the archive name itself contains .img before the .tar.

The correct way to do this is to rename the file to just boot with no extension at all. In Windows Explorer, make sure file extensions are visible by going to View and enabling "File name extensions". Then rename the file by removing everything including the .img extension so the name is simply boot. Now right-click on it and choose 7-Zip, then "Add to archive". Set the format to tar and the compression level to Store. The archive name will automatically become boot.tar. Click OK.

The result is a boot.tar file where the file inside the archive is named boot. Odin will recognize this correctly and flash it to the boot partition without errors.

If you named the file boot.img and compressed it, the archive would be called boot.img.tar and Odin would either reject it or silently fail. Use boot with no extension, compress it, and get boot.tar.

---

## 7. Flashing the Patched Boot Image

For Samsung devices, this is done using Odin. For other brands, refer to their fastboot flashing process.

Power off your phone completely. Boot into Download Mode by holding Volume Down, Home button, and Power simultaneously. On devices without a physical home button, hold Volume Down and Power. When the warning screen appears, press Volume Up to confirm.

Open Odin as Administrator. Right-click Odin3.exe and choose "Run as administrator". The phone should appear in the top left box as a blue COM port entry.

Click the Options tab and make sure only "Auto Reboot" and "F. Reset Time" are checked. "Re-Partition" must be unchecked.

Click the AP button and change the file filter in the dialog to show all files by typing *.* in the filename field and pressing Enter. Select your boot.img.tar file. Click Start.

Odin will flash the file and the phone will reboot automatically. Do not touch anything until the phone restarts on its own.

After the Samsung logo appears during the reboot, you will see a warning screen about a system modification. This is Samsung's Knox security warning and is expected. There will be a single button to Factory Reset the device. Press it. The phone will wipe itself and boot into the initial setup screen.

Complete the basic setup steps like language and Wi-Fi, then open the Magisk app. If it shows "Installed" with a version number at the top, the root was successful.

Common issues at this step:

If Odin closes immediately after pressing Start without doing anything, the boot.img.tar was not created correctly. Make sure the file inside the archive is named boot.img and not something else.

If Odin shows "FAIL" in the log, check that Re-Partition is unchecked and try again.

If the phone bootloops after flashing (stuck on Samsung logo repeatedly), the patched boot image is incompatible. This usually means the firmware version you downloaded does not match what is installed on the phone. Download a different firmware version and start the patching process again.

For non-Samsung devices using fastboot, the equivalent command after booting into fastboot mode is:

```powershell
fastboot flash boot magisk_patched_xxxxx.img
fastboot reboot
```

---

## 8. Setting Up Termux and Ubuntu

After the factory reset and setup, re-install Termux since the wipe removed everything:

```powershell
.\adb.exe install termux.apk
```

Open Termux and update the package list:

```bash
pkg update && pkg upgrade
```

When asked to confirm package upgrades, press Y and Enter.

Install proot-distro, which is the tool that lets you run a full Linux distribution inside Termux:

```bash
pkg install proot-distro
```

Install Ubuntu:

```bash
proot-distro install ubuntu
```

This will download the Ubuntu rootfs, which is around 50 to 100 MB depending on the version. Wait for it to complete.

Log into Ubuntu:

```bash
proot-distro login ubuntu
```

Your prompt will change to show root@localhost. You are now inside Ubuntu. Update the package list and upgrade installed packages:

```bash
apt update && apt upgrade -y
```

Install the tools you will need:

```bash
apt install -y nano net-tools wget unzip
```

Exit Ubuntu for now:

```bash
exit
```

You are back in Termux. Install the SSH server here in Termux directly, not inside Ubuntu. The Termux SSH implementation has fewer compatibility issues with Android's kernel than the one inside Ubuntu:

```bash
pkg install openssh
```

Set a password for SSH login:

```bash
passwd
```

Enter a password and confirm it. This password will be used when you SSH into the phone from your PC.

Start the SSH server:

```bash
sshd
```

Find your phone's IP address on the local network:

```bash
ip a
```

Look for the wlan0 interface near the bottom of the output. The IP will look something like 192.168.x.x or 172.16.x.x. Note this IP address.

From your Windows PC, connect via SSH:

```powershell
ssh root@172.16.0.214 -p 8022
```

Replace 172.16.0.214 with your actual phone IP. The default Termux SSH port is 8022, not 22.

Once connected, log into Ubuntu from inside the SSH session:

```bash
proot-distro login ubuntu
```

You now have full remote terminal access to a Ubuntu environment running on your phone.

Common issues at this step:

If SSH connection is refused on port 8022, the sshd process is not running. Go to Termux on the phone and run sshd again.

If the connection times out, make sure your PC and phone are on the same Wi-Fi network.

If proot-distro install fails midway, run it again. It will resume from where it left off.

---

## 9. Testing with a Basic Web Server

Log into Ubuntu via SSH as shown above, then install Python:

```bash
apt install python3 -y
```

Create a test directory and a basic HTML file:

```bash
mkdir ~/www && cd ~/www
echo "<h1>Hello World</h1>" > index.html
```

Start a simple web server:

```bash
python3 -m http.server 8080
```

Open a browser on your Windows PC and go to:

```
http://172.16.0.214:8080
```

You should see the Hello World heading. Press Ctrl+C to stop the server.

---

## 10. Running a Minecraft Server

This is possible because the Minecraft server runs on Java, and Java works as a runtime that handles 32-bit compatibility on its own regardless of the underlying architecture.

Install Java inside Ubuntu:

```bash
apt install openjdk-21-jre-headless -y
```

Create a directory for the server:

```bash
mkdir ~/minecraft && cd ~/minecraft
```

Download the Minecraft server jar. You can find direct download links for all versions at https://gist.github.com/cliffano/77a982a7503669c3e1acb0a0cf6127e9

Example for a recent version:

```bash
wget https://piston-data.mojang.com/v1/objects/59353fb40c36d304f2035d51e7d6e6baa98dc05c/server.jar
```

Accept the EULA:

```bash
echo "eula=true" > eula.txt
```

Start the server with memory limits appropriate for a 3GB RAM device:

```bash
java -Xms512M -Xmx1G -jar server.jar nogui
```

The first startup takes several minutes as it generates the world. The server will be reachable from Minecraft's multiplayer menu using your phone's local IP address and port 25565.

Common issues at this step:

If the server crashes immediately with an out of memory error, reduce the Xmx value. Try -Xmx768M instead.

If players experience constant lag, the J7 Prime's CPU is the bottleneck. The Exynos 7870 from 2016 is not powerful enough to handle more than one or two simultaneous players without noticeable lag.

---

## 11. Setting a Static IP on the Phone

By default, your router assigns a different IP to your phone each time it reconnects. To keep a permanent IP, configure the Wi-Fi connection manually on the phone itself.

Go to Settings, then Wi-Fi. Long press on your current network and choose Manage Network Settings or Modify Network. Change the IP settings from DHCP to Static.

The phone will pre-fill the current values. Leave the Gateway and Subnet Mask as they are. Change only the IP Address field to the IP you want to keep permanently. Use the same IP that was shown when you ran ip a earlier.

In the DNS fields, enter 8.8.8.8 for the first DNS and 1.1.1.1 for the second. Save the settings.

From this point on, your phone will always use that IP address on this network, so your SSH connection address will never change.

---

## 12. Running PocketBase as a Database Server

PocketBase is a lightweight backend with a built-in SQLite database, authentication system, file storage, and an admin dashboard. It is distributed as a single binary with no dependencies.

Important note about version compatibility: PocketBase versions from v0.23.0 onward require a Linux kernel feature called statx, which was introduced in kernel version 4.11 in 2017. The Samsung J7 Prime runs kernel version 3.18, so those newer versions will crash immediately. Additionally, builds after a certain Go version require 64-bit execution, which is not available on the J7 Prime due to Samsung shipping a 32-bit kernel on a 64-bit processor. For this reason, you must use version 0.22.27 specifically. If your device is newer and runs a 64-bit kernel, you can use the latest version.

In Termux (not inside Ubuntu), download and run PocketBase:

```bash
cd ~
wget https://github.com/pocketbase/pocketbase/releases/download/v0.22.27/pocketbase_0.22.27_linux_armv7.zip
unzip pocketbase_0.22.27_linux_armv7.zip
chmod +x pocketbase
./pocketbase serve --http="0.0.0.0:8090"
```

Open your browser on Windows and go to:

```
http://172.16.0.214:8090/_/
```

You will be prompted to create an admin account. After creating it, you have access to the full PocketBase admin dashboard where you can create collections, manage records, configure authentication, and access the API.

Common issues at this step:

If you see a SIGSYS error mentioning statx or geteuid in the crash output, the version you downloaded is incompatible with your kernel. Confirm you are using version 0.22.27 specifically.

If the port is already in use, choose a different port number:

```bash
./pocketbase serve --http="0.0.0.0:8091"
```

---

## 13. Keeping Services Running When the Screen is Off

This is the most critical part of the setup. By default, Android will suspend or kill background processes when the screen turns off, even if you have disabled battery optimization for Termux. There are two separate problems to solve, and both must be addressed.

### Problem 1: Battery Optimization Killing Termux

Go to Settings and search for Battery. Open the Battery settings page. Scroll down to find "App Power Monitor" or "Unmonitored Apps". Tap on Unmonitored Apps and add Termux to the list. This tells Android not to put Termux to sleep based on usage patterns.

Also make sure the battery saving mode at the top of the Battery page is set to Off, not Mid or Max.

### Problem 2: CPU Entering Deep Sleep When the Screen Turns Off

Even with battery optimization disabled, Android's kernel can still throttle CPU activity and suspend processes when the screen turns off. The battery optimization setting only prevents Android from scheduling app termination. It does not prevent the CPU from entering deep sleep states.

The correct solution is a wake lock. A wake lock is a signal your app sends to the Android kernel that says the CPU must stay active. Termux includes a built-in command for this.

Install the Termux API package:

```bash
pkg install termux-api
```

Also install the Termux:API companion app on your phone. Download it from https://f-droid.org/en/packages/com.termux.api and install it:

```powershell
.\adb.exe install termux-api.apk
```

To acquire a wake lock that prevents the CPU from sleeping:

```bash
termux-wake-lock
```

This must be run every time Termux starts. The wake lock is released automatically when Termux is closed or when you run:

```bash
termux-wake-unlock
```

The wake lock does increase battery drain because the CPU cannot enter its lowest power states. This is unavoidable. If you want the phone to act as a server, the CPU needs to stay active.

### Problem 3: Auto-Starting on Boot

Install Termux:Boot, which allows Termux to start automatically when the phone boots:

```powershell
.\adb.exe install termux-boot.apk
```

Open the Termux:Boot app on your phone once. Just opening it is enough to register it as a boot service. Close it immediately after.

Now create the startup script that Termux:Boot will execute on every boot:

```bash
mkdir -p ~/.termux/boot
nano ~/.termux/boot/start.sh
```

Paste the following content:

```bash
#!/data/data/com.termux/files/usr/bin/bash
sleep 15
termux-wake-lock
sshd
tmux new-session -d -s main
tmux send-keys -t main "proot-distro login ubuntu -- /root/pb/pocketbase serve --http=0.0.0.0:8090" Enter
```

Save the file with Ctrl+X, then Y, then Enter.

Make the script executable:

```bash
chmod +x ~/.termux/boot/start.sh
```

The sleep 15 at the beginning gives Android time to fully initialize networking before the services start. Without this delay, the SSH server may fail to bind to the network interface.

### Setting Up tmux for Persistent Sessions

tmux allows you to create terminal sessions that continue running even when you disconnect from SSH. Install it in Termux:

```bash
pkg install tmux
```

To manually start everything right now and test that it works:

```bash
termux-wake-lock
sshd
tmux new-session -d -s main
tmux send-keys -t main "proot-distro login ubuntu -- /root/pb/pocketbase serve --http=0.0.0.0:8090" Enter
```

To verify PocketBase is running inside the tmux session:

```bash
tmux attach -t main
```

You should see PocketBase running in the terminal. Press Ctrl+B then D to detach from the session without stopping it.

From this point on, even if you close Termux, disconnect SSH, or lock the phone screen, PocketBase will keep running. On every reboot, the boot script will bring everything back up automatically within about 15 to 20 seconds.

Common issues at this step:

If services stop when the screen turns off despite following these steps, confirm that termux-wake-lock is running. You can check by looking for a persistent notification from Termux in your notification shade. If the wake lock is active, Termux will show a notification that says something about holding a wake lock.

If Termux:Boot does not start your script on reboot, make sure the script file is executable and that you opened the Termux:Boot app at least once after installing it.

If sshd fails in the boot script but works when run manually, increase the sleep value from 15 to 30.

---

## 14. Exposing Your Server to the Internet

By default, your server is only accessible from devices on the same local network. To reach it from anywhere in the world, you have three options.

### Option 1: Cloudflare Tunnels (No Domain Required, Temporary URL)

This is the quickest way to get a public URL. Download cloudflared for ARM inside Termux:

```bash
wget https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-arm
chmod +x cloudflared-linux-arm
./cloudflared-linux-arm tunnel --url http://localhost:8090
```

After a few seconds, it will print a URL like:

```
https://random-words-here.trycloudflare.com
```

This URL is accessible from anywhere in the world and forwards traffic to your PocketBase instance. The URL changes every time you restart cloudflared, which makes it unsuitable for production but useful for testing.

### Option 2: Cloudflare Tunnels (With Your Own Domain, Permanent)

This requires a domain registered with Cloudflare. Follow the full setup documented at:

https://developers.cloudflare.com/cloudflare-one/connections/connect-apps

The permanent tunnel approach creates a stable subdomain like api.yourdomain.com that points to your phone regardless of its public IP address. It also provides automatic HTTPS certificates and Cloudflare's DDoS protection.

### Option 3: Port Forwarding

If you have access to your router's admin panel, you can forward an external port directly to your phone's local IP. Log into your router at 192.168.1.1 or 192.168.0.1, find the Port Forwarding section, and create a rule pointing external port 8090 to internal IP 172.16.0.214 port 8090.

Your server will then be accessible at your public IP address, which you can find by running:

```bash
curl ifconfig.me
```

The disadvantage of port forwarding is that your public IP may change unless you pay for a static IP from your ISP, and it exposes your server directly without Cloudflare's protection layer.

---

## Final Notes

At this point you have a rooted Android phone running a full Ubuntu environment accessible via SSH, with PocketBase as a database backend, a persistent wake lock preventing CPU sleep, automatic startup on boot, and a method to expose your services to the internet.

The J7 Prime with its 2016-era Exynos 7870 processor and 3GB of RAM is a capable lightweight server for personal projects, small APIs, and development environments. For heavier workloads or anything requiring Docker, a phone from 2018 or later with a 64-bit kernel will remove the version compatibility limitations you encountered with this device.

All services run as long as the phone has power and is connected to Wi-Fi. Plug it in permanently if you intend to use it as a full-time server.
