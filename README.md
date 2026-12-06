# EFI for the ThinkPad X1 Carbon Gen 8, macOS Ventura 13.7.8

OpenCore 1.0.7. Built on 5 December 2026 from `EFI.1.0.7`, which came from a desktop (`iMac20,1`, Realtek 2.5G network card, AMD graphics). `EFI.1.0.7` itself wasn't changed.

- **Runs on an X1C8** (Intel AX201) booted from a USB stick: Wi-Fi, Bluetooth, and AirDrop to an iMac on 13.7.8.
- **Checked:** `plutil -lint` passes, and ocvalidate 1.0.7 reports "No issues found". Every file the config names is in the folder.
- **No serial numbers:** `SystemSerialNumber`, `MLB`, `SystemUUID` and `ROM` are empty. Make your own before booting (see "Before the first boot").
- Section numbers below refer to an X1C8 OpenCore guide that isn't part of this repository.

## What's here

```
Hackintosh-Thinkpad-EFI-X1C8
├── EFI/          copy this to the USB stick (later, to the laptop's EFI partition)
│   ├── BOOT/BOOTx64.efi
│   └── OC/       OpenCore.efi, config.plist, ACPI, Drivers, Kexts, Tools, Resources
└── Utilities/    from OpenCore 1.0.7: macrecovery, ocvalidate, macserial (they stay off the stick)
```

## Make the USB stick

1. Format the stick as FAT32 with a GUID partition map (section 4).
2. Download the Ventura recovery. The board ID comes from OpenCore's own `recovery_urls.txt`:
   ```bash
   cd Utilities/macrecovery
   ```
   ```bash
   python3 macrecovery.py -b Mac-B4831CEBD52A0C4C -m 00000000000000000 download
   ```
3. Copy two things to the stick's root: the `com.apple.recovery.boot` folder it made, and this folder's `EFI`.

Ventura 13.7.8 (build 22H730) is the last Ventura update. Apple released it on 20 August 2025 and hasn't released another since. Recovery therefore installs exactly the build your AirDrop allow-list has.

## Before the first boot

1. **The BIOS:** use the settings from section 3: Sleep State Linux, Secure Boot off, VT-d off, CSM off, and so on.
2. **Only for the 6-core i7-10710U or i7-10810U:** in `Kernel → Emulate` set:
   - `Cpuid1Data` to `EC060800000000000000000000000000`
   - `Cpuid1Mask` to `FFFFFFFF000000000000000000000000`

   The 4-core i5 and i7 chips need nothing.
3. **Keyboard language:** `prev-lang:kbd` is set to `en-US:0`. The desktop EFI had it set to `ru-RU:252`.
4. **Make your own SMBIOS.** Under `PlatformInfo → Generic`, fill in the four empty values:
   - `SystemSerialNumber` and `MLB`, from macserial for `MacBookPro16,2`:
     ```bash
     Utilities/macserial/macserial -m MacBookPro16,2 -g -n 1
     ```
   - `SystemUUID`, from `uuidgen`.
   - `ROM`: the Wi-Fi MAC address, written without colons (find it later with `ifconfig en0 | grep ether`).

   Enter the serial at [checkcoverage.apple.com](https://checkcoverage.apple.com/). You want Apple to say it can't check the coverage; if it finds a real Mac, make a new serial and MLB.
5. **Country for AirDrop:** the driver reports the country of the router you're joined to, as Apple's Macs do, so AirDrop picks the same channel as your iPhone and other Macs. To force a country, add `itlwm_cc=XX` to `boot-args` (for example `itlwm_cc=DE`).

## After installing

1. **AirDrop:** `AirportItlwm.kext` and `BTLEAdvFixup.kext` are a pair, built together from [liqili/itlwm](https://github.com/liqili/itlwm), branch `awdl-airdrop`. Keep `-btleadv` in `boot-args`. Section 6 lists the checks.
2. **Copy `EFI` to the internal disk's EFI partition** (section 7.1). Keep the stick as a rescue disk.
3. **Later, still on the laptop:**
   - Make the CPUFriend data provider (7.6).
   - Replace the prebuilt SSDTs with ones SSDTTime makes from this laptop's own DSDT (5.3).
   - Turn off automatic macOS updates. Ventura gets no more updates, but Software Update will offer the newest Tahoe, which may not be on the allow-list.

## What changed from EFI.1.0.7

| Area | EFI.1.0.7 (desktop) | Now (X1C8) |
| --- | --- | --- |
| `BOOT/BOOTx64.efi` | GRUB, running a PCIe power script for the desktop | OpenCore 1.0.7's own `BOOTx64.efi` |
| ACPI | SSDT-PLUG, SSDT-EC, SSDT-AWAC, SSDT-USBX (off), SSDT-USB-Reset (off), SSDT-RHUB | SSDT-PLUG-DRTNIA, SSDT-AWAC, SSDT-USBX, SSDT-PNLF, SSDT-XOSI with the `_OSI → XOSI` patch. **SSDT-EC is gone:** the ThinkPad's own controller is already named `EC`, so a fake one would clash |
| Booter quirks | Desktop set (`EnableWriteUnprotector` on, `RebuildAppleMemoryMap` and `SetupVirtualMap` off) | Dortania's Comet Lake laptop set: `RebuildAppleMemoryMap`, `SetupVirtualMap`, `SyncRuntimePermissions` and `ProtectUefiServices` on, `EnableWriteUnprotector` off |
| iGPU | `0300C89B` (desktop UHD 630, display off) | `0900A53E` with `device-id` `C89B0000`, as the community X1C8 EFI's README gives them; no connector patches. `complete-modeset`: without it, the built-in screen loses its picture (the backlight stays on) when an external display connects over USB-C, and stays dark until reboot. `enable-backlight-registers-alternative-fix` and `enable-backlight-smoother`: on 13.4 and later the older `enable-backlight-registers-fix` does nothing, and the smoother needs the alternative fix |
| Audio | `alcid=1` | `layout-id` 71 on `PciRoot(0x0)/Pci(0x1f,0x3)` |
| Kernel quirks | `AppleCpuPmCfgLock` on, `PowerTimeoutKernelPanic` on | `AppleCpuPmCfgLock` off; `PowerTimeoutKernelPanic` **off**, because the AirDrop fork of itlwm says it slows AirDrop (on Tahoe and Sequoia; untested on Ventura). `AppleXcpmCfgLock` stays on |
| `boot-args` | `agdpmod=pikera alcid=1 unfairgva=6` | `-btleadv` (for BTLEAdvFixup). To debug a boot, add `-v keepsyms=1 debug=0x100` |
| NVRAM | | Added `bluetoothExternalDongleFailed` and `bluetoothInternalControllerInfo`, which BlueToolFixup needs for Intel Bluetooth |
| SMBIOS | `iMac20,1` with the desktop's serial | `MacBookPro16,2`, with the serial, MLB, UUID and ROM left empty for you to fill in. Ventura and Tahoe both support it, so it can stay when you move to Tahoe |
| `SecureBootModel` | Default | Default, as before and as in the community X1C8 EFI. Switch to Disabled only when you move to Tahoe and use `revpatch=sbvmm` |
| Picker | OpenCanopy, GoldenGate theme, `UIScale` 2 | Same theme, `UIScale` 0 (automatic), `GopPassThrough` off |
| Debug | Off | Off: `AppleDebug` and `ApplePanic` off, `Target` 3 (warnings and errors on screen, no log file). To debug a boot, set `Target` to 67, which also writes `opencore-YYYY-MM-DD-HHMMSS.txt` to the root of the boot disk |

## Kexts, in load order

| Kext | Version | Source |
| --- | --- | --- |
| Lilu | 1.7.2 | from EFI.1.0.7 |
| VirtualSMC, SMCProcessor, SMCBatteryManager | 1.3.8 | [acidanthera/VirtualSMC](https://github.com/acidanthera/VirtualSMC/releases) (was 1.3.7 without the plugins) |
| WhateverGreen | 1.7.0 | from EFI.1.0.7 |
| AppleALC | 1.9.7 | from EFI.1.0.7 |
| ECEnabler | 1.0.6 | [averycblack/ECEnabler](https://github.com/averycblack/ECEnabler/releases) |
| NVMeFix | 1.1.3 | from EFI.1.0.7 |
| BrightnessKeys | 1.0.3 | [acidanthera/BrightnessKeys](https://github.com/acidanthera/BrightnessKeys/releases) |
| VoodooPS2Controller with Keyboard, Mouse, Trackpad (its VoodooInput off) | 2.3.7 | [acidanthera/VoodooPS2](https://github.com/acidanthera/VoodooPS2/releases) |
| VoodooI2C (VoodooGPIO, VoodooI2CServices, VoodooInput), VoodooI2CHID | 2.9.1 | [VoodooI2C/VoodooI2C](https://github.com/VoodooI2C/VoodooI2C/releases) |
| YogaSMC | 1.5.3 | [zhen-zen/YogaSMC](https://github.com/zhen-zen/YogaSMC/releases) (optional; for its settings pane, install `YogaSMC-App-Release.dmg` from the same page) |
| IntelMausi | 1.0.8 | from EFI.1.0.7 |
| IntelBluetoothFirmware | 2.4.0 | [OpenIntelWireless/IntelBluetoothFirmware](https://github.com/OpenIntelWireless/IntelBluetoothFirmware/releases). IntelBTPatcher left out on purpose: it clashes with BTLEAdvFixup |
| BlueToolFixup | 2.7.2 | [acidanthera/BrcmPatchRAM](https://github.com/acidanthera/BrcmPatchRAM/releases) |
| BTLEAdvFixup | 0.9.11 | [liqili/itlwm](https://github.com/liqili/itlwm), branch `awdl-airdrop` |
| AirportItlwm | 2.4.0, Ventura build with AirDrop | [liqili/itlwm](https://github.com/liqili/itlwm), branch `awdl-airdrop`, commit `9e5abb5` |
| USBMap | 1.0 | made for this laptop's ports; Bluetooth needs it |

The OpenCore files (`OpenCore.efi`, drivers, tools) are byte-identical to the official 1.0.7 release. The release zips I downloaded matched GitHub's published SHA-256 where one exists (OpenCore, VirtualSMC, ECEnabler, BrcmPatchRAM); the rest matched in size. The three prebuilt SSDTs come from [dortania/Getting-Started-With-ACPI](https://github.com/dortania/Getting-Started-With-ACPI).

**Left out from EFI.1.0.7:**
- Desktop hardware: `LucyRTL8125Ethernet`, `USBMap` (the desktop's ports), `USBWakeFixup`, `AppleALCU`, SSDT-EC, SSDT-RHUB, SSDT-USB-Reset.
- The `grub` folder.
- `OpenVariableRuntimeDxe`: emulated NVRAM, which the laptop doesn't need.
- Most of the debugging tools.

## Watch out for

- **The AirDrop build of AirportItlwm has run on one X1C8 only** (AX201, sending to an iMac).
  - If Wi-Fi misbehaves, boot with `-itlawdloff` to rule out the AirDrop code.
  - If Wi-Fi still doesn't work, use upstream AirportItlwm 2.3.0 for Ventura from [OpenIntelWireless/itlwm](https://github.com/OpenIntelWireless/itlwm/releases) instead.
  - If Wi-Fi doesn't work in Recovery, use iPhone USB tethering or a USB Ethernet adapter for the install.
- **The prebuilt SSDTs are generic.**
  - If the touchpad is dead, check the `_OSI → XOSI` patch and SSDT-XOSI first.
  - If brightness doesn't change, check SSDT-PNLF.
  - If `sysctl machdep.xcpm.mode` doesn't print 1, check SSDT-PLUG-DRTNIA.
- **Values copied from one community X1C8 EFI:** layout 71, and the iGPU's `0900A53E` and `C89B0000` from its README. If there's no sound, try layout 11, then 21.
- **External displays have been tested only over USB-C**, through a dock to a 2560×1440 monitor. The HDMI port is untested.
