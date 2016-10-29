| Device Model  | Generation  | I2C Input Device Model  |  Interface | Special Instructions |
|---|---|---|---|---|
|  Dell Venue 11 Pro | Haswell  | SYNA7500  |  i2c-hid | Must be on latest BIOS. Windows 7 DSDT Patch required.  |
| ASUS X556UA  | Skylake  | ELAN1000  | Elan Touchpad  | Must use a few DSDT Patches: Windows 10 (May work with 8 as well), INT3442, INT3443 and must delete Lpss kexts  |
|  ASUS GL552VW  |  Skylake |  ELAN1000 | Elan Touchpad  | N/A  |
| Asus ZenBook Pro UX501VW  | Skylake  | ELAN1000  | Elan Touchpad  | Windows 8/10 Patch might be needed. Try without first (If you already have it, it's OK)  |