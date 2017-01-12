| Device Model  | Generation  | I2C Input Device Model  |  Interface | Special Instructions |
|---|---|---|---|---|
|  Dell Venue 11 Pro | Haswell  | SYNA7500  |  i2c-hid | Must be on latest BIOS. Windows 7 DSDT Patch required.  |
| Acer C720 Chromebook | Haswell  | CYAP0000<br/>ATML0000  | Cypress Touchpad/Atmel Touch Screen  | Must flash custom coreboot + Tianocore UEFI Firmware.  |
| Acer C740 Chromebook | Broadwell  | ELAN0000  | Elan Touchpad  | Must flash custom coreboot + Tianocore UEFI Firmware.  |
| Acer CB5-571/C910 Chromebook | Broadwell  | ELAN0000  | Elan Touchpad  | Must flash custom coreboot + Tianocore UEFI Firmware.  |
| Toshiba Chromebook 2 [2015] | Broadwell  | ELAN0000  | Elan Touchpad  | Must flash custom coreboot + Tianocore UEFI Firmware.  |
| Dell Chromebook 13 [2015] | Broadwell  | SYNA0000  | Synaptics Touchpad  | Must flash custom coreboot + Tianocore UEFI Firmware.  |
| ASUS X556UA  | Skylake  | ELAN1000  | Elan Touchpad  | Must use a few DSDT Patches: Windows 10 (May work with 8 as well), INT3442, INT3443 and must delete Lpss kexts  |
|  ASUS GL552VW  |  Skylake |  ELAN1000 | Elan Touchpad  | N/A  |
| Asus ZenBook Pro UX501VW  | Skylake  | ELAN1000  | Elan Touchpad  | Windows 8/10 Patch might be needed. Try without first (If you already have it, it's OK)  |
| ASUS ZenBook UX305CA  | Skylake  | ELAN1000  | Elan Touchpad  | N/A  |
| ASUS X456UR  | Skylake  | ELAN1000  | Elan Touchpad  | Use INT3442 & INT3443 DSDT patches  |