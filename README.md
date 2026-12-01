# Other Desktop — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-1-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **Other Desktop** (Desktop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **HUAWEI MateStation B520** | - | - | macOS | [Download 7z](https://github.com/ocboot/Other-Desktop-Hackintosh-EFI/releases/download/latest/HUAWEI-MateStation-B520-EFI.7z) · [Details](https://ocboot.com/huawei-matestation-b520-efi/) |

## Model Notes & BIOS Settings

### HUAWEI MateStation B520

HUAWEI MateStation B520 (PUBZ-W) business desktop. A dGPU must be installed to run macOS (low-profile RX 560 / RX 480 recommended); the iGPU is not supported.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/Other-Desktop-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
