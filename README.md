# Installing Fedora on a 2019 16-inch MacBook Pro (T2 Chip)

This guide provides a comprehensive, step-by-step process for installing Fedora Linux on the 2019 16-inch MacBook Pro. This specific model requires special attention due to the **Apple T2 Security Chip**, which controls the keyboard, trackpad, SSD, and audio.

---

## 📋 Prerequisites
- **A 16-inch 2019 MacBook Pro** (Intel CPU with T2 Chip).
- **MicroSD Card:** At least 8GB capacity.
- **USB-C Adapter/Hub:** To connect the MicroSD card to your Mac.
- **Internet Access:** You may need a USB-to-Ethernet adapter or Android phone (for USB tethering) for the initial WiFi driver setup.

---

## 🛠 Step 1: Prepare macOS (The Safety Net)
1. **Backup:** Back up your important data using Time Machine or an external drive.
2. **Partition the SSD:**
   - Open **Disk Utility**.
   - Select your internal SSD and click **Partition**.
   - Add a new partition of at least **64GB to 100GB**.
   - Format it as **MS-DOS (FAT)** and label it `FEDORA`.

---

## 🔒 Step 2: Unlock the T2 Security Chip
By default, Apple blocks third-party operating systems. You must lower these protections:
1. Shut down your Mac.
2. Hold **Command (⌘) + R** and press the Power button. Release when the Apple logo appears.
3. In the menu bar, go to **Utilities > Startup Security Utility**.
4. Set **Secure Boot** to **No Security**.
5. Set **Allowed Boot Media** to **Allow booting from external or removable media**.
6. Restart normally into macOS.

---

## 💿 Step 3: Create the Bootable Media
Standard Fedora images will not work correctly. Use the T2-optimized version.
1. **Download:** Get the latest Fedora T2 ISO from [T2Linux.org](https://wiki.t2linux.org/distributions/fedora/installation/).
2. **Combine Files (if split):** If the ISO is downloaded in parts (e.g., `.iso.00`, `.iso.01`), join them in Terminal:
   ```bash
   cat Fedora-t2linux-Workstation.iso.00 Fedora-t2linux-Workstation.iso.01 > Fedora-T2-Full.iso
   ```
3. **Flash:** Use **BalenaEtcher** or **Fedora Media Writer** to write the `Fedora-T2-Full.iso` to your MicroSD card.

---

## 🚀 Step 4: Boot into Fedora
1. Connect your MicroSD card via the USB-C adapter.
2. Shut down the Mac.
3. Hold the **Option (⌥)** key and press Power.
4. Select the yellow **EFI Boot** icon.
5. In the GRUB menu, select **Start Fedora**.

---

## 💾 Step 5: Installation
1. Once the Live Desktop loads, click **Install to Hard Drive**.
2. **Installation Destination:** Select your internal SSD.
3. **Partitioning:** Choose **Custom**.
4. Delete the `FEDORA` partition you created earlier and tell Fedora to **"Create them automatically"** in that free space.
5. Finish the installation and reboot.

---

## 🔧 Step 6: Post-Installation Fixes
### 1. WiFi Firmware
Open Terminal and run the T2Linux firmware script:
```bash
curl -s https://raw.githubusercontent.com/t2linux/T2Linux-Wiki/main/docs/guides/wifi-firmware.sh | sudo bash
```

### 2. Audio & Kernel Updates
Update your system to ensure the latest T2 kernel patches are active:
```bash
sudo dnf update
```

---

## 🐳 Bonus: Podman on Fedora
Fedora comes with **Podman** pre-installed. It is a daemonless, open-source alternative to Docker.
- To search for a container: `podman search [name]`
- To run a container: `podman run -it [name]`
- **It is 100% free and works out of the box.**

---

*Disclaimer: Proceed at your own risk. Modifying partitions and security settings can lead to data loss if not done carefully.*
