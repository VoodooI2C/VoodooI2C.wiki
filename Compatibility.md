| Device Model  | Generation  | I2C Input Device Model  |  Interface | Special Instructions |
|---|---|---|---|---|
|  Dell Venue 11 Pro | Haswell  | SYNA7500  |  VoodooI2CHIDDevice | Must be on latest BIOS. Windows 7 DSDT Patch required.  |
| ASUS X556UA  | Skylake  | ELAN1000  | VoodooElanTouchpadDevice  | Must use a few DSDT Patches: Windows 10 (May work with 8 as well), INT3442, INT3443 and must delete Lpss kexts  |
|   |   |   |   |   |