# ADB Scripts (Android Debug Bridge)
Android Deug Bridge is required to allow connection to your device for android apop development. Below are some common scripts for playing around with adb.

<br>

## 1. Initial Setup: Android studio + SDK tools

Android Studion can be downloaded from the [official site](https://developer.android.com)

Detailed setup for SDK tooks on linux can be found [here](https://github.com/ankur1812/devkit-setup-scripts/blob/main/ubuntu/android-studio.md)

<br>
<br>

## 2. Basic commands: 
```
adb kill-server
adb devices
adb tcpip 5555
adb connect phone_ip:5555
```

<br>

## 3 Debugging / Fixing failing device connections

In case, there are connection issues with a new device, add the device's vendor ID to `android_usb.ini` file
<br>
 
#### android_usb.ini file location: 

```
Windows: %USERPROFILE%\.android\adb_usb.ini
Linux/Mac: ~/.android/adb_usb.ini
```

### 3.1. Find the Device ID use the `lsusb` command 

(Note: Below is a cheatsheet for popular vendor Hexcodes )

```
0x2a96  ← ASUS
0x1ebf  ← BQ
0x2a70  ← Essential
0x18d1  ← Google
0x1004  ← LG
0x2a45  ← Meizu
0x0e8d  ← MediaTek
0x2a4d  ← Micromax
0x12d1  ← Huawei
0x24e3  ← HTC
0x22b8  ← Motorola
0x0bb4  ← OnePlus (formerly HTC's code, reused)
0x04e8  ← Samsung
0x1f3a  ← Sharp
0x0489  ← Sony Ericsson
0x0502  ← Toshiba
0x17ef  ← Lenovo
0x05c6  ← Qualcomm / Xiaomi (shared with some others)
0x2ae5  ← Vivo
0x2a48  ← Wiko
0x2a40  ← ZTE
```

Incase the hexcode isn't available in the above list, it can be fetched using the `lsusb` command:

```
> lsusb
    Bus 001 Device 005: ID 0e8b:102a MediaTek Inc. LAVA LXX5004
    ......
    Bus 002 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
    Bus 003 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
```
In the `lsusb` list, search for the `<Vendor_ID>:<Product_ID>` pair for your android device.
E.g. 0e8b is the Vendor ID (for MediaTek) and 102a is product ID (specific to the smartphone model).

*NOTE*: In android_usb.ini, *the hex code must start with 0x*. So the above case for MediaTek, entry for your smartphone would be *0x0e8e*


Once the `android_usg.ini` is updated, restart the adb server.
```
adb kill-server
adb start-server
```
<br>


### 3.2. (For Linux) You may need to updated udev permissions
<br>


```
sudo nano /etc/udev/rules.d/51-android.rules

# Add the device info to the file:
# SUBSYSTEM=="usb", ATTR{idVendor}=="18d1", MODE="0666", GROUP="plugdev"


# Restart the udev services.

sudo udevadm control --reload-rules
sudo service udev restart

```


