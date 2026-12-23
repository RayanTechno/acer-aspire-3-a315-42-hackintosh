# Acer Aspire 3 A315-42 Hackintosh

OpenCore EFI and notes for running macOS on an Acer Aspire 3 A315-42.
This is a personal build log, kept as a working reference.

## Hardware

| Component | Detail |
| --- | --- |
| Model | Acer Aspire 3 A315-42 |
| CPU | AMD Ryzen 5 3500U (4C/8T, Zen+) |
| iGPU | AMD Radeon Vega 8 — driven by `NootedRed` |
| RAM | 16 GB DDR4-3200 (configured with Smokeless UMAF) |
| Storage | Kingston SATA SSD 480 GB |
| Wi-Fi / Bluetooth | Qualcomm Atheros QCA9377 — `Ath10kMac` + `QCABluetoothFirmware` |
| Ethernet | Realtek — `RealtekRTL8111` |

## Software

- macOS Sequoia 15.8.3 (build `24H241`); the EFI was originally built on macOS 13 Ventura
- OpenCore (config schema from a 1.x build; the `OpenCore.efi` in this tree carries no version stamp, confirm with `ocvalidate`)
- SMBIOS model: `MacBookPro16,2`

## Privacy / SMBIOS

`EFI/OC/config.plist` is committed with the SMBIOS fields **zeroed**:

- `SystemSerialNumber` → `000000000000`
- `MLB` → `00000000000000000`
- `SystemUUID` → `00000000-0000-0000-0000-000000000000`
- `ROM` → six zero bytes

Generate your own values with [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) before booting.
Never commit real values.

## Repository layout

```
EFI/
  BOOT/
    BOOTx64.efi
  OC/
    config.plist        # active, sanitised configuration
    OpenCore.efi
    ACPI/               # SSDT-EC, SSDT-HPET, SSDT-PLUG, SSDT-PNLF, SSDT-USBX, SSDT-XOSI
    Drivers/            # OpenCanopy, OpenHfsPlus, OpenLinuxBoot, OpenRuntime,
                        # ResetNvramEntry, ToggleSipEntry, btrfs_x64
    Kexts/              # see table below
    Resources/          # OpenCanopy icons, fonts, audio
    Tools/              # OpenShell, ResetSystem
```

Only the active `config.plist` is versioned; `config-backup.plist` from the ESP is
intentionally not committed.

## Kexts

| Kext | Version |
| --- | --- |
| `AMDRyzenCPUPowerManagement.kext` | 0.7.2 |
| `AppleALC.kext` | 1.9.8 |
| `AppleMCEReporterDisabler.kext` | 1.2 |
| `Ath10kMac.kext` | 0.0.98 |
| `BlueToolFixup.kext` | 2.7.2 |
| `BrcmFirmwareData.kext` | 2.7.2 |
| `BrcmPatchRAM3.kext` | 2.7.2 |
| `BrightnessKeys.kext` | 1.0.3 |
| `ECEnabler.kext` | 1.0.5 |
| `FeatureUnlock.kext` | 1.1.8 |
| `GenericUSBXHCI.kext` | 1.3.0b2 |
| `iBridged.kext` | 1.0.1 |
| `Lilu.kext` | 1.7.2 |
| `NootedRed.kext` | 0.8.10 |
| `NVMeFix.kext` | 1.1.3 |
| `QCABluetoothFirmware.kext` | 1.0.0 |
| `RadeonSensor.kext` | 0.3.3 |
| `RealtekRTL8111.kext` | 3.0.0 |
| `Ryzen-CtlnaAHCIPort.kext` | 341.0.2 |
| `SMCBatteryManager.kext` | 1.3.8 |
| `SMCProcessor.kext` | 1.3.8 |
| `SMCSuperIO.kext` | 1.3.8 |
| `USBMapDummy.kext` | 1.0 |
| `USBToolBox.kext` | 1.2.0 |
| `VirtualSMC.kext` | 1.3.8 |
| `VoodooI2C.kext` | 2.9.1 |
| `VoodooI2CHID.kext` | 1.0 |
| `VoodooPS2Controller.kext` | 2.3.7 |

## Boot arguments

```
npci=0x3000 -radcodec -vi2c-force-polling alcid=22 nvme=-1
```

## Setup

1. Install OpenCore on a USB installer.
2. Copy this `EFI/` tree to the USB EFI partition, after generating your own SMBIOS values.
3. Verify BIOS settings (UEFI boot, Secure Boot off, SATA mode AHCI).
4. Boot from the installer and proceed with the macOS installation.

## Notes

- This project is not affiliated with Apple, Acer, or any kext vendor. Use at your own risk.
- Kexts, drivers and OpenCore binaries belong to their respective upstream projects and licenses.
- The repository history may contain earlier EFI snapshots; treat this tree as the reference.

## License

MIT.
