### Patch Repo

You must first be familiar with editing your DSDT. Follow these instructions to add the VoodooI2C patch repo:

1. Open MaciASL and navigate to the preferences.
2. In the preferences, open up the Sources tab and click the plus button.
3. In the name column write `VoodooI2C` and put `http://raw.github.com/alexandred/VoodooI2C-Patches/master` as the URL.
4. Close the preferences window.

### Haswell/Broadwell

VoodooI2C will most of the time require DSDT patches in order to function. To determine whether or not you need these patches, open up IORegExplorer and search for `I2C0` or `I2C1`. If you have results then VoodooI2C should work out of the box. If not then you will need to follow these instructions:


4. Open MaciASL and click the patch tab.
5. On the left-hand column, you should see a VoodooI2C folder. Inside will be various patches tagged Has/Broad. 
6. Select the Windows version that corresponds to the one that was installed on your device when you bought it. If you do not know which version came with your device, find the Windows product key underneath - you should find your version written there. If your device did not come preinstalled with Windows, you will need to test each patch one after the other (in this case, I would recommend starting with Windows 7).
7. Patch your DSDT and save it in the correct location for your bootloader.
8. Restart the system and confirm that you have `I2C0` or `I2C1` in IORegExplorer.

### Skylake

Most of the time, the I2C controller will need patching in the DSDT. Sometimes the I2C slave device will also need patching.

1. You must first identify the PCI ID of the parent I2C controller(s) of your input device. This can be done in Windows using Device Manager, Linux using lspci or OS X using IORegExplorer. 
2. WIP

### Disabling I2C Devices

Sometimes, VoodooI2C does not like it when two devices are on the same I2C controller (such as a touchscreen and accelerometer). If your BIOS does not support switching these devices off individually, you can manually switch them off from the DSDT. First identify the ID of the device you want to switch off. You can do this from IORegExplorer by switching the view to IOACPIPlane in the top left. This will give you a parent-child view of the system's devices. Scroll down until you find the offending I2C controller. You will see its children. Choose the device you want to disable, on the right you will see a model name, for example `SYNA7500`, next to the label 'name'. Search this name in your DSDT until you get something that looks like this:

```
            Device (TPL0)
            {
                Name (_ADR, Zero)  // _ADR: Address
                Name (_HID, "SYNA7500")  // _HID: Hardware ID
                Name (_CID, "PNP0C50")  // _CID: Compatible ID
                Name (_UID, One)  // _UID: Unique ID
                Name (_S0W, 0x04)  // _S0W: S0 Device Wake State
                Method (_DEP, 0, NotSerialized)  // _DEP: Dependencies

                ....
                ....
                ....
             
                Method (_STA, 0, NotSerialized)  // _STA: Status
                {
                    If (LEqual (And (SDS1, One), One))
                    {
                        If (LEqual (RST1, Zero))
                        {
                            Return (0x0F)
                        }
                        Else
                        {
                            If (LEqual (RST2, Zero))
                            {
                                Store (One, RST2)
                                Store (Timer, TMRV)
                            }
                            Else
                            {
                                Divide (Subtract (Timer, TMRV), 0x2710, , Local0)
                                If (LGreater (Local0, TMRI))
                                {
                                    Store (Zero, RST2)
                                    Store (Zero, RST1)
                                }
                            }

                            Notify (TPL0, One)
                            Return (Zero)
                        }
                    }
                    Else
                    {
                        Return (Zero)
                    }
                }

                ....
                ....
                ....
            }
```
You will want to modify the `_STA` method so it looks like this (don't delete anything, just add the line):

```
Method (_STA, 0, NotSerialized)  // _STA: Status
{
Return (Zero)

....
....
....
}
```
Recompile your DSDT and that should disable that specific device.