_**This page is outdated and is no longer correct. It is left here for posterity and reference for VoodooI2C versions earlier than v2**_


| Device Model  | Generation  | I2C Input Device Model  |  Interface | Special Instructions |
|---|---|---|---|---|
|  Dell Venue 11 Pro | Haswell  | SYNA7500  |  i2c-hid | Must be on latest BIOS. Windows 7 DSDT Patch required.  |
| Acer C720 Chromebook | Haswell  | CYAP0000<br/>ELAN0000<br/>ATML0000  | Cypress/Elan Touchpad<br>Atmel Touch Screen  | Must flash custom coreboot + Tianocore UEFI Firmware.  |
| Acer C740 Chromebook | Broadwell  | ELAN0000  | Elan Touchpad  | Must flash custom coreboot + Tianocore UEFI Firmware.  |
| Acer CB5-571/C910 Chromebook | Broadwell  | ELAN0000  | Elan Touchpad  | Must flash custom coreboot + Tianocore UEFI Firmware.  |
| Toshiba Chromebook 2 [2015] | Broadwell  | ELAN0000  | Elan Touchpad  | Must flash custom coreboot + Tianocore UEFI Firmware.  |
| Dell Chromebook 13 [2015] | Broadwell  | SYNA0000  | Synaptics Touchpad  | Must flash custom coreboot + Tianocore UEFI Firmware.  |
| ASUS X456UR  | Skylake  | ELAN1000  | Elan Touchpad  | Use INT3442 & INT3443 DSDT patches  |
| ASUS X556UA  | Skylake  | ELAN1000  | Elan Touchpad  | Use Windows 10 + INT3443 DSDT patches and delete Lpss kexts  |
| ASUS ZenBook UX305CA  | Skylake  | ELAN1000  | Elan Touchpad  | N/A  |
| Asus Zenbook UX305UA  | Skylake  | ELAN0100  | Elan Touchpad  | INT3443 + Windows 10 DSDT patches  |
| Asus ZenBook Pro UX501VW  | Skylake  | ELAN1000  | Elan Touchpad  | Windows 8/10 patch might be needed  |
| ASUS Asus K401UB  | Skylake  | ELAN1000  | Elan Touchpad  | Use Windows 8/10 + INT3443 DSDT patches and delete Lpss kexts  |
|  ASUS GL552VW  |  Skylake |  ELAN1000 | Elan Touchpad  | N/A  |
| Lenovo Yoga 720 (15") | Kaby Lake | ELAN0651 | Precision Touchpad | Windows 10 DSDT patch |

The following trackpads have basic multitouch: CYAP0000, ELAN0000, ELAN0100, ELAN0600, ELAN1000, SYNA0000, ELAN0651.