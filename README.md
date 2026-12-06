# EFI for the ThinkPad X1 Carbon Gen 8, macOS Ventura 13.7.8

OpenCore 1.0.7 for an X1C8 with an Intel AX201, SMBIOS `MacBookPro16,2`. It passes `plutil -lint` and ocvalidate ("No issues found"). Serial numbers are left empty: make your own before booting (see "Set up").

## What works

Checked on one X1C8 (AX201) running 13.7.8:

- **Booting:** from a USB stick, or from the internal disk through another boot menu (see "Boot from the internal disk").
- **Graphics:** acceleration, with the built-in screen lit at boot.
- **Wi-Fi:** the AX201, with the AirDrop build of AirportItlwm.
- **Bluetooth:** needs the included USB map.
- **AirDrop:** from the X1C8 to an iMac on 13.7.8.
- **External display over USB-C:** a 2560×1440 monitor through a dock.
- **Sleep and wake:** including a timed wake (`pmset relative wake`).
- **Keyboard.**

## What doesn't work

- **External display darkens the built-in screen.** Plugging a monitor in can make the built-in screen lose its picture (the backlight stays on) until the next reboot. WhateverGreen's `complete-modeset` fixes that, but then the built-in screen is black at every boot until a sleep and wake, so it's left out.
- **No high refresh rates on external displays.** macOS rejects modes above the iGPU's 337 MHz pixel clock, so the 2560×1440 monitor runs at 59 Hz.
- **No HiDPI ("Retina") sizes for a 2560×1440 monitor.** Don't run one-key-hidpi or similar scripts that write a display override with a modified EDID: they left the X1C8 with no desktop.
- **"Power off Card" in the menu bar panics the Mac.** macOS shows the Thunderbolt controller as a removable card. Choosing "Power off Card" crashes the kernel (`IOThunderboltConnectionManager`). Hide the icon with ⌘-drag, and don't use it.

## Not checked

- Audio (layout 71; if there's no sound, try 11, then 21).
- Trackpad and TrackPoint, brightness keys, and the webcam.
- The HDMI port.
- Thunderbolt devices plugged in after boot.
- Battery life.

## Set up

1. **BIOS:** Sleep State Linux, Secure Boot off, VT-d off, CSM off.
2. **6-core CPUs only** (i7-10710U, i7-10810U): in `Kernel → Emulate`, set `Cpuid1Data` to `EC060800000000000000000000000000` and `Cpuid1Mask` to `FFFFFFFF000000000000000000000000`.
3. **SMBIOS:** under `PlatformInfo → Generic`, fill in the four empty values:
   - `SystemSerialNumber` and `MLB`: `Utilities/macserial/macserial -m MacBookPro16,2 -g -n 1`. Check the serial at [checkcoverage.apple.com](https://checkcoverage.apple.com/): you want "unable to check coverage".
   - `SystemUUID`: from `uuidgen`.
   - `ROM`: the Wi-Fi MAC address without colons.
4. **USB stick:** FAT32 with a GUID partition map. Copy this folder's `EFI` and a Ventura recovery to it:
   ```bash
   cd Utilities/macrecovery && python3 macrecovery.py -b Mac-B4831CEBD52A0C4C -m 00000000000000000 download
   ```
   Copy the `com.apple.recovery.boot` folder it makes to the stick's root.
5. **AirDrop:** keep `-btleadv` in `boot-args`, and keep `AirportItlwm.kext` and `BTLEAdvFixup.kext` together (both from [liqili/itlwm](https://github.com/liqili/itlwm), branch `awdl-airdrop`).
6. **Turn off automatic updates.** Software Update offers Tahoe, which may not work with this EFI.

To debug a boot, add `-v keepsyms=1 debug=0x100` to `boot-args`, and set `Misc → Debug → Target` to 67 for a log file on the boot disk.

## Boot from the internal disk

Copy `EFI/OC` to the internal disk's EFI partition next to the other systems' folders, without replacing anything there. Then add an entry for `EFI/OC/OpenCore.efi` to the boot menu you already use. For systemd-boot (Pop!_OS), that's a file `loader/entries/macos-opencore.conf`:

```
title   macOS (OpenCore)
efi     /EFI/OC/OpenCore.efi
```

`LauncherOption` is `Disabled`, so OpenCore never adds itself to the firmware's boot order. Keep the USB stick as a rescue disk.

## Kexts, in load order

| Kext | Version | Source |
| --- | --- | --- |
| Lilu | 1.7.2 | from the desktop EFI this one started from (EFI.1.0.7) |
| VirtualSMC, SMCProcessor, SMCBatteryManager | 1.3.8 | [acidanthera/VirtualSMC](https://github.com/acidanthera/VirtualSMC/releases) |
| WhateverGreen | 1.7.0 | from the desktop EFI this one started from (EFI.1.0.7) |
| AppleALC | 1.9.7 | from the desktop EFI this one started from (EFI.1.0.7) |
| ECEnabler | 1.0.6 | [averycblack/ECEnabler](https://github.com/averycblack/ECEnabler/releases) |
| NVMeFix | 1.1.3 | from the desktop EFI this one started from (EFI.1.0.7) |
| BrightnessKeys | 1.0.3 | [acidanthera/BrightnessKeys](https://github.com/acidanthera/BrightnessKeys/releases) |
| VoodooPS2Controller (Keyboard, Mouse, Trackpad) | 2.3.7 | [acidanthera/VoodooPS2](https://github.com/acidanthera/VoodooPS2/releases) |
| VoodooI2C, VoodooI2CHID | 2.9.1 | [VoodooI2C/VoodooI2C](https://github.com/VoodooI2C/VoodooI2C/releases) |
| YogaSMC | 1.5.3 | [zhen-zen/YogaSMC](https://github.com/zhen-zen/YogaSMC/releases) |
| IntelMausi | 1.0.8 | from the desktop EFI this one started from (EFI.1.0.7) |
| IntelBluetoothFirmware | 2.4.0 | [OpenIntelWireless/IntelBluetoothFirmware](https://github.com/OpenIntelWireless/IntelBluetoothFirmware/releases) (IntelBTPatcher left out: it clashes with BTLEAdvFixup) |
| BlueToolFixup | 2.7.2 | [acidanthera/BrcmPatchRAM](https://github.com/acidanthera/BrcmPatchRAM/releases) |
| BTLEAdvFixup | 0.9.11 | [liqili/itlwm](https://github.com/liqili/itlwm), branch `awdl-airdrop` |
| AirportItlwm | 2.4.0, Ventura, all cards' firmware | [liqili/itlwm](https://github.com/liqili/itlwm), branch `awdl-airdrop`, commit `9e5abb5` |
| USBMap | 1.0 | made for this laptop's ports |

## Graphics settings

iGPU `PciRoot(0x0)/Pci(0x2,0x0)`: `AAPL,ig-platform-id` `0900A53E`, `device-id` `C89B0000`, `enable-backlight-registers-fix`, `enable-backlight-smoother`. No connector or memory patches. Changing `device-id` to `9B3E0000` together with `framebuffer-stolenmem` and `framebuffer-fbmem` left both screens black.

## If something breaks

- **Wi-Fi:** boot with `-itlawdloff` to rule out the AirDrop code. If it still fails, use upstream AirportItlwm 2.3.0 for Ventura from [OpenIntelWireless/itlwm](https://github.com/OpenIntelWireless/itlwm/releases).
- **Touchpad dead:** check the `_OSI → XOSI` patch and SSDT-XOSI.
- **Brightness doesn't change:** check SSDT-PNLF.
- **`sysctl machdep.xcpm.mode` isn't 1:** check SSDT-PLUG-DRTNIA.
