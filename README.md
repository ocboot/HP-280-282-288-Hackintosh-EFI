# HP 280 282 288 — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-3-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **HP 280 282 288** (Desktop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **HP 282 Pro G4 Microtower PC** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-280-282-288-Hackintosh-EFI/releases/download/latest/HP-282-Pro-G4-Microtower-PC-EFI.7z) · [Details](https://ocboot.com/hp-282-pro-g4-microtower-pc-efi/) |
| **HP 288 Pro G4 MT Business PC** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-280-282-288-Hackintosh-EFI/releases/download/latest/HP-288-Pro-G4-MT-Business-PC-EFI.7z) · [Details](https://ocboot.com/hp-288-pro-g4-mt-business-pc-efi/) |
| **HP 288 Pro G6** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-280-282-288-Hackintosh-EFI/releases/download/latest/HP-288-Pro-G6-EFI.7z) · [Details](https://ocboot.com/hp-288-pro-g6-efi/) |

## Model Notes & BIOS Settings

### HP 288 Pro G4 MT Business PC

Be sure to update the BIOS to the latest version first.

### HP 288 Pro G6

HP 288 Pro G6 mini desktop with 10th Gen iGPU and HDMI output.

- Display output: HDMI
- Wi-Fi/BT: BCM94360

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/HP-280-282-288-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
