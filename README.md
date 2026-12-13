# Unofficial One UI 7 (Android 15) Odin-Flashable ROM for Samsung Galaxy A10 (`SM-A105F` / `SM-A105FN`)

An all-in-one, **Odin-flashable `.tar` package** bringing **One UI 7 (Android 15)** (ported from the Galaxy S21 5G by *The Winner's Cloud*) to the Samsung Galaxy A10 — complete with **Equiknox Kernel**, **TWRP 3.7.0**, and a **patched `param.bin`** out of the box.

```text
/*
 * Your warranty is now void.
 *
 * I am not responsible for bricked devices, dead SD cards,
 * thermonuclear war, or you getting fired because the alarm app failed. Please
 * do some research if you have any concerns about features included in this ROM
 * before flashing it! YOU are choosing to make these modifications, and if
 * you point the finger at me for messing up your device, I will laugh at you.
 *
 * Flashing custom firmware also permanently trips Knox (0x1).
 */
```

> 📌 **Note:** This odin flashable One UI 7 does **NOT** include KernelSU, APatch, or Magisk! You have to patch the Boot Image yourself if you want Root Access!

> ℹ️ **Download Mode Note:** After flashing this ROM, **`CARRIER_ID:` will appear blank/empty** in Download Mode. This is completely normal and expected due to the modified `product.img` used in this port — it will not affect cellular signal, mobile data, or future Odin flashing.

---

## 🔒 What Does Tripping Knox (`0x1`) Mean?
Unlocking the bootloader and flashing unofficial binaries permanently blows a physical hardware **e-Fuse** inside the processor, changing the Knox Warranty Void status from `0x0` to **`0x1`**. **This cannot be undone**, even if you flash back full stock Samsung firmware later.

Once Knox is tripped (`0x1`), the following Samsung services will permanently stop working:
- ❌ **Samsung Pay / Samsung Wallet**
- ❌ **Samsung Pass**
- ❌ **Secure Folder**
- ❌ **Samsung Health** *(some features may require workarounds or patched APKs)*
- ❌ **Official Samsung Warranty** *(hardware warranty claims may be denied)*

*(Note: Standard Google services, Play Store, YouTube, and most third-party apps continue to work normally, though banking apps or Play Integrity may require Magisk/KernelSU + Play Integrity Fix modules.)*

---

## 📱 Supported Devices & Bootloader Requirement
- ✅ **Supported Models:** `SM-A105F` & `SM-A105FN` *(Unified package — works identically on both Exynos 7884B variants)*
- ✅ **Required Base / Bootloader:** **Binary `U9` (`XXS9` / `XXU9`)** Stock Android 11 firmware.
- ❌ **NOT Supported:** `SM-A105G`, `SM-A105M`, `SM-A105N`, or other binary revisions.

---

## ✨ What's Included in This Package
- **One UI 7 (Android 15) System:** Based on the Galaxy S21 5G One UI 7 Port (*The Winner's Cloud*).
- **Equiknox Kernel (`boot.img`):** Unlocks full **Exynos 7904 (`universal7904`) CPU clock speeds** on the Exynos 7884B (removing Samsung's factory clock cap on both BIG and LITTLE cores for significantly smoother performance).
- **Pre-installed TWRP 3.7.0 (`recovery.img`):** Built directly into the `AP` tar — no need to flash custom recovery separately.
- **Patched `param.bin`:** Removes all annoying *"Bootloader is unlocked"* / *"Software integrity"* warning screens for a clean, stock-like boot splash.
- **Unrooted out of the box:** No pre-installed root solution (patch `boot.img` manually with Magisk, APatch, or KernelSU if needed).

---

## 📋 Prerequisites
1. **Unlocked Bootloader** on your Galaxy A10 (`SM-A105F` / `SM-A105FN`).
2. **Stock Android 11 (`XXS9` / Binary `U9`)** firmware already installed as the base bootloader/modem.
3. **Samsung USB Drivers** installed on your Windows PC.
4. **Odin v3.14.4** (or Patched Odin).
5. **At least 50% battery charge** before starting.

---

## 🚀 Start Flashing Guide

### Step 1: Enter Download Mode
1. Power off your Galaxy A10 completely.
2. Press and hold **Volume Up + Volume Down** simultaneously, then connect the USB cable to your PC.
3. When the blue warning screen appears, press **Volume Up** once to enter **Download Mode**.

### Step 2: Flash via Odin
1. Open **Odin** as Administrator on your Windows PC and confirm your phone shows up in the `ID:COM` slot (`Added!`).
2. Click the **AP** button and select:
   `AP_A105FNXXSGCWB12_CL21848546_QB62131870_ONEUI7_user_low_ship_meta_OS15.tar`
   *(Wait 10–20 seconds for Odin to verify the ~3.76 GB archive).*
3. *(If provided separately)* Load `vbmeta.tar` into the **USERDATA** slot.
4. Open the **Options** tab in Odin:
   - ✅ **Auto Reboot** (Checked)
   - ✅ **F. Reset Time** (Checked)
   - ❌ **Re-Partition** (Must be **UNCHECKED**)
5. Click **Start** and wait until the progress bar finishes and Odin displays the green **PASS!** box.

### Step 3: Boot into TWRP & Format Data (Mandatory!)
> ❗ **Do NOT skip this step!** Because you are migrating from Stock Android 11 (`XXS9`) to ported Android 15 (One UI 7), encrypted user data will cause a bootloop unless formatted.

1. Keep your eyes on the screen as Odin finishes. **The exact moment the phone screen turns black to reboot**, immediately press and hold **Volume Up + Power** until **TWRP 3.7.0** boots up.
   *(Note: Thanks to the patched `param.bin`, you won't see the unlocked bootloader warning screen.)*
2. In TWRP, tap **Wipe** → **Format Data**.
3. Type `yes` and press Enter on the keyboard to confirm.
4. Once finished, go back and tap **Reboot** → **System**.

### Step 4: First Boot
- The first boot on Exynos 7884B takes approximately **5 to 8 minutes**. Be patient and do not interrupt it.
- *(Note: Because the Equiknox kernel unlocks full Exynos 7904 CPU frequencies, the phone may run slightly warmer during initial app setup or heavy gaming — this is normal.)*

---

## 🔧 Troubleshooting
- **`CARRIER_ID:` is blank in Download Mode:** Completely normal due to the modified `product.img`. Nothing is broken, and if you ever revert to full Stock firmware (including Stock `CSC` / `PRODUCT`), it will return automatically.
- **Phone keeps rebooting / stuck on Samsung logo after 10 minutes:** Boot back into TWRP (**Volume Up + Power**), go to **Wipe → Format Data → type `yes`**, and reboot again.
- **Odin fails with `SW REV. CHECK FAIL` or `SECURE CHECK FAIL`:** Ensure your device is on **Binary `U9` (`XXS9`)**, **OEM Unlocking** is enabled, and the Bootloader is unlocked in Download Mode.

---

## ☕ Support the Young Developer
This Odin-flashable repack was built by my **13-year-old son**, who enjoys bringing old Samsung devices back to life (he also recently revived a Galaxy Tab 4 `SM-T335` with `/e/OS` Android 11, and converted this One UI 7 port into an all-in-one Odin package with TWRP 3.7.0 and a patched `param.bin`).

---

The ROM is completely **free for everyone**, and all original credits belong to the base ROM and kernel developers listed below.

---

## 🙏 Credits
- **The Winner's Cloud** (SourceForge) — Galaxy S21 5G One UI 7 Base Port.
- **Equiknox Kernel Team** — Exynos 7884B / 7904 unlocked kernel.
- **TWRP Team & A10 Maintainers** — TWRP 3.7.0 recovery.
