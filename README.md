# Acer Aspire 3 A315-42 Hackintosh

This repository contains notes, OpenCore configuration files, and troubleshooting information for running macOS on an Acer Aspire 3 A315-42.

## Hardware
- Model: Acer Aspire 3 A315-42
- CPU: AMD Ryzen 5 3500U
- GPU: Radeon Vega 8 graphics, (IGPU)
- RAM: 16GB RAM DDR4 3200mhz (OC with Smokeless umaf)
- Storage: SSD Sata kingston 480gb
- Wi-Fi/BT: Qualcomm Atheros QCA9377

## macOS Version
- Tested macOS: MacOS 13 Ventura
- OpenCore Version: Opencore 1.0.6
- Bootloader: OpenCore

## Notes
This repo is a personal build log and should be treated as a working reference. Before sharing any EFI configuration publicly, remove personal identifiers from the plist, especially:
- SMBIOS serial
- MLB
- ROM
- UUID

## Repository Layout
- `docs/` — hardware details, BIOS settings, installation steps, troubleshooting, and changelog
- `EFI/OC/` — OpenCore configuration and files
- `patches/` — ACPI patches and notes
- `scripts/` — backups and validation helpers

## Setup
1. Install OpenCore on a USB installer.
2. Configure `EFI/OC/config.plist` for your hardware.
3. Add required kexts and drivers.
4. Verify BIOS settings.
5. Boot from the installer and proceed with macOS installation.

## BIOS Settings
Use the notes in `docs/bios-settings.md` as a starting point.

## Troubleshooting
See `docs/troubleshooting.md`.

## License
This project is licensed under the MIT License. See `LICENSE` for details.
