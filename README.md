# Dell Latitude 7490 touchpad: patched INF files for Windows 7 x64

Two patched `.inf` files that let the Alps I2C HID touchpad of the **Dell Latitude 7490** (`ACPI\DELL081C`) be installed on **Windows 7 x64**.

Windows 7 has no inbox I2C HID support, so this touchpad is not detected out of the box. Dell's Windows 10 touchpad package already contains Windows 7 install sections for older Latitude models, but not for the 7490's hardware IDs. This repository only adds those IDs.

> **This repository contains no driver binaries.** You must download the original Dell package yourself (see below) and replace two files in it.

## What's in this repo

| File | Purpose |
|------|---------|
| `AlpHIDI2C.inf` | I2C transport driver ("Alps I2C HID Device"). Added `ACPI\DELL081C` to the `[ApHIDI2C.NTamd64.6.1]` section. |
| `ApHidFiltr.inf` | Touchpad filter driver with the settings utility. Added `HID\DELL081C&Col03` to the Windows 7 section, using the existing `HidFilter_Inst_W7_Dell_E8_01` profile. |

Nothing else was modified.

## Which driver to download

You need the original **Dell Touchpad Driver, version 10.3201.101.108 (A00)**, the Windows 10 x64 package for Latitude 7x80 / 7x90 series laptops.

- Get it from Dell: <https://www.dell.com/support/drivers> → Latitude 7490 → Input → Dell Touchpad Driver. Dell now offers newer versions by default, so look for the older **10.3201.101.108 (A00)** in the driver's version history.
- Extract the downloaded `.exe` (run it and take the unpacked files from its temporary folder, or open it with 7-Zip) and find the `I2Cx64` folder.
- Check that your copy matches before replacing anything:
  - `AlpHIDI2C.inf` contains `DriverVer=04/06/2017,1.0.0.13`
  - `ApHidFiltr.inf` contains `DriverVer = 08/21/2017, 10.3201.101.108`

The patched files in this repo are made for this exact version. Newer packages (for example 10.3201.101.216 A10) are **not** supported. According to the Seven Forums thread listed in the credits, version 10.3201.101.211 (A04) also contains Windows 7 drivers and works with a similar INF edit, but patched files for it are **not** included here.

## Installation

1. In BIOS, enable **Legacy Option ROMs** (required to boot Windows 7).
2. Install the Intel Serial IO **I2C Host Controller** and **GPIO Host Controller** drivers first. Without them the touchpad does not appear in the system.
3. Copy `AlpHIDI2C.inf` and `ApHidFiltr.inf` from this repo into the `I2Cx64` folder, overwriting the originals.
4. The modified INF files no longer match the package's digital signature. Boot with **F8 → Disable Driver Signature Enforcement**, or run `bcdedit /set testsigning on` and reboot.
5. Open Device Manager (`devmgmt.msc`) and find the unknown device whose hardware ID is `ACPI\DELL081C`.
   Update Driver → Browse my computer → Let me pick from a list → Have Disk → select `AlpHIDI2C.inf` → **Alps I2C HID Device**.
6. For the resulting HID device (`HID\DELL081C&Col03`), install the touchpad driver: run `DPInst.exe` from the same folder, or install `ApHidFiltr.inf` the same way via Have Disk.

## Hardware

- Laptop: Dell Latitude 7490
- Touchpad: `ACPI\DELL081C` (child device `HID\DELL081C&Col03`)
- **Not covered:** `ACPI\ELAN25B6`. This is a different (Elan) device that these Alps drivers do not support. If that is your touchpad, you need a separate Elan driver.

## Known limitations

- On the 7490 the Dell touchpad settings utility may treat the touchpad as a generic one, so not all settings may be available.
- **Status: tested on my real hardware. If you see any problems - welcome to Issues.**

## Security note

The 10.3201.101.108 package is from 2017. Dell has published a security advisory (DSA-2021-251, CVE-2021-27971) for the Alps Alpine touchpad driver, fixed in 10.3201.101.216 and later, so older versions are affected. Windows 7 itself no longer receives security updates. Disabling driver signature enforcement or enabling test signing lowers system security further. Consider switching `testsigning` back off after installation if your setup allows it.

## Disclaimer

This project is provided **"as is", without warranty of any kind**. You use it **entirely at your own risk**. The author is not responsible for any damage, data loss, system instability, boot failures, or security problems resulting from the use of these files or the instructions above.

- The files in this repository are modified installation scripts. The modification invalidates the original digital signature, and installing the result requires lowering Windows driver security settings.
- Driver binaries and software are the property of Alps Alpine and Dell Technologies and are **not** distributed here. Download them only from official sources and follow their license terms.
- This project is not affiliated with, endorsed by, or supported by Dell, Alps Alpine, or Microsoft. All trademarks belong to their respective owners.
- Create a system restore point or a full backup before installing any driver.

## Credits

The approach is based on the discussion in the Seven Forums thread "Win7 driver for Dell Latitude 7490 touchpad": <https://www.sevenforums.com/threads/win7-driver-for-dell-latitude-7490-touchpad.415177/>
