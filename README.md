# Modifying-samsung-galaxy-a05s-A057GXXUCDZH2-CUston-software
Made for samsung.
# Samsung Galaxy A05s (SM-A057G) - A057GXXUCDZH2 Modification Toolkit

> **Disclaimer:** Modifying your device's software can void your warranty, trip Samsung Knox (`0x1`), and erase your data. Proceed at your own risk!

## Package Contents
* **USB Driver:** Official Samsung USB Drivers (`v1.9.5.0`)
* **ADB Sideload:** ADB executable and required DLLs
* **Scripts & APKs:** `Startup.sh`, `odin.sh`, and `apk.tar`

## How to Use
1. **Download & Extract:** Download the `.tar` archive from the [Releases](https://github.com) page and extract it on your PC using **7-Zip** or **WinRAR**.
2. **Install Drivers:** Open the `USB Driver` folder and run `SAMSUNG_USB_Driver_for_Mobile_Phones_v1.9.5.0.exe` so your PC can detect your Galaxy A05s.
3. **Prepare Your Phone:**
   * Enable **Developer Options** on your phone (tap *Build Number* 7 times).
   * Turn on **USB Debugging** (and **OEM Unlocking** if flashing custom images).
4. **Use ADB Sideload:**
   * Connect your phone to the PC via USB cable.
   * Open the `ADB SIdeload` folder, type `cmd` in the address bar, and press **Enter**.
   * Test the connection by typing `adb devices`.
[image alt]
